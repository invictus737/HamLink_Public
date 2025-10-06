# HamLink iOS - Logical Architecture

## Overview

This document describes the logical organization of HamLink's components, their responsibilities, dependencies, and interactions. The logical architecture represents the **conceptual structure** independent of physical deployment or runtime concerns.

---

## 1. Architectural Layers

### Layer Diagram

```
╔════════════════════════════════════════════════════════════╗
║                    PRESENTATION LAYER                       ║
║  ┌─────────────┐  ┌──────────────┐  ┌─────────────────┐   ║
║  │  MainView   │  │ SettingsView │  │ CarPlay UI      │   ║
║  │  (SwiftUI)  │  │  (SwiftUI)   │  │ (MediaPlayer)   │   ║
║  └─────────────┘  └──────────────┘  └─────────────────┘   ║
╚════════════════════════════════════════════════════════════╝
                         ↕ @Published / Combine
╔════════════════════════════════════════════════════════════╗
║                  APPLICATION LOGIC LAYER                    ║
║  ┌──────────────────┐  ┌──────────────┐  ┌─────────────┐  ║
║  │ NetworkManager   │  │ ProfileMgr   │  │ AppSettings │  ║
║  │ (Coordinator)    │  │              │  │             │  ║
║  └──────────────────┘  └──────────────┘  └─────────────┘  ║
║                                                             ║
║  ┌──────────────────┐  ┌──────────────┐                   ║
║  │ AudioManager     │  │ AudioSession │                   ║
║  │                  │  │ Manager      │                   ║
║  └──────────────────┘  └──────────────┘                   ║
╚════════════════════════════════════════════════════════════╝
                         ↕
╔════════════════════════════════════════════════════════════╗
║               AUDIO PROCESSING LAYER                        ║
║                                                             ║
║  TX Pipeline:                                               ║
║  ┌──────────────┐ → ┌──────────────┐ → ┌──────────────┐  ║
║  │ iOS Voice    │   │ Voice DSP    │   │ Opus Encoder │  ║
║  │ Processor    │   │ Processor    │   │              │  ║
║  └──────────────┘   └──────────────┘   └──────────────┘  ║
║                                                             ║
║  RX Pipeline:                                               ║
║  ┌──────────────┐ → ┌──────────────┐ → ┌──────────────┐  ║
║  │ Opus Decoder │   │ Jitter FIFO  │   │ RX Enhance   │  ║
║  │              │   │              │   │ Processor    │  ║
║  └──────────────┘   └──────────────┘   └──────────────┘  ║
╚════════════════════════════════════════════════════════════╝
                         ↕
╔════════════════════════════════════════════════════════════╗
║                   NETWORK LAYER                             ║
║  ┌────────────────────────┐  ┌─────────────────────────┐  ║
║  │  SVXLink Protocol      │  │  NWConnection           │  ║
║  │  (TCP + UDP)           │  │  (Apple Network.fw)     │  ║
║  └────────────────────────┘  └─────────────────────────┘  ║
╚════════════════════════════════════════════════════════════╝
                         ↕
╔════════════════════════════════════════════════════════════╗
║                  PLATFORM SERVICES                          ║
║  ┌─────────────┐  ┌──────────┐  ┌────────┐  ┌──────────┐ ║
║  │AVAudioSession│ │ CallKit  │  │CarPlay │  │Background│ ║
║  │   (iOS)      │ │          │  │        │  │  Tasks   │ ║
║  └─────────────┘  └──────────┘  └────────┘  └──────────┘ ║
╚════════════════════════════════════════════════════════════╝
```

---

## 2. Component Catalog

### 2.1 Presentation Layer Components

#### MainView
**Type:** SwiftUI View
**Responsibility:** Primary radio interface
**Key Features:**
- PTT button with gestures (tap, long-press)
- Connection status display
- VU meters (TX/RX with peak hold)
- QSO timer
- Dynamic scaling based on device size

**Dependencies:**
- NetworkManager (observed)
- AudioManager (observed)

