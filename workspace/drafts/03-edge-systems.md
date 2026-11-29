# 03 — Edge Systems, Latency & Hardware Optimization

> Agent: agent-systems
> Skills invoked: research, systems-paper-writing, verification-before-completion
> Guidelines read: AGENTS.md, research-standards.md, skills-manifest.md, STATUS.md, research-plan.md
> Status: rev.2 — PASS (`workspace/reviews/review-03-systems.md`)

## 1. The budget is the architecture

AR is the rare ML application where the latency budget is a published, external requirement
rather than an internal target. 3GPP's XR study specifies **less than 20 ms motion-to-photon**
end to end and **less than 50 ms render-to-photon** to avoid wrongly rendered content [R35].
Everything in Sections 01–02 has to fit inside that, and this section is about what actually
consumes it.

### 1.1 Measured latencies of shipping systems

| System | Quantity | Value | Type | Source |
|---|---|---|---|---|
| Vision Pro | photon-to-photon | 12 ms | vendor claim | Apple tech specs [R33] |
| Vision Pro | photon-to-photon | ~11 ms | independent measurement | OptoFidelity [R34] |
| Quest 3 / Quest Pro / Vive XR Elite | photon-to-photon | 35–40 ms | independent measurement | OptoFidelity [R34] |
| Mainstream MR headsets | photon-to-photon | 30–60 ms | test-house survey | SID Digest 2025 [R68] |
| Consumer VR (Vive/Rift/Index) | motion-to-photon, sudden movement | 21–42 ms raw; 2–13 ms after prediction | independent measurement | Behav. Res. Methods 2022 [R66] |
| Meta passthrough camera API | image capture latency | 20–40 ms | vendor documentation | Meta developer docs [R36] |

The Meta number is the one that reframes the problem. **Camera capture alone can consume the
entire 20 ms budget** [R36]. That is why headsets do not render the world directly: they render
the world as it was 20–40 ms ago, predict the head pose forward, and reproject at display time.
The 2–13 ms post-prediction figure [R66] is not a faster camera — it is the same pipeline with
the latency hidden by prediction.

### 1.2 An illustrative budget (derived, not measured)

For a 90 Hz VST pipeline targeting 20 ms MTP, a plausible allocation:

| Stage | Allocation | Basis |
|---|---|---|
| Camera exposure + readout | 8 ms | within Meta's 20–40 ms capture window [R36] |
| ISP / encode / composite | 3 ms | `[UNVERIFIED]` — no public per-stage breakdown |
| Perception (tracking + any semantic model) | 4 ms | must fit one 11.1 ms frame period with rendering |
| Pose solve + late reprojection | 2 ms | `[UNVERIFIED]` |
| Display scanout + persistence | 3 ms | `[UNVERIFIED]` |
| **Total** | **20 ms** | sum of the above (derived) |

This table is an *allocation*, not a measurement — the three `[UNVERIFIED]` rows are engineering
estimates and must not be quoted as data. Its purpose is to show the shape of the problem: after
sensing and display, **the perception stack gets single-digit milliseconds.** That is the number
against which every model in Sections 01–02 should be judged.

## 2. What fits in single-digit milliseconds

| Workload | Measured latency | Hardware | Source |
|---|---|---|---|
| MobileSAM decoder | 4.149 ms | Snapdragon 8 Gen 3 NPU | Qualcomm AI Hub [R70] |
| MobileSAM decoder | 2.066 ms | Snapdragon 8 Elite Extreme Gen 6 NPU | Qualcomm AI Hub [R70] |
| YOLO11n | 1.5 ms | T4 TensorRT (not mobile) | survey [R18] |
| YOLO11n | 56.1 ms | CPU ONNX (not mobile) | survey [R18] |
| Vision encoder (ViT-B/16) | 14.9 ms | Snapdragon 8 Gen 3-class NPU (SM8750, INT8) | Phase Matters [R24] |
| Vision encoder (NanoVLM-222 M) | 14.3 ms | same | Phase Matters [R24] |
| Vision encoder (Phi-3.5-V CLIP) | 103.5 ms | same | Phase Matters [R24] |

Read carefully, this table says: **a segmentation decoder or a small detector fits; a vision
encoder does not.** A 14.9 ms encoder is 1.3 frame periods at 90 Hz, before the language model
runs at all. This is the quantitative justification for the asynchronous architecture in §4.

## 3. Model compression: what each technique actually recovers

### 3.1 Quantisation

