# Development

Swift UI uses SwiftUI for its screens and Apple frameworks for storage, audio, notifications, authentication, and device state. There is no separate application backend in this repository.

## Source layout

Paths below are under `IndicaOS/` unless noted.

| File | Role |
| --- | --- |
| `SystemModels.swift` | App catalog, shell state, local models, preferences, and sample migrations |
| `SystemShell.swift` | Launcher, app hosting, switcher, overlays, and shared surfaces |
| `HomePager.swift`, `PagerPhysics.swift` | Page tracking and settling |
| `CoreApps.swift`, `EverydayApps.swift` | Embedded app views |
| `LocalCalendar.swift`, `ClockApp.swift`, `LocalLogic.swift` | Calendar and Clock behavior |
| `FilesApp.swift`, `VoiceMemos.swift` | File management and audio recording |
| `Connections.swift` | Service configuration, Keychain, OAuth, and API requests |
| `SettingsSystem.swift` | Settings screens |
| `CalculatorEngine.swift` | Arithmetic without UI dependencies |
| `ContentView.swift`, `Haptics.swift` | Root environment and feedback |

## Checks

Run these from the repository root:

```sh
swiftc IndicaOS/CalculatorEngine.swift Tests/CalculatorTests.swift -o /tmp/calculator-tests
/tmp/calculator-tests
swiftc IndicaOS/PagerPhysics.swift Tests/PagerPhysicsTests.swift -o /tmp/pager-tests
/tmp/pager-tests
swiftc IndicaOS/LocalLogic.swift Tests/LocalLogicTests.swift -o /tmp/local-tests
/tmp/local-tests
```

GitHub Actions runs these suites and an unsigned iOS Simulator build. Calculator checks cover 13 arithmetic cases; pager checks cover movement and settling; local logic checks cover Calendar and Clock rules, including time zones and daylight saving.

Use [Getting Started](https://github.com/Bryce-Whittsette/indica-os/wiki/Getting-Started) for the build command. Keep build output outside the source tree.

## Changing the project

Use a focused branch and PR. Add a regression check when changing a rule that can be tested without the UI, and run the affected flows in a simulator. Record the device, OS, and build when reporting interaction results. A simulator result does not establish how a physical Home gesture, microphone, or notification behaves.

The project and scheme are still `IndicaOS`. The bundle ID, URL scheme, Spotify callback, saved data keys, and Keychain service identify existing installs. Changing them needs a migration plan.

The selected Instrument design direction is documented in [DESIGN.md](https://github.com/Bryce-Whittsette/indica-os/blob/main/DESIGN.md). Implementation status and remaining checks belong in the [changelog](https://github.com/Bryce-Whittsette/indica-os/blob/main/CHANGELOG.md) and [release checklist](https://github.com/Bryce-Whittsette/indica-os/blob/main/docs/release-checks.md).

[Home](https://github.com/Bryce-Whittsette/indica-os/wiki)
