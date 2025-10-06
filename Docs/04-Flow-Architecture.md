# HamLink iOS - Flow Architecture

## Overview

This document describes the **dynamic behavior** of HamLink through key operational flows, sequence diagrams, and state transitions. It focuses on **how data moves** through the system and **how components interact** over time.

---

## 1. Connection Flow

### 1.1 Initial Connection Sequence

```
┌─────┐                   ┌──────────┐              ┌─────────┐              ┌────────┐
│User │                   │NetworkMgr│              │NWConnect│              │ Server │
└──┬──┘                   └────┬─────┘              └────┬────┘              └───┬────┘
   │                           │                         │                       │
   │ Tap "Connect"             │                         │                       │
   ├─────────────────────────► │                         │                       │
   │                           │ connect(profile)        │                       │
   │                           ├─────────┐               │                       │
   │                           │         │ DNS resolve   │                       │
   │                           │ ◄───────┘               │                       │
   │                           │                         │                       │
   │                           │ Create TCP connection   │                       │
   │                           ├────────────────────────►│                       │
   │                           │                         │ TCP SYN              │
   │                           │                         ├──────────────────────►│
   │                           │                         │                       │
   │                           │                         │ TCP SYN-ACK          │
   │                           │                         │◄──────────────────────┤
   │                           │                         │                       │
   │                           │ stateUpdateHandler()    │                       │
   │                           │◄────────────────────────┤                       │
   │                           │ State: .ready           │                       │
   │                           │                         │                       │
   │                           │ Start receive loop      │                       │
   │                           ├────────────────────────►│                       │
   │                           │                         │                       │
   │                           │                         │ AUTH_CHALLENGE        │
   │                           │◄────────────────────────┼───────────────────────┤
   │                           │ handleTcpData()         │                       │
   │                           ├─────────┐               │                       │
   │                           │         │ Compute       │                       │
   │                           │         │ HMAC-MD5      │                       │
   │                           │ ◄───────┘               │                       │
   │                           │                         │                       │
   │                           │ AUTH_RESPONSE           │                       │
   │                           ├────────────────────────►│──────────────────────►│
   │                           │                         │                       │
   │                           │                         │ AUTH_OK               │
   │                           │◄────────────────────────┼───────────────────────┤
   │                           │                         │                       │
   │                           │                         │ SERVER_INFO           │
   │                           │◄────────────────────────┼───────────────────────┤
   │                           │ handleServerInfo()      │                       │
   │                           ├─────────┐               │                       │
   │                           │         │ Parse codec,  │                       │
   │                           │         │ client ID     │                       │
   │                           │ ◄───────┘               │                       │
   │                           │                         │                       │
   │                           │ Create UDP connection   │                       │
   │                           ├────────────────────────►│                       │
   │                           │                         │                       │
   │                           │ Start heartbeat timers  │                       │
   │                           ├─────────┐               │                       │
   │                           │         │ TCP: 10s      │                       │
   │                           │         │ UDP: 10s      │                       │
   │                           │ ◄───────┘               │                       │
   │                           │                         │                       │
   │                           │ isConnected = true      │                       │
   │                           ├─────────┐               │                       │
   │                           │         │ @Published    │                       │
   │ UI updates                │ ◄───────┘               │                       │
   │◄──────────────────────────┤                         │                       │
   │ "Connected"               │                         │                       │
   │                           │                         │                       │
```

### 1.2 Connection State Transitions

```
        START
          │
          ↓
    ┌───────────┐
    │disconnected│
    └─────┬─────┘
          │ connect() called
          ↓
    ┌───────────┐
    │connecting │
    └─────┬─────┘
          │ TCP established
          ↓
    ┌──────────────────────┐
    │expectingAuthChallenge│
    └─────┬────────────────┘
          │ AUTH_CHALLENGE received
          ↓
    ┌──────────────────┐
    │expectingAuthOk   │
    └─────┬────────────┘
          │ AUTH_OK received
          ↓
    ┌──────────────────┐
    │expectingServerInfo│
    └─────┬────────────┘
          │ SERVER_INFO received
          ↓
    ┌──────────────┐
    │authenticated │
    └─────┬────────┘
          │ Start heartbeats
          ↓
    ┌──────────┐
    │connected │◄────────────┐
    └─────┬────┘             │
          │                  │
          │ Network error    │
          ↓                  │
    ┌──────────────┐         │
    │reconnecting  │─────────┘
    └──────────────┘  Auto-reconnect
                      (exponential backoff)
```

---

## 2. TX Audio Flow (Push-to-Talk)

### 2.1 PTT Press Sequence

