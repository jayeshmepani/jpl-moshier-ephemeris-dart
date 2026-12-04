# JPL Moshier Ephemeris Dart

[![pub version](https://img.shields.io/pub/v/jpl_moshier_ephemeris_dart.svg?style=flat-square)](https://pub.dev/packages/jpl_moshier_ephemeris_dart)
[![pub points](https://img.shields.io/pub/points/jpl_moshier_ephemeris_dart?style=flat-square)](https://pub.dev/packages/jpl_moshier_ephemeris_dart)
[![likes](https://img.shields.io/pub/likes/jpl_moshier_ephemeris_dart?style=flat-square)](https://pub.dev/packages/jpl_moshier_ephemeris_dart)
[![dart](https://img.shields.io/badge/dart-3.3%2B-blue.svg?style=flat-square)](https://dart.dev/)
[![flutter](https://img.shields.io/badge/flutter-3.19%2B-blue.svg?style=flat-square)](https://flutter.dev/)
[![License: MIT AND CeCILL-B](https://img.shields.io/badge/license-MIT%20AND%20CeCILL--B-blue.svg?style=flat-square)](#license)

Flutter FFI plugin for the JPL Moshier Ephemeris native library.

This package exposes the native `jme_*` API and ships the required runtime binaries for supported mobile and desktop targets. After adding the dependency, no separate native download step is required for the default setup.

Dart and Flutter setup, and the shared function list, are in the native library's single reference: <https://jayeshmepani.github.io/jpl-ephemeris/#lang-dart>.

## Features

- Direct Dart FFI bindings for the JPL Moshier Ephemeris native API
- Bundled runtimes for Android, iOS, Linux, macOS, and Windows
- JPL mode support through bundled CALCEPH binaries
- Suitable for Flutter applications that need low-level access to the native library

## Native API surface

The binding exposes the shared JME native API: **226 public `jme_*` functions** and **485 public `JME_*` constants**. The two C header include guards are not included in the public-constant count. The PHP and Python wrappers target the same native surface.

## JME 2.1.0

`JME_VERSION` is `2.1.0`.

## JME 2.0.0 upgrade note

Extended-body identifiers now use JME's negative identifier range, separate from the core body identifiers. Applications that stored the old numeric values must migrate to the corresponding `JME_BODY_*` constants. Function signatures are unchanged.

## Supported Platforms

### Android

The published package includes:

- `android/src/main/jniLibs/arm64-v8a/libjme.so`
- `android/src/main/jniLibs/arm64-v8a/libcalceph.so*`
- `android/src/main/jniLibs/x86_64/libjme.so`
- `android/src/main/jniLibs/x86_64/libcalceph.so*`

This covers modern Android devices and x86_64 emulators.

### iOS

The published package includes:

- `ios/Frameworks/Jme.xcframework`
- `ios/Frameworks/Calceph.xcframework`

These frameworks contain device and simulator slices, so iOS consumers do not need to build or fetch them manually.

### Linux

The published package includes:

- `libs/linux-x64/libjme.so`
- `libs/linux-x64/libcalceph.so*`
- `libs/linux-arm64/libjme.so`
- `libs/linux-arm64/libcalceph.so*`

Flutter Linux builds bundle the matching runtime beside the executable, and local package usage can also resolve the libraries directly from the package itself.

### macOS

The published package includes:

- `libs/macos-x64/libjme.dylib`
- `libs/macos-x64/libcalceph.dylib`
- `libs/macos-arm64/libjme.dylib`
- `libs/macos-arm64/libcalceph.dylib`

The macOS plugin stages the matching host-architecture dylibs during pod installation, so a normal Flutter macOS build does not require a separate manual download.

### Windows

The published package includes:

- `libs/windows-x64/jme.dll`
- `libs/windows-x64/calceph.dll`

Flutter Windows builds bundle these DLLs beside the executable.

## Installation

Add the package:

```bash
flutter pub add jpl_moshier_ephemeris_dart
```

or

```bash
dart pub add jpl_moshier_ephemeris_dart
```

That is enough. The plugin already ships the required Android JNI libraries and iOS xcframeworks.
It also ships the desktop runtime payload used by Linux, macOS, and Windows builds.

## Manual Runtime Override

If you need to replace the bundled desktop runtime with a custom build, set:

- `JME_LIBRARY_PATH`
- `JME_CALCEPH_LIBRARY_PATH`

Or download the prebuilt desktop archives from:

- `https://github.com/jayeshmepani/jpl-moshier-ephemeris-php/releases/tag/prebuilt-libs`

Those archives are the same canonical desktop binaries mirrored into this package.

## Quick Start

```dart
import 'package:jpl_moshier_ephemeris_dart/jpl_moshier_ephemeris_dart.dart';

void main() {
  final jme = JmeEph();
  print(JME_VERSION);
}
```

## Development

Run the local quality checks with:

```bash
./scripts/quality.sh
```

On macOS, if you need to regenerate the iOS frameworks before publishing:

```bash
./scripts/build_ios_xcframework.sh
```

To regenerate Android JNI libraries:

```bash
./scripts/build_android_libs.sh
```

## Credits

This package is a binding for [JPL Moshier Ephemeris (JME)](https://github.com/jayeshmepani/jpl-ephemeris) by Jayesh Mepani (Jayesh Patel). JME builds on:

- **JPL DE440 / DE441** ephemerides (NASA/JPL; Park et al. 2021). Kernels are downloaded separately and are redistributed unmodified per the NAIF rules.
- **CALCEPH 5.0.1 (desktop runtimes) and CALCEPH 4.0.5 (Android and iOS runtimes)** (Copyright CNRS, Observatoire de Paris, Observatoire de la Côte d'Azur), used under the CeCILL-B license. Prebuilt CALCEPH runtime libraries are bundled unmodified; license text in [`LICENSES/CeCILL-B.txt`](LICENSES/CeCILL-B.txt); provided without warranty (CeCILL-B Articles 8 and 9); source code at https://calceph.imcce.fr/.
- **Stephen L. Moshier**: plan404 and Astronomical Almanac 5.6 analytical theories (Moshier engine). MIT License by permission of the author (12 October 2026; [record](https://github.com/jayeshmepani/jpl-ephemeris/blob/main/docs/permissions/MOSHIER_PERMISSION.md)). Portions derived from the work of Stephen L. Moshier, incorporated herein by permission of the author.
- **ELP 2000-82B** by M. Chapront-Touzé and J. Chapront (CDS VI/79), evaluated by JME's own code generated from the unmodified CDS files.
- **VSOP87** by P. Bretagnon and G. Francou (CDS VI/81); C code from Greg A. Miller's VSOP87-Multilang (public domain dedication).
- **Jean Meeus**, *Astronomical Algorithms* (formulas cited); **F. Espenak and J. Meeus** (NASA) ΔT polynomials; **ERFA** (BSD 3-Clause, NumFOCUS Foundation) IAU 2000B nutation; **Yale Bright Star Catalogue** (Hoffleit and Warren).

Full credits, terms, and required notice texts: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

**Package license: `MIT AND CeCILL-B`.**

- The original code in this repository (the Dart/Flutter FFI plugin, tests and build scripts) is licensed under the [MIT License](LICENSE), Copyright (c) 2026 Jayesh Mepani (Jayesh Patel). The `LICENSE` file contains only the MIT text for that code.
- The bundled prebuilt CALCEPH 5.0.1 (desktop runtimes) and CALCEPH 4.0.5 (Android and iOS runtimes) runtime libraries are licensed under CeCILL-B; the full text is in [`LICENSES/CeCILL-B.txt`](LICENSES/CeCILL-B.txt).
- The bundled JME runtime libraries contain the Moshier material (plan404, AA 5.6), which is distributed under the MIT License by permission of Stephen L. Moshier, 12 October 2026 ([permission record](https://github.com/jayeshmepani/jpl-ephemeris/blob/main/docs/permissions/MOSHIER_PERMISSION.md)). Portions derived from the work of Stephen L. Moshier, incorporated herein by permission of the author.

Third-party components keep their own terms; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
