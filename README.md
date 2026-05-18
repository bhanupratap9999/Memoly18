# 🧠 Memoly (Memoly Dock)

[![Android](https://img.shields.io/badge/Platform-Android%208.0%20(API%2026)%20-%2016.0%20(API%2036)-green.svg?style=for-the-badge&logo=android)](https://developer.android.com/)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-purple.svg?style=for-the-badge&logo=kotlin)](https://kotlinlang.org/)
[![Compose](https://img.shields.io/badge/UI-Jetpack%20Compose%20Material3-orange.svg?style=for-the-badge&logo=jetpackcompose)](https://developer.android.com/jetpack/compose)
[![ML Kit](https://img.shields.io/badge/OCR-Google%20ML%20Kit-blue.svg?style=for-the-badge&logo=google)](https://developers.google.com/ml-kit)
[![Room](https://img.shields.io/badge/Database-Room%20SQLite-red.svg?style=for-the-badge&logo=sqlite)](https://developer.android.com/training/data-storage/room)

Memoly is a privacy-first, context-aware memory assistant and search utility for Android. It seamlessly captures screenshots, selected text, shared attachments, and links, automatically extracting content using on-device OCR. By running fully offline, it turns your device's visual and textual history into a secure, searchable, and actionable personal knowledge base.

---

## ✨ Features

### 📸 Smart Screenshot Observer & On-Device OCR
*   **Media Content Observer**: Monitors `MediaStore` for newly captured screenshots.
*   **Baseline Timestamp Check**: Uses installation-based timestamp filters to ensure old photos are ignored, preventing gallery bloating.
*   **Privacy-First OCR**: Utilizes **Google ML Kit Text Recognition** to extract, index, and cache text on-device. Your screenshot contents are fully searchable offline!
*   **Visual Indexing**: Stores rich visual previews mapped directly to searchable metadata.

### ⚡ Seamless Quick Capture Entrypoints
*   **Universal Text Action (`PROCESS_TEXT`)**: Adds a custom "Save to Memoly" item directly to the native Android text-selection popup menu inside any app.
*   **Catch-All Android Share Sheet (`ACTION_SEND`)**: Accepts single or multiple images, HTML, URLs, documents, files, and text with custom fallbacks to capture snippets instantly.
*   **Quick Settings Tile**: Adds a system notification pulldown tile to trigger rapid textual note overlay capture.
*   **Accessibility Service integration**: Configured for gestural captures, allowing background quick-action triggers.

### 📅 Advanced Natural Language Reminders
*   **NLP Parser**: Intuitively parses typed statements (e.g. *"Review slides tomorrow at 10 AM"*) to deduce scheduled calendar reminders.
*   **WorkManager & AlarmManager**: Employs robust background workers and broadcast receivers (`ReminderWorker`, `BootReceiver`) to ensure reminders trigger even after a device reboot.

---

## 🛠️ Technology Stack

*   **Core Language**: Kotlin 1.9+ (Modern Kotlin features, Coroutines, Flow API)
*   **UI System**: Jetpack Compose (Material Design 3, dynamic theme wrappers, extended icons)
*   **Database**: Room Database (SQLite abstraction with multi-version schema migration support)
*   **OCR Engine**: Google ML Kit (Text Recognition Latin module, Play Services Coroutines integration)
*   **Background Jobs**: Android WorkManager & Broadcast Receivers
*   **Image Loading**: Coil Compose (asynchronous, lifecycle-aware image loading)
*   **Build System**: Gradle (Kotlin DSL, Version Catalogs (`libs.versions.toml`), KSP annotation processing)
*   **Developer Deployment**: Custom PowerShell ADB automation suite (`launch-wireless.ps1`)

---

## 📋 Architectural Overview

Memoly follows Modern Android Development (MAD) practices and clean architectural guidelines:

```mermaid
flowchart TD
    %% Define styles
    classDef default fill:#1A1B26,stroke:#7AA2F7,stroke-width:1.5px,color:#C0CAF5;
    classDef service fill:#24283C,stroke:#BB9AF7,stroke-width:2px,color:#C0CAF5;
    classDef data fill:#1F2335,stroke:#414868,stroke-width:1.5px,color:#9ECE6A;
    classDef ui fill:#24283C,stroke:#FF9E64,stroke-width:2px,color:#C0CAF5;

    %% Elements
    A["System MediaStore"] -->|"New Image Added"| B["ScreenshotObserverService"]:::service
    B -->|"Filter & Check Baseline"| C["OCRManager (ML Kit)"]:::service
    C -->|"On-Device Text Extraction"| D["Room Database (SQLite)"]:::data
    
    E["Android OS / External Apps"] -->|"Share Sheet / Text Selection / QS Tile"| F["QuickCapture / Share Activities"]:::service
    F --> D
    
    D -->|"Kotlin Flow Updates"| G["Repository & ViewModels"]:::ui
    G -->|"Stateflow"| H["Timeline / Detail Screens (Compose)"]:::ui
```

*   **UI Layer**: Jetpack Compose screens (`TimelineScreen`, `EditorScreen`, `DetailScreen`) bind to architectural ViewModels that handle clean state mutation.
*   **Domain Layer**: Use cases and utilities like `ReminderParser` handle standard business rules.
*   **Data Layer**: `MemoryRepository` acts as the single source of truth, synchronizing operations between `AppPreferences` (JetStore DataStore) and the offline `MemolyDatabase` (Room).

---

## 🚀 Setup & Local Deployment

### 1. Import to Android Studio
1. Clone the repository to your local system:
   ```bash
   git clone https://github.com/your-username/memoly.git
   ```
2. Open **Android Studio** (Koala or later recommended).
3. Select **File > Open** and choose the root folder of this project.
4. Allow Gradle to sync dependencies automatically.

---

### 2. Fast Wireless Build & ADB Deployment (`launch-wireless.ps1`)

For developers on Windows, Memoly includes a highly advanced automated PowerShell deployment script. It handles smart differential compilation, wireless device connectivity, and single-click execution.

#### 💡 Script Features:
*   **Smart Differential Builds**: Analyzes your code modification times (`app/src/main/java` and `app/src/main/res`) against the compiled APK timestamp. It skips gradle builds entirely if no files have changed, saving valuable compilation time!
*   **Auto-Locates Android SDK**: Checks environment variables (`ANDROID_HOME`, `ANDROID_SDK_ROOT`), local configurations (`local.properties`), and default directory pathways.
*   **Interactive Target Selection**: Automatically detects and lists:
    1. Active wired or USB-connected devices.
    2. Active network devices via **mDNS Wireless Debugging**.
    3. Installed local emulators (AVDs).
*   **Automated Wireless Pairing**: Supports secure TLS ADB pairing and connections directly within the terminal prompt.
*   **Automatic Signature Correction**: If an incompatible version is installed, it handles uninstallation and cleans installation cache before deploying the new Debug APK.

#### How to run:
1. Ensure your target Android device has **USB Debugging** (or **Wireless Debugging**) enabled in Developer Options.
2. Open PowerShell in the root directory.
3. Run the script:
   ```powershell
   # Interactive mode (Build, select device/emulator, install and run)
   .\launch-wireless.ps1
   
   # List available deployment targets without building
   .\launch-wireless.ps1 -ListTargets
   
   # Deploy directly to a specific target
   .\launch-wireless.ps1 -Target "connected:emulator-5554"
   ```

---

## 🔑 Permissions & Security

Memoly is designed with a **privacy-first approach** and functions entirely offline without a centralized server. To enable its advanced background utilities, configure the following system-level settings on first launch:

1.  **Media Access / Photos**: Used by `ScreenshotObserverService` to scan for native screenshots in `Pictures/Screenshots`.
2.  **Accessibility Permission**: Allows gestural shortcuts and rapid captures to launch the transparent overlay.
3.  **POST_NOTIFICATIONS**: Required for calendar reminders and background service indicators on Android 13+.
4.  **Quick Settings Tile**: Long-press on your system quick-toggles, click edit, and drag the **Memoly Quick Capture** tile to your active board.

---

## 📁 Repository Structure

```
Memoly-main/
├── app/                        # Android application module
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/memoly/dock/
│   │   │   │   ├── data/       # Entities, DAOs, Room DB, Repository
│   │   │   │   ├── domain/     # ContentType, Reminder/NLP Utilities
│   │   │   │   ├── receivers/  # Boot & Reminder Broadcast Receivers
│   │   │   │   ├── services/   # Accessibility Service, OCR, Screenshot Observer, QS Tile
│   │   │   │   ├── settings/   # AppPreferences (Jetpack DataStore)
│   │   │   │   └── ui/         # Jetpack Compose Screens, ViewModels, Theme tokens
│   │   │   │   └── workers/    # Reminder background WorkManager tasks
│   │   │   └── AndroidManifest.xml
│   ├── build.gradle.kts        # App Gradle configuration
│   └── proguard-rules.pro      # Code shrinking / R8 optimization rules
├── gradle/                     # Gradle wrapper and global version catalogs
│   └── libs.versions.toml      # Dependency declaration catalog
├── build.gradle.kts            # Root Gradle configuration
├── settings.gradle.kts         # Root Project configuration settings
├── launch-wireless.ps1         # Windows PowerShell automated ADB deployment script
└── .gitignore                  # Optimized Git ignore patterns
```

---

## 📄 License

This project is licensed under the Apache License 2.0. Feel free to fork, adapt, and build upon this application.

---

*Memoly - Capture everything. Recall instantly. Safe on-device.*