**Data Flow:**
- IN: @Published state from managers
- OUT: User actions (PTT press, connect button)

---

#### SettingsView
**Type:** SwiftUI View
**Responsibility:** Configuration interface
**Key Features:**
- 5 connection profiles
- Audio processing controls (Voice Isolation, RX Enhancement)
- Microphone gain per device type
- Application preferences

**Dependencies:**
- ProfileManager (observed)
- AppSettings (observed)
- AudioSessionManager (for Voice Isolation control)
- RXEnhancementProcessor (for enhancement settings)

**Data Flow:**
- IN: Settings state via @Published
- OUT: User configuration changes

---

#### CarPlay UI
**Type:** CarPlay CPTemplateApplicationSceneDelegate
**Responsibility:** Vehicle integration
**Components:**
- CarPlaySceneDelegate (lifecycle)
- CarPlayViewController (custom landscape UI)
- CPNowPlayingTemplate (Now Playing info)
- MPRemoteCommandCenter (steering wheel controls)

**Dependencies:**
- NetworkManager (for status, PTT control)
- CarPlayAlbumArt (dynamic artwork generation)

**Data Flow:**
- IN: Connection state, talker info, QSO duration
- OUT: PTT commands from steering wheel buttons

---

### 2.2 Application Logic Layer Components

#### NetworkManager
**Type:** Singleton Business Logic Coordinator
**Responsibility:** Central orchestrator for network, audio, and state management

**Sub-Responsibilities:**
- TCP/UDP connection lifecycle
- SVXLink protocol implementation
- Authentication (HMAC-MD5)
- Heartbeat monitoring
- VU meter calculations
- QSO timing
- Auto-reconnection
- Background task coordination

**Published State:**
```swift
@Published var isConnected: Bool
@Published var isTransmitting: Bool
@Published var isReceiving: Bool
@Published var currentTalker: String
@Published var lastTalker: String
@Published var rxLevel: Float          // -60 to 0 dB
@Published var rxPeakLevel: Float
@Published var micLevel: Float
@Published var micPeakLevel: Float
@Published var unifiedQSODuration: TimeInterval
@Published var isTOTWarning: Bool
```

**Internal State:**
```swift
private var connectionState: ConnectionState
private var tcpConnection: NWConnection?
private var udpConnection: NWConnection?
private var heartbeatTimer: DispatchSourceTimer?
private var udpSequenceNumber: UInt16
```

**Dependencies:**
- AudioManager (for PTT audio control)
- OpusEncoder/OpusDecoder (for codec operations)
- AudioJitterFifo (for RX buffering)
- NWConnection (Apple Network framework)

**Collaboration:**
- Receives decoded audio from OpusDecoder
- Sends audio to AudioJitterFifo
- Receives encoded audio from OpusEncoder
- Sends UDP packets via NWConnection

---

#### AudioManager
**Type:** Singleton Audio System Manager
**Responsibility:** AVAudioEngine lifecycle and audio I/O

**Key Features:**
- RX playback via AVAudioSourceNode + ring buffer
- TX capture via audio tap
- Sample rate conversion (16kHz ↔ 44.1/48kHz)
- Interruption handling
- Route change handling
- Mute control

**Audio Modes:**
- `.playback` - RX monitoring only
- `.playAndRecord` - TX active (PTT)

**Internal Components:**
```swift
private var audioEngine: AVAudioEngine?
private var sourceNode: AVAudioSourceNode?  // RX playback
private var ringBuffer: RingBuffer          // RX buffer
private var txAudioCallback: ((AVAudioPCMBuffer, Bool) -> Void)?
```

**Dependencies:**
- AudioSessionManager (exclusive AVAudioSession control)
- AVAudioEngine (Apple AVFoundation)
- AVAudioConverter (for 44.1kHz conversion)

**Collaboration:**
- Notifies NetworkManager via callbacks
- Delegates session control to AudioSessionManager
- Receives RX audio from NetworkManager
- Sends TX audio to NetworkManager

