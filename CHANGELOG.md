# Changelog

Notable changes are documented in this file, whose format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Added

- Support for hashing UTF-8 `String` inputs without an intermediate `ByteArray`. (#155)

### Removed

- **Breaking:** Artifacts for `watchosArm32`, `tvosX64`, and `macosX64` will no longer be published because [Kotlin 2.5.0 no longer compiles these targets](https://kotlinlang.org/docs/whatsnew25.html#support-for-xcode-27-and-changes-to-native-target-support).

## [0.4.2] - 2025-12-17

### Added

- `wasmJs` target
- `watchosDeviceArm64` target

## [0.4.1] - 2025-07-26

### Added

- `watchosSimulatorArm64` and `tvosSimulatorArm64` targets

## [0.4.0] - 2022-01-23

### Fixed

- Handling of negative bytes in the input in MurmurHash3's 32-bit and 128-bit versions.

## [0.3.0] - 2021-12-11

### Added

- Support for MurmurHash3's 128-bit x86 version.

## [0.2.0] - 2021-12-11

### Added

- Support for MurmurHash3's 128-bit x64 version.

## [0.1.0] - 2021-12-10

### Added

- Initial release with support for MurmurHash3's 32-bit version.