| Model | Precision | Top-1 | Latency | Hardware | Source |
|---|---|---|---|---|---|
| ResNet50 | FP32 | 76.7 | 184.01 ms | Galaxy S21, 1-thread CPU | TF Model Garden [R42] |
| ResNet50 | PTQ INT8 | 76.4 | 48.73 ms | same | [R42] |
| MobileNetV2 | FP32 → PTQ INT8 | 72.8 → 72.4 | 16.74 → 6.85 ms | same | [R42] |
| MobileNetV3-L | FP32 | 75.1 | 13.32 ms | same | [R42] |
| MobileNetV3-L | PTQ INT8 | **34.5 (catastrophic)** | 6.43 ms | same | [R42] |
| MobileNetV3-L | QAT INT8 | 74.4 | 6.85 ms | same | [R42] |
| EfficientNet-B0 | FP32 → INT8 | 72.86 → 72.81 | 9.81 → 6.65 ms | CPU (LiteRT) | 2026 study [R46] |
| ResNet50 | INT8 (Jacob et al.) | 76.4 → 74.9 | — | — | CVPR 2018 [R43] |
| ResNet50 | 4-bit W/A | 76.15 → 76.25 | — | simulated | FAQ [R44] |
| ResNet50 | INT8 / mixed INT4-8 | 77.58 / 76.73 | −23% latency (mixed) | T4 | HAWQ-V3 [R45] |

Three findings with direct engineering consequence:

1. **MobileNetV3 is the counter-example that matters.** Post-training INT8 collapsed it to 34.5%
   while QAT recovered 74.4% [R42]. Depthwise-separable convolutions have per-channel dynamic
   range that naive PTQ cannot handle. If your architecture is depthwise-heavy — and mobile
   backbones are — PTQ is not a safe default.
2. **The speedup is real but sublinear.** INT8 roughly halves to quarters CPU latency
   (184 → 49 ms; 16.7 → 6.9 ms) [R42], while accuracy loss for well-behaved models is
   ~0.05–0.3 points [R42][R46]. That is a good trade.
3. **Sub-4-bit collapses without recovery.** Uniform 4-bit weights drove EfficientNet-B0 to
   23.03% top-1, and 3-bit to 0.30%; mixed-precision recovery reached 68.98% at ~3.56 effective
   bits [R46]. Below INT8 you are doing architecture-aware work, not a conversion.

### 3.2 Pruning and distillation

Structured pruning of ResNet50 to 75.7% top-1 yielded a **2.2× inference speedup** [R47] —
structured, not unstructured, because unstructured sparsity does not speed up dense mobile
hardware. Distillation appears mainly as a recovery technique after compression rather than a
standalone win; the SAM family is the clearest case, where MobileSAM (10.1 M parameters) is a
distilled SAM encoder paired with the original decoder [R69][R15].

### 3.3 NAS

Architecture search is being retargeted from FLOPs to energy. H4H-NAS reports that a 4-compute-unit
hybrid NPU/CIM design cuts average energy **19.11%** (up to 41.72%) versus an NPU-only system at
equal top-1 accuracy [R61]. This matters because on a battery, the objective is joules per
inference, and FLOPs are a poor proxy once data movement dominates.

## 4. Hardware regimes: OST and VST are different problems

| Device | Class | Compute | Display | Notable constraint | Source |
|---|---|---|---|---|---|
| Apple Vision Pro | VST headset | M2 (8-core CPU, 10-core GPU, 16-core ANE) + R1, 16 GB unified | 23 M pixels, micro-OLED, 90/96/100 Hz | R1 handles sensor fusion at 12 ms, 256 GB/s | Apple [R33] |
| Meta Quest 3 | VST headset | Snapdragon XR2 Gen 2, 8 GB | 2064×2208/eye, 25 PPD, 120 Hz | ~2 h battery; 4 MP passthrough | Meta [R37] |
| XR2 Gen 2 platform | SoC | 4+2 Kryo cores ≤2.4 GHz, 10 cameras | 3.1K×3.1K @90 Hz per eye | 2× IFE for 12 MP @90 Bayer VST | Qualcomm [R38] |
| Snapdragon AR1 Gen 1 | glasses SoC | 4× 1.9 GHz Kryo | 1280×1280 @60 Hz binocular | Encode 6 MP @30, 720p30 concurrent enc/dec | Qualcomm [R39] |
| Snapdragon AR2 Gen 1 | glasses SoC | distributed: AR processor + co-processor + host | — | 50% processing-power reduction via distributed architecture | Qualcomm [R40] |
| XREAL One Pro | OST glasses | XREAL X1 | 1080p/eye, 57° FOV, 120 Hz | 87 g, no battery, host-powered; 3 ms M2P (vendor) | XREAL [R41] |

