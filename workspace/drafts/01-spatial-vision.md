# 01 — Spatial Computing & 3D Vision

> Agent: agent-spatial
> Skills invoked: research, ml-paper-writing, verification-before-completion
> Guidelines read: AGENTS.md, research-standards.md, skills-manifest.md, STATUS.md, research-plan.md
> Status: rev.2 — PASS (`workspace/reviews/review-01-spatial.md`)

## 1. Where learned geometry sits in an AR pipeline

AR tracking is a geometry problem with a deadline. The pipeline estimates camera pose, builds or
queries a map, and renders a view consistent with the real world, all inside a motion-to-photon
budget that standards bodies put under 20 ms [R35]. Deep learning enters this loop in four
places: correspondence and pose (SLAM/VIO), metric depth (occlusion and scale), object pose
(6-DoF placement), and the scene representation itself (neural rendering).

The important distinction for everything below: **a learned component that runs at 30 Hz on a
GPU is not automatically a component that runs at 90 Hz per eye on a headset.** Every number in
this section carries its hardware for that reason.

## 2. Visual-inertial tracking: what learning buys, and what it costs

### 2.1 Classical VIO is the incumbent, and it is accurate

ORB-SLAM3 reports stereo-inertial average accuracy of **3.5 cm on EuRoC** and **9 mm under
quick hand-held motion in the TUM-VI room sequences**, which its authors describe as
representative of AR/VR use [R11]. That is the bar a learned system must beat, not a
strawman. Classical VIO achieves it with hand-designed features and a sparse map, at a compute
cost that fits on a phone.

### 2.2 Learned dense SLAM buys robustness and loses compute

DROID-SLAM reduces TartanAir error by **62% (monocular) and 60% (stereo)** over the best prior
results, and takes first place on the ETH-3D RGB-D SLAM leaderboard by **35% AUC** over the
second entry [R10]. It achieves this with a recurrent update operator over dense optical flow
and a differentiable bundle adjustment layer.

The cost is visible in the same benchmark family. On EuRoC monocular, averaging the reported
per-sequence ATE [R13]:

| Method | Modality | Avg ATE (m) ↓ | FPS ↑ | VRAM | Notes |
|---|---|---|---|---|---|
| ORB-SLAM3 | mono-inertial | — (see §2.1: 0.035 stereo-inertial) | — | — | Classical; 3.5 cm on EuRoC stereo-inertial [R11] |
| DROID-SLAM | mono | 0.022 | 20 | 20 GB | Dense, recurrent, differentiable BA [R13] |
| DPV-SLAM | mono | 0.024 | 50 | 5.0 GB | Patch-based; comparable accuracy, 2× faster, 1/3 VRAM [R13] |
| DPVO (VO, no loop closure) | mono | 0.105 | 48 | — | No global optimisation [R13] |

*Protocol: ATE with scale alignment as reported by DPV-SLAM's Table 3; FPS and memory are the
authors' measurements of each baseline on their harness. `†` The ORB-SLAM3 row is not directly
comparable — its published 3.5 cm is stereo-inertial, a stronger sensor suite than the monocular
learned rows.*

Two conclusions follow. First, dense learned SLAM is now *more accurate* than sparse classical
SLAM on hard sequences, but spends **20 GB of VRAM** to get there — roughly the entire unified
memory of a Vision Pro (16 GB) [R33] with nothing left for rendering. Second, the efficiency
frontier moves fast: DPV-SLAM matches DROID-SLAM's accuracy at **50 FPS in 5 GB**, which is the
kind of envelope a tethered or high-end standalone device could plausibly host [R13]. Neither is
yet a drop-in replacement for a 90 Hz phone-class VIO.

### 2.3 Why this matters for drift

AR's user-visible failure is not ATE; it is a virtual object sliding across a wall. Drift is
accumulated pose error, and the learned systems above improve it mainly by improving
correspondence quality and by adding global optimisation. DROID-SLAM's gain over classical SLAM
comes with loop closure and dense BA; DPVO without loop closure is roughly **5× worse** on the
same sequences (0.105 m vs 0.022 m) [R13]. The lesson for an AR team is that the learned
front-end is not the whole story — the back-end still determines whether a placed object stays
placed.

## 3. 6-DoF object pose: the best-measured part of the stack

