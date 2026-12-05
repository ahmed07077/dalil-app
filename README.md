# dalil-app — رفيق (Rafiq)

Source code and release builds for the Android app **رفيق** (Rafiq), package `com.alawadi.dililmisr`.

رفيق تطبيق مصري بيجمع أرقام خدمة العملاء والطوارئ والمواصلات والأدوية والأعشاب في مكان واحد، وشغال أوفلاين في الأساس.

## What is in every release

- `Ahmed-<version>.apk` — the signed release build, same signing key for every version.
- `Ahmed-source-<version>.zip` — the complete source tree of that exact version.
- `guide-<version>.pdf` — the user guide for that version.

## Build

Needs Android SDK build-tools 35 and JDK 17. The script used for each release is inside the source zip (`build*.sh`): aapt2 for resources, javac, d8, zipalign, apksigner.

## Data and sources

Every number, price and timetable comes from a named source: the official ENR timetable for trains, the Ministry of Health medicines dataset, NCCIH for herbs, KingOfSat for satellite channels, and the published Egyptian emergency numbers. Data files live in `assets/`.

## Privacy

Nothing leaves the phone: `allowBackup=false`, no cloud backup, no device transfer, no analytics.

© شركة العوضي جروب للاستيراد والتصدير — جميع الحقوق محفوظة.
