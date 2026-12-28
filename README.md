# online.genxnext.app

Standard Android Gradle project structure for **GenXNext** (`app.genxnext.online`), Old-Time Vibes LLC.

## Project Structure

```text
online.genxnext.app/
├── build.gradle
├── settings.gradle
├── gradle.properties
├── .gitignore
├── keystore/
│   └── README.md                # Place myProject_keyAndCertBundle_2.jks locally (gitignored)
├── docs/
│   └── meeting-evaluator-extension.md
└── app/
    ├── build.gradle
    ├── proguard-rules.pro
    └── src/
        └── main/
            ├── AndroidManifest.xml
            ├── java/app/genxnext/online/
            │   └── MainActivity.java
            └── res/
                ├── layout/
                │   └── activity_main.xml
                ├── values/
                │   ├── strings.xml
                │   └── themes.xml
                └── mipmap-hdpi/
                    └── ic_launcher.png
```

## Build

Requires Android SDK (`compileSdk 35`) and JDK 17+:

```bash
# Debug APK
gradle :app:assembleDebug

# Signed Release App Bundle (reads signing env vars — never hardcode secrets)
gradle :app:bundleRelease
```

See [keystore/README.md](keystore/README.md) for signing setup.

> Previous Manifest V3 Chrome extension notes were preserved verbatim in [docs/meeting-evaluator-extension.md](docs/meeting-evaluator-extension.md).