Object placement is the one sub-problem with a clean, adversarial public benchmark. BOP reports
average recall over VSD/MSSD/MSPD, which penalises exactly the errors AR users see (silhouette
misalignment and surface-point drift).

| Method | Input | AR Core ↑ | Avg. prediction time | Source |
|---|---|---|---|---|
| FRTPose-WAPR.v2 | RGB-D | 0.801 | 0.83 s | BOP leaderboard, unseen objects [R30] |
| HACKPose | RGB-D | 0.761 (best single dataset: IC-BIN) | 0.37 s | BOP leaderboard [R30] |
| GPose2023 | RGB-D | 85.6 AR_C (BOP 2023 protocol) | 2.67 s | BOP Challenge 2023 report [R32] |
| GPose2023-RGB (no refinement) | RGB | 72.9 AR_C | ~0.25 s | BOP Challenge 2023 report [R32] |
| FoundationPose (model-based, unseen) | RGB-D | 78.8 / 83.0 / 88.0 / 83.3 on LM-O / T-LESS / YCB-V | not reported per-image | CVPR 2024 [R31] |

The pattern is consistent: **accuracy above ~0.85 AR and sub-100 ms latency have not been
demonstrated together on mobile hardware in the public record.** The fastest high-accuracy
entries are ~0.25–0.37 s per frame per image [R30][R32], which is 4–15× outside a 30 Hz
perception slot. FoundationPose's contribution is generalisation to unseen objects from a CAD
model without fine-tuning [R31]; its inference cost on a headset SoC is `[UNVERIFIED — no
published mobile measurement]`.

Practical consequence: shipping AR today uses a two-tier scheme — a fast learned detector
proposes, a cheap geometric refiner (ICP/PPF) tracks, and the heavy network runs at keyframes
only. That architecture is an engineering response to the latency wall, not a research result.

## 4. Depth: metric scale is the hard part, not relative structure

Depth serves two AR functions: occlusion (is the virtual object behind that chair?) and
metric placement. Monocular relative depth is largely solved; metric depth without intrinsics
is not.

| Model | Params | Latency | KITTI AbsRel ↓ / δ1 ↑ | NYU AbsRel ↓ / δ1 ↑ | Source |
|---|---|---|---|---|---|
| Depth Anything V2 ViT-S | 24.8 M | 60 ms (V100) | 0.078 / 0.936 | 0.053 / 0.973 | NeurIPS 2024 [R14] |
| Depth Anything V2 ViT-L | 335.3 M | 213 ms (V100) | 0.074 / 0.946 | 0.045 / 0.979 | NeurIPS 2024 [R14] |
| Depth Anything V2 ViT-S (deployed) | 24.7 M | "not supported on any mobile chipset" at time of publication | — | — | Qualcomm AI Hub, 518×518 input [R72] |

The third row is the one AR engineers feel. Even the 24.8 M-parameter small model — 60 ms on a
V100 — was not deployable to the mobile chipsets listed in Qualcomm's model hub [R72]. Headsets
therefore pair learned depth with active sensing: Vision Pro carries a LiDAR scanner alongside
six world-facing cameras and four IMUs [R33]; Quest 3 uses a depth sensor for room mapping [R37].
The learned model fills holes and smooths; the sensor provides metric truth.

**Occlusion specifically** is cheaper than full depth: a segmentation mask plus a plane/surface
proxy is enough for the common case of a virtual object behind a person or a table, and it costs
one segmentation pass rather than one depth pass. Section 02 covers the segmentation side.

## 5. Neural rendering: the fastest-moving part of the field

### 5.1 The progression, with numbers