---

#### AudioSessionManager
**Type:** Singleton AVAudioSession Controller
**Responsibility:** THE ONLY component that touches AVAudioSession

**Critical Role:** Prevents conflicts from multiple components configuring audio session

**Key Features:**
- Category/mode/options management
- CarPlay detection
- Input/output device tracking
- Hardware/software gain control
- Voice Isolation mode control

**Audio Session Configuration:**
```swift
// RX Mode (.playback)
category: .playback
mode: .default
options: .mixWithOthers

// TX Mode (.playAndRecord)
category: .playAndRecord
mode: .voiceChat  // Enables Voice Isolation on iOS 15+
options: .allowBluetooth, .defaultToSpeaker
```

**Published State:**
```swift
@Published var currentInputDevice: String
@Published var currentOutputDevice: String
@Published var isCarPlayConnected: Bool
```

**Dependencies:**
- AVAudioSession (iOS platform)
- NotificationCenter (for route changes)

---

#### ProfileManager
**Type:** Data Manager
**Responsibility:** Connection profile storage and management

**Profile Data:**
```swift
struct Profile {
    var name: String
    var serverHostname: String
    var callsign: String
    var password: String
    var isActive: Bool
}
```

**Key Features:**
- 5 connection profiles (hardcoded limit)
- Active profile tracking
- UserDefaults persistence
- Published state for reactive UI

**Dependencies:**
- UserDefaults
- Combine (@Published)

---

#### AppSettings
**Type:** Settings Manager with Thread Safety
**Responsibility:** Centralized application settings

**Settings:**
```swift
@Published var autoReconnect: Bool
@Published var keepScreenAwake: Bool
@Published var pttMode: PTTMode  // push vs toggle
@Published var voiceIsolationEnabled: Bool
@Published var opusQualityMode: OpusQualityMode
```

**Thread Safety:**
```swift
private let settingsQueue: DispatchQueue
private let settingsQueueKey: DispatchSpecificKey<Void>

// Deadlock prevention
func getSettingSync<T>(_ getter: () -> T) -> T {
    if DispatchQueue.getSpecific(key: settingsQueueKey) != nil {
        return getter()  // Already on queue
    } else {
        return settingsQueue.sync { getter() }
    }
}
```

**Dependencies:**
- UserDefaults
- Combine

---

### 2.3 Audio Processing Layer Components

#### iOSVoiceProcessor (TX)
**Type:** Singleton TX Audio Processor
**Responsibility:** Prepare microphone audio for encoding

**Processing Steps:**
1. Sample rate conversion (44.1/48/96kHz → 16kHz)
2. Device-specific gain application
3. Validation and format checks

**Pre-Allocated Converters:**
```swift
private var converter48to16: AVAudioConverter?
private var converter44to16: AVAudioConverter?
private var converter96to16: AVAudioConverter?
private var genericConverter: AVAudioConverter?  // For uncommon rates
```

**Device Gain Profiles:**
```swift
Internal Mic:  8dB
Wired Headset: 6dB
Bluetooth:     4dB
CarPlay:       8dB
```

**Dependencies:**
- AVAudioConverter
- AudioSessionManager (for device type detection)
- UserDefaults (for gain storage)

---

#### VoiceDSPProcessor (TX)
**Type:** Singleton TX DSP Enhancer
**Responsibility:** Voice quality enhancement for transmission

**Processing Chain:**
1. Gentle presence boost (+0.25dB @ 2-4kHz)
2. Light compression (2:1 ratio, envelope follower)
3. Conservative hard limiting (-1dBFS)

**Performance:**
- ~7μs per 2048-sample buffer
- ~0.05% CPU usage
- All vDSP operations (SIMD optimized)
- Pre-allocated buffers

**Internal State:**
```swift
private var envelopeState: Float
private var absBuffer: [Float]  // Pre-allocated
```

**Dependencies:**
- Accelerate framework (vDSP)

---

