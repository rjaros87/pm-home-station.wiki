### Requirements

#### Desktop & console
- Java Development Kit 8+

#### Android
- Android Studio 3.0 (Android Plugin for Gradle 3.0.0+)
- Build tools and SDK 27+
- `ANDROID_HOME` environmental variable or `sdk.dir` in `local.properties` within the project root pointing to SDK directory

#### iOS
- XCode 9+

### Useful commands

#### Desktop:
- `gradlew pm-home-station:shadowJar` - create a single (fat) JAR file with the desktop application
- `gradlew pm-home-station:createExe` - create a Windows EXE file with the desktop application
- `gradlew pm-home-station:run` - run the desktop application

#### Android:
- `gradlew android:build` - create APK-s for Android devices