```
┌────┐    ┌────────┐   ┌──────────┐   ┌──────────┐   ┌────────┐   ┌────────┐
│User│    │MainView│   │NetworkMgr│   │AudioMgr  │   │AudioSes│   │AVAudio │
└──┬─┘    └───┬────┘   └────┬─────┘   └────┬─────┘   └───┬────┘   └───┬────┘
   │          │              │              │             │            │
   │ Press    │              │              │             │            │
   │ PTT      │              │              │             │            │
   ├─────────►│              │              │             │            │
   │          │ startTransmitting()         │             │            │
   │          ├─────────────►│              │             │            │
   │          │              │ Check:       │             │            │
   │          │              │ - isConnected?            │            │
   │          │              │ - !isReceiving?           │            │
   │          │              │ - PTT mode?   │            │            │
   │          │              ├──────┐        │            │            │
   │          │              │      │        │            │            │
   │          │              │◄─────┘        │            │            │
   │          │              │               │            │            │
   │          │              │ startPTT()    │            │            │
   │          │              ├──────────────►│            │            │
   │          │              │               │ switchToMode(.playAndRecord)
   │          │              │               ├───────────►│            │
   │          │              │               │            │ Set category
   │          │              │               │            │ Set mode (.voiceChat)
   │          │              │               │            │ Set options
   │          │              │               │            │ Apply gain
   │          │              │               │            ├───────────►│
   │          │              │               │            │ Activate   │
   │          │              │               │            ├───────────►│
   │          │              │               │◄───────────┤            │
   │          │              │               │            │            │
   │          │              │               │ Stop existing engine
   │          │              │               ├──────┐     │            │
   │          │              │               │      │     │            │
   │          │              │               │◄─────┘     │            │
   │          │              │               │            │            │
   │          │              │               │ Create new engine
   │          │              │               ├──────┐     │            │
   │          │              │               │      │     │            │
   │          │              │               │◄─────┘     │            │
   │          │              │               │            │            │
   │          │              │               │ Install tap on inputNode
   │          │              │               ├───────────►│            │
   │          │              │               │            │ Tap installed
   │          │              │               │◄───────────┤            │
   │          │              │               │            │            │
   │          │              │               │ Start engine            │
   │          │              │               ├───────────►│            │
   │          │              │               │            │ Engine running
   │          │              │               │◄───────────┤            │
   │          │              │               │            │            │
   │          │              │               │ Start TX health monitor
   │          │              │               ├──────┐     │            │
   │          │              │               │      │     │            │
   │          │              │               │◄─────┘     │            │
   │          │              │               │            │            │
   │          │              │               │ Start iOS voice processing
   │          │              │               ├──────────────────────────┐
   │          │              │               │                          │
   │          │              │◄──────────────┤                          │
   │          │              │               │                          │
   │          │              │ isTransmitting = true                    │
   │          │              ├──────┐        │                          │
   │          │              │      │ @Published                        │
   │          │              │◄─────┘        │                          │
   │          │              │               │                          │
   │ UI       │              │               │                          │
   │ updates  │              │               │                          │
   │◄─────────┤              │               │                          │
   │ "Transmitting"          │               │                          │
   │          │              │               │                          │
   │          │              │               │ ◄────Audio tap fires─────┘
   │          │              │               │ (512 sample buffers @ 48kHz)
   │          │              │               │                          │
   │          │              │               │ txAudioCallback()        │
   │          │              │◄──────────────┤                          │
   │          │              │ processTXAudioDirect()                   │
   │          │              ├──────────────────────────►               │
   │          │              │ [Audio continues...]                     │
   │          │              │                                          │
```

### 2.2 TX Audio Processing Pipeline

```
┌──────────────┐
│ Audio Tap    │ (512 samples @ 48kHz, every ~10ms)
│ Callback     │
└──────┬───────┘
       │ AVAudioPCMBuffer
       ↓
┌──────────────────────┐
│ AudioManager         │ (Audio Thread - Real-time)
│ txAudioCallback      │
└──────┬───────────────┘
       │ Direct function call (no lock)
       ↓
┌──────────────────────┐
│ NetworkManager       │ (Audio Thread - Real-time)
│ processTXAudioDirect │
└──────┬───────────────┘
       │ Check atomic flag
       ↓
┌──────────────────────┐
│ LockFreeTXProcessor  │ (Audio Thread - Real-time)
│ processAudioBuffer   │
└──────┬───────────────┘
       │ AVAudioPCMBuffer
       ↓
┌──────────────────────┐
│ iOSVoiceProcessor    │ (Audio Thread - Real-time)
│ processBufferDirect  │
└──────┬───────────────┘
       │ Convert 48kHz → 16kHz
       │ Apply device-specific gain
       ↓
┌──────────────────────┐
│ VoiceDSPProcessor    │ (Audio Thread - Real-time)
│ processBuffer        │
└──────┬───────────────┘
       │ Presence boost (+0.25dB)
       │ Gentle compression (2:1)
       │ Hard limiting (-1dBFS)
       ↓
┌──────────────────────┐
│ NetworkManager       │ (Audio Thread - Real-time)
│ Split into 320-sample│
│ chunks (20ms frames) │
└──────┬───────────────┘
       │ Escape real-time thread
       ↓
╔══════════════════════╗
║ encodingQueue.async  ║ (Encoding Thread - User Interactive)
╚══════┬═══════════════╝
       │ AVAudioPCMBuffer (320 samples @ 16kHz)
       ↓
┌──────────────────────┐
│ OpusEncoder          │ (Encoding Thread)
│ encodeDirectly       │
└──────┬───────────────┘
       │ Zero-copy pointer encoding
       ↓
┌──────────────────────┐
│ Opus bitstream       │ (Data, ~60-100 bytes)
└──────┬───────────────┘
       │
       ↓
┌──────────────────────┐
│ NetworkManager       │ (Encoding Thread)
│ sendUdpAudioDirect   │
└──────┬───────────────┘
       │ Wrap in SVXLink UDP packet
       │ Add sequence number
       ↓
┌──────────────────────┐
│ NWConnection         │ (Network Thread)
│ send()               │
└──────┬───────────────┘
       │ UDP packet
       ↓
┌──────────────┐
│   Network    │
└──────────────┘
```