#### OpusEncoder (TX)
**Type:** Singleton Codec
**Responsibility:** Compress PCM audio to Opus format

**Configuration:**
- Input: 16kHz mono PCM, 20ms frames (320 samples)
- Output: Opus bitstream
- Modes:
  - Standard: 20kb/s, 6kHz bandwidth (Mediumband)
  - High: 32kb/s, 8kHz bandwidth (Wideband)

**Encoding Strategy:**
```swift
// Zero-copy pointer encoding
func encodeDirectly(_ buffer: AVAudioPCMBuffer) -> Data? {
    let floatData = buffer.floatChannelData![0]
    let frameCount = Int(buffer.frameLength)

    var packetData = [UInt8](repeating: 0, count: 4000)
    let encodedBytes = opus_encode_float(encoder, floatData,
                                         Int32(frameCount),
                                         &packetData, 4000)
    return Data(packetData.prefix(Int(encodedBytes)))
}
```

**Dependencies:**
- libopus (C library)
- Accelerate framework

---

#### OpusDecoder (RX)
**Type:** Singleton Codec
**Responsibility:** Decompress Opus audio to PCM

**Configuration:**
- Input: Opus bitstream
- Output: 16kHz mono PCM
- Adaptive frame size: 320 samples (V2) or 960 samples (V1 stations)

**Packet Loss Concealment:**
- Automatic PLC by Opus codec
- Graceful degradation on packet loss

**Pre-Allocated Buffers:**
```swift
private var decodeBuffer: [Float]      // 320 samples
private var v1DecodeBuffer: [Float]    // 960 samples
```

**Dependencies:**
- libopus
- Accelerate framework

---

#### AudioJitterFifo (RX)
**Type:** Jitter Buffer
**Responsibility:** Absorb network jitter for smooth playback

**Configuration:**
- Capacity: 480ms (7680 samples @ 16kHz)
- Prebuffer: 120ms (1920 samples)
- Adaptive timer based on detected chunk size

**Algorithm:**
```
1. Receive decoded audio → write to circular FIFO
2. Detect chunk size (320 or 960 samples)
3. Start adaptive timer when prebuffer full
4. Timer fires → pull chunk → send to playback
5. Circular wrap-around for continuous operation
```

**Performance:**
- Zero-copy DMA-style writes
- Lock-free operation
- Handles V1/V2 station jitter differences

**Internal State:**
```swift
private var fifoBuffer: [Float]        // 7680 samples
private var writeIndex: Int
private var readIndex: Int
private var detectedChunkSize: Int     // 320 or 960
private var prebufferingComplete: Bool
```

**Dependencies:**
- DispatchSourceTimer (adaptive timer)

---

#### RXEnhancementProcessor (RX)
**Type:** Singleton Adaptive DSP Enhancer
**Responsibility:** Improve poor quality received audio

**Adaptive Processing:**
- Signal quality detection (SNR-based)
- Hysteresis-based activation (only for poor signals)
- Good signals (SNR > 20dB) → bypass enhancement
- Poor signals (SNR < 10dB) → apply enhancement

**Enhancement Chain:**
1. High-pass filter (200Hz, removes CTCSS/DCS tones) - ALWAYS applied
2. Smooth noise gate (prevents breathing artifacts)
3. Gentle voice clarity boost
4. Soft limiting (soft-knee at 0.85)

**Enhancement Levels:**
```swift
case off        = 0.0   // HPF only
case light      = 0.3   // Gentle processing
case moderate   = 0.6   // Balanced (default)
case aggressive = 1.0   // Maximum enhancement
```

**Signal Quality Detection:**
```swift
private func detectSignalQuality() -> Float {
    // RMS signal power
    // Noise floor estimation
    // SNR calculation
    // Clipping detection
    // Low level detection
    return estimatedSNR
}
```

**Internal State:**
```swift
private var noiseProfile: [Float]              // Learned noise floor
private var signalQualityHistory: [Float]      // Ring buffer
private var needsEnhancement: Bool             // Hysteresis flag
private var gateGain: Float                    // Smooth gate
private var hpState: Float                     // HPF state
```

