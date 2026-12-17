# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.6.4](https://github.com/yshrsmz/historian/compare/historian-v0.6.3...historian-v0.6.4) (2026-12-17)


### Bug Fixes

* **deps:** update dependency org.jetbrains.kotlin.android to v2.5.0 ([#121](https://github.com/yshrsmz/historian/issues/121)) ([6b45ab9](https://github.com/yshrsmz/historian/commit/6b45ab9099b1432ce9730d9d80f9ba1a39bd020f))
* **deps:** update dependency org.robolectric:robolectric to v4.18.1 ([#115](https://github.com/yshrsmz/historian/issues/115)) ([90725b4](https://github.com/yshrsmz/historian/commit/90725b4e6a19555fe112909e9f1b5e009c06856a))

## [0.6.3](https://github.com/yshrsmz/historian/compare/historian-v0.6.2...historian-v0.6.3) (2026-10-26)


### Bug Fixes

* **deps:** update dependency androidx.annotation:annotation to v1.11.0 ([#103](https://github.com/yshrsmz/historian/issues/103)) ([1ef702b](https://github.com/yshrsmz/historian/commit/1ef702bc161ec51b873744044d052e52c62784f3))
* **deps:** update dependency org.jetbrains.kotlin.android to v2.4.20 ([#98](https://github.com/yshrsmz/historian/issues/98)) ([056c768](https://github.com/yshrsmz/historian/commit/056c768504971d55cb9679fdadb1fda5d1b84576))
* **deps:** update dependency org.jetbrains.kotlin.android to v2.4.21 ([#106](https://github.com/yshrsmz/historian/issues/106)) ([e98722e](https://github.com/yshrsmz/historian/commit/e98722eb539e958e09966669ac179d6c14fc7e80))
* **deps:** update dependency org.robolectric:robolectric to v4.17 ([#100](https://github.com/yshrsmz/historian/issues/100)) ([59604ca](https://github.com/yshrsmz/historian/commit/59604ca2e68496ac808e35e4fe80d6bd613c5bcb))

## [0.6.2](https://github.com/yshrsmz/historian/compare/historian-v0.6.1...historian-v0.6.2) (2026-09-10)


### Bug Fixes

* **deps:** update dependency androidx.annotation:annotation to v1.10.0 ([#59](https://github.com/yshrsmz/historian/issues/59)) ([ef7363c](https://github.com/yshrsmz/historian/commit/ef7363c52048bf3fe65cc2eb37b278186bdfe86f))
* **deps:** update dependency androidx.appcompat:appcompat to v1.8.0 ([#92](https://github.com/yshrsmz/historian/issues/92)) ([a1cd7e5](https://github.com/yshrsmz/historian/commit/a1cd7e53625a26b36222c4ed0180d5613fa90452))
* **deps:** update dependency com.google.android.material:material to v1.14.0 ([#71](https://github.com/yshrsmz/historian/issues/71)) ([8793651](https://github.com/yshrsmz/historian/commit/879365109e0601a03d23f2b73d4b30785692fe99))
* **deps:** update dependency org.jetbrains.kotlin.android to v2.4.10 ([#81](https://github.com/yshrsmz/historian/issues/81)) ([ae77cb1](https://github.com/yshrsmz/historian/commit/ae77cb1bc94b6b1d48fede76228d01084c564c49))
* **deps:** update dependency org.robolectric:robolectric to v4.16.1 ([#43](https://github.com/yshrsmz/historian/issues/43)) ([959c381](https://github.com/yshrsmz/historian/commit/959c38168f316c31d429390886946102c2ec60b6))

## [0.6.1](https://github.com/yshrsmz/historian/compare/historian-v0.6.0...historian-v0.6.1) (2025-12-17)


### Dependencies

* update agp to v8.13.2 ([#37](https://github.com/yshrsmz/historian/issues/37)) ([7f2060b](https://github.com/yshrsmz/historian/commit/7f2060bf9a6b7bc1e0975eb18e1d7381777ca2f0))
* update dependency org.jetbrains.kotlin.android to v2.3.0 ([#39](https://github.com/yshrsmz/historian/issues/39)) ([39747df](https://github.com/yshrsmz/historian/commit/39747df8b0425fc6d5cbb5d0cec4d59e07cdf60d))

## [0.6.0](https://github.com/yshrsmz/historian/compare/historian-v0.5.0...historian-v0.6.0) (2025-11-30)


### ⚠ BREAKING CHANGES

* Library migrated from Java to Kotlin
* `Historian.Builder` is now deprecated in favor of Kotlin DSL
* `Historian.Callbacks` interface split into `OnSuccessCallback` and `OnFailureCallback`
* `terminate()` is deprecated in favor of `terminateSafe()`

### Features

* Migrate library from Java to Kotlin ([#31](https://github.com/yshrsmz/historian/issues/31)) ([f66eb77](https://github.com/yshrsmz/historian/commit/f66eb773d77ccb8fc56a5cd65799f457176e731d))
* Add Kotlin DSL for `Historian` configuration
* Add `Historian.toTree()` extension function for Kotlin users
* Add `terminateSafe()` method for graceful shutdown with configurable timeout
* Split callbacks into separate `OnSuccessCallback` and `OnFailureCallback` functional interfaces


### Bug Fixes

* **deps:** update dependency androidx.appcompat:appcompat to v1.7.1 ([6b53233](https://github.com/yshrsmz/historian/commit/6b5323354e1e0d61248a392ee3d73997c75a6ec5))
* **deps:** update dependency com.google.android.material:material to v1.13.0 ([#24](https://github.com/yshrsmz/historian/issues/24)) ([8d669b6](https://github.com/yshrsmz/historian/commit/8d669b695218821cb8c739736406198b9ec18c68))
* **deps:** update dependency org.robolectric:robolectric to v4.16 ([#25](https://github.com/yshrsmz/historian/issues/25)) ([dde3856](https://github.com/yshrsmz/historian/commit/dde3856dff6fd66c2e58390ac49fc634863b92fe))
* make signing conditional on credential availability ([2168b9f](https://github.com/yshrsmz/historian/commit/2168b9ff5c10df6f55b4a246f8340db95adc8691))
* properly close resources in unit tests to eliminate CloseGuard warnings ([8aabaec](https://github.com/yshrsmz/historian/commit/8aabaecc3f3cc5c23f26e0e2252471e7ebe995b0))


### Dependencies

* update dependency org.jetbrains.kotlin.android to v2.2.21 ([#32](https://github.com/yshrsmz/historian/issues/32)) ([6ae5c88](https://github.com/yshrsmz/historian/commit/6ae5c88660b842e12e82215fdd041492fa0ab002))


### Documentation

* add conventional commits section to CLAUDE.md ([57aca18](https://github.com/yshrsmz/historian/commit/57aca18fdc076198b3d1486702e42534b0836a9d))
* update documentation for release-please and v0.5.0 ([d062491](https://github.com/yshrsmz/historian/commit/d062491569f722231d6b52558352d46b2909e0ed))

## [0.5.0](https://github.com/yshrsmz/historian/compare/historian-v0.4.0...historian-v0.5.0) (2025-11-30)


### ⚠ BREAKING CHANGES

* Minimum SDK raised from 15 to 21

### Features

* Modernize Gradle build configuration ([c8c190d](https://github.com/yshrsmz/historian/commit/c8c190d))
* Migrate build scripts from Groovy to Kotlin DSL ([baebc9b](https://github.com/yshrsmz/historian/commit/baebc9b))
* Migrate dependency management to Gradle Version Catalog ([0a6c130](https://github.com/yshrsmz/historian/commit/0a6c130))

### Changed

* **Breaking**: Minimum SDK raised from 15 to 21
* Target SDK updated from 30 to 35
* Compile SDK updated to 35
* Android Gradle Plugin updated from 4.1.3 to 8.13.1
* Gradle wrapper updated from 6.8.3 to 8.14.3
* Java compatibility set to Java 11

### Removed

* Removed deprecated jcenter() repository
* Removed AutoService dependency (replaced with robolectric.properties for tests)

### Bug Fixes

* **deps:** update dependency androidx.appcompat:appcompat to v1.7.1 ([6b53233](https://github.com/yshrsmz/historian/commit/6b5323354e1e0d61248a392ee3d73997c75a6ec5))
* **deps:** update dependency com.google.android.material:material to v1.13.0 ([#24](https://github.com/yshrsmz/historian/issues/24)) ([8d669b6](https://github.com/yshrsmz/historian/commit/8d669b695218821cb8c739736406198b9ec18c68))
* **deps:** update dependency org.robolectric:robolectric to v4.16 ([#25](https://github.com/yshrsmz/historian/issues/25)) ([dde3856](https://github.com/yshrsmz/historian/commit/dde3856dff6fd66c2e58390ac49fc634863b92fe))
* make signing conditional on credential availability ([2168b9f](https://github.com/yshrsmz/historian/commit/2168b9ff5c10df6f55b4a246f8340db95adc8691))


### Documentation

* add conventional commits section to CLAUDE.md ([57aca18](https://github.com/yshrsmz/historian/commit/57aca18fdc076198b3d1486702e42534b0836a9d))

## [0.4.0] - 2021/03/21

### Changed
- Target SDK version is now 30
- AGP 4.1.3
- androidx
- remove appcompat dependency

## [0.3.1] - 2017/02/20

### Changed
- Historian now automatically skip logs whose message is null or empty

### Added
- add tag column


## v0.2.0 - 2017/02/14

### Changed

- change column name `timestamp` -> `created_at`


## [0.1.0] - 2017/02/10

Initial Release.