### 2.3 PTT Release Sequence

```
┌────┐    ┌────────┐   ┌──────────┐   ┌──────────┐   ┌────────┐
│User│    │MainView│   │NetworkMgr│   │AudioMgr  │   │AudioSes│
└──┬─┘    └───┬────┘   └────┬─────┘   └────┬─────┘   └───┬────┘
   │          │              │              │             │
   │ Release  │              │              │             │
   │ PTT      │              │              │             │
   ├─────────►│              │              │             │
   │          │ stopTransmitting()          │             │
   │          ├─────────────►│              │             │
   │          │              │ stopPTT()    │             │
   │          │              ├─────────────►│             │
   │          │              │              │ Remove taps immediately
   │          │              │              ├──────┐      │
   │          │              │              │      │      │
   │          │              │              │◄─────┘      │
   │          │              │              │             │
   │          │              │              │ Clear TX callback
   │          │              │              ├──────┐      │
   │          │              │              │      │      │
   │          │              │              │◄─────┘      │
   │          │              │              │             │
   │          │              │              │ Stop iOS voice processing
   │          │              │              ├──────┐      │
   │          │              │              │      │      │
   │          │              │              │◄─────┘      │
   │          │              │              │             │
   │          │              │              │ switchToMode(.playback)
   │          │              │              ├────────────►│
   │          │              │              │             │ Set category
   │          │              │              │             │ Activate
   │          │              │              │◄────────────┤
   │          │              │              │             │
   │          │              │              │ Reset VU meters
   │          │              │◄─────────────┤             │
   │          │              │              │             │
   │          │              │              │ Recreate engine for RX
   │          │              │              ├──────┐      │
   │          │              │              │      │      │
   │          │              │              │◄─────┘      │
   │          │              │              │             │
   │          │              │ isTransmitting = false     │
   │          │              ├──────┐       │             │
   │          │              │      │ @Published          │
   │          │              │◄─────┘       │             │
   │          │              │              │             │
   │ UI       │              │              │             │
   │ updates  │              │              │             │
   │◄─────────┤              │              │             │
   │ "Monitoring"            │              │             │
   │          │              │              │             │
```

---

## 3. RX Audio Flow (Receiving)

### 3.1 Talker Start Sequence

