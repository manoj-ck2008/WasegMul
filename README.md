# WasegMul

> **Point a phone camera at waste and get the right bin with zero cloud calls.**

On-device Android waste classification and live detection app built with Kotlin, Jetpack Compose, Kotlin Multiplatform (KMP), and TensorFlow Lite. It pairs two fine-tuned EfficientNet-B0 classifiers (4 categories, 30 subclasses) with live CameraX YOLO detection, using Shannon entropy to arbitrate when the models disagree.

No images, telemetry, or scan history ever leave the device. A recycling app should not need a cloud round-trip to tell you a cardboard box goes in paper.

## How It Works

```mermaid
flowchart TD
    CAM["CameraX (YUV_420_888) / Gallery"] --> PRE["ImagePreprocessor (224x224 RGB)"]
    CAM --> YPRE["YoloDetector (640x640 Letterbox)"]
    PRE --> CAT["CategoryClassifier: EfficientNet-B0 (4 classes)"]
    PRE --> SUB["SubclassClassifier: EfficientNet-B0 (30 classes)"]
    YPRE --> YOLO["YOLO11n / YOLOv8n Live Boxes"]
    YOLO -.->|"Tap bounding box to classify ROI"| PRE
    CAT --> ARB{"MLArbitrator (Shannon Entropy)"}
    SUB --> ARB
    ARB --> KB["WasteKnowledgeBase (EPA disposal rules)"]
    ARB --> ECO["EcoImpactCalculator"]
    ARB --> DB[("Room SQLite v11")]
```

## Highlights

- **Dual-Model Arbitration:** Runs category (4 classes) and subclass (30 classes) EfficientNet-B0 TFLite models in parallel over preallocated native `ByteBuffer`s to avoid GC churn, then resolves disagreements via Shannon entropy.
- **Live CameraX YOLO Detection:** Real-time bounding boxes with tap-to-classify ROI cropping, per-detection disposal cards, and temporal smoothing (600 ms hold, confidence hysteresis, shake deadband).
- **Barcode & Deep Linking:** Supports `wasegmul://barcode` cold and warm starts, EAN-13/GTIN resolution, and a local `barcode_products` Room cache (schema v11).
- **Shared KMP Core:** Platform-agnostic domain logic (`MLArbitrator`, `EcoImpactCalculator`, `PredictionCodec`, `WasteKnowledgeBase`, `WasteMapping`, `IOSBridge`) lives in `shared/`, with a SwiftUI shell under `iosApp/`.
- **Offline Storage & Export:** Room v11 with indexed history queries, user feedback correction (automatically re-deriving canonical categories), and background CSV export.

## Bundled Models

| Model | Architecture | Input | Output |
| :--- | :--- | :--- | :--- |
| **Category** | EfficientNet-B0 (fine-tuned) | `224x224x3` Float32, raw `[0, 255]` | 4 classes (`E-Waste`, `Organic`, `Recyclable`, `Trash`) |
| **Subclass** | EfficientNet-B0 (fine-tuned) | `224x224x3` Float32, raw `[0, 255]` | 30 fine-grained waste subclasses |
| **Detector** | YOLO11n / YOLOv8n fallback | `640x640x3` normalized letterbox | Bounding boxes (IoU `0.45`, conf `0.45`) |

See [docs/training-guide.md](docs/training-guide.md) and `scripts/` for the dataset prep, Kaggle training, and TFLite export pipeline.

## Build & Test

Requires JDK 21 and Android SDK 35 (`minSdk 29`).

```bash
git clone https://github.com/manoj-ck2008/WasegMul.git
cd WasegMul

# Run Android + KMP shared unit test suites
./gradlew testDebugUnitTest

# Build and install debug APK
./gradlew assembleDebug
./gradlew installDebug
```

### Release Signing & Versioning

Release builds enable R8 shrinking and fail closed without signing config in `keystore.properties` (`storeFile`, `storePassword`, `keyAlias`, `keyPassword`):

```bash
./gradlew assembleRelease
```

Keep `keystore.properties`, `*.jks`, and `*.keystore` out of Git (they are git-ignored; prefer CI secrets on shared machines). App version is sourced from `gradle.properties` (`VERSION_NAME=3.0.0`, `VERSION_CODE=4`); bump `kAppVersionString` in `iosApp/iosApp/ContentView.swift` and `IOSBridge` in the same commit when releasing.

## Docs

- [docs/architecture.md](docs/architecture.md): System architecture and Mermaid diagrams
- [docs/developer-guide.md](docs/developer-guide.md): Engineering handbook
- [docs/taxonomy.md](docs/taxonomy.md): Full 30-class taxonomy (`taxonomy.yaml`)
- [docs/FAQ.md](docs/FAQ.md), [CHANGELOG.md](CHANGELOG.md), [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md)

## License

MIT. See [LICENSE](LICENSE). Bundled Ultralytics YOLO weights and training tooling are subject to AGPL-3.0 or an Ultralytics commercial license ([ultralytics.com/license](https://www.ultralytics.com/license)).
