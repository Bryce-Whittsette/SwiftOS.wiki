# Data and Privacy

## Where content is stored

| Content | Location |
| --- | --- |
| Notes, reminders, messages, journal entries, Calendar events, and Clock state | UserDefaults in the app's container |
| Appearance and other local preferences | UserDefaults |
| Canvas drawing | `Application Support/canvas-strokes.json` |
| Files app content | The app's `Documents/` folder |
| Voice Memos audio and index | `Application Support/VoiceMemos/` |
| API keys and Spotify tokens | iOS Keychain |
| Assistant conversation | Memory for the current session |

There is no built-in account that syncs all of this across devices. Calendar events are local to Swift UI rather than entries in the system Calendar.

Files and Voice Memos can share individual items. Keep a separate copy of anything important before removing the app or experimenting with its stored data.

## Sample content and resets

Under **Settings → General → Transfer or Reset**, there are two different actions:

- **Reset All Settings** restores Swift UI's preferences. It keeps personal content and account credentials.
- **Remove Sample Content** removes the example notes, reminders, messages, and journal entry shipped with the app, and clears simulated camera captures. Content you added and notes you edited are kept. It does not clear your Canvas drawing.

These actions do not reset your iPhone's system settings.

## Permissions

Voice Memos uses the microphone. Clock uses notifications for alarms and timers. Grant these only if you want to use the corresponding feature. Device battery and network status come from public iOS APIs; unsupported details are shown as unavailable.

The password vault is a concept demo, not secure password storage.

## Network use

Spotify requests go to Spotify. Assistant prompts go to the configured API provider. Opening an external service hands you to its app or website. Disconnecting a service removes the relevant local credentials; it does not automatically revoke access at the provider.

## Recovery limits

The shared model loader keeps unreadable data under a timestamped backup key before using fallback content. That is a recovery aid, not a full backup system. Voice Memos has separate storage: an unreadable index currently produces an empty list, and an interrupted recording can leave an unlisted audio file. Avoid deleting the app if you are trying to recover missing recordings.

[Home](https://github.com/Bryce-Whittsette/indica-os/wiki)