```
┌──────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│Server│   │NetworkMgr│   │OpusDecode│   │JitterFIFO│   │AudioMgr  │
└───┬──┘   └────┬─────┘   └────┬─────┘   └────┬─────┘   └────┬─────┘
    │           │              │              │              │
    │ TALKER_START(W1ABC)      │              │              │
    ├──────────►│              │              │              │
    │ (TCP)     │ handleTcpData()            │              │
    │           ├──────┐       │              │              │
    │           │      │ Parse callsign      │              │
    │           │◄─────┘       │              │              │
    │           │              │              │              │
    │           │ currentTalker = "W1ABC"     │              │
    │           ├──────┐       │              │              │
    │           │      │ @Published            │              │
    │           │◄─────┘       │              │              │
    │           │              │              │              │
    │           │ isReceiving = true          │              │
    │           ├──────┐       │              │              │
    │           │      │ @Published            │              │
    │           │◄─────┘       │              │              │
    │           │              │              │              │
    │           │ startUnifiedQSOTimer()      │              │
    │           ├──────┐       │              │              │
    │           │      │       │              │              │
    │           │◄─────┘       │              │              │
    │           │              │              │              │
    │ AUDIO_PACKET (UDP)       │              │              │
    ├──────────►│              │              │              │
    │           │ handleUdpData()            │              │
    │           ├──────┐       │              │              │
    │           │      │ Extract Opus payload│              │
    │           │◄─────┘       │              │              │
    │           │              │              │              │
    │           │ Queue decoding             │              │
    │           ├─────────────►│              │              │
    │           │ decodingQueue.async         │              │
    │           │              │ decode()     │              │
    │           │              ├──────┐       │              │
    │           │              │      │ Opus decompression  │
    │           │              │◄─────┘       │              │
    │           │              │              │              │
    │           │              │ 16kHz PCM    │              │
    │           │              ├─────────────►│              │
    │           │              │              │ writeAudioData()
    │           │              │              ├──────┐       │
    │           │              │              │      │ Write to FIFO
    │           │              │              │      │ Detect chunk size
    │           │              │              │◄─────┘       │
    │           │              │              │              │
    │           │              │              │ Check prebuffer full
    │           │              │              ├──────┐       │
    │           │              │              │      │ 120ms prebuffered?
    │           │              │              │◄─────┘       │
    │           │              │              │              │
    │           │              │              │ Start adaptive timer
    │           │              │              ├──────┐       │
    │           │              │              │      │ Timer interval = chunk size
    │           │              │              │◄─────┘       │
    │           │              │              │              │
    │           │              │              │ Timer fires  │
    │           │              │              ├────────────────────┐
    │           │              │              │ playBufferedAudio()│
    │           │              │              │ Read chunk from FIFO
    │           │              │              │                    │
    │           │              │              │ RX enhancement     │
    │           │              │              │ (if enabled)       │
    │           │              │              │                    │
    │           │              │              │ playAudioBuffer() ─┤
    │           │              │              │                    │
    │           │              │              │◄───────────────────┘
    │           │              │              │              │
    │           │              │              │              │ Sample rate 16kHz→48kHz
    │           │              │              │              ├──────┐
    │           │              │              │              │      │
    │           │              │              │              │◄─────┘
    │           │              │              │              │
    │           │              │              │              │ Write to ring buffer
    │           │              │              │              ├──────┐
    │           │              │              │              │      │
    │           │              │              │              │◄─────┘
    │           │              │              │              │
    │           │              │              │              │ AVAudioSourceNode pulls
    │           │              │              │              ├──────┐
    │           │              │              │              │      │ Read from ring
    │           │              │              │              │      │ → Speaker
    │           │              │              │              │◄─────┘
    │           │              │              │              │
```

### 3.2 RX Audio Processing Pipeline

```
┌──────────────┐
│   Network    │ UDP packet arrives
└──────┬───────┘
       │
       ↓
╔══════════════════════╗
║ NWConnection receive ║ (Network Thread - User Initiated)
╚══════┬═══════════════╝
       │ Data (UDP packet)
       ↓
┌──────────────────────┐
│ NetworkManager       │ (Network Thread)
│ handleUdpData        │
└──────┬───────────────┘
       │ Extract Opus payload
       ↓
╔══════════════════════╗
║ decodingQueue.async  ║ (Decoding Thread - User Interactive)
╚══════┬═══════════════╝
       │ Data (Opus bitstream)
       ↓
┌──────────────────────┐
│ OpusDecoder          │ (Decoding Thread)
│ decode               │
└──────┬───────────────┘
       │ Adaptive frame size (320 or 960 samples)
       │ Automatic PLC
       ↓
┌──────────────────────┐
│ 16kHz PCM            │ AVAudioPCMBuffer
└──────┬───────────────┘
       │
       ↓
┌──────────────────────┐
│ AudioJitterFifo      │ (Decoding Thread)
│ writeAudioData       │
└──────┬───────────────┘
       │ Zero-copy write to circular buffer (480ms capacity)
       │ Detect chunk size (320 or 960)
       │ Prebuffer 120ms
       ↓
┌──────────────────────┐
│ Adaptive Timer       │ (Timer fires based on chunk size)
└──────┬───────────────┘
       │
       ↓
╔══════════════════════╗
║ Timer Queue          ║ (Timer Thread - Default QoS)
╚══════┬═══════════════╝
       │ Timer callback
       ↓
┌──────────────────────┐
│ AudioJitterFifo      │ (Timer Thread)
│ playBufferedAudio    │
└──────┬───────────────┘
       │ Read chunk from FIFO
       ↓
┌──────────────────────┐
│ RXEnhancementProcessor│ (Timer Thread)
│ processBuffer        │ [If enabled and poor signal]
└──────┬───────────────┘
       │ High-pass filter (always)
       │ Noise gate (adaptive)
       │ Voice clarity (adaptive)
       │ Soft limiting
       ↓
┌──────────────────────┐
│ AudioManager         │ (Timer Thread)
│ playAudioBuffer      │
└──────┬───────────────┘
       │ Sample rate conversion 16kHz → 48kHz (custom FIR)
       │                           or → 44.1kHz (AVAudioConverter)
       ↓
┌──────────────────────┐
│ AudioManager         │ (Timer Thread)
│ RingBuffer           │
└──────┬───────────────┘
       │ Write to playback buffer
       ↓
╔══════════════════════╗
║ AVAudioSourceNode    ║ (Audio Thread - Real-time)
║ Pull Callback        ║
╚══════┬═══════════════╝
       │ Read from ring buffer (lock-free)
       ↓
┌──────────────────────┐
│ AVAudioEngine        │ (Audio Thread)
│ mainMixerNode        │
└──────┬───────────────┘
       │ 44.1/48kHz PCM
       ↓
┌──────────────┐
│   Speaker    │ (Hardware DAC)
└──────────────┘
```