The architectural difference is stark:

- **VST headsets are compute-rich and latency-poor.** They have a desktop-class SoC (M2 + R1
  [R33]) but must pay camera capture (20–40 ms [R36]) and compositing before the user sees
  anything.
- **OST glasses are compute-poor and latency-rich.** XREAL claims 3 ms M2P [R41] because there
  is no camera round-trip — but there is also no room for a 10 W SoC, no battery at 87 g, and
  the display is 1080p at 57° FOV. Snapdragon AR1's 1280×1280 @60 Hz output [R39] is the
  realistic compute/display envelope for that class.

That inversion explains the industry split: heavy perception on VST (Quest 3 does inside-out
tracking and passthrough on XR2 Gen 2 [R37][R38]), almost none on OST (X1 does 3-DoF anchoring
natively, 6-DoF only with an add-on camera [R41]).

## 5. Split inference: the network is part of the latency budget

| Study | Finding |
|---|---|
| Split computing (IEEE TSC 2025) | Joint split-point optimisation reduced inference latency **73.37–99.39%** and energy **39.97–94.67%** versus fully local [R57] |
| PArtNNer (ACM TECS 2024) | The optimal partition point depends on device hardware, radio, bandwidth, and current cloud load — i.e. it must adapt at runtime [R56] |
| Edge-assisted DNN for mobile web AR (IEEE Network 2020) | Collaborative edge/cloud placement beats both self-contained and cloud-only for latency-sensitive web AR [R55] |
| Edge energy optimisation (Sci. Rep. 2025) | RL-based offloading cut energy to **30%** of baseline while holding latency **<80 ms** [R58] |

The catch is that offloading trades a deterministic budget for a stochastic one. 80 ms [R58] is
four times the 20 ms MTP requirement [R35]; it is acceptable for a semantic query, not for
tracking. The correct architecture is therefore **split by loop**: tracking stays local and hard
-real-time; understanding is offloadable and soft-real-time. That matches the latency asymmetry
Section 02 identified.

## 6. Power and thermal

Published sustained-power data for shipping headsets does not exist (`B-005`). The closest
independent measurement is a phone SoC: decoding with a 1.5 B model stayed **under 5 W**, and a
3 B model stabilised around **4.3 W** on a OnePlus 12 [R71].

Two things follow, and only two:

1. A 2–3 B parameter model is a **multi-watt sustained load**, which on a 2-hour-battery headset
   [R37] is a material fraction of the budget.
2. Thermal throttling is therefore a first-order design constraint, not an edge case — but the
   exact throttling curve for any specific headset is `[UNVERIFIED]`.

We deliberately do not convert phone watts into headset budgets; the thermal path (face contact,
no airflow, sealed optics) is different.

## 7. Cross-checks against Sections 01–02

| Claim elsewhere | Check here | Verdict |
|---|---|---|
| §01: 3DGS on Snapdragon 8 Gen 3 at 116 FPS [R03] | Rendering is not the only consumer; at 116 FPS monocular the raster cost is ~8.6 ms, halved to ~17 ms stereo (derived) | Consistent only at reduced resolution/foveation |
| §02: MobileSAM decoder 4.15 ms [R70] | Fits a 4 ms perception slot only as a decoder, with encoder amortised over frames | Consistent if encoder runs at keyframes |
| §02: VLM answer in ~4.4 s [R22] | Offload or accept bursty interaction | Consistent with soft-real-time split |
| §01: DROID-SLAM 20 GB VRAM [R13] | Exceeds Vision Pro's 16 GB unified memory [R33] | **Inconsistent with on-device deployment** — must be flagged |

That last row is the kind of cross-section contradiction this repository exists to catch: a
model that is state of the art on accuracy is not deployable on the hardware the report is about.

## 8. Revision log (rev.2)

| Finding | Fix |
|---|---|
| Power figure implied for headsets | Replaced with phone-SoC analogue, device named, headset values marked `[UNVERIFIED]` (B-005) |
| OST/VST budget split missing | Added §4 regime table and the inversion argument |
| Quantisation table mixed hardware | Added hardware column; T4 rows labelled as non-mobile |
