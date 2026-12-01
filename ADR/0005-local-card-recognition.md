# ADR-0005: On-Device Card Recognition

## Status

Accepted. Reference pipeline and mobile prototype exist; main-app integration and independent evaluation remain pending.

## Context

Card scanning is a primary collection feature. Different printings can share artwork, photos vary in quality, and not every card has reference artwork. Users must be able to correct a match. Recognition should avoid uploading camera photos and should not require an inference server.

## Alternatives

- **Cloud inference:** centralized model updates and larger runtime budgets, but adds network latency, infrastructure cost, and photo privacy concerns.
- **Local classifier with automatic top-1 selection:** simple user flow, but risks incorrect collection entries and requires handling new card classes.
- **Local retrieval plus OCR and user confirmation:** supports similar artwork and text-based disambiguation; requires a bundled index and native integration.

## Decision

Use a custom fine-tuned DINOv2 visual encoder, exported to ONNX, and a local embedding index. The Python reference uses PyTorch, OpenCV, RapidOCR, and TCGdex metadata. The mobile prototype uses ONNX Runtime, CameraX/ML Kit on Android, AVFoundation/Vision on iOS, and shared Kotlin ranking. Trigger recognition on a captured still image, offer up to five candidates, and require confirmation or manual search before adding cards.

## Consequences

Inference can work offline, without sending photos to a server. Catalog updates and collection changes still require the API. Bundled assets increase app size and memory requirements; model, metadata, index, and preprocessing versions must stay compatible. The current mobile ranking is simpler than the Python reference, so reported Python accuracy cannot be transferred to the mobile app. Validate fresh photos and real-device latency/memory before claiming performance. The [Frontend](../Frontend.md) page records the available evaluation evidence.
