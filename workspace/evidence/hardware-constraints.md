# Evidence — Hardware Constraints

> Agent: agent-systems
> Format: `guidelines/research-standards.md` §3
> Status: complete — 39 claims

## 1. Latency requirements and measurements

| # | Claim | Value | Unit | Hardware | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| H-01 | Motion-to-photon requirement | <20 | ms | — | R35 §6.2.4.1 | 1 | VERIFIED |
| H-02 | Render-to-photon limit | <50 | ms | — | R35 §6.2.4.1 | 1 | VERIFIED |
| H-03 | Vision Pro photon-to-photon (vendor) | 12 | ms | Vision Pro | R33 | 1 (vendor) | VERIFIED (claim) |
| H-04 | Vision Pro photon-to-photon (independent) | ~11 | ms | Vision Pro | R34 | 3 | VERIFIED |
| H-05 | Quest 3 / Quest Pro / Vive XR Elite PTP | 35–40 | ms | those headsets | R34 | 3 | VERIFIED |
| H-06 | Mainstream MR headset PTP range | 30–60 | ms | survey | R68 | 3 | VERIFIED |
| H-07 | Consumer VR MTP, sudden movement | 21–42 raw; 2–13 post-prediction | ms | Vive/Rift/Index | R66 | 1 | VERIFIED |
| H-08 | Meta passthrough camera capture latency | 20–40 | ms | Quest (Spatial SDK) | R36 | 1 (vendor) | VERIFIED (claim) |
| H-09 | Meta passthrough stream cost | 1–2% GPU, ~45 MB, 60 Hz, 1728×1728 | — | Quest | R36 | 1 | VERIFIED |
| H-10 | Recommended MTP for comfort | <20 (responsive <50) | ms | — | R67 | 2 | VERIFIED |

## 2. Quantisation

| # | Claim | Value | Unit | Hardware | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| H-11 | ResNet50 FP32 → PTQ INT8 accuracy | 76.7 → 76.4 | top-1 % | — | R42 Table 1 | 3 | VERIFIED |
| H-12 | ResNet50 FP32 → PTQ INT8 latency | 184.01 → 48.73 | ms | Galaxy S21, 1-thread CPU | R42 Table 1 | 3 | VERIFIED |
| H-13 | MobileNetV2 FP32 → PTQ INT8 | 72.8 → 72.4 | top-1 % | — | R42 | 3 | VERIFIED |
| H-14 | MobileNetV2 latency | 16.74 → 6.85 | ms | Galaxy S21 CPU | R42 | 3 | VERIFIED |
| H-15 | MobileNetV3-L PTQ INT8 collapse | 75.1 → 34.5 | top-1 % | — | R42 | 3 | VERIFIED |
| H-16 | MobileNetV3-L QAT INT8 recovery | 74.4 | top-1 % | — | R42 | 3 | VERIFIED |
| H-17 | MobileNetV3-L latency FP32/QAT | 13.32 / 6.85 | ms | Galaxy S21 CPU | R42 | 3 | VERIFIED |
| H-18 | EfficientNet-B0 FP32 → INT8 accuracy | 72.86 → 72.81 | top-1 % | — | R46 | 2 | VERIFIED |
| H-19 | EfficientNet-B0 size / latency | 20.43 → 6.00 MB; 9.81 → 6.65 ms | MB, ms | CPU LiteRT | R46 | 2 | VERIFIED |
| H-20 | Uniform 4-bit / 3-bit collapse | 23.03 / 0.30 | top-1 % | simulated | R46 | 2 | VERIFIED |
| H-21 | Mixed-precision recovery | 68.98 at ~3.56 effective bits | top-1 % | simulated | R46 | 2 | VERIFIED |
| H-22 | Jacob et al. ResNet50 INT8 | 76.4 → 74.9 | top-1 % | — | R43 Table 4.1 | 1 | VERIFIED |
| H-23 | FAQ 4-bit ResNet50 | 76.15 → 76.25 | top-1 % | simulated | R44 Table | 2 | VERIFIED |
| H-24 | HAWQ-V3 ResNet50 INT8 / mixed | 77.58 / 76.73 | top-1 % | T4 | R45 | 2 | VERIFIED |
| H-25 | HAWQ-V3 mixed-precision latency | −23 | % | T4 | R45 | 2 | VERIFIED |

