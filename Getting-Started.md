# Getting Started

## What you need

- A Mac with Xcode 26 or newer and an iOS Simulator runtime.
- Git, if you are cloning the source.

The app targets iOS 17 and later. Recent local builds used Xcode 27.2. A successful build does not establish that every feature works on every supported iPhone or iOS version.

## Run in Xcode

1. Clone the repository:

   ```sh
   git clone https://github.com/Bryce-Whittsette/SwiftOS.git
   cd SwiftOS
   ```

2. Open `IndicaOS.xcodeproj`.
3. Select the `IndicaOS` scheme and an installed iPhone simulator.
4. Press Run.

Use the existing Xcode project and scheme names shown above. The installed build may display the earlier name Swift UI.

You can also build from Terminal:

```sh
xcodebuild -project IndicaOS.xcodeproj -scheme IndicaOS \
  -sdk iphonesimulator -configuration Debug \
  -destination 'generic/platform=iOS Simulator' \
  -derivedDataPath /tmp/swift-ui-build CODE_SIGNING_ALLOWED=NO build
```

This compiles the app. Use Xcode's Run button to launch it in a simulator.

## First run

Swipe up from the Lock Screen to reach Home. Try creating a note, adding a Calendar event, or opening Calculator. The local apps need no service account or API key.

Clock asks for notification permission when needed. Voice Memos asks for the microphone when you start recording. You can leave both permissions off while exploring the rest of the app.

## Run on your iPhone

Connect your iPhone, select it in Xcode, and choose your own development team under Signing & Capabilities. Resolve signing requirements before running. A personal bundle identifier may be needed; changing it also changes the app's storage identity and can affect registered service callbacks.

Physical-device testing is still pending in the release checklist. In particular, check edge gestures, recording startup, and notification behavior on your device.

[Home](https://github.com/Bryce-Whittsette/SwiftOS/wiki)
