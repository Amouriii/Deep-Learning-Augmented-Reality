# Evidence — Interaction Models

> Agent: agent-interaction
> Format: `guidelines/research-standards.md` §3
> Status: complete — 42 claims (plus 2 derived figures)

## 1. Detection

| # | Claim | Value | Unit | Hardware | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| I-01 | YOLO11n mAP50-95 | 39.5 | mAP | COCO val | R18 Table 3 | 3 | VERIFIED |
| I-02 | YOLO11n params / FLOPs | 2.6 / 6.5 | M / GFLOPs | — | R18 Table 3 | 3 | VERIFIED |
| I-03 | YOLO11n CPU ONNX latency | 56.1 | ms | CPU | R18 Table 3 | 3 | VERIFIED |
| I-04 | YOLO11n T4 TensorRT latency | 1.5 | ms | T4 GPU | R18 Table 3 | 3 | VERIFIED |
| I-05 | YOLOv8n mAP / CPU latency | 37.3 / 80.4 | mAP / ms | CPU | R18 Table 3 | 3 | VERIFIED |
| I-06 | YOLOv8n T4 latency | 0.99 | ms | T4 | R18 Table 3 | 3 | VERIFIED |

## 2. Segmentation

| # | Claim | Value | Unit | Hardware | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| I-07 | MobileSAM params | 10.1 | M | — | R69 | 2 | VERIFIED |
| I-08 | MobileSAM latency | ~12 | ms | GPU | R69 | 2 | VERIFIED |
| I-09 | MobileSAM decoder latency | 4.149 | ms | Snapdragon 8 Gen 3 NPU | R70 | 2 | VERIFIED |
| I-10 | MobileSAM decoder latency (newest listed) | 2.066 | ms | Snapdragon 8 Elite Extreme Gen 6 NPU | R70 | 2 | VERIFIED |
| I-11 | MobileSAM decoder params / float size | 6.16 / 23.7 | M / MB | — | R70 | 2 | VERIFIED |
| I-12 | MobileSAM encoder params / float size | 6.95 / 26.6 | M / MB | — | R70 | 2 | VERIFIED |
| I-13 | MobileSAM CPU / Jetson Nano latency | 424 / 1328 | ms | CPU / Jetson Nano | R15 Table | 2 | VERIFIED |
| I-14 | EdgeSAM params / FLOPs | 9.58 / 44.02 | M / GFLOPs | — | R15 | 2 | VERIFIED |
| I-15 | SAM-H params | 641.09 | M | — | R15 | 2 | VERIFIED |
| I-16 | SAM 2 hiera-tiny params / FPS | 38.9 / 91.2 | M / FPS | A100 | R16 repo Table | 2 | VERIFIED |
| I-17 | EdgeTAM FPS on phone | 16 | FPS | iPhone 15 Pro Max, unquantised | R17 | 2 | VERIFIED |
| I-18 | EdgeTAM speedup vs SAM 2 | 22× | ratio | iPhone 15 Pro Max | R17 | 2 | VERIFIED |

## 3. Hand / body / gaze / objects

| # | Claim | Value | Unit | Hardware | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| I-19 | HOT3D duration / frames | 833 / 1.5 | min / M frames | Aria + Quest 3 | R27 | 1 | VERIFIED |
| I-20 | HOT3D subjects / objects | 19 / 33 | count | — | R27 | 1 | VERIFIED |
| I-21 | Objectron scale | 15 K clips, 4 M images, 9 categories, 10 countries | — | — | R28 | 1 | VERIFIED |
| I-22 | Ego-Exo4D scale | 1,286 h, 740 participants, 13 cities | — | — | R29 | 1 | VERIFIED |
| I-23 | Vision Pro sensor set | 6 world cameras, 4 eye cameras, LiDAR, 4 IMUs | count | — | R33 | 1 | VERIFIED |
| I-24 | Shipping hand-pose error | — | mm | Quest 3 / Vision Pro | none found | — | UNVERIFIED |
| I-25 | Shipping gaze angular error | — | ° | Vision Pro | none found | — | UNVERIFIED |

## 4. Lighting

| # | Claim | Value | Unit | Hardware | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| I-26 | EnvMapNet FID / angular error | 52.7 / 34.3 ± 18.5 | FID / ° | — | R49 Table 1 | 1 | VERIFIED |
| I-27 | EnvMapNet directional error reduction | >50 | % | — | R49 (abstract) | 1 | VERIFIED |
| I-28 | Lighthouse PSNR / angular error | 17.29 / 4.71 | dB / ° | — | R48 Table | 1 | VERIFIED |
| I-29 | Garon et al. latency | <20 | ms | laptop mobile GPU | R50 (abstract) | 1 | VERIFIED |
| I-30 | CleAR FID full / selected regions | 86.3 / 44.31 | FID | mobile AR target | R51 Fig. 12 | 2 | VERIFIED |

## 5. VLMs

| # | Claim | Value | Unit | Hardware | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| I-31 | MobileVLM throughput, phone CPU | 21.5 | tok/s | Snapdragon 888 CPU | R19 | 2 | VERIFIED |
| I-32 | MobileVLM throughput, Orin | 65.3 | tok/s | Jetson Orin GPU | R19 | 2 | VERIFIED |
| I-33 | MobileVLM V2 1.7 B (4-bit) | 51.63 tok/s, 4.96 s total | tok/s, s | Jetson Orin | R20 Table 5 | 2 | VERIFIED |
| I-34 | MobileVLM V2 3 B (4-bit) | 30.80 tok/s, 8.38 s total | tok/s, s | Jetson Orin | R20 Table 5 | 2 | VERIFIED |
| I-35 | Qwen2-VL-2B size | 2 | B params | — | R21 | 2 | VERIFIED |
| I-36 | Gemini Nano image-to-text | 510 prefill + 0.8 s image encode, 11 decode | tok/s, s | Pixel 9 Pro | R22 | 1 | VERIFIED |
| I-37 | LLaVA-OneVision-Qwen2-0.5 B endurance | 18.8 | h | Nanomind, 2,000 mAh | R23 | 2 | VERIFIED |
| I-38 | Nanomind energy reduction | 42.3 | % | prototype | R23 | 2 | VERIFIED |
| I-39 | Vision encoder NPU latency range | 14.3–103.5 | ms | SM8750, 336×336, INT8 | R24 Table 5 | 2 | VERIFIED |
| I-40 | CPU vs NPU encoder speedup | 20–45× | ratio | SM8750 | R24 | 2 | VERIFIED |
| I-41 | GPU vs NPU encoder penalty | CPU 20–45× slower; GPU 1.7–6.9× slower | ratio | SM8750 | R24 | 2 | VERIFIED |
| I-42 | FastVLM-0.5B INT8 fidelity loss | 0.4 CIDEr, 0.3% VQAv2 | points | NPU INT8 vs CPU FP16 | R24 | 2 | VERIFIED |

## 6. Derived figures (not measured — flagged in prose)

| # | Derivation | Inputs |
|---|---|---|
| D-01 | 40-token answer ≈ 4.4 s | 0.8 s encode + 40/11 tok/s [R22] |
| D-02 | Occlusion halo visibility | qualitative, no measurement |

## 7. Gaps

- Hand/eye tracking accuracy on shipping headsets is unpublished (I-24, I-25).
- No AR-specific gesture false-accept benchmark found.
- VLM throughput on headset NPUs is unpublished; phone and Orin numbers are the available proxies.
- No public measurement of segmentation mask boundary error in AR compositing.
