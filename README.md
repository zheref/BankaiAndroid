# BankaiAndroid

Android/JVM modules of the internal **Bankai** library, extracted for consumption by
[KroAndroid](https://github.com/zheref/KroAndroid). This repository is the source of
truth for the Bankai code that ships in the Android app.

## Modules

| Module | Coordinate | Purpose |
| --- | --- | --- |
| `BankaiCore` | `io.zheref.bankai.core:BankaiCore` | Core Kotlin/JVM utilities (string/collection helpers, parity types). |
| `BankaiUDF`  | `io.zheref.bankai.udf:BankaiUDF`   | Unidirectional-data-flow primitives. Depends on `BankaiCore`. |

Both are standalone Gradle builds (Kotlin 2.1.20, `jvmToolchain(17)`, Gradle 8.4) with
their own wrapper and `settings.gradle.kts`. `BankaiUDF` references `BankaiCore` as a
sibling composite build (`includeBuild("../BankaiCore")`).

## How it's consumed

KroAndroid vendors this repo as a **git submodule** at `bankai/` and wires the modules
in via Gradle `includeBuild`:

```kotlin
includeBuild("bankai/BankaiCore")
includeBuild("bankai/BankaiUDF")
```

To update Bankai in the app: commit here, then bump the submodule pointer in KroAndroid.

## Relationship to the Bankai monorepo

These modules originate from the polyglot `Bankai` monorepo (`Spaces/Bankai/Kotlin`).
This repo is a flattened, Android-only extraction at the Kotlin-2.1.20 / JDK-17 baseline
the app builds against; the monorepo remains the cross-platform home.
