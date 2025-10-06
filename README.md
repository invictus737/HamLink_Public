# HamLink iOS - Software Architecture Documentation

<p align="center">
  <img src="logo.png" alt="HamLink Logo" width="200"/>
</p>

## Executive Summary

HamLink is a professional-grade ham radio VoIP application for iOS implementing the SVXLink protocol. The architecture prioritizes real-time audio performance, resilience, and platform integration while maintaining clean separation of concerns across UI, business logic, audio processing, and network layers.

**Key Characteristics:**
- Real-time voice communication with <50ms audio latency
- Apple-native frameworks (AVFoundation, SwiftUI, Combine, Network)
- Lock-free audio processing for glitch-free performance
- Adaptive jitter buffering for network resilience
- Professional DSP chain for optimal voice quality
- Full iOS integration (CarPlay, CallKit, background audio)

## Documentation

This repository contains comprehensive architectural documentation for the HamLink iOS application:

### Architecture Documents

1. **[Software Architecture](Docs/01-Software-Architecture.md)** - System overview, technology stack, and core components
2. **[Logical Architecture](Docs/02-Logical-Architecture.md)** - Component interactions and data flow
3. **[Process Architecture](Docs/03-Process-Architecture.md)** - Threading model and concurrency
4. **[Flow Architecture](Docs/04-Flow-Architecture.md)** - Detailed operational flows and state machines

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| UI | SwiftUI + Combine | Declarative reactive UI |
| Business Logic | Swift Singletons | Central coordination |
| Audio Processing | AVFoundation + Accelerate | Real-time DSP |
| Codec | Opus (libopus) | VoIP compression |
| Network | NWConnection (Network.framework) | Modern UDP/TCP |
| Platform Services | AVAudioSession, CallKit, CarPlay | iOS integration |

## Features

- **Real-time VoIP Communication** - SVXLink protocol implementation
- **Professional Audio Processing** - Voice isolation, AGC, noise reduction
- **CarPlay Support** - Full dashboard integration with steering wheel PTT
- **Multiple Profiles** - 5 connection profiles for different networks
- **Background Operation** - VoIP background mode for continuous monitoring
- **Advanced Audio Settings** - Per-device gain control, RX enhancement
- **Time-Out Timer** - Automatic TX timeout protection

## Architecture Highlights

### Real-Time Audio Pipeline
```
TX: Microphone → Voice Isolation → AGC → Opus Encoder → UDP
RX: UDP → Opus Decoder → Jitter Buffer → Enhancement → Speaker
```

### Network Protocol
- **TCP** - Authentication, control, and heartbeat (10s intervals)
- **UDP** - Real-time Opus audio packets (20ms frames)

### Thread Architecture
- **Main Thread** - UI updates only
- **Audio Thread** - Lock-free real-time processing
- **Network Thread** - TCP/UDP I/O operations
- **Background QoS** - Settings and non-critical tasks

## License

Copyright © 2025 Chris (YO3TCO). All rights reserved.

## Contact

- **Developer**: Chris (YO3TCO)
- **Email**: yo3tco@gmail.com
- **Website**: [hamlink.app/rolink](https://hamlink.app/rolink)

---

*This documentation is maintained for architectural reference and developer understanding of the HamLink iOS application.*
