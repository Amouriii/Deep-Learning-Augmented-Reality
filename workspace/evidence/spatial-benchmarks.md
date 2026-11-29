# Evidence — Spatial Benchmarks

> Agent: agent-spatial
> Format: `guidelines/research-standards.md` §3
> Status: complete — 36 claims

## 1. Visual-inertial tracking

| # | Claim | Value | Unit | Hardware | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| S-01 | ORB-SLAM3 stereo-inertial average accuracy, EuRoC | 3.5 | cm | drone sequences | R11 (abstract) | 1 | VERIFIED |
| S-02 | ORB-SLAM3 stereo-inertial, TUM-VI quick hand-held | 9 | mm | hand-held room | R11 (abstract) | 1 | VERIFIED |
| S-03 | DROID-SLAM TartanAir error reduction, monocular | 62 | % | — | R10 (§1) | 1 | VERIFIED |
| S-04 | DROID-SLAM TartanAir error reduction, stereo | 60 | % | — | R10 (§1) | 1 | VERIFIED |
| S-05 | DROID-SLAM ETH-3D RGB-D leaderboard margin over 2nd | 35 | % AUC | — | R10 (§1) | 1 | VERIFIED |
| S-06 | DROID-SLAM EuRoC monocular avg ATE | 0.022 | m | 20 GB VRAM, 20 FPS | R13 Table 3 | 2 | VERIFIED |
| S-07 | DPV-SLAM EuRoC monocular avg ATE | 0.024 | m | 5.0 GB, 50 FPS | R13 Table 3 | 2 | VERIFIED |
| S-08 | DPVO EuRoC monocular avg ATE | 0.105 | m | 48 FPS | R13 Table 3 | 2 | VERIFIED |
| S-09 | DPV-SLAM speed/VRAM vs DROID-SLAM | 2× faster, 1/3 VRAM | ratio | — | R13 (abstract) | 2 | VERIFIED |

## 2. 6-DoF object pose

| # | Claim | Value | Unit | Hardware | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| S-10 | FRTPose-WAPR.v2 AR Core (BOP, unseen) | 0.801 | AR | not stated | R30 leaderboard | 1 | PARTIAL (hardware unstated) |
| S-11 | FRTPose avg prediction time | 0.834 | s | not stated | R30 leaderboard | 1 | PARTIAL |
| S-12 | HACKPose AR on IC-BIN | 0.761 | AR | not stated | R30 IC-BIN board | 1 | PARTIAL |
| S-13 | HACKPose IC-BIN prediction time | 0.368 | s | not stated | R30 | 1 | PARTIAL |
| S-14 | GPose2023 AR_C, BOP 2023 protocol | 85.6 | AR_C | not stated | R32 §4.2 | 1 | PARTIAL |
| S-15 | GPose2023 inference time | 2.67 | s | — | R32 §4.2 | 1 | VERIFIED |
| S-16 | GPose2023-RGB (no refinement) AR_C | 72.9 | AR_C | — | R32 §4.2 | 1 | VERIFIED |
| S-17 | RGB-only pose variants inference time | ~0.25 | s | — | R32 §4.2 | 1 | VERIFIED |
| S-18 | FoundationPose AR, LM-O / T-LESS / YCB-V | 78.8 / 83.0 / 88.0 / 83.3 | AR | RGB-D, unseen objects | R31 Table 3 | 1 | VERIFIED |
| S-19 | ITODD best AR vs TUD-L best AR | 0.765 / 0.988 | AR | RGB-D | R30 | 1 | PARTIAL (method-dependent) |

## 3. Depth

| # | Claim | Value | Unit | Hardware | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| S-20 | Depth Anything V2 ViT-S params | 24.8 | M | — | R14 | 1 | VERIFIED |
| S-21 | Depth Anything V2 ViT-S latency | 60 | ms | V100 | R14 Fig. 1 | 1 | VERIFIED |
| S-22 | Depth Anything V2 ViT-L params / latency | 335.3 / 213 | M / ms | V100 | R14 Fig. 1 | 1 | VERIFIED |
| S-23 | DAV2 ViT-S KITTI AbsRel / δ1 | 0.078 / 0.936 | — | — | R14 Table 7 | 1 | VERIFIED |
| S-24 | DAV2 ViT-L NYU AbsRel / δ1 | 0.045 / 0.979 | — | — | R14 Table 7 | 1 | VERIFIED |
| S-25 | DAV2 small deployability | "not supported on any mobile chipset" | — | 518×518 | R72 | 2 | VERIFIED (as of page) |

## 4. Neural rendering

| # | Claim | Value | Unit | Hardware | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| S-26 | Original 3DGS real-time threshold | ≥30 @1080p | FPS | desktop GPU | R01 (abstract) | 1 | VERIFIED |
| S-27 | MobileNeRF iPhone XS synthetic/forward/unbounded | 55.89 / 27.19 / 22.20 | FPS | iPhone XS | R02 Table 2 | 1 | VERIFIED |
| S-28 | MobileNeRF Pixel 3 synthetic/forward/unbounded | 37.14 / 12.40 / 9.24 | FPS | Pixel 3 | R02 Table 2 | 1 | VERIFIED |
| S-29 | MobileNeRF GPU memory, synthetic | 538.38 (vs SNeRG 2707.25) | MB | — | R02 Table 3 | 1 | VERIFIED |
| S-30 | Mobile-GS on mobile | 116 @1600×1063 | FPS | Snapdragon 8 Gen 3 | R03 Fig. 1 | 1 | VERIFIED |
| S-31 | Mobile-GS on desktop / storage | 1098 FPS / 4.8 | FPS / MB | RTX 3090 Ti | R03 Fig. 1 | 1 | VERIFIED |
| S-32 | Sort-Free GS mobile runtime | 143.0 → 42.2 | ms | mobile phone | R04 Fig. 1 | 1 | VERIFIED |
| S-33 | Sort-Free GS memory | 421 → 241 | MB | mobile phone | R04 Fig. 1 | 1 | VERIFIED |
| S-34 | MEGS² Dimensity 9400+, 3DGS vs theirs | 6.6 → 91.0 | FPS | Dimensity 9400+ | R05 Table 10 | 1 | VERIFIED |

## 5. Gaussian SLAM

| # | Claim | Value | Unit | Hardware | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| S-35 | GS-SLAM tracking+mapping rate | 8.43 | FPS | GPU | R07 | 1 | VERIFIED |
| S-36 | SplatMAP vs SplaTAM ATE | 50% lower | % | Replica | R08 §5 | 1 | PARTIAL (absolute units unstated) |

## 6. Gaps

- **No published mobile latency for FoundationPose or BOP top entries.** BOP reports seconds per
  image averaged over a dataset, not per-frame on a headset.
- **SplatMAP absolute ATE units** are ambiguous in the retrieved text; only the relative claim is used.
- **No stereo neural-rendering benchmark.** Every FPS figure in §4 of the draft is monocular.
- **No ARKitScenes-based tracking benchmark** — the dataset targets detection/depth, not drift.
