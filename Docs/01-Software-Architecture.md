# HamLink iOS - Software Architecture

## Executive Summary

HamLink is a professional-grade ham radio VoIP application for iOS implementing the SVXLink protocol. The architecture prioritizes real-time audio performance, resilience, and platform integration while maintaining clean separation of concerns across UI, business logic, audio processing, and network layers.

**Key Characteristics:**
- Real-time voice communication with <50ms audio latency
- Apple-native frameworks (AVFoundation, SwiftUI, Combine, Network)
- Lock-free audio processing for glitch-free performance
- Adaptive jitter buffering for network resilience
- Professional DSP chain for optimal voice quality
- Full iOS integration (CarPlay, CallKit, background audio)

---

## 1. System Overview

### Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| UI | SwiftUI + Combine | Declarative reactive UI |
| Business Logic | Swift Singletons | Central coordination |
| Audio Processing | AVFoundation + Accelerate | Real-time DSP |
| Codec | Opus (libopus) | VoIP compression |
| Network | NWConnection (Network.framework) | Modern UDP/TCP |
| Platform Services | AVAudioSession, CallKit, CarPlay | iOS integration |

### Architecture Layers

```
┌─────────────────────────────────────────────────────────────┐
│                      UI Layer (SwiftUI)                      │
│  MainView │ SettingsView │ CarPlayViewController             │
└─────────────────────────────────────────────────────────────┘
                              ↕ @Published
┌─────────────────────────────────────────────────────────────┐
│                   Business Logic Layer                       │
│  NetworkManager │ ProfileManager │ AppSettings               │
└─────────────────────────────────────────────────────────────┘
                              ↕
┌─────────────────────────────────────────────────────────────┐
│                  Audio Processing Layer                      │
│  TX: iOSVoiceProcessor → VoiceDSPProcessor → OpusEncoder    │
│  RX: OpusDecoder → Jitter → RXEnhancement → AudioManager    │
└─────────────────────────────────────────────────────────────┘
                              ↕
┌─────────────────────────────────────────────────────────────┐
│                      Network Layer                           │
│  TCP (auth, control) │ UDP (Opus packets)                   │
└─────────────────────────────────────────────────────────────┘
                              ↕
┌─────────────────────────────────────────────────────────────┐
│                  Platform Services Layer                     │
│  AVAudioSession │ CallKit │ CarPlay │ Background Tasks      │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Core Components

### 2.1 UI Layer

#### **HamLinkApp.swift**
- Main application entry point
- SwiftUI TabView navigation (Radio, Settings)
- App lifecycle management (foreground/background)
- VU meter update orchestration
- Splash screen

#### **MainView**
- Primary radio interface
- PTT button (push/toggle modes)
- Connection status display
- VU meters (TX/RX with peak hold)
- QSO timer
- Scaling system (proportional to device size)

#### **SettingsView**
- 5 connection profiles
- Audio processing settings
- Application preferences
- Voice Isolation toggle

#### **CarPlay Integration**
- **CarPlaySceneDelegate** - Lifecycle management
- **CarPlayViewController** - Custom landscape UI
- **CPNowPlayingTemplate** - Now Playing integration
- **MPRemoteCommandCenter** - Steering wheel PTT control

---

### 2.2 Business Logic Layer

#### **NetworkManager.shared** (51,916 tokens - largest component)

**Responsibilities:**
- TCP/UDP connection management
- SVXLink protocol implementation
- Connection state machine
- Authentication (HMAC-MD5)
- Heartbeat monitoring (TCP + UDP, 10s interval)
- VU meter calculations (True Peak with hold/decay)
- QSO timing and TOT (Time-Out Timer)
- Auto-reconnection with exponential backoff
- Background task management
- CallKit integration

**State Machine:**
```
disconnected → connecting → expectingAuthChallenge →
expectingAuthOk → expectingServerInfo → authenticated → connected
```

**Published State:**
- `isConnected`, `isTransmitting`, `isReceiving`
- `currentTalker`, `lastTalker`
- `rxLevel`, `rxPeakLevel`, `micLevel`, `micPeakLevel`
- `unifiedQSODuration`, `isTOTWarning`

#### **AudioManager.shared**

**Responsibilities:**
- AVAudioEngine lifecycle management
- RX audio playback via AVAudioSourceNode
- TX audio capture via audio tap
- Sample rate conversion (16kHz ↔ 44.1/48kHz)
- Ring buffer for RX playback
- Interruption handling (phone calls, Siri)
- Route change handling (Bluetooth, headphones)
- Mute control

**Audio Session Modes:**
- `.playback` - RX only (monitoring)
- `.playAndRecord` - TX active (PTT)

#### **AudioSessionManager.shared**

**Critical Role:** THE ONLY component that directly touches AVAudioSession

**Responsibilities:**
- Audio session configuration and activation
- CarPlay detection and routing
- Input/output device tracking
- Hardware/software gain control
- Voice Isolation mode control
- Category/mode/options management

**Why Singleton?**
Multiple components setting AVAudioSession = conflicts and crashes. Centralized control ensures clean state.

#### **ProfileManager**

**Responsibilities:**
- Manage 5 connection profiles
- Profile switching
- Per-profile settings (server, callsign, password)
- UserDefaults persistence

#### **AppSettings**

**Responsibilities:**
- Centralized settings storage
- Thread-safe queue access (prevents deadlocks)
- UserDefaults backing
- Published properties for reactive UI

**Thread Safety Pattern:**
```swift
private let settingsQueue = DispatchQueue(label: "com.hamlink.settings")
private let settingsQueueKey = DispatchSpecificKey<Void>()

