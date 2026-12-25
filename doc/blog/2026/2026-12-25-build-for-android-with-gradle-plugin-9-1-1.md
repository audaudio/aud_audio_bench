<!--
@license
Copyright (c) Audanika. All Rights Reserved.

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Build for Android with Gradle plugin 9.1.1

## Motivation

- Flutter 3.50.0 refuses every Android Gradle plugin below 9.1.1.
- The app named 9.1.0, so `flutter build apk` failed.

## Strategy

- Raise the Android Gradle plugin from 9.1.0 to 9.1.1.
- Raise Kotlin from 2.4.0 to 2.4.20, the version from which on Flutter does not
  warn.
- Change nothing in the Dart code.

## Implementation

- `android/settings.gradle.kts` names both versions.

## Result

- The app builds a debug APK.

## Open Points

- Flutter warns that Gradle below 9.5.0 and the plugin below 9.3.1 will soon be
  dropped; both are a later step.
