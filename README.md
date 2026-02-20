# Geisha Nanny Monitor

**Geisha Nanny Monitor** is a baby monitor for iPhone and Apple Watch that uses on-device sound classification to detect infant crying and alert caregivers in real time.

The iPhone captures audio through the built-in microphone or connected accessories, classifies it using Apple's SoundAnalysis framework, and sends alerts when crying is detected. The Apple Watch acts as a remote companion — displaying monitoring status, controlling sessions, and delivering haptic alerts when the phone detects a cry.

## Architecture

The project is structured as a set of Swift packages, each encapsulating a single domain concern. All packages follow a Protocol + Live + Mock pattern for full testability.

| Package | Purpose |
|---------|---------|
| **MonitorSession** | Domain kernel — shared types, protocols, and state machine. No framework dependencies. |
| **AudioCapture** | Microphone access, audio engine management, buffer extraction, and route observation. |
| **CryAnalysis** | Sound classification via SoundAnalysis, detection engine with threshold and cooldown logic. |
| **Alerting** | Local notification delivery when crying is detected. |
| **WatchSync** | Phone-Watch communication via WatchConnectivity — snapshot sending and command receiving. |
| **MonitorInterface** | iPhone UI — views, view model, session coordination, and Watch sync orchestration. |
| **WatchInterface** | watchOS UI — views, view model, and snapshot-driven state display. |
| **DesignKit** | Design system — theme, typography, colour harmonies, spacing, and motion tokens. |
| **Logging** | Structured logging with file-backed storage, rotation, and export. |

## Requirements

- Xcode 26.2 or later
- iOS 26 / watchOS 26
- Swift 6.2

## Building

Individual packages can be built and tested from their directory:

```bash
cd Packages/MonitorSession
swift build && swift test
```

The full app (iPhone + Watch) is built via Xcode:

```bash
xcodebuild build \
  -project NannyMonitor.xcodeproj \
  -scheme NannyMonitor \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro' \
  -quiet
```

## Testing

All packages use [Swift Testing](https://developer.apple.com/documentation/testing/) with `@Suite`, `@Test`, and `#expect`. Tests run on macOS — Live implementations that depend on iOS-only frameworks (AVAudioSession, SoundAnalysis, WatchConnectivity) are guarded with `#if os()` and substituted with mocks during testing.

```bash
cd Packages/CryAnalysis
swift test
```

## Contributing

Issues and proposals are tracked using structured templates:

- **Feature** — propose new functionality
- **Fix** — report a bug or defect
- **Improvement** — enhance existing behaviour
- **Question** — ask for help or clarification

Templates are available for both [GitHub](.github/ISSUE_TEMPLATE/) and [GitLab](.gitlab/issue_templates/).

This project follows the [Omnifi Foundation community governance model](https://handbook.omnifi.foundation/engineering/architecture/governance/).

## License

Geisha Nanny Monitor is licensed under the [GNU Lesser General Public License v3.0](LICENSE.txt).

Copyright Omnifi Foundation and Eolian Ab.