// Deadlock prevention: detect if already on queue
func getSettingSync<T>(_ getter: () -> T) -> T {
    if DispatchQueue.getSpecific(key: settingsQueueKey) != nil {
        return getter()  // Already on queue
    } else {
        return settingsQueue.sync { getter() }
    }
}
```

---

### 2.3 Audio Processing Layer

#### TX (Transmit) Chain

```
Microphone (48kHz/44.1kHz mono)
    ↓ [Audio Tap]
iOSVoiceProcessor
    • Sample rate conversion → 16kHz
    • Device-specific gain (Internal/Wired/Bluetooth/CarPlay)
    ↓
VoiceDSPProcessor
    • Presence boost (+0.25dB @ 2-4kHz)
    • Gentle compression (2:1 ratio)
    • Hard limiting (-1dBFS)
    ↓
OpusEncoder (20ms frames, 320 samples)
    • Standard: 20kb/s, 6kHz bandwidth
    • High: 32kb/s, 8kHz bandwidth
    ↓
NetworkManager → UDP packets
```

#### RX (Receive) Chain

```
NetworkManager ← UDP packets
    ↓
OpusDecoder
    • Adaptive frame size (320 or 960 samples)
    • Automatic PLC (Packet Loss Concealment)
    ↓
AudioJitterFifo (480ms circular buffer, 120ms prebuffer)
    • SVXLink-style jitter tolerance
    • Adaptive timer based on chunk size
    ↓
RXEnhancementProcessor (adaptive, only for poor signals)
    • High-pass filter (200Hz, removes CTCSS/DCS)
    • Smooth noise gate
    • Voice clarity boost
    • Soft limiting
    ↓
AudioManager
    • Sample rate conversion 16kHz → 44.1/48kHz
    • Ring buffer
    ↓
AVAudioSourceNode → Speaker
```

---

### 2.4 Network Layer

#### SVXLink Protocol

**TCP Control Channel:**
- Authentication (HMAC-MD5 challenge-response)
- Heartbeats (10s interval)
- Talker start/end notifications
- Disconnect signaling

**UDP Audio Channel:**
- Opus audio packets with sequence numbers
- Heartbeats (10s interval)
- Low latency (~20-50ms)

**Connection Flow:**
```
1. DNS resolution
2. TCP connect
3. Receive AUTH_CHALLENGE
4. Send AUTH_RESPONSE (HMAC-MD5)
5. Receive AUTH_OK
6. Receive SERVER_INFO (codec, client ID)
7. Start heartbeats (TCP + UDP)
8. Connected state
```

**Resilience:**
- Heartbeat monitoring (detect connection loss)
- Exponential backoff reconnection (5s → 60s max)
- NWPathMonitor for network changes
- 10s grace period before uptime reset
- Background task support

---

## 3. Design Patterns

### 3.1 Singleton Pattern

**Usage:**
- `NetworkManager.shared`
- `AudioManager.shared`
- `AudioSessionManager.shared`
- `OpusEncoder.shared` / `OpusDecoder.shared`
- `iOSVoiceProcessor.shared`
- `RXEnhancementProcessor.shared`
- `VoiceDSPProcessor.shared`

**Rationale:**
Audio and network systems require single source of truth, shared state, and coordination. Multiple instances would cause conflicts.

### 3.2 Observer Pattern (Combine)

**Published Properties:**
```swift
@Published var isConnected: Bool
@Published var isTransmitting: Bool
@Published var isReceiving: Bool
@Published var currentTalker: String
@Published var rxLevel: Float
```

**SwiftUI Observation:**
```swift
@ObservedObject private var networkManager = NetworkManager.shared
```

**NotificationCenter:**
- `.audioInterrupted` - Phone calls, Siri
- `.AVAudioEngineConfigurationChange` - Hardware changes
- `.AVAudioSessionInterruption`
- `.AVAudioSessionRouteChange` - Bluetooth, headphones

### 3.3 State Machine Pattern

```swift
enum ConnectionState {
    case disconnected
    case connecting
    case connected
    case expectingAuthChallenge
    case expectingAuthOk
    case expectingServerInfo
    case authenticated
    case reconnecting
}
```

Manages SVXLink protocol authentication flow with clear state transitions.

### 3.4 Strategy Pattern

**Per-Device Configuration:**
```swift
enum InputType: String, CaseIterable {
    case internalMic    // 8dB default gain
    case wiredMic       // 6dB default gain
    case bluetooth      // 4dB default gain
    case carplay        // 8dB default gain
}
```

**Enhancement Levels:**
```swift
enum RXEnhancementLevel: Double {
    case off = 0.0
    case light = 0.3
    case moderate = 0.6
    case aggressive = 1.0
}
```

### 3.5 Lock-Free Programming

**Audio Thread Safety:**
```swift
class LockFreeTXProcessor {
    private var isTransmittingFlag: Int32 = 0  // Atomic