### 3.3 Talker End Sequence

```
┌──────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│Server│   │NetworkMgr│   │JitterFIFO│   │AudioMgr  │
└───┬──┘   └────┬─────┘   └────┬─────┘   └────┬─────┘
    │           │              │              │
    │ TALKER_END(W1ABC)        │              │
    ├──────────►│              │              │
    │ (TCP)     │ handleTcpData()            │
    │           ├──────┐       │              │
    │           │      │ Verify callsign matches
    │           │◄─────┘       │              │
    │           │              │              │
    │           │ lastTalker = currentTalker  │
    │           ├──────┐       │              │
    │           │      │       │              │
    │           │◄─────┘       │              │
    │           │              │              │
    │           │ currentTalker = ""          │
    │           ├──────┐       │              │
    │           │      │ @Published            │
    │           │◄─────┘       │              │
    │           │              │              │
    │           │ isReceiving = false         │
    │           ├──────┐       │              │
    │           │      │ @Published            │
    │           │◄─────┘       │              │
    │           │              │              │
    │           │ stopUnifiedQSOTimer()       │
    │           ├──────┐       │              │
    │           │      │       │              │
    │           │◄─────┘       │              │
    │           │              │              │
    │           │ Stop jitter timer           │
    │           ├─────────────►│              │
    │           │              │ stopTimer()  │
    │           │              ├──────┐       │
    │           │              │      │       │
    │           │              │◄─────┘       │
    │           │              │              │
    │           │ Reset RX VU meters          │
    │           ├─────────────────────────────►│
    │           │              │              │
    │           │              │              │ resetVUMeters(resetRX: true)
    │           │              │              ├──────┐
    │           │              │              │      │
    │           │              │              │◄─────┘
    │           │              │              │
```

---

## 4. Error & Recovery Flows

### 4.1 Connection Loss & Auto-Reconnect

```
┌──────────┐   ┌──────────┐   ┌──────────┐
│NetworkMgr│   │NWConnect │   │  Server  │
└────┬─────┘   └────┬─────┘   └────┬─────┘
     │              │              │
     │ Connected, heartbeating     │
     ├──────────────┼─────────────►│
     │ TCP heartbeat every 10s     │
     │              │              │
     │              │              X Network disruption
     │              │                (WiFi drops, cellular handoff)
     │              │
     │ stateUpdateHandler()
     │◄─────────────┤
     │ State: .failed
     ├──────┐       │
     │      │ Detect connection loss
     │◄─────┘       │
     │              │
     │ isConnected = false
     ├──────┐       │
     │      │ @Published
     │◄─────┘       │
     │              │
     │ Check autoReconnect setting
     ├──────┐       │
     │      │ If enabled...
     │◄─────┘       │
     │              │
     │ Schedule reconnection
     ├──────┐       │
     │      │ Exponential backoff:
     │      │ Attempt 1: 5s
     │      │ Attempt 2: 10s
     │      │ Attempt 3: 20s
     │      │ Attempt 4+: 60s
     │      │ (± 20% jitter)
     │◄─────┘       │
     │              │
     │ Wait...      │
     │              │
     │ reconnect()  │
     ├──────┐       │
     │      │ Attempt connection
     │      │ [Same flow as initial connection]
     │◄─────┘       │
     │              │
     │ If successful:
     │ - Restore state
     │ - Resume heartbeats
     │ - Reset backoff
     │              │
     │ If failed:
     │ - Increment attempt counter
     │ - Schedule next attempt
     │   (longer delay)
     │              │
```

### 4.2 Audio Session Interruption (Phone Call)

