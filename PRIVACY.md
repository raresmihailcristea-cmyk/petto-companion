# Privacy Policy — Petto Companion

**Effective Date:** December 21, 2026  
**Application:** Petto Companion (`ro.petto.app` · `RaresCristea.PettoCompanion`)  
**Platforms:** macOS, Windows, Android  
**Developer:** Rareș-Mihail Cristea

## Summary — 100% On-Device, Zero Data Collection

Petto Companion runs entirely on your device. We do not collect, store, sell, or transmit personal data, analytics, telemetry, keystrokes, window titles, calendar events, contacts, or browsing history to any developer server or third-party SDK.

## On-Device Activity Coordination & Opt-In Calendar / Birthdays

All optional companion behaviors and calendar integrations run locally and can be disabled individually inside Petto settings at any time:
- **macOS (`NSWorkspace`, `CGEventSource`, `IOKit`, `CoreAudio`, `EventKit`, `Contacts`):** Reads active app category, idle seconds, battery/thermal/audio state, and — strictly when opted in — local Calendar events and Contact birthdays on-device.
- **Windows (Win32 / WinRT `appointments` & `contacts`, direct HTTPS `.ics`):** Reads foreground process category, HID idle, power/WASAPI audio state locally; when opted in, reads Windows Calendar/Contacts birthdays locally or fetches user-provided HTTPS `.ics` calendar feeds (Google Calendar / iCloud / Outlook) directly from your PC without any Petto intermediary server.
- **Android (`SYSTEM_ALERT_WINDOW`, optional `PACKAGE_USAGE_STATS`, opt-in `READ_CALENDAR` / `WRITE_CALENDAR` / `READ_CONTACTS`):** Displays the floating companion locally; when explicitly opted in by the user, reads synced device calendars (Google Calendar, Samsung Calendar, Outlook) and Contact birthdays strictly on-device for meeting nudges and birthday pills.

## Purchases & Subscriptions

Purchases (`monthly`, `yearly`, `lifetime`) are processed exclusively by Apple StoreKit 2, Microsoft Store (`StoreContext`), or Google Play Billing. Local preferences and trial start dates remain strictly on your device.

## Contact

For privacy inquiries, see [User Privacy Choices](./privacy-choices.html) or [Support](./support.html).