    func processAudioBuffer(_ buffer: AVAudioPCMBuffer) -> Bool {
        guard OSAtomicOr32OrigBarrier(0, &isTransmittingFlag) == 1 else {
            return false  // Lock-free read
        }
        // Zero allocations, zero locks in audio thread
    }
}
```

**Pre-Allocated Buffers:**
```swift
private var absBuffer: [Float] = Array(repeating: 0.0, count: 2048)
private var decodeBuffer: [Float]
```

**Rationale:** Audio callbacks run on real-time thread. Locks = audio glitches. Memory allocation = glitches.

### 3.6 Circular Buffer (Ring Buffer)

**AudioJitterFifo:**
- 480ms capacity (7680 samples @ 16kHz)
- 120ms prebuffering for jitter tolerance
- Zero-copy DMA-style writes
- Adaptive timer for V1/V2 station compatibility

**AudioManager.RingBuffer:**
- RX playback buffering
- Pull-based consumption by AVAudioSourceNode

---

## 4. Threading Model

### Thread Hierarchy (by priority)

| Thread | QoS | Purpose | Characteristics |
|--------|-----|---------|----------------|
| Audio Callback | Real-time | TX/RX audio processing | Non-preemptible, lock-free, zero allocations |
| Encoding Queue | User Interactive | Opus encoding | pthread priority boost |
| Decoding Queue | User Interactive | Opus decoding | High priority |
| Network Queue | User Initiated | TCP/UDP I/O | NWConnection callbacks |
| Main Thread | Default | UI updates | @Published → SwiftUI |
| Settings Queue | Utility | UserDefaults access | Deadlock prevention |

### Thread Safety Techniques

**Atomic Operations:**
```swift
OSAtomicOr32Barrier()
OSAtomicIncrement64()
```

**Direct Callbacks (bypass NotificationCenter):**
```swift
var txAudioCallback: ((AVAudioPCMBuffer, Bool) -> Void)?
```

**Zero-Copy Operations:**
- Pointer-based Opus encoding
- DMA-style FIFO writes
- In-place vDSP operations

---

## 5. Performance Optimizations

### 5.1 Audio Processing

**Accelerate Framework (SIMD):**
```swift
vDSP_vsmul()      // Vectorized gain application
vDSP_vclip()      // Vectorized hard limiting
vDSP_measqv()     // RMS power calculation
vDSP_maxmgv()     // Peak detection
```

**Pre-Allocated Buffers:**
- No malloc() in audio thread
- Reusable scratch buffers
- Fixed-size converter buffers

**Lock-Free Audio Path:**
- No mutex/semaphore in audio callbacks
- Atomic flags for state
- Direct function pointers for callbacks

### 5.2 Network Processing

**Efficient Packet Handling:**
- Direct buffer access (no copies)
- Sequence number tracking
- Minimal parsing overhead

**Connection Pooling:**
- Reuse NWConnection instances
- Pre-allocated packet buffers

### 5.3 Memory Management

**Object Pooling:**
```swift
// Pre-allocated converters for common rates
private var converter48to16: AVAudioConverter?
private var converter44to16: AVAudioConverter?
private var converter96to16: AVAudioConverter?
```

**ARC Optimization:**
- Weak references to prevent cycles
- Unowned references where safe
- Careful closure capture lists

---

## 6. Error Handling & Resilience

### 6.1 Audio Session Interruptions

**Phone Calls:**
```
1. AVAudioSession interruption notification
2. Pause TX (if active)
3. Maintain network connection
4. Resume audio when interruption ends
```

**Route Changes (Bluetooth disconnect during TX):**
```
1. Detect route change notification
2. Reconfigure audio tap with new format
3. Retry logic (up to 3 attempts)
4. Fall back to stop PTT if failed
```

### 6.2 Network Resilience

**Heartbeat Monitoring:**
- TCP heartbeat every 10s
- UDP heartbeat every 10s
- Detect missing ACKs
- Trigger reconnection

**Auto-Reconnect Strategy:**
```
Attempt 1: 5s delay
Attempt 2: 10s delay
Attempt 3: 20s delay
Attempt 4+: 60s delay (max)
± 20% jitter to prevent thundering herd
```

**Path Monitoring:**
- NWPathMonitor detects WiFi ↔ cellular
- Graceful transition (10s grace period)
- Maintains uptime counter across transient changes

### 6.3 TX Stall Detection

```swift
private var txHealthCheckTimer: Timer?
private var txStallRecoveryAttempts = 0