**Dependencies:**
- Accelerate framework (vDSP)

---

### 2.4 Network Layer Components

#### SVXLink Protocol Handler
**Type:** Embedded in NetworkManager
**Responsibility:** Implement SVXLink protocol

**Message Types:**
```swift
// TCP Control Messages
AUTH_CHALLENGE    // Server → Client
AUTH_RESPONSE     // Client → Server (HMAC-MD5)
AUTH_OK           // Server → Client
SERVER_INFO       // Server → Client (codec, client ID)
HEARTBEAT         // Client → Server (every 10s)
DISCONNECT        // Client → Server

// TCP Notifications
TALKER_START      // Server → Client (callsign)
TALKER_END        // Server → Client (callsign)

// UDP Audio Messages
AUDIO_PACKET      // Bidirectional (Opus + sequence number)
UDP_HEARTBEAT     // Client → Server (every 10s)
```

**Authentication Flow:**
```swift
1. Receive AUTH_CHALLENGE(random_data)
2. Compute HMAC-MD5(password, random_data)
3. Send AUTH_RESPONSE(hmac_result)
4. Receive AUTH_OK
5. Receive SERVER_INFO
```

**Heartbeat Monitoring:**
```
TCP: Every 10s, expect ACK within 5s
UDP: Every 10s (connectionless, no ACK expected)
Missing heartbeat → trigger reconnection
```

---

#### NWConnection Manager
**Type:** Embedded in NetworkManager
**Responsibility:** Low-level TCP/UDP socket management

**Connections:**
```swift
private var tcpConnection: NWConnection?    // Control channel
private var udpConnection: NWConnection?    // Audio channel
```

**Path Monitoring:**
```swift
private var pathMonitor: NWPathMonitor?
// Detects WiFi ↔ cellular transitions
// Triggers graceful reconnection
```

**Background Support:**
- Maintains connections in background
- Background task identifiers
- Limited TX in background (iOS restrictions)

---

### 2.5 Platform Services

#### CallKit Integration
**Type:** CXCallObserver Delegate
**Responsibility:** Phone call detection

**Behavior:**
```
Phone call starts:
  → Pause TX if active
  → Continue RX monitoring
  → Maintain network connection

Phone call ends:
  → Resume normal operation
```

---

#### CarPlay Integration
**Type:** MediaPlayer + MPRemoteCommandCenter
**Responsibility:** Vehicle UI and control

**Components:**
- CarPlaySceneDelegate - Lifecycle
- CarPlayViewController - Custom UI
- CPNowPlayingTemplate - Info display
- MPRemoteCommandCenter - Steering wheel buttons

**Audio Routing:**
- Forces iPhone built-in microphone
- CarPlay speakers via A2DP (media path)
- NOT HFP (phone call path) for lower latency

---

#### Background Tasks
**Type:** UIBackgroundTaskIdentifier
**Responsibility:** Maintain connection when backgrounded

**Strategy:**
```
App enters background:
  → Register background task
  → Continue heartbeats
  → Maintain network connections
  → Limited TX capability

App returns to foreground:
  → End background task
  → Validate state (clear stuck RX if no talker)
  → Refresh VU meters
```

---

## 3. Component Relationships

### 3.1 Dependency Graph

```
┌─────────────┐
│   MainView  │─────┐
└─────────────┘     │
                    ↓ observes
┌─────────────┐  ┌──────────────────┐
│SettingsView │→ │ NetworkManager   │
└─────────────┘  │  (Coordinator)   │
                 └──────────────────┘
                    ↓           ↓
         ┌──────────┘           └─────────┐
         ↓                                ↓
┌────────────────┐                 ┌────────────────┐
│ AudioManager   │                 │ OpusCodec      │
└────────────────┘                 └────────────────┘
         ↓                                ↓
┌────────────────┐                 ┌────────────────┐
│ AudioSession   │                 │ Jitter FIFO    │
│ Manager        │                 └────────────────┘
└────────────────┘                        ↓
         ↓                         ┌────────────────┐
┌────────────────┐                 │ RX Enhance     │
│ AVAudioSession │                 └────────────────┘
│   (iOS API)    │
└────────────────┘
```