```
┌──────┐   ┌──────────┐   ┌──────────┐   ┌────────┐
│Phone │   │AVAudioSes│   │AudioMgr  │   │NetworkMgr│
└───┬──┘   └────┬─────┘   └────┬─────┘   └────┬─────┘
    │           │              │              │
    │ Incoming  │              │              │
    │ call      │              │              │
    │           │ Interruption notification   │
    │           ├─────────────►│              │
    │           │ .began       │              │
    │           │              │ handleInterruption()
    │           │              ├──────┐       │
    │           │              │      │ Check if transmitting
    │           │              │◄─────┘       │
    │           │              │              │
    │           │              │ If TX active:│
    │           │              │ stopPTT()    │
    │           │              ├─────────────►│
    │           │              │              │ stopTransmitting()
    │           │              │              ├──────┐
    │           │              │              │      │
    │           │              │              │◄─────┘
    │           │              │              │
    │           │              │ Stop engine  │
    │           │              ├──────┐       │
    │           │              │      │       │
    │           │              │◄─────┘       │
    │           │              │              │
    │           │              │ Maintain network connection
    │           │              │              │ (heartbeats continue)
    │           │              │              │
    │ User      │              │              │
    │ answers   │              │              │
    │ call      │              │              │
    │           │              │              │
    │ ...       │              │              │
    │ Call      │              │              │
    │ ends      │              │              │
    │           │              │              │
    │           │ Interruption notification   │
    │           ├─────────────►│              │
    │           │ .ended       │              │
    │           │              │ handleInterruption()
    │           │              ├──────┐       │
    │           │              │      │ Resume normal operation
    │           │              │◄─────┘       │
    │           │              │              │
    │           │              │ ensureEngineRunning()
    │           │              ├──────┐       │
    │           │              │      │ Restart for RX
    │           │              │◄─────┘       │
    │           │              │              │
```

### 4.3 TX Stall Detection & Recovery

```
┌──────────┐   ┌──────────┐   ┌──────────┐
│AudioMgr  │   │NetworkMgr│   │User/UI   │
└────┬─────┘   └────┬─────┘   └────┬─────┘
     │              │              │
     │ PTT active, transmitting    │
     │              │              │
     │ Start TX health monitor     │
     ├─────────────►│              │
     │              │ Start timer (500ms interval)
     │              ├──────┐       │
     │              │      │       │
     │              │◄─────┘       │
     │              │              │
     │ Audio tap fires normally    │
     ├─────────────►│              │
     │ Buffer       │ lastTXCallbackTime = now
     │              ├──────┐       │
     │              │      │       │
     │              │◄─────┘       │
     │              │              │
     X Audio tap STOPS firing      │
     │   (iOS bug, route change issue)
     │              │              │
     │              │ Timer fires  │
     │              ├──────┐       │
     │              │      │ Check: now - lastTXCallbackTime
     │              │      │ > 500ms?
     │              │◄─────┘       │
     │              │              │
     │              │ STALL DETECTED
     │              ├──────┐       │
     │              │      │ Increment txStallRecoveryAttempts
     │              │◄─────┘       │
     │              │              │
     │ Stop PTT     │              │
     │◄─────────────┤              │
     │              │              │
     │ Wait 100ms   │              │
     │              │              │
     │ Restart PTT  │              │
     │◄─────────────┤              │
     │              │              │
     │ Reinstall tap│              │
     ├──────┐       │              │
     │      │ Retry tap installation
     │◄─────┘       │              │
     │              │              │
     │ If successful:              │
     │ Audio tap fires again       │
     ├─────────────►│              │
     │              │ Recovery successful
     │              ├──────┐       │
     │              │      │ Reset attempts = 0
     │              │◄─────┘       │
     │              │              │
     │ If still stalled after 3 attempts:
     │              │ Force stop PTT
     │              ├─────────────►│
     │              │              │ Show error toast
     │              │              │ "Audio system error"
     │              │              │
```

---

## 5. State Transition Flows

### 5.1 Audio Session Mode Transitions

```
                 ┌───────────────┐
                 │  App Launch   │
                 └───────┬───────┘
                         │
                         ↓
                 ┌───────────────┐
    ┌───────────►│  .playback    │◄────────────┐
    │            │  (RX only)    │             │
    │            └───────┬───────┘             │
    │                    │                     │
    │                    │ PTT press           │
    │                    ↓                     │
    │            ┌───────────────┐             │
    │            │.playAndRecord │             │
    │            │  (TX active)  │             │
    │            │ .voiceChat    │             │
    │            └───────┬───────┘             │
    │                    │                     │
    │                    │ PTT release         │
    │                    └─────────────────────┘
    │
    │ Phone call
    │
    └──────┐
           │
           ↓
    ┌───────────────┐
    │  Interrupted  │ (Phone call active)
    └───────┬───────┘
            │
            │ Call ends
            ↓
    (Return to .playback)
```

### 5.2 RX Enhancement Activation Flow

```
         ┌──────────────────┐
         │ RX audio arrives │
         └────────┬─────────┘
                  │
                  ↓
         ┌──────────────────┐
         │ Measure signal   │
         │ quality (SNR)    │
         └────────┬─────────┘
                  │
                  ↓
            ┌─────┴─────┐
            │  SNR?     │
            └─────┬─────┘
                  │
        ┌─────────┼─────────┐
        │         │         │
      >20dB    10-20dB    <10dB
        │         │         │
        ↓         ↓         ↓
    ┌────────┐ ┌──────┐ ┌──────────┐
    │Bypass  │ │Keep  │ │Enable    │
    │enhance │ │state │ │enhance   │
    └────────┘ └──────┘ └──────────┘
   (good)    (hysteresis) (poor)
        │         │         │
        └─────────┼─────────┘
                  │
                  ↓
         ┌──────────────────┐
         │ Apply processing │
         │ (or pass through)│
         └────────┬─────────┘
                  │
                  ↓
         ┌──────────────────┐
         │  Output audio    │
         └──────────────────┘

State retention (hysteresis):
- Once enhancement enabled, need SNR > 20dB to disable
- Once enhancement disabled, need SNR < 10dB to enable
- Prevents rapid switching on marginal signals
```

