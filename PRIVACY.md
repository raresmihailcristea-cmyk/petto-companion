# Privacy Policy — Petto Companion

**Effective Date:** December 7, 2026  
**Application:** Petto Companion (`ro.petto.app`)  
**Platforms:** macOS 15+, iOS 17+, iPadOS 17+  
**Developer:** Rareș-Mihail Cristea

## Summary — 100% On-Device, Zero Data Collection

Petto Companion runs entirely on your device. We do not collect, store, sell, or transmit personal data, analytics, telemetry, keystrokes, window titles, or browsing history to any external server or third-party SDK.

## On-Device Activity Coordination

Optional companion behaviors rely exclusively on Apple's sandboxed system APIs in local memory:
- **macOS Active App Category (`NSWorkspace`):** Reads only the frontmost app bundle identifier category (coding, design, reading, music, meetings). Never reads document content or keystrokes.
- **macOS Inactivity (`CGEventSource`):** Reads elapsed idle seconds only for sleep/wake and 45-minute break nudges (zero keylogging).
- **Power, Thermal & Audio (`IOKit.ps`, `UIDevice`, `ProcessInfo`, `AVAudioSession`):** Synchronizes battery, thermal, and background music animations locally.
- **iOS/iPadOS Motion & Apple Focus Filters (`CoreMotion`, `AppIntents`):** Runs locally in the foreground or via official Apple Focus Filters.

Every signal can be disabled individually inside Petto Companion settings.

## Purchases & Subscriptions

Purchases (`ro.petto.app.monthly`, `ro.petto.app.yearly`, `ro.petto.app.lifetime`) are processed exclusively by Apple via StoreKit 2. Local preferences and trial start dates remain strictly in on-device `UserDefaults`.

## Contact

For privacy inquiries, see [User Privacy Choices](./privacy-choices.html) or [Support](./support.html).