### 3.2 Communication Patterns

#### Publish-Subscribe (Combine)
```swift
// NetworkManager publishes
@Published var isTransmitting: Bool

// MainView subscribes
@ObservedObject private var networkManager = NetworkManager.shared

// UI updates automatically when value changes
```

#### Direct Callbacks (Performance-Critical)
```swift
// AudioManager sets callback on NetworkManager
networkManager.txAudioCallback = { buffer, isLast in
    // Process TX audio in lock-free manner
}
```

#### Notification Broadcasting
```swift
// AudioManager broadcasts interruption
NotificationCenter.default.post(name: .audioInterrupted, object: nil)

// Multiple components can observe
```

#### Delegate Pattern
```swift
// CallKit observer
class NetworkManager: CXCallObserverDelegate {
    func callObserver(_ observer: CXCallObserver,
                     callChanged call: CXCall) {
        // Handle phone call state
    }
}
```

---

## 4. Data Flow Patterns

### 4.1 TX Audio Data Flow

```
┌───────────┐
│ Microphone│ (Hardware)
└─────┬─────┘
      │ 48kHz PCM
      ↓
┌─────────────────┐
│ AVAudioEngine   │ (Audio Tap)
│   .inputNode    │
└─────┬───────────┘
      │ AVAudioPCMBuffer
      ↓
┌──────────────────┐
│ AudioManager     │ (Tap Callback)
│ txAudioCallback  │
└─────┬────────────┘
      │ AVAudioPCMBuffer
      ↓
┌──────────────────────┐
│ NetworkManager       │ (processTXAudioDirect)
│ LockFreeTXProcessor  │
└─────┬────────────────┘
      │ AVAudioPCMBuffer
      ↓
┌──────────────────────┐
│ iOSVoiceProcessor    │ (Sample rate conversion)
└─────┬────────────────┘
      │ 16kHz PCM
      ↓
┌──────────────────────┐
│ VoiceDSPProcessor    │ (Enhancement)
└─────┬────────────────┘
      │ 16kHz PCM
      ↓
┌──────────────────────┐
│ OpusEncoder          │ (Compression)
└─────┬────────────────┘
      │ Opus bitstream (Data)
      ↓
┌──────────────────────┐
│ NetworkManager       │ (UDP send)
└─────┬────────────────┘
      │ UDP packet
      ↓
┌───────────┐
│  Network  │ (SVXLink server)
└───────────┘
```

### 4.2 RX Audio Data Flow

```
┌───────────┐
│  Network  │ (SVXLink server)
└─────┬─────┘
      │ UDP packet
      ↓
┌──────────────────────┐
│ NetworkManager       │ (handleUdpData)
└─────┬────────────────┘
      │ Opus bitstream (Data)
      ↓
┌──────────────────────┐
│ OpusDecoder          │ (Decompression)
└─────┬────────────────┘
      │ 16kHz PCM
      ↓
┌──────────────────────┐
│ AudioJitterFifo      │ (Jitter absorption)
└─────┬────────────────┘
      │ 16kHz PCM (timer-driven)
      ↓
┌──────────────────────┐
│ RXEnhancement        │ (Adaptive enhancement)
│ Processor            │
└─────┬────────────────┘
      │ 16kHz PCM
      ↓
┌──────────────────────┐
│ AudioManager         │ (Sample rate conversion)
│ playAudioBuffer      │
└─────┬────────────────┘
      │ 44.1/48kHz PCM
      ↓
┌──────────────────────┐
│ AudioManager         │ (Ring buffer)
│ RingBuffer           │
└─────┬────────────────┘
      │ 44.1/48kHz PCM
      ↓
┌──────────────────────┐
│ AVAudioSourceNode    │ (Pull callback)
└─────┬────────────────┘
      │ 44.1/48kHz PCM
      ↓
┌───────────┐
│  Speaker  │ (Hardware)
└───────────┘
```