## 3. Pruning / NAS

| # | Claim | Value | Unit | Hardware | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| H-26 | Structured-pruned ResNet50 | 75.7 top-1, 2.2× speedup | % / ratio | single-sample | R47 App. I.1 | 2 | VERIFIED |
| H-27 | H4H-NAS energy reduction, 4 CUs vs NPU-only | 19.11 avg (41.72 max) | % | modeled | R61 | 2 | VERIFIED |

## 4. Hardware

| # | Claim | Value | Unit | Source | Tier | Status |
|---|---|---|---|---|---|---|
| H-28 | Vision Pro compute | M2 + R1, 16 GB unified, 256 GB/s | — | R33 | 1 | VERIFIED |
| H-29 | Vision Pro display | 23 M pixels, micro-OLED, 90/96/100 Hz | — | R33 | 1 | VERIFIED |
| H-30 | Quest 3 | XR2 Gen 2, 2064×2208/eye, 25 PPD, 8 GB, 110°×96°, ~2 h | — | R37 | 1 | VERIFIED |
| H-31 | XR2 Gen 2 platform | 3.1K×3.1K @90 Hz/eye, 10 cameras, 12 MP@90 Bayer ×2 IFE | — | R38 | 1 | VERIFIED |
| H-32 | AR1 Gen 1 | 4× 1.9 GHz, 1280×1280 @60 Hz binocular, 6 MP@30 encode | — | R39 | 1 | VERIFIED |
| H-33 | AR2 Gen 1 power reduction | 50 | % | R40 | 1 | VERIFIED |
| H-34 | XREAL One Pro | 3 ms M2P (vendor), 1080p/eye, 57° FOV, 120 Hz, 87 g, no battery | — | R41 | 4 (vendor) | VERIFIED (claim) |

## 5. Split inference / power

| # | Claim | Value | Unit | Hardware | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| H-35 | Split computing latency / energy reduction | 73.37–99.39% / 39.97–94.67% | % | mobile devices | R57 (abstract) | 1 | VERIFIED |
| H-36 | RL offloading energy / latency | 30% of baseline energy, <80 ms | % / ms | edge setup | R58 | 1 | VERIFIED |
| H-37 | Optimal split point depends on | hardware, radio, bandwidth, cloud load | — | — | R56 | 1 | VERIFIED |
| H-38 | Phone SoC decode power | <5 W (1.5 B), ~4.3 W (3 B) | W | OnePlus 12 | R71 | 2 | VERIFIED |
| H-39 | NPU stereo PTQ latency reduction | ~33 | % | NPU, 960×540 | R59 | 2 | VERIFIED |

## 6. Cross-section contradiction register

| # | Contradiction | Resolution |
|---|---|---|
| X-01 | DROID-SLAM needs 20 GB VRAM [R13]; Vision Pro has 16 GB unified [R33] | Reported as a deployment blocker, not averaged away |
| X-02 | XREAL claims 3 ms M2P [R41] while 3GPP targets <20 ms [R35] | Different quantities (3-DoF display anchoring vs. full 6-DoF AR); not ranked |
| X-03 | Meta capture alone is 20–40 ms [R36], exceeding the 20 ms MTP target [R35] | Explained by prediction + late reprojection; not a measurement error |

## 7. Gaps

- No sustained power or thermal-throttling data for any shipping headset (`B-005`).
- No per-stage latency breakdown published by any vendor.
- No mobile latency for FoundationPose or top BOP entries.