// Monitor audio callback activity
// If no buffers for 500ms → attempt recovery
// After 3 failed attempts → stop PTT
```

### 6.4 VU Meter Consistency

**Stuck Meter Prevention:**
- Reset on app inactive
- Reset on settings navigation
- Reset on background/foreground transition
- Validate RX state (check currentTalker.isEmpty)

---

## 7. Platform Integration

### 7.1 CarPlay

**Architecture:**
- CPNowPlayingTemplate (no custom templates)
- MPRemoteCommandCenter for steering wheel controls
- Dynamic album artwork generation
- WiFi/USB path preference (low latency vs Bluetooth)

**Audio Strategy:**
- Force iPhone built-in mic when CarPlay connected
- CarPlay speakers via A2DP media path (not HFP phone call path)
- Optimized for in-vehicle use

**Controls:**
- Play button → Start PTT
- Pause/Stop button → Stop PTT
- Toggle Play/Pause → Toggle PTT

### 7.2 CallKit

**Phone Call Detection:**
```swift
CXCallObserver → detect active calls
→ Pause TX if call starts
→ Resume monitoring when call ends
```

### 7.3 Background Audio

**Background Tasks:**
- Maintains network connection in background
- Audio category allows background playback
- Heartbeats continue in background
- Limited TX in background (iOS restrictions)

---

## 8. Security

### Authentication

**HMAC-MD5 Challenge-Response:**
```
1. Server sends AUTH_CHALLENGE with random data
2. Client computes HMAC-MD5(password, challenge)
3. Client sends AUTH_RESPONSE
4. Server validates and sends AUTH_OK
```

### Data Protection

- No plaintext password storage
- UserDefaults for non-sensitive settings
- Profile passwords stored in UserDefaults (app sandbox protected)

---

## 9. Configuration Management

### Settings Hierarchy

**Global Settings (AppSettings.shared):**
- Auto-reconnect
- Keep screen awake
- PTT mode (push vs toggle)
- Voice Isolation
- Opus quality mode

**Per-Profile Settings:**
- Server hostname
- Callsign
- Password
- Profile name

**Per-Device Audio Settings:**
- Microphone gain (Internal/Wired/Bluetooth/CarPlay)
- RX enhancement levels
- Stored in UserDefaults with device-specific keys

---

## 10. Future Extensibility

### Designed for Evolution

**Plugin-Ready Audio Processing:**
```swift
protocol AudioProcessor {
    func processBuffer(_ buffer: AVAudioPCMBuffer) -> AVAudioPCMBuffer?
}
```

**Modular Enhancement:**
- RXEnhancementProcessor can be disabled/enabled
- Enhancement levels adjustable
- New processors can be chained

**Network Protocol Abstraction:**
- SVXLink protocol encapsulated in NetworkManager
- Could support additional protocols (M17, FreeDV)

**Codec Flexibility:**
- OpusEncoder/Decoder separate from network layer
- Could add Codec2, other codecs

---

## Summary

HamLink's software architecture demonstrates:

✅ **Clean Separation of Concerns** - UI, business logic, audio, network clearly separated

✅ **Real-Time Performance** - Lock-free audio paths, pre-allocated buffers, SIMD optimization

✅ **Platform Integration** - Native iOS frameworks, CarPlay, CallKit, background audio

✅ **Resilience** - Interruption handling, network recovery, error tolerance

✅ **Maintainability** - Clear patterns, singleton coordination, reactive state management

✅ **Extensibility** - Modular design allows future enhancement

The architecture successfully balances **audio quality**, **low latency**, **battery efficiency**, and **user experience** for professional ham radio VoIP communication on iOS.