---

## 6. Timing Diagrams

### 6.1 TX Audio Timing

```
Time ────────────────────────────────────────────────────────────────►

Audio Tap:
          ├──512──┤├──512──┤├──512──┤├──512──┤├──512──┤├──512──┤
          ~10ms    ~10ms    ~10ms    ~10ms    ~10ms    ~10ms
          (48kHz)

Processing:
          ├1ms┤   ├1ms┤   ├1ms┤   ├1ms┤   ├1ms┤   ├1ms┤
          (RT thread - iOSVoiceProcessor, VoiceDSPProcessor)

Buffering:
          ├─────320 samples @ 16kHz (20ms)─────┤
                                    ├─────320 samples @ 16kHz─────┤

Encoding:
                                    ├2ms┤
                                    (Encoding thread)

UDP Send:
                                      ├send┤
                                      (Non-blocking)

End-to-End TX Latency: ~15-25ms (mic → network)
```

### 6.2 RX Audio Timing

```
Time ────────────────────────────────────────────────────────────────►

UDP Receive:
          ├packet┤    ├packet┤    ├packet┤    ├packet┤
          (20ms frames)

Decoding:
          ├1ms┤        ├1ms┤        ├1ms┤        ├1ms┤
          (Decoding thread)

Jitter FIFO:
          ├─────────120ms prebuffer─────────┤
                                            ├──chunk──┤├──chunk──┤
                                            (Timer-driven)

Enhancement:
                                            ├1ms┤      ├1ms┤
                                            (If enabled)

Sample Rate:
                                              ├1ms┤      ├1ms┤

Ring Buffer:
                                              ├─10ms─┤

Speaker Pull:
                                                ├─────►
                                                (RT thread)

End-to-End RX Latency: ~135-145ms (network → speaker)
                       (Dominated by 120ms jitter buffer)
```

---

## 7. CarPlay Integration Flows

### 7.1 CarPlay Connection Flow

```
┌────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│User│   │CarPlayDel│   │AudioSes  │   │NetworkMgr│   │NowPlaying│
└──┬─┘   └────┬─────┘   └────┬─────┘   └────┬─────┘   └────┬─────┘
   │          │              │              │              │
   │ Connect  │              │              │              │
   │ CarPlay  │              │              │              │
   ├─────────►│              │              │              │
   │          │ templateApplicationScene   │              │
   │          │ didConnect                 │              │
   │          ├──────┐       │              │              │
   │          │      │ Setup Now Playing template        │
   │          │◄─────┘       │              │              │
   │          │              │              │              │
   │          │ Setup MPRemoteCommandCenter│              │
   │          ├─────────────────────────────┼─────────────►│
   │          │ - Play command              │              │
   │          │ - Pause command             │              │
   │          │ - Toggle Play/Pause         │              │
   │          │              │              │              │
   │          │ Detect CarPlay connected    │              │
   │          ├─────────────►│              │              │
   │          │              │ isCarPlayConnected = true   │
   │          │              ├──────┐       │              │
   │          │              │      │ @Published            │
   │          │              │◄─────┘       │              │
   │          │              │              │              │
   │          │              │ Force iPhone mic            │
   │          │              │ (not CarPlay mic)           │
   │          │              ├──────┐       │              │
   │          │              │      │       │              │
   │          │              │◄─────┘       │              │
   │          │              │              │              │
   │          │ Update Now Playing info     │              │
   │          ├─────────────────────────────┼─────────────►│
   │          │ Title: Connection status    │              │
   │          │ Artist: Action              │              │
   │          │ Album: Profile + duration   │              │
   │          │ Artwork: Dynamic            │              │
   │          │              │              │              │
```

### 7.2 CarPlay PTT via Steering Wheel

