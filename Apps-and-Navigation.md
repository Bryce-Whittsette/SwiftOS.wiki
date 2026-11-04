# Apps and Navigation

## Getting around

| Action | Control |
| --- | --- |
| Unlock | Swipe up from the Lock Screen. |
| Change Home pages | Swipe sideways across the app grid. |
| Move through pages quickly | Hold the Search pill, then drag sideways. |
| Search | Tap the Search pill. Results include apps and notes. |
| Return Home | Use the in-app Home button or swipe up on the app's bottom navigation bar. |
| Close a switcher card | Swipe the card upward. A short drag returns it to place. |
| Open Notifications | Drag down from the upper left. |
| Open Control Center | Drag down from the upper right. |

The shell has an app switcher for returning to recent apps. Its cards are placeholders rather than live screenshots. Closing a card is separate from deleting that app's saved content.

When the keyboard is open, dismiss it before trying a bottom-edge gesture. The keyboard owns that part of the screen. iOS still controls the real system Home gesture and Control Center; edge handling needs more testing on a physical iPhone.

## Local apps

- **Notes:** create and search notes. Changes save as you type.
- **Reminders:** keep a local checklist.
- **Journal:** save dated entries.
- **Canvas:** draw with different colors, undo strokes, and clear the drawing after confirmation.
- **Calendar:** create local events, including all-day and multi-day events. These do not sync with the iOS Calendar. Repeating events and invitations are not supported.
- **Clock:** world clocks, alarms, a countdown timer, and a stopwatch with laps. Alarms and timers use notifications; Silent mode and Focus can affect delivery.
- **Files:** browse Swift UI's own Documents folder. Create folders, import, preview, share, rename, and delete files. Imports choose a new name rather than overwriting an existing file.
- **Voice Memos:** record, play back, rename, share, and delete recordings. Leaving the app stops and saves an active recording.
- **Calculator:** arithmetic, percentages, sign changes, and chained calculations. It uses immediate execution rather than algebraic operator precedence.

## Service links and demos

Spotify and the optional assistant have provider request code. Their live-account flows still need verification. Gmail, YouTube, Outlook, Notion, Discord, and Telegram provide external links or setup information rather than a complete replacement for those services.

Twenty-nine of the current 49 catalog entries remain concept demos. Wallet, Health, device views, and the password vault are examples. The vault has no real authentication; do not put passwords in it. Weather still shows a sample forecast.

For current limits, see [Troubleshooting](https://github.com/Bryce-Whittsette/indica-os/wiki/Troubleshooting). The [source inventory](https://github.com/Bryce-Whittsette/indica-os/blob/main/docs/audit/app-inventory.md) contains the original audit; its line numbers and classifications describe that earlier baseline.

[Home](https://github.com/Bryce-Whittsette/indica-os/wiki)