### 4.3 Control Flow (PTT)

```
┌─────────────┐
│   User      │ (Press PTT button)
└──────┬──────┘
       ↓
┌─────────────┐
│  MainView   │ (Gesture recognizer)
└──────┬──────┘
       │ startTransmitting()
       ↓
┌──────────────────┐
│ NetworkManager   │ (State validation)
└──────┬───────────┘
       │ startPTT()
       ↓
┌──────────────────┐
│ AudioManager     │ (Audio session mode switch)
└──────┬───────────┘
       │ switchToMode(.playAndRecord)
       ↓
┌──────────────────────┐
│ AudioSessionManager  │ (Configure AVAudioSession)
└──────┬───────────────┘
       │ Activate session
       ↓
┌──────────────────┐
│ AudioManager     │ (Install audio tap)
└──────┬───────────┘
       │ Audio flows...
       ↓
┌──────────────────┐
│ NetworkManager   │ (Send UDP audio)
└──────────────────┘
```

---

## 5. State Management

### 5.1 Connection State Machine

```
┌──────────────┐
│ disconnected │
└──────┬───────┘
       │ connect()
       ↓
┌──────────────┐
│  connecting  │
└──────┬───────┘
       │ TCP established
       ↓
┌─────────────────────────┐
│ expectingAuthChallenge  │
└──────┬──────────────────┘
       │ AUTH_CHALLENGE received
       ↓
┌──────────────────────┐
│ expectingAuthOk      │
└──────┬───────────────┘
       │ AUTH_OK received
       ↓
┌──────────────────────┐
│ expectingServerInfo  │
└──────┬───────────────┘
       │ SERVER_INFO received
       ↓
┌──────────────┐
│ authenticated│
└──────┬───────┘
       │ Start heartbeats
       ↓
┌──────────────┐
│  connected   │ ←─────────┐
└──────┬───────┘           │
       │ Connection lost   │
       ↓                   │
┌──────────────┐           │
│ reconnecting │──────Auto─┘
└──────────────┘   (exponential backoff)
```

### 5.2 Audio Session State

```
┌──────────────────┐
│ .playback        │ (RX monitoring)
│ category         │
└────────┬─────────┘
         │ PTT press
         ↓
┌──────────────────┐
│ .playAndRecord   │ (TX active)
│ category         │
│ .voiceChat mode  │
└────────┬─────────┘
         │ PTT release
         ↓
┌──────────────────┐
│ .playback        │ (RX monitoring)
│ category         │
└──────────────────┘
```

### 5.3 RX Enhancement State

```
┌──────────────────┐
│ Signal arrives   │
└────────┬─────────┘
         ↓
┌──────────────────┐
│ Measure SNR      │
└────────┬─────────┘
         ↓
    ┌────┴────┐
    │ SNR?    │
    └────┬────┘
         │
    ┌────┴────┬──────────────┐
    │         │              │
 > 20dB    10-20dB        < 10dB
    │         │              │
    ↓         ↓              ↓
┌────────┐ ┌──────┐    ┌───────────┐
│ Bypass │ │ Keep │    │ Enable    │
│        │ │ State│    │ Enhance   │
└────────┘ └──────┘    └───────────┘
(good)   (hysteresis)   (poor)
```

---

## 6. Logical Interfaces

### 6.1 NetworkManager Public Interface

```swift
// Connection Control
func connect(profile: Profile)
func disconnect()
func reconnect()

// Transmission Control
func startTransmitting()
func stopTransmitting()

// VU Meter Control
func resetVUMeters(resetTX: Bool, resetRX: Bool, force: Bool)
func refreshVUMeters()

// State Observation
@Published var isConnected: Bool
@Published var isTransmitting: Bool
@Published var isReceiving: Bool
@Published var currentTalker: String
@Published var rxLevel: Float
@Published var micLevel: Float
```

