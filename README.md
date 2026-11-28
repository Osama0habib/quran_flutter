# 📖 Quran Flutter

A federated Flutter plugin that brings a native Quran engine to Flutter: surahs, mushaf pages, recitation audio and bookmarks.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white) ![iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=apple&logoColor=white)

> 🚧 Work in progress.

## ✨ Features

- List of all surahs
- Mushaf page rendering data
- Recitation audio playback through a native audio controller
- Bookmarks stored natively
- Example app with surah list, page and bookmarks screens

## 🧰 Tech Stack

| Area | Used |
|---|---|
| Plugin type | Federated plugin (platform interface + Android + iOS) |
| Android | Kotlin (QuranNativeService, AudioController, BookmarkStore) |
| Example app | Provider-based state |

## 🗂️ Project Structure

```
packages/
├── quran_bridge/                     # Public Dart API (QuranBridge)
├── quran_bridge_platform_interface/  # Platform interface
├── quran_bridge_android/             # Kotlin implementation
└── quran_bridge_ios/                 # iOS implementation
example/                              # Demo app
```

## 🚀 Getting Started

```bash
git clone https://github.com/Osama0habib/quran_flutter.git
cd quran_flutter/example
flutter pub get
flutter run
```

## 🧩 Usage

```dart
final surahs = await QuranBridge.getSurahs();
final page = await QuranBridge.getPage(1);
```

## 👨‍💻 Author

**Osama Habib**, Flutter & mobile developer

[![GitHub](https://img.shields.io/badge/GitHub-Osama0habib-181717?style=flat&logo=github)](https://github.com/Osama0habib)