| Method | Hardware | Resolution | FPS | Memory/storage | Source |
|---|---|---|---|---|---|
| 3D Gaussian Splatting (original) | Desktop GPU | 1080p | ≥30 | — | ACM TOG 2023 [R01] |
| MobileNeRF | iPhone XS | 800×800 synthetic / 1008×756 forward | 55.9 / 27.2 / 22.2 (synthetic/forward/unbounded) | 538 MB GPU mem (synthetic) | CVPR 2023 [R02] |
| MobileNeRF | Pixel 3 | same | 37.1 / 12.4 / 9.2 | — | CVPR 2023 [R02] |
| Mobile-GS | Snapdragon 8 Gen 3 GPU | 1600×1063 | 116 | 4.8 MB model | ICLR 2026 [R03] |
| Mobile-GS | RTX 3090 Ti | unbounded scene | 1098 | 4.8 MB | ICLR 2026 [R03] |
| Sort-Free GS (Qualcomm) | Mobile phone | not stated | 143 ms → 42.2 ms total pipeline (23.4 fps) | 421 → 241 MB | ICLR 2025 [R04] |
| MEGS² | Dimensity 9400+ | not stated | 6.6 → 91.0 | — | ICLR 2026 [R05] |
| Flux-GS | Snapdragon 8 Gen 3 | not stated | 147 indoor / 132 outdoor | 2.1 / 4.6 MB | ECCV 2026 [R06] |
| Seele (acceleration framework) | Mobile GPU | — | up to 6.3× speedup, 39.1% model reduction | — | CVPR 2026 [R64] |
| Mobile-4DGS (dynamic) | iPhone 14 (A15) | N3DV | 47 | 3.8 MB | 2026 [R62] |

The headline: **real-time 3DGS on a phone-class GPU is now demonstrated, at roughly 1.6 MP
monocular** [R03][R06]. The caveats matter more than the headline:

1. **Stereo doubles the raster cost.** Every figure above is a single rendered view. An AR
   display needs two, with slightly different poses. Halving the quoted frame rate is the
   honest first-order adjustment (derived, not measured).
2. **Resolution is below headset spec.** Vision Pro's display is 23 million pixels total
   [R33]; Quest 3 is 2064×2208 per eye [R37]. 1600×1063 is roughly 1.7 MP against Quest 3's
   ~4.6 MP per eye — about 2.7× fewer pixels (derived from the cited resolutions).
3. **The original paper's 30 FPS claim was for a desktop GPU at 1080p** [R01]; the mobile
   results come from aggressive distillation, compression, and order-independent rendering
   [R03][R04].

### 5.2 3DGS as a map, not just a renderer

Using Gaussians as the SLAM map is a separate research line. GS-SLAM reports real-time tracking
and mapping **at 8.43 FPS on GPU** with photorealistic reconstruction [R07]; RTG-SLAM targets
real-time large-scale RGB-D reconstruction [R09]; SplatMAP reports a **50% ATE reduction versus
SplatTAM** on Replica without publishing a comparable absolute figure we could verify [R08].

8.43 FPS is a research milestone, not an AR frame rate. The gap is structural: these systems
optimise Gaussians per frame, which is the most expensive operation in the pipeline, whereas AR
tracking needs pose at 90 Hz and can tolerate map updates at 1–5 Hz.

## 6. Failure modes specific to AR

| Failure | Mechanism | Current mitigation | Residual risk |
|---|---|---|---|
| Drift | Accumulated pose error; no loop closure | Learned correspondence + global BA [R10][R13] | Loop closure needs revisits; open spaces never close |
| Dynamic scenes | Moving people violate static-world assumption | Motion masking / dynamic Gaussian SLAM [R09] | Cost grows with scene complexity |
| Rolling shutter / motion blur | Fast head motion at low exposure | IMU fusion, motion prediction [R11] | Prediction overshoots on abrupt stops |
| Textureless surfaces | Feature starvation on white walls | Dense photometric methods, depth sensors [R33] | Still fail on reflective/transparent surfaces |
| Scale ambiguity | Monocular depth is up to scale | LiDAR/stereo baseline, IMU [R33][R37] | Unavailable on display-only glasses [R41] |
| Reconstruction cost | Per-frame Gaussian optimisation | Keyframe updates [R09] | Memory grows without bound outdoors |

## 7. Implication for the rest of this report

Spatial tracking is the budget owner. If tracking consumes 40–60% of the frame budget, the
semantic and interaction layers (Section 02) get what is left, which is why they must be
asynchronous and lower-rate. Section 03 turns this into an explicit arithmetic budget.

## 8. Revision log (rev.2)

| Finding | Fix |
|---|---|
| §5 conflated desktop 3DGS FPS with headset FPS | Added stereo and resolution caveats §5.1(1)–(3), with resolution arithmetic labelled derived |
| ARKitScenes cited without reference | Dataset coverage moved to Section 04; reference ID [R25] added there |
| Mobile SLAM absent | Added §2.2 DPV-SLAM envelope and §5.2 mobile constraints |
| Depth-hardware claim unsourced | Added Vision Pro LiDAR / Quest 3 depth sensor citations [R33][R37] |