### 6.2 AudioManager Public Interface

```swift
// Audio Session Control
func startPTT()
func stopPTT()
func ensureEngineRunning()

// RX Playback
func playAudioBuffer(_ buffer: AVAudioPCMBuffer)

// Settings
func setInputGain(_ gainDB: Float)
func setMuted(_ muted: Bool)

// TX Callback
var txAudioCallback: ((AVAudioPCMBuffer, Bool) -> Void)?
```

### 6.3 AudioSessionManager Public Interface

```swift
// Mode Switching
func switchToMode(_ mode: AudioMode)

// Gain Control
func setInputGain(_ gainDB: Double)

// Voice Isolation
func setVoiceIsolation(enabled: Bool)

// State Observation
@Published var currentInputDevice: String
@Published var isCarPlayConnected: Bool
```

---

## 7. Logical Constraints

### 7.1 Singleton Constraints

**Rule:** Audio and network components MUST be singletons

**Rationale:**
- AVAudioSession requires single controller
- Audio graph must be coordinated
- Network connections are stateful
- Multiple instances = conflicts

**Enforced By:**
```swift
private init() { }  // Private initializer
static let shared = ClassName()
```

### 7.2 Thread Safety Constraints

**Rule:** Audio processing MUST be lock-free

**Rationale:**
- Audio callbacks run on real-time thread
- Locks cause audio glitches
- Allocations cause glitches

**Enforced By:**
- Pre-allocated buffers
- Atomic operations (OSAtomic*)
- Direct callbacks (not NotificationCenter)

### 7.3 Audio Session Constraints

**Rule:** Only AudioSessionManager touches AVAudioSession

**Rationale:**
- Multiple components setting AVAudioSession = crashes
- Centralized control prevents conflicts

**Enforced By:**
- Code review
- Architecture documentation
- Clear naming (AudioSessionManager.shared.switchToMode)

---

## 8. Extensibility Points

### 8.1 Audio Processing Pipeline

**Extension Pattern:**
```swift
protocol AudioProcessor {
    func processBuffer(_ buffer: AVAudioPCMBuffer) -> AVAudioPCMBuffer?
}

// New processors can be inserted:
TX: iOSVoiceProcessor → [NewProcessor] → VoiceDSPProcessor
RX: OpusDecoder → Jitter → [NewProcessor] → RXEnhancement
```

### 8.2 Network Protocol

**Extension Pattern:**
```swift
protocol VoIPProtocol {
    func connect(server: String, credentials: Credentials)
    func sendAudio(_ data: Data)
    func disconnect()

    var onAudioReceived: ((Data) -> Void)? { get set }
    var onTalkerChanged: ((String) -> Void)? { get set }
}

// NetworkManager could support multiple protocols:
// - SVXLink (current)
// - M17
// - FreeDV
```

### 8.3 Codec Support

**Extension Pattern:**
```swift
protocol AudioCodec {
    func encode(_ pcm: AVAudioPCMBuffer) -> Data?
    func decode(_ data: Data) -> AVAudioPCMBuffer?
}

// Could add:
// - Codec2
// - AMR-WB
// - EVS
```

---

## Summary

HamLink's logical architecture demonstrates:

✅ **Clear Layer Separation** - Presentation, business logic, audio processing, network, platform

✅ **Well-Defined Responsibilities** - Each component has a single, clear purpose

✅ **Singleton Coordination** - Shared state managed through singletons with published properties

✅ **Reactive Data Flow** - Combine publishers for UI updates

✅ **Lock-Free Audio Path** - Real-time thread safety without locks

✅ **Centralized Session Control** - AudioSessionManager prevents AVAudioSession conflicts

✅ **Extensible Design** - Protocol-based extension points for future features

The logical architecture provides a **maintainable, scalable foundation** for professional VoIP communication on iOS.