```
┌────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│User│   │MPRemote  │   │CarPlayVC │   │NetworkMgr│
└──┬─┘   └────┬─────┘   └────┬─────┘   └────┬─────┘
   │          │              │              │
   │ Press    │              │              │
   │ "Play"   │              │              │
   │ on       │              │              │
   │ steering │              │              │
   │ wheel    │              │              │
   ├─────────►│              │              │
   │          │ playCommand.addTarget       │
   │          ├─────────────►│              │
   │          │              │ handlePlayCommand()
   │          │              ├──────┐       │
   │          │              │      │ Check mode
   │          │              │◄─────┘       │
   │          │              │              │
   │          │              │ startTransmitting()
   │          │              ├─────────────►│
   │          │              │              │ [PTT flow]
   │          │              │              │
   │          │              │ Update Now Playing
   │          │              │ Title: "Transmitting"
   │          │              │ Artwork: Red (TX)
   │          │              │              │
   │ Release  │              │              │
   │ "Pause"  │              │              │
   │ button   │              │              │
   ├─────────►│              │              │
   │          │ pauseCommand.addTarget      │
   │          ├─────────────►│              │
   │          │              │ handlePauseCommand()
   │          │              ├──────┐       │
   │          │              │      │       │
   │          │              │◄─────┘       │
   │          │              │              │
   │          │              │ stopTransmitting()
   │          │              ├─────────────►│
   │          │              │              │
   │          │              │ Update Now Playing
   │          │              │ Title: "Monitoring"
   │          │              │ Artwork: Green
   │          │              │              │
```

---

## 8. Performance Flow Analysis

### 8.1 Critical Path Analysis (TX)

```
┌─────────────────────────────────────────────────────────────┐
│                    TX CRITICAL PATH                          │
└─────────────────────────────────────────────────────────────┘

Step                              Time      Cumulative  Thread
────────────────────────────────────────────────────────────────
1. Audio ADC (hardware)           ~5ms      5ms         Hardware
2. Audio tap fires                <0.1ms    5.1ms       Audio RT
3. Callback dispatch              <0.1ms    5.2ms       Audio RT
4. iOSVoiceProcessor              0.5-1ms   5.7-6.2ms   Audio RT
   - Sample rate conversion
5. VoiceDSPProcessor              <0.5ms    6.2-6.7ms   Audio RT
   - DSP processing
6. Buffer chunking                <0.1ms    6.3-6.8ms   Audio RT
7. Queue to encoding              <0.5ms    6.8-7.3ms   Dispatch
8. OpusEncoder                    1-2ms     7.8-9.3ms   Encoding
9. UDP packet wrap                <0.1ms    7.9-9.4ms   Encoding
10. NWConnection.send()           <0.5ms    8.4-9.9ms   Network
11. OS network stack              1-5ms     9.4-14.9ms  Kernel
12. Network transmission          5-20ms    14.4-34.9ms Network
────────────────────────────────────────────────────────────────
Total TX Latency:                 15-35ms  ✅
```

### 8.2 Bottleneck Identification (RX)

```
┌─────────────────────────────────────────────────────────────┐
│                    RX CRITICAL PATH                          │
└─────────────────────────────────────────────────────────────┘

Step                              Time      Cumulative  Thread
────────────────────────────────────────────────────────────────
1. Network transmission           5-20ms    5-20ms      Network
2. UDP receive interrupt          <0.1ms    5.1-20.1ms  Kernel
3. NWConnection callback          <0.5ms    5.6-20.6ms  Network
4. Queue to decoding              <0.5ms    6.1-21.1ms  Dispatch
5. OpusDecoder                    0.5-1ms   6.6-22.1ms  Decoding
6. Jitter FIFO write              <0.1ms    6.7-22.2ms  Decoding
7. ⚠️ JITTER BUFFER PREBUFFER     120ms     126.7-142.2ms Timer ⚠️
8. Timer callback                 <0.1ms    126.8-142.3ms Timer
9. RX enhancement (if enabled)    <1ms      127.8-143.3ms Timer
10. Sample rate conversion        0.5-1ms   128.3-144.3ms Timer
11. Ring buffer write             <0.1ms    128.4-144.4ms Timer
12. AVAudioSourceNode pull        <0.5ms    128.9-144.9ms Audio RT
13. Audio DAC (hardware)          ~5ms      133.9-149.9ms Hardware
────────────────────────────────────────────────────────────────
Total RX Latency:                 135-150ms

BOTTLENECK: Jitter buffer (120ms prebuffer)
- Required for V1 station jitter tolerance (960-sample chunks)
- Could reduce to 60ms for V2 stations (320-sample chunks)
- Trade-off: Latency vs. robustness
```

---

## Summary

HamLink's flow architecture demonstrates:

✅ **Well-Orchestrated Flows** - Clear sequences for connection, TX, RX, error handling

✅ **Low-Latency TX** - 15-35ms mic-to-network with lock-free processing

✅ **Robust RX** - 135-150ms network-to-speaker with jitter tolerance

✅ **Graceful Error Handling** - Auto-reconnect, interruption recovery, stall detection

✅ **Efficient State Transitions** - Clean audio session mode switching

✅ **CarPlay Integration** - Seamless vehicle control with Now Playing UI

✅ **Performance Optimization** - Identified bottlenecks (jitter buffer) with clear trade-offs

The flow architecture achieves **professional-grade real-time communication** with predictable latency, robust error handling, and smooth state management.
