# Troubleshooting

## Xcode cannot find the scheme or simulator

Open `IndicaOS.xcodeproj` and select the shared `IndicaOS` scheme. Install an iOS Simulator runtime from Xcode's settings, then choose a device that uses it. The generic build command compiles the app but does not launch a simulator.

For a signing error, first try an iPhone simulator. Running on a physical phone requires your own development team and valid signing settings.

## A swipe leaves Swift UI

The app runs inside iOS, which keeps its own Home and Control Center gestures. Swift UI requests edge deferral, but the result has not been established on a physical iPhone. Use the in-app Home button while testing navigation. Dismiss the keyboard before starting a bottom-edge swipe.

## Spotify does not connect

Check the client ID and the exact redirect URI, `indicaos://oauth/spotify`. Confirm that your account can use your Spotify developer app. If the sign-in page opens but a request fails afterward, record that distinction and the displayed error. The live flow remains unverified.

## The assistant rejects a request

Check the API key, billing access, and model ID in Assistant Settings. Saving a key only confirms local storage. It does not verify credentials or model access. Consumer subscription status does not establish developer API access.

## Voice Memos is slow or empty

Allow microphone access in iOS Settings. Recording stops when you leave the app. Simulator capture took 5–8 seconds to begin during testing; physical-device startup and audible playback still need checks.

If recordings disappear, preserve the app's container before reinstalling. The current index loader has limited recovery, and an audio file may exist even when it is missing from the list.

## An alarm is quiet

Alarms use notifications, so Silent mode, Focus, and notification permission matter. Alarm delivery and several rescheduling cases still need device testing. A one-time alarm's switch can remain on while Clock stays open.

## A screen shows sample data

Look for **Concept demo · sample data**. Twenty-nine catalog entries are still demos. Weather is a sample forecast; switcher cards are placeholders. Some notifications and device controls also remain simulated.

## Report a problem

[Open an issue](https://github.com/Bryce-Whittsette/indica-os/issues) with the app version or commit, device and iOS version, steps to reproduce, expected result, and what happened. Add a screenshot or recording when it helps. Remove personal content, API keys, and tokens first.

The [release checklist](https://github.com/Bryce-Whittsette/indica-os/blob/main/docs/release-checks.md) tracks outstanding device, accessibility, audio, and live-account tests.

[Home](https://github.com/Bryce-Whittsette/indica-os/wiki)
