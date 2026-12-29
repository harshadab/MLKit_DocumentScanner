# ML Kit Document Scanner

An Android application demonstrating document scanning capabilities using **Google Play Services ML Kit Document Scanner API** built with **Jetpack Compose** and **Material 3**.

---

## 📱 Features

- **Google ML Kit Integration**: Utilizes Google Play Services ML Kit Document Scanner for high-quality document digitizing.
- **Full Scanner Mode**: Captures documents with automatic border detection, cropping, rotation, and filter adjustments.
- **Gallery Import**: Allows importing existing document images from the device gallery.
- **Multi-page Support**: Configured to scan up to 5 pages in a single scanning session.
- **PDF & JPEG Output**: Exports scanned documents as high-quality JPEG images and as a compiled PDF saved directly to local storage (`scan.pdf`).
- **Modern Jetpack Compose UI**: Declarative UI built with Material 3 components and edge-to-edge layout support.
- **Asynchronous Image Rendering**: Displays scanned page thumbnails using **Coil 3**.

---

## 🛠️ Tech Stack & Dependencies

- **Language**: [Kotlin](https://kotlinlang.org/)
- **UI Framework**: [Jetpack Compose](https://developer.android.com/jetpack/compose) with Material 3
- **Document Scanner**: Google Play Services ML Kit (`com.google.android.gms:play-services-mlkit-document-scanner`)
- **Image Loading**: [Coil 3](https://coil-kt.github.io/coil/) (`io.coil-kt.coil3:coil-compose`)
- **Architecture/Components**:
  - `ComponentActivity`
  - `rememberLauncherForActivityResult` with `ActivityResultContracts.StartIntentSenderForResult`
  - Kotlin Coroutines & I/O Streams for file saving

---

## 📋 Requirements

- **Android Studio**: Ladybug / ME / Jellyfish or newer recommended
- **Minimum SDK**: 24 (Android 7.0 Nougat)
- **Target SDK**: 37
- **Google Play Services**: Required on the test device or emulator for ML Kit Document Scanner module availability.

---

## 📂 Project Structure

```text
MLKit_DocumentScanner/
├── app/
│   ├── src/main/java/com/example/mlkit_documentscanner/
│   │   ├── MainActivity.kt          # Main Activity containing ML Kit Document Scanner logic & Compose UI
│   │   └── ui/theme/                # Material 3 Color, Type, and Theme definitions
│   └── build.gradle.kts             # App-level build configuration
├── gradle/
│   └── libs.versions.toml           # Version Catalog defining dependencies and plugin versions
└── README.md                        # Project documentation
```

---

## 🚀 How It Works

1. **Scanner Initialization**:
   `GmsDocumentScannerOptions` is configured with `SCANNER_MODE_FULL`, allowing gallery imports, setting a 5-page limit, and requesting both JPEG and PDF result formats:
   ```kotlin
   val options = GmsDocumentScannerOptions.Builder()
       .setScannerMode(SCANNER_MODE_FULL)
       .setGalleryImportAllowed(true)
       .setPageLimit(5)
       .setResultFormats(RESULT_FORMAT_JPEG, RESULT_FORMAT_PDF)
       .build()

   val scanner = GmsDocumentScanning.getClient(options)
   ```

2. **Scanner Launch**:
   Clicking the **Scan PDF** button requests an IntentSender from `scanner.getStartScanIntent(activity)` and launches the activity result picker via `rememberLauncherForActivityResult`.

3. **Processing Results**:
   - Extracted JPEG page URIs are updated in Compose state and displayed using Coil (`AsyncImage`).
   - The PDF document URI is copied to the app's internal storage as `scan.pdf`.

---

## ⚡ Getting Started

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/MLKit_DocumentScanner.git
   cd MLKit_DocumentScanner
   ```

2. **Open in Android Studio**:
   - Open Android Studio and choose **Open an Existing Project**.
   - Select the `MLKit_DocumentScanner` directory.

3. **Build & Run**:
   - Connect a physical Android device or launch an emulator with Google Play Services.
   - Run the app by clicking **Run 'app'** (`Shift + F10` / `Ctrl + R`).

---

## 📄 License

This project is open source and available under the standard MIT License or project guidelines.
