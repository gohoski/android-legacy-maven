# android-legacy-maven
This is a Maven repository that preserves Android Gradle Plugin 2.3.2 to support legacy Android development.

Prior to version 3.0.0, the Android Gradle Plugin (AGP) and its companion build tools were published to JCenter/Bintray. Following the shutdown of JCenter, these historical versions (including AGP 2.3.2) became completely unavailable on the public internet.

Because of this, legacy projects targeting old API levels (such as Android 1.0+) cannot easily compile without fully installing Android Studio 2.3.2, where AGP 2.3.0-2.3.2 just so happens to be built-in.

This repository acts as a public Maven source hosted via GitHub Pages. It contains a complete copy of the offline m2repository bundled with Android Studio 2.3.2, enabling builds of projects without forcing upgrades to newer, incompatible Gradle versions.

## How to use
It is highly recommended for all legacy developers to include this Maven repository to support build environments where AS 2.3.2 is absent.

Replace the `repositories` block of your project's `build.gradle` file with the following:
```gradle
repositories {
    maven { url "https://gohoski.github.io/android-legacy-maven/" }
    mavenCentral()
}
```

## Known issues
### SunCertPathBuilderException
#### unable to find valid certification path to requested target
This is a TLS issue. Install [Eclipse Temurin JDK 8](https://adoptium.net/temurin/releases?version=8) which has updated TLS certificates, and specify to use it in Android Studio: File > Project Structure > tick off 'Use embedded JDK' and enter the path to your Temurin JDK installation.

## Acknowledgments
This is an unofficial, independent mirror of the legacy Android Gradle Plugin (AGP) version 2.3.2. 
This repository is not affiliated with, sponsored by, or endorsed by Google LLC or the Android Open Source Project. 
"Android" is a trademark of Google LLC.
All artifacts in this repository are provided unmodified for build preservation purposes under the Apache License, Version 2.0. For more details, please see [LICENSE](LICENSE).