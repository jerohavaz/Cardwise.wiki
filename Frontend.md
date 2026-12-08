# Frontend

Cardwise targets Android and iOS using Kotlin Multiplatform and Compose Multiplatform. Shared UI and application logic reduce duplicated implementation; camera, OCR, native inference, and secure storage require platform integration.

## Current structure

```text
app/frontend/
├── androidApp/             # Android application entry point
├── iosApp/                 # iOS application and Xcode project
├── shared/
│   └── src/
│       ├── commonMain/     # Shared Compose UI and design system
│       ├── androidMain/    # Android-specific code
│       ├── androidDeviceTest/ # Android tests on emulator/device
│       ├── iosMain/        # iOS-specific code
│       └── commonTest/     # Shared tests
├── gradle/
└── build.gradle.kts
```

The main app contains reusable Cardwise theme, typography, shapes, icons, navigation bar, cards, buttons, inputs, sheets, and price components. It uses Material 3 and includes Vico for charting. The `cardwise.api` package contains the REST client and secure token storage ([ADR-0008](ADR-0008-http-client), [ADR-0009](ADR-0009-secure-token-storage)); no screen uses it yet. The root `App.kt` still displays the starter screen; complete feature navigation, authenticated screens, and scanner integration are planned. The main repo also contains a manually triggered iOS build workflow producing an unsigned IPA; signing and device installation are separate concerns.

## Application design (planned)

```mermaid
flowchart LR
    UI[Compose screens and design system] --> STATE[Feature state and actions]
    STATE --> CLIENT[Shared REST client]
    CLIENT --> API[Cardwise backend]
    STATE --> SESSION[Session manager]
    SESSION --> SECURE[Platform secure storage]
    STATE --> SCAN[Recognition interface]
    SCAN --> NATIVE[Native camera / OCR / ONNX]
```

Organize code by feature (authentication, Pokédex, collection, trading, friends, profile) as functionality grows. Keep presentation and state transitions separate from network and native integrations, but avoid mandatory repository layers for trivial calls. The main app has lifecycle/ViewModel Compose dependencies; the HTTP client is Ktor ([ADR-0008](ADR-0008-http-client)); a final navigation library and dependency-injection approach have not been established.

## Navigation and sessions

An authentication gate should lead to email sign-in, code verification, and username onboarding when needed. After onboarding, use the existing five-tab navigation and shared theme. See [UI Features](UI-Features) for user journeys.

- Use the backend's versioned REST/JSON contract, with typed request/response models derived from or checked against OpenAPI.
- Keep access tokens short-lived and store refresh credentials in platform-backed secure storage (Android Keystore-backed storage / iOS Keychain). Do not log either token.
- Coordinate refresh requests so concurrent API failures do not rotate the same token repeatedly. Persist newly rotated credentials and return to sign-in when refresh fails irrecoverably.
- Let the backend determine resource authorization; the UI only reflects permitted actions. Show loading, empty, failure, and retry states.

## Local card recognition

There are two existing implementations: a Python reference pipeline and a separate native-camera Kotlin Multiplatform prototype. They share the visual encoder concept but do **not** implement identical ranking pipelines.

### Offline training and export

The Python tooling uses German TCGdex metadata, OpenCV cropping, a DINOv2-small visual encoder fine-tuned with PyTorch, and RapidOCR-assisted ranking. Recognition is retrieval-based: the model produces an embedding and the pipeline ranks candidate card IDs using artwork similarity and text/collector-number information. Reference artwork, labeled scans, and training/evaluation splits are maintained outside the production backend.

The export contains an ONNX encoder, FP16 reference embeddings, card metadata, ranking weights, preprocessing metadata, manifests, and golden tensors for parity checks. Keep these assets versioned together; the input normalization, embedding order, and card-ID mapping must match.

### Mobile scanner prototype

```mermaid
flowchart TD
    USER[User taps Scan card] --> PHOTO[Native still-image capture]
    PHOTO --> OCR[Local OCR on the same photo]
    PHOTO --> PRE[Decode and preprocess]
    PRE --> ONNX[ONNX encoder]
    ONNX --> RANK[Shared Kotlin visual and text ranking]
    OCR --> RANK
    INDEX[Bundled card index and ranking data] --> RANK
    RANK --> TOP[Up to five candidates]
    TOP --> CONFIRM[User confirms or searches manually]
    CONFIRM --> COLLECTION[Add selected card to collection via API]
```

The prototype implements the path through candidate display; confirmation, manual catalog search, and collection updates belong to the planned main-app integration. Capture is triggered by the user, not continuous frame analysis. OCR failure can fall back to visual recognition. Recognition itself does not require the backend or uploading photos.

| Integration | Android prototype | iOS prototype |
| --- | --- | --- |
| Camera | CameraX | AVFoundation (Swift bridge) |
| OCR | Bundled ML Kit text recognition | Apple Vision |
| Encoder | ONNX Runtime for Android | ONNX Runtime through Swift adapter |
| Shared logic | Kotlin preprocessing, index loading, ranking | Same shared Kotlin code |

The supplied scanner manifest describes a German index of 14,852 reference embeddings, 20,483 catalogue entries, a `1 × 3 × 224 × 224` RGB tensor, and a 384-dimensional embedding (ONNX opset 18). The visual model is bundled once and referenced by both native apps; the shared resources contain the compact FP16 index and matching metadata. The current mobile matcher ranks reference entries with a simplified OCR fusion, not the full Python catalogue/rectification pipeline.

### Evaluation and limitations

The Python reference README reports v3.1 results on 135 photos across 78 card IDs: 85.19% top-1, 88.15% top-3/top-5, and 94.81% candidate recall. Top-5 was 95.79% with reference artwork and 70.00% without. Test photos were inspected during development, so an independent evaluation requires fresh photos. The underlying result artifacts and original photos are not included in the supplied Python archive.

These are reported **Python** results, not measured mobile accuracy. The mobile README references an earlier 87.41% top-5 experiment and explicitly warns its simplified OCR/ranking is not equivalent. Neither percentage should be advertised as app accuracy. Ranking scores are not calibrated probabilities. The prototype README also states the native-camera revision has not been verified by Android/iOS builds or device scanning in its original environment.

Before integration is considered complete, validate bundle compatibility and card IDs against the backend catalog; measure top-k accuracy, latency, memory, and failures on both platforms using fresh photos; test permissions and manual fallback. The main repository does not yet include the scanner code or its assets.

## Testing

Keep shared logic tests in `commonTest` and native tests where platform APIs require them. The scanner prototype has preprocessing tests and a model-bundle validation script. Extend tests to cover session restoration/refresh, UI state, card candidate confirmation, and native camera/inference behavior. Use real-device checks on Android and iOS for camera and recognition.

See [ADR-0002](ADR-0002-mobile-framework) and [ADR-0005](ADR-0005-local-card-recognition).
