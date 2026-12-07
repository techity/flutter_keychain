# Contechity fork of flutter_keychain

Based on https://github.com/Al-Qaseh/flutter_keychain branch hot-fix/v1-embedding-deprecation
(96d6d8a), itself a fork of https://github.com/jeroentrappers/flutter_keychain. The iOS code is
unchanged, so existing keychain entries are read exactly as before.

Change, `android/build.gradle` only: no own `apply plugin: 'kotlin-android'`, `kotlinOptions`
replaced by a top-level `kotlin { compilerOptions }` block, and compileSdkVersion 31 -> 36 (AGP 9
AAR metadata check). On AGP 9 Kotlin is built in; otherwise the Flutter Gradle plugin applies KGP.
See https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin
