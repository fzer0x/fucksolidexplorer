# Changelog

All notable changes to **FuckSolidExplorer** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1] - 2026-12-13

### Added
- Integrated **XposedServiceHelper (libxposed API 102)** for accurate module activation and scope detection (`ACTIVE` / `NO SCOPE` / `INACTIVE`).
- Added persistent spoofed **Device ID** storage via `RemotePreferences`, including a `NEW ID` randomization button in the Status App.
- Added a 3-second Matrix decryption animation in the *About Solid Explorer* tab, displaying License Status (`Patched by fzer0x ❤️`), Device ID, and User ID (`0xFZER0X`).

### Fixed
- Fixed the Status App incorrectly displaying `INACTIVE` due to legacy self-hooking under libxposed API 102.
- Restored the missing module description in **LSPosed Manager** via `android:description` in `AndroidManifest.xml` and cleaned up `META-INF/xposed/module.prop`.
- Fixed License Status and User ID incorrectly displaying as *Unknown* in the *About Solid Explorer* tab.
- Fixed GitHub API rate-limit issues by replacing repeated requests with 15-minute local caching.

### Changed
- Optimized `MatrixBackground` rendering performance and improved responsive card and footer layouts.
- Improved hook safety with an `isFirstPackage` guard and proper logging.
- Removed the overly broad `firebase` DNS block.

## [2.0] - Unreleased

### Added
- Added full support for **Solid Explorer 3.6.6+** and its modern Kotlin-based licensing system.
- Added interception of `LicensingManager` and `LicenseDetails` to grant `LicenseState.PREMIUM_PRO`.
- Added `FeatureGate` hooks to unlock premium features, including Folder Encryption, Storage Analyzer actions, and custom Icon Sets.
- Added `BackendApi` cloud function (`getLicenseState`) response spoofing.

### Fixed
- Fixed premium feature lockouts on Solid Explorer 3.6.6+ caused by the new singleton licensing flow.
- Improved case-insensitive matching for ad and tracking domain blocking.

### Changed
- Updated Target SDK to Android 16 (API Level 36).
- Synchronized `versionCode` (`200`) and `versionName` (`2.0`) across `build.gradle.kts` and `module.prop`.

## [1.9] - 2025-02-23

### Changed
- Bumped version to `1.9` (`versionCode`: `10`).
- Updated Solid Explorer 3.6.6+ hooks and compatibility optimizations.

## [1.7] - 2025-02-23

### Added
- Added full support for **Solid Explorer 3.6.6+** and its modern Kotlin-based licensing system.
- Added interception of `LicensingManager` and `LicenseDetails` to grant `LicenseState.PREMIUM_PRO`.
- Added `FeatureGate` hooks to unlock premium features, including Folder Encryption, Storage Analyzer actions, and custom Icon Sets.
- Added `BackendApi` cloud function (`getLicenseState`) response spoofing.

### Fixed
- Fixed premium feature lockouts on Solid Explorer 3.6.6+ caused by the new singleton licensing flow.
- Improved case-insensitive matching for ad and tracking domain blocking.

### Changed
- Updated Target SDK to Android 16 (API Level 36).
- Synchronized `versionCode` (`8`) and `versionName` (`1.7`) across `build.gradle.kts` and `module.prop`.

## [1.6] - Unreleased

### Added
- Added support for **libxposed API 102**.
- Added a modern Jetpack Compose UI featuring a 3D Status Card and Matrix Background.
- Added GitHub repository statistics display.

## [1.5] - Unreleased

### Added
- Added privacy protection through session-based fake `ANDROID_ID` and `Build.SERIAL` generation.
- Added network-level ad blocking by hooking `InetAddress.getAllByName`.

## [1.0] - Unreleased

### Added
- Initial release with legacy `SELicenseManager` method interception.
