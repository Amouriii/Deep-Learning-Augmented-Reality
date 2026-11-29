# Deep Learning in Augmented Reality: Architectures, Budgets and Bottlenecks

**Version:** 1.0 · **Evidence cutoff:** 2026-11-29 · **Status:** integrated from four reviewed sections

> Synthesised by `agent-orchestrator` from `workspace/drafts/01–04` (all PASS).
> Skills invoked at synthesis: orchestrating-swarms, handoff, git-workflow-and-versioning.
> No claim here originates with the orchestrator; every one traces to a draft, an evidence file,
> or a reference in `reports/references.md`.

---

## 1. Scope and method

### 1.1 What this report is

An engineering-oriented technical survey of how deep learning is used across the AR pipeline,
what each use costs in latency, memory and power, and where it still fails. It is written for
someone who has to decide what runs on the device, what runs at the edge, and what is not ready.

For training data, model adaptation, recent architectures and deployment parameter choices, see the
[model training follow-up](model-training-and-optimization.md).
For the recommended application stack and the first models to train, see the
[AR architecture decision](ar-model-architecture-decision.md).

### 1.2 Assumptions (override any of these and parts of the conclusion change)

| ID | Assumption | Why it was chosen | Effect if reversed |
|---|---|---|---|
| A1 | Engineering survey, not a paper-style literature review | The deliverable requires latency/power trade-offs and benchmark tables | Conclusions about bottlenecks survive; the taxonomy would need re-framing |
| A2 | Evidence cutoff 2026-11-29 | Nothing later could be verified | Additive only |
| A3 | Both OST glasses and VST headsets covered, as distinct regimes | Their latency and power physics differ | Covering one would misstate the other (see §6.4) |
| A4 | Mechanism-level explanation, no derivations | Decision-making needs the *why* | Additive |

### 1.3 How to read the evidence

| Marker | Meaning |
|---|---|
| `[Rnn]` | Traces to an entry in `reports/references.md` |
| `[UNVERIFIED]` | No primary source found; stated as a gap, never as a number |
| *derived* | Arithmetic performed here from cited inputs; inputs are shown |
| `†` | Cell's protocol or hardware context is incomplete in the source |
| *(vendor)* | Vendor claim, not an independent measurement |

Three structural rules held throughout, and they explain most of the report's shape:

1. **Every latency carries its hardware.** A GPU number and a phone number are not comparable.
2. **Benchmarks are not portable.** ATE with and without scale alignment, AR vs. AR_C, and
   monocular vs. stereo change the answer more than most algorithmic improvements do.
3. **A gap is a result.** The absence of a benchmark is reported as an absence.

---

## 2. Architectural taxonomy

### 2.1 Six stages, one budget

The AR pipeline decomposes into stages that have different deadlines, and that difference — not
model quality — determines which architecture is appropriate at each stage.

```
 S1 SENSING        S2 TRACKING         S3 UNDERSTANDING      S4 RENDERING
 cameras, IMU,  →  VIO/SLAM, pose,  →  detect/segment/   →  raster, splat,
 depth, gaze       depth, occlusion     depth, lighting      reproject
                        │                    │                    │
                        └──── S5 INTERACTION (gesture, speech, VLM agent) ────┘
                                             │
                        S6 SYSTEMS LAYER (quantise, prune, NAS, split inference)
```

**The core structural fact of AR:** stages S1, S2 and S4 run in the frame loop at 60–120 Hz and
share a sub-20 ms motion-to-photon budget [R35]. Stages S3 and S5 do not. That asymmetry is why a
10× more expensive model can be the right choice for understanding while a 10% latency regression
in tracking is fatal.

### 2.2 Model family × stage matrix

| Family | S1 Sensing | S2 Tracking | S3 Understanding | S4 Rendering | S5 Interaction | Maturity in AR |
|---|---|---|---|---|---|---|
| **CNNs** | learned ISP/denoise; stereo matching | feature extraction, optical flow | YOLO-class detection [R18] | — | — | **Production** |
| **Vision Transformers** | — | learned correspondence (DROID/DPV family) [R10][R13] | SAM-line promptable segmentation [R15][R70]; depth [R14] | — | vision encoders in VLMs [R24] | **Production (distilled) / research (full)** |
| **GNNs / learned optimisation** | — | pose-graph refinement, differentiable bundle adjustment [R10] | relational/scene-graph reasoning | — | — | **Research, embedded in SLAM** |
| **Diffusion models** | — | — | lighting estimation [R51]; monocular depth (~0.9 B params, seconds/image on V100 [R14]) | asset generation / authoring | — | **Authoring and offline only** |
| **NeRF / 3DGS** | — | map representation (GS-SLAM [R07]) | — | real-time novel view synthesis [R01][R03] | — | **Emerging: rendering yes, SLAM map no** |
| **VLMs** | — | — | open-vocabulary queries | — | conversational assistant [R19][R22] | **Prototype** |

Three readings of this matrix drive the rest of the report:

- **CNNs own the frame loop.** Everything that must run at 90 Hz today is convolutional or
  classical.
- **Transformers own the semantic layer,** but only in distilled form fits a mobile encoder
  budget: NPU encoder latency spans 14.3–103.5 ms across families on one SoC [R24], and a 14.9 ms
  encoder already consumes 1.3 frame periods at 90 Hz.
- **Diffusion is not a per-frame tool.** In the same comparison where a ViT-S depth model runs at
  60 ms, diffusion depth models carry roughly an order of magnitude more parameters and take
  seconds per image on a V100 [R14]. Its AR role is authoring and lighting, not tracking.

### 2.3 Where each family breaks

| Family | Failure mode in AR | Evidence |
|---|---|---|
| CNN | Depthwise convolutions quantise badly; PTQ collapsed MobileNetV3 to 34.5% [R42] | §6.5 |
| ViT | Encoder latency too high for the frame loop; 103.5 ms for a CLIP-style encoder [R24] | §4.6 |
| GNN / learned BA | Memory: dense learned SLAM needs 20 GB [R13] | §3.2 |
| Diffusion | Seconds per sample; unsuitable for interactive feedback [R14] | §5.4 |
| NeRF/3DGS | Monocular FPS at demo resolution; stereo and headset resolution unproven [R03][R37] | §5.2 |
| VLM | Decode-bound; 11 tok/s on a flagship phone [R22] | §4.5 |

---

## 3. Tracking and geometry

*Full detail: `workspace/drafts/01-spatial-vision.md`.*

### 3.1 The incumbent is strong

ORB-SLAM3 reports **3.5 cm** average stereo-inertial accuracy on EuRoC and **9 mm** under quick
hand-held motion on TUM-VI, which its authors describe as representative of AR/VR [R11]. Any
learned replacement is measured against that, at a compute cost that already fits a phone.

### 3.2 Learned dense SLAM: accuracy up, memory up

DROID-SLAM cuts TartanAir error by **62% monocular / 60% stereo** and leads the ETH-3D RGB-D
leaderboard by **35% AUC** [R10]. On EuRoC monocular it reaches **0.022 m** average ATE at
**20 FPS in 20 GB** of VRAM [R13].

| Method | Modality | Avg ATE (m) ↓ | FPS ↑ | Memory | Source |
|---|---|---|---|---|---|
| ORB-SLAM3 | stereo-inertial | 0.035 (EuRoC avg) | — | phone-class | [R11] † |
| DROID-SLAM | mono | 0.022 | 20 | 20 GB | [R13] |
| DPV-SLAM | mono | 0.024 | 50 | 5.0 GB | [R13] |
| DPVO (no loop closure) | mono | 0.105 | 48 | — | [R13] |

† ORB-SLAM3's figure is a different modality from the monocular rows; the comparison is
indicative, not controlled.

The efficiency frontier moves fast — DPV-SLAM matches DROID-SLAM at **2× the speed and a third of
the VRAM** [R13] — but the deployment arithmetic is unforgiving: **20 GB exceeds the 16 GB unified
memory of a Vision Pro** [R33]. This is contradiction **X-01**, and it is the single clearest
example of a state-of-the-art result that is not deployable on the hardware the field is aiming at.

The drift lesson is separate: removing loop closure makes DPVO roughly **5× worse** (0.105 m vs
0.024 m) on the same sequences [R13]. The learned front-end improves correspondences; the
back-end still decides whether a placed object stays placed.

### 3.3 6-DoF object pose: the best-measured sub-problem

| Method | Input | AR Core ↑ | Time | Source |
|---|---|---|---|---|
| FRTPose-WAPR.v2 | RGB-D | 0.801 | 0.83 s | [R30] † |
| HACKPose | RGB-D | 0.761 (IC-BIN) | 0.37 s | [R30] † |
| GPose2023 | RGB-D | 85.6 AR_C | 2.67 s | [R32] |
| GPose2023-RGB | RGB | 72.9 AR_C | ~0.25 s | [R32] |
| FoundationPose (unseen objects) | RGB-D | 78.8 / 83.0 / 88.0 / 83.3 (LM-O/T-LESS/YCB-V) | not reported | [R31] |

High accuracy and sub-100 ms latency have not been demonstrated together on mobile hardware in
the public record. Production therefore uses a two-tier scheme: cheap learned detection plus
geometric refinement, with the heavy network at keyframes. That is an engineering response to the
latency wall, not a research result.

An industrial-specific signal sits in the same leaderboard: best AR on ITODD, the industrial
dataset, is **0.765**, against **0.988** on the easier TUD-L [R30]. Reflective metal and
low-texture parts are why industrial AR is usually marker- or CAD-anchored.

### 3.4 Depth and occlusion

| Model | Params | Latency | KITTI AbsRel ↓ / δ1 ↑ | Source |
|---|---|---|---|---|
| Depth Anything V2 ViT-S | 24.8 M | 60 ms (V100) | 0.078 / 0.936 | [R14] |
| Depth Anything V2 ViT-L | 335.3 M | 213 ms (V100) | 0.074 / 0.946 | [R14] |

Even the small model was listed as **not supported on any mobile chipset** in Qualcomm's
deployment hub at the time of retrieval [R72]. Headsets consequently pair learned depth with
active sensing — Vision Pro carries a LiDAR scanner with six world-facing cameras and four IMUs
[R33]; Quest 3 uses a depth sensor for room mapping [R37].

For occlusion specifically, the cheaper path is a segmentation mask plus a surface proxy (§4.2),
not a dense depth field. That keeps the occlusion mechanism consistent with the understanding
budget rather than the tracking budget.

---

## 4. Understanding and interaction

*Full detail: `workspace/drafts/02-semantics-interaction.md`.*

### 4.1 Why this layer can be expensive

A user does not need object labels at 90 Hz. They need them when they look, and a conversational
answer in about a second. That permits a model 10× more expensive than the tracker, provided it
runs at 3 Hz rather than 90 Hz.

### 4.2 Detection and segmentation

| Model | Task | Params | Latency | Hardware | Source |
|---|---|---|---|---|---|
| YOLO11n | detect | 2.6 M | 56.1 ms | CPU ONNX | [R18] |
| YOLO11n | detect | 2.6 M | 1.5 ms | T4 TensorRT | [R18] |
| MobileSAM | promptable seg | 10.1 M | ~12 ms | GPU | [R69] |
| MobileSAM decoder | promptable seg | 6.16 M | 4.149 ms | Snapdragon 8 Gen 3 NPU | [R70] |
| SAM 2 hiera-tiny | video seg | 38.9 M | 91.2 FPS | A100 | [R16] |
| EdgeTAM | on-device tracking | — | 16 FPS | iPhone 15 Pro Max, unquantised | [R17] |
| SAM-H (reference) | promptable seg | 641 M | — | — | [R15] |

The 37× CPU-to-GPU gap on YOLO11n [R18] is the real mobile signal: without an NPU path, detection
is not running at 30 Hz. The recent unlock is on-device video-object tracking — EdgeTAM at 16 FPS
on a phone, claimed 22× faster than SAM 2 [R17] — which makes "stick a mask to a moving object"
plausible on device for the first time.

### 4.3 Hands, body, gaze — datasets without accuracy

| Signal | Data | Shipping sensors | Published on-device accuracy |
|---|---|---|---|
| Hand pose | HOT3D: 833 min, 1.5 M frames, 19 subjects, 33 objects on Aria + Quest 3 [R27] | Quest 3 hand tracking [R37] | `[UNVERIFIED]` |
| Body pose | Ego-Exo4D: 1,286 h, 740 participants, 13 cities [R29] | Vision Pro 6 cameras + 4 IMUs [R33] | `[UNVERIFIED]` |
| Gaze | HOT3D includes Aria gaze [R27] | Vision Pro 4 eye cameras [R33] | `[UNVERIFIED]` |
| 3D boxes | Objectron: 15 K clips, 4 M images [R28] | Vision Pro LiDAR [R33] | `[UNVERIFIED]` |

This is a genuine literature gap, not a search failure: vendors publish sensor counts and withhold
error distributions. Any "sub-degree gaze" or "millimetre hand tracking" claim for a specific
headset should be treated as marketing until independently measured.

### 4.4 Lighting

| Method | Output | FID ↓ | Angular error ↓ | Latency | Source |
|---|---|---|---|---|---|
| EnvMapNet | HDR env map | 52.7 | 34.3° ± 18.5 | real-time (claimed) | [R49] |
| Lighthouse | 3D lighting volume | — | 4.71° | not reported | [R48] |
| Garon et al. | 5th-order SH | — | — | <20 ms on laptop mobile GPU | [R50] |
| CleAR | generative env map | 86.3 full / 44.31 regions | — | mobile-targeted | [R51] |

Angular errors here are **not** comparable across rows (different representations, different
datasets) and are not averaged. The usable trend: full HDR maps remain hard at ~34° [R49], while
low-dimensional SH is effectively free [R50]. Production AR uses SH for diffuse shading plus a
few explicit lights, reserving generative maps for capture-and-share rather than live relighting.

### 4.5 On-device VLMs: the interaction bottleneck

| Model | Params | Throughput | Hardware | Source |
|---|---|---|---|---|
| MobileVLM | 1.4–2.7 B | 21.5 tok/s | Snapdragon 888 CPU | [R19] |
| MobileVLM V2 1.7 B (4-bit) | 1.7 B | 51.63 tok/s, 4.96 s total | Jetson Orin | [R20] |
| Gemini Nano (image-to-text) | undisclosed | 510 tok/s prefill + 0.8 s image encode, 11 tok/s decode | Pixel 9 Pro | [R22] |
| LLaVA-OneVision-Qwen2-0.5 B | 0.5 B | 18.8 h on 2,000 mAh | Nanomind prototype | [R23] |

The arithmetic that defines the product experience:

```
0.8 s image encode + 40 tokens / 11 tok/s ≈ 4.4 s per answer     (derived from [R22])
```

Four seconds is fine for "what is this?" and unusable for "where does this bolt go?" while both
hands are occupied. **VLM latency, not VLM capability, is the binding constraint.**

Two mitigations are visible. Encoder choice dominates: across four families on one SoC, INT8 NPU
encoder latency ranged 14.3–103.5 ms — a 7× spread, larger than any backend switch — with CPU
20–45× slower [R24]. And quantisation fidelity is good at this scale: FastVLM-0.5 B lost 0.4 CIDEr
and 0.3% VQAv2 at INT8 [R24].

### 4.6 The privacy coincidence

A head-mounted always-on camera records bystanders. On-device inference keeps the stream local;
a cloud VLM does not. The models cheap enough to run on-device — sub-1 B, 18.8 h on a small
battery in a research prototype [R23] — are also the models that avoid uploading faces. Latency
and privacy point the same direction, which is rare and worth exploiting in architecture decisions.

---

## 5. Rendering

*Full detail: `workspace/drafts/01-spatial-vision.md` §5.*

### 5.1 The progression

| Method | Hardware | Resolution | FPS | Storage | Source |
|---|---|---|---|---|---|
| 3DGS (original) | desktop GPU | 1080p | ≥30 | — | [R01] |
| MobileNeRF | iPhone XS | 800×800 / 1008×756 | 55.9 / 27.2 / 22.2 | 538 MB GPU mem | [R02] |
| MobileNeRF | Pixel 3 | same | 37.1 / 12.4 / 9.2 | — | [R02] |
| Mobile-GS | Snapdragon 8 Gen 3 | 1600×1063 | 116 | 4.8 MB | [R03] |
| Sort-Free GS | mobile phone | not stated | 42.2 ms (~23.4 fps) | 241 MB | [R04] |
| MEGS² | Dimensity 9400+ | not stated | 91.0 (from 6.6) | — | [R05] |
| Flux-GS | Snapdragon 8 Gen 3 | not stated | 147 indoor / 132 outdoor | 2.1 / 4.6 MB | [R06] |
| Mobile-4DGS (dynamic) | iPhone 14 (A15) | N3DV | 47 | 3.8 MB | [R62] |

### 5.2 Three caveats that change the conclusion

1. **Every figure is monocular.** AR renders two views; stereo roughly doubles raster cost
   (*derived*). 116 FPS becomes ~58 FPS at the same resolution.
2. **The resolution is below headset spec.** 1600×1063 ≈ 1.7 MP against Quest 3's 2064×2208 per
   eye ≈ 4.6 MP [R37] — about 2.7× fewer pixels (*derived from cited resolutions*). At headset
   resolution the frame rate falls further.
3. **The mobile results are engineered, not automatic.** They come from distillation, compression
   and order-independent rendering [R03][R04], not from running the original method.

The honest statement: neural rendering is viable today for objects and mid-size scenes at reduced
resolution and foveation; it is not yet viable for full-field photoreal passthrough at headset
resolution in stereo.

### 5.3 Gaussian maps are further behind

GS-SLAM reports real-time tracking and mapping at **8.43 FPS on GPU** [R07]; RTG-SLAM targets
real-time large-scale RGB-D reconstruction [R09]; SplatMAP reports a **50% ATE reduction versus
SplatTAM** on Replica without a verifiable absolute figure in the retrieved text [R08].

8.43 FPS is a research milestone. The gap is structural: these systems optimise Gaussians per
frame, while AR needs pose at 90 Hz and can update the map at 1–5 Hz.

### 5.4 Diffusion's role

Diffusion belongs to authoring and lighting. In the depth comparison, diffusion-based models carry
~0.9 B parameters and take seconds per image on a V100, against 60 ms for a 24.8 M-parameter ViT-S
[R14]. It is the right tool for generating an environment map [R51] and the wrong tool for
anything in the frame loop.

---

## 6. Systems: budgets, compression, hardware

*Full detail: `workspace/drafts/03-edge-systems.md`.*

### 6.1 The budget, and why prediction exists

3GPP specifies **<20 ms motion-to-photon** and **<50 ms render-to-photon** [R35]. Measured:

| System | Quantity | Value | Type | Source |
|---|---|---|---|---|
| Vision Pro | photon-to-photon | 12 ms | vendor | [R33] |
| Vision Pro | photon-to-photon | ~11 ms | independent | [R34] |
| Quest 3 / Quest Pro / Vive XR Elite | photon-to-photon | 35–40 ms | independent | [R34] |
| Mainstream MR | photon-to-photon | 30–60 ms | test house | [R68] |
| Consumer VR | motion-to-photon | 21–42 ms raw; 2–13 ms post-prediction | independent | [R66] |
| Meta passthrough API | capture latency | 20–40 ms | vendor doc | [R36] |

**Contradiction X-03, and the most important observation in this report:** the camera path alone
can consume the entire 20 ms budget [R36]. Headsets therefore render the world as it was 20–40 ms
ago and reproject at display time; the 2–13 ms post-prediction figure [R66] is the same pipeline
with latency hidden, not a faster camera. Any budget that ignores prediction is wrong.

**Contradiction X-02:** XREAL claims 3 ms motion-to-photon for One Pro [R41] against a 20 ms
standard [R35]. These are different quantities — 3-DoF display anchoring on host-powered glasses
versus a full 6-DoF AR stack — and this report does not rank devices on them.

### 6.2 An illustrative allocation (*derived*)

For a 90 Hz VST pipeline targeting 20 ms:

| Stage | Allocation | Basis |
|---|---|---|
| Camera exposure + readout | 8 ms | inside Meta's 20–40 ms window [R36] |
| ISP / encode / composite | 3 ms | `[UNVERIFIED]` |
| Perception | 4 ms | one 11.1 ms frame period, shared with rendering |
| Pose solve + late reprojection | 2 ms | `[UNVERIFIED]` |
| Display scanout | 3 ms | `[UNVERIFIED]` |
| **Total** | **20 ms** | sum (*derived*) |

This is an allocation, not a measurement. Its point is the shape: **perception gets single-digit
milliseconds.** A vision encoder at 14.9 ms [R24] does not fit; a segmentation decoder at 4.15 ms
[R70] does.

### 6.3 What fits

| Workload | Latency | Hardware | Fits a 4 ms slot? |
|---|---|---|---|
| MobileSAM decoder | 4.149 ms | Snapdragon 8 Gen 3 NPU [R70] | Marginal |
| MobileSAM decoder | 2.066 ms | Snapdragon 8 Elite Extreme Gen 6 NPU [R70] | Yes |
| ViT-B/16 encoder | 14.9 ms | SM8750 NPU, INT8 [R24] | No |
| Phi-3.5-V CLIP encoder | 103.5 ms | SM8750 NPU, INT8 [R24] | No |
| YOLO11n | 56.1 ms CPU / 1.5 ms T4 [R18] | neither is a headset | `[UNVERIFIED]` on headset NPU |

### 6.4 OST vs VST: inverted constraints

| Device | Class | Compute | Display | Binding constraint | Source |
|---|---|---|---|---|---|
| Vision Pro | VST | M2 + R1, 16 GB, 256 GB/s | 23 M px, 90/96/100 Hz | latency through capture path | [R33] |
| Quest 3 | VST | XR2 Gen 2, 8 GB | 2064×2208/eye, 120 Hz | ~2 h battery, thermals | [R37] |
| XR2 Gen 2 platform | SoC | 4+2 cores ≤2.4 GHz, 10 cameras | 3.1K×3.1K @90/eye | 2× IFE for 12 MP@90 Bayer | [R38] |
| AR1 Gen 1 | glasses | 4× 1.9 GHz | 1280×1280 @60 Hz | encode/decode concurrency | [R39] |
| AR2 Gen 1 | glasses | distributed processor + co-processor + host | — | 50% processing-power reduction | [R40] |
| XREAL One Pro | OST | XREAL X1 | 1080p/eye, 57°, 120 Hz | 87 g, no battery, host-powered | [R41] |

**VST is compute-rich and latency-poor; OST is compute-poor and latency-fast.** That inversion
explains the industry split: heavy perception on VST, almost none on OST — X1 does 3-DoF anchoring
natively and 6-DoF only with an add-on camera [R41].

### 6.5 Compression: what each technique recovers

| Model | Precision | Top-1 | Latency | Hardware | Source |
|---|---|---|---|---|---|
| ResNet50 | FP32 → PTQ INT8 | 76.7 → 76.4 | 184.01 → 48.73 ms | Galaxy S21 CPU | [R42] |
| MobileNetV2 | FP32 → PTQ INT8 | 72.8 → 72.4 | 16.74 → 6.85 ms | Galaxy S21 CPU | [R42] |
| MobileNetV3-L | FP32 | 75.1 | 13.32 ms | Galaxy S21 CPU | [R42] |
| MobileNetV3-L | PTQ INT8 | **34.5** | 6.43 ms | Galaxy S21 CPU | [R42] |
| MobileNetV3-L | QAT INT8 | 74.4 | 6.85 ms | Galaxy S21 CPU | [R42] |
| EfficientNet-B0 | FP32 → INT8 | 72.86 → 72.81 | 9.81 → 6.65 ms | CPU LiteRT | [R46] |
| ResNet50 | INT8 | 76.4 → 74.9 | — | — | [R43] |
| ResNet50 | mixed INT4/8 | 76.73 (−23% latency) | — | T4 | [R45] |
| EfficientNet-B0 | uniform 4-bit | **23.03** | — | simulated | [R46] |
| EfficientNet-B0 | 3-bit | **0.30** | — | simulated | [R46] |

Four rules follow:

1. **QAT is mandatory for depthwise-heavy backbones.** MobileNetV3's PTQ collapse to 34.5% is not
   an anomaly; it is what per-channel dynamic range does to depthwise convolutions [R42].
2. **INT8 is a 2–4× latency win at 0.05–0.3 points of accuracy** for well-behaved models
   [R42][R46].
3. **Below INT8 you are doing architecture-aware work.** Mixed precision recovered 68.98% at
   ~3.56 effective bits, but uniform 4-bit gave 23.03% [R46].
4. **Prune structurally.** Structured pruning of ResNet50 to 75.7% yielded a 2.2× speedup [R47];
   unstructured sparsity does not accelerate dense mobile hardware.

NAS is being retargeted from FLOPs to energy: H4H-NAS reports **19.11% average energy reduction**
(up to 41.72%) at equal accuracy with a 4-compute-unit hybrid NPU/CIM design [R61]. On a battery,
joules per inference is the objective.

### 6.6 Split inference

| Study | Result |
|---|---|
| Split computing (IEEE TSC 2025) | latency −73.37% to −99.39%, energy −39.97% to −94.67% vs. fully local [R57] |
| PArtNNer (ACM TECS 2024) | optimal split depends on device, radio, bandwidth and cloud load — must adapt at runtime [R56] |
| Edge-assisted mobile web AR (IEEE Network 2020) | collaborative edge/cloud beats both local-only and cloud-only [R55] |
| RL offloading (Sci. Rep. 2025) | energy to 30% of baseline while holding latency <80 ms [R58] |

80 ms [R58] is four times the MTP requirement [R35]: acceptable for a semantic query, never for
tracking. **Split by loop, not by model** — tracking local and hard-real-time, understanding
offloadable and soft-real-time.

### 6.7 Power and thermal: the honest state

No vendor publishes sustained power or throttling data for any shipping headset (`B-005`). The
closest independent measurement is a phone SoC: 1.5 B decode under **5 W**, 3 B around **4.3 W**
on a OnePlus 12 [R71].

A 2–3 B model is therefore a multi-watt sustained load — material against Quest 3's ~2 h battery
[R37]. Converting phone watts into headset budgets is not valid; the thermal path (face contact,
sealed optics, no airflow) differs. The number is an order-of-magnitude analogue, nothing more.

### 6.8 Synthesis: design choice → AR consequence

| Design choice | Buys | Costs | Verdict |
|---|---|---|---|
| Dense learned SLAM | accuracy on hard sequences [R10] | 20 GB, 20 FPS [R13] | Workstation/tethered only; violates X-01 |
| Classical VIO at 90 Hz | 3.5 cm, phone-class compute [R11] | fails textureless/dynamic scenes | Default tracking backbone |
| Distilled promptable segmentation | 4.15 ms decoder [R70] | 10–64× smaller than SAM [R15] | Production occlusion path |
| Full 3DGS rendering | photoreal, 116 FPS monocular phone [R03] | stereo + headset resolution unproven | Objects/mid-scenes with foveation |
| On-device VLM | privacy, no network [R23] | ~4.4 s per answer [R22] | Bursty, streaming output |
| Edge offload of VLM | capability | stochastic latency, privacy loss [R56][R58] | Soft-real-time only |
| INT8 + QAT | 2–4× latency [R42] | pipeline work, accuracy 0.05–0.3 pts | Default |
| Sub-4-bit weights | size | collapse without recovery [R46] | Avoid for vision backbones |

---

## 7. Applications

*Full detail: `workspace/drafts/04-applications-outlook.md`.*

### 7.1 Evidence is lopsided

| Vertical | Strength | Headline result | Source |
|---|---|---|---|
| Surgical / medical | **Strong** | weighted mean positional error **2.58 mm** (0.8–13.0), angular **1.26°** | [R52] |
| Industrial maintenance | **Moderate** | **23.61%** mean process-time saving (sd 10.21), 8 of 9 sites improved | [R54] |
| Automotive HUD | Weak | `[UNVERIFIED]` | — |
| Retail | Weak | `[UNVERIFIED]` | — |
| Education | Weak–moderate | `[UNVERIFIED — no pooled tier-1 estimate]` | — |
| Collaboration | Weak | `[UNVERIFIED]` | — |

### 7.2 The surgical caveat travels with the number

The 2.58 mm figure is real synthesis across 27 studies and 186 participants — and **all but two of
those studies were rated very low certainty** [R52]. A prospective markerless HoloLens 2 study
gives the field-realistic picture: **3.9 mm** median per-point intraoperatively, degrading to
**5.3 mm on the lower leg** and **4.3 mm on the ear**, with 5 mm coverage of only 72–86% on the
lower leg [R53].

Registration — not rendering, not detection — is the bottleneck. A 3.9 mm error is a
tracking-and-calibration problem, not a model-capacity problem. A larger network does not fix it.

### 7.3 Industrial: the spread is the finding

Individual savings were **18.34%, 28.21%, 10.39% and 37.50%** [R54]. A 10% saving and a 38%
saving are different products, and the study does not isolate which capability produced the
difference. Industrial pose accuracy on ITODD (**0.765** vs 0.988 on TUD-L [R30]) suggests the
anchoring mechanism — marker or CAD model — explains much of it.

### 7.4 Datasets

| Dataset | Scale | Task | Source |
|---|---|---|---|
| ARKitScenes | 5,048 captures / 1,661 scenes | 3D detection, depth upsampling | [R25] |
| ScanNet++ | 460 scenes, 280 K DSLR, 3.7 M+ frames | NVS, 3D semantics | [R26] |
| HOT3D | 833 min, 1.5 M frames | hand + object tracking | [R27] |
| Objectron | 15 K clips, 4 M images | 3D object detection | [R28] |
| Ego-Exo4D | 1,286 h, 740 participants | egocentric activity | [R29] |
| BOP | 7+ core datasets | 6D pose | [R30] |

**The missing benchmark is the one AR needs:** an end-to-end pipeline scored on drift, occlusion
correctness and motion-to-photon, on fixed headset hardware. Every table in this report stitches
per-component results measured on different machines. That stitching is the field's reproducibility
problem.

---

## 8. Bottlenecks and roadmap

### 8.1 Engineering gaps (close with known techniques and money, 1–3 years)

| Gap | Current state | Lever |
|---|---|---|
| Stereo neural rendering at headset resolution | 116 FPS monocular at 1.6 MP [R03]; headset ~4.6 MP/eye [R37] | Foveation, tiling, per-eye LOD; Seele already reports 6.3× speedup [R64]; ScaleGS targets XR throughput [R65] |
| INT8 deployment without accuracy loss | QAT required for depthwise models [R42] | Pipeline discipline, not research |
| On-device segmentation for occlusion | 4.15 ms decoder on NPU [R70] | Distillation + NPU compilation |
| Encoder latency | 14.3–103.5 ms spread [R24] | Model selection |

### 8.2 Research gaps (no known solution)

| Gap | Why it is fundamental | Wall |
|---|---|---|
| Sub-second assistance at 2 B+ parameters | Decode is memory-bandwidth-bound | 11 tok/s on a flagship phone [R22] |
| Drift-free tracking in dynamic, unstructured space | Mapping + motion segmentation + relocalisation under 20 ms | 20 FPS at 20 GB best case [R13] |
| Photorealistic relighting from a narrow-FOV camera | Light behind the user is never observed | 34.3° angular error [R49] |
| End-to-end AR evaluation | No composed-pipeline benchmark exists | Absence (§7.4) |
| Calibrated refusal in assistants | "I don't know" reliably is a different model, not a threshold | Not addressed by current VLM benchmarks [R21] |

### 8.3 What would change the picture

Three concrete results would move the field more than incremental accuracy:

1. **A published sustained power and thermal profile for one shipping headset.** Without it every
   architecture recommendation is conditional.
2. **A standard AR pipeline benchmark** on fixed hardware reporting drift, occlusion error and MTP
   together. Highest-leverage missing artifact in the field.
3. **A 1 B-parameter VLM at ≥50 tok/s on a headset NPU.** That single number converts the AR
   assistant from demo to interface.

### 8.4 Three-to-five-year view

| Horizon | Expect | Do not expect |
|---|---|---|
| Now–1 yr | Foveated stereo 3DGS for objects; INT8-QAT everywhere; on-device tracking of segmented objects (EdgeTAM-class [R17]) | Full-field photoreal passthrough at native resolution |
| 1–3 yr | Split-inference architectures that adapt per query [R56]; sub-1 B always-on assistants [R23] | Conversational 7 B models on glasses |
| 3–5 yr | Neural rendering as the default scene representation for captured content; hybrid classical/learned SLAM as the norm | Drift-free SLAM in arbitrary dynamic space without external infrastructure |

The direction of travel is consistent: **learning absorbs the semantic layer, classical geometry
keeps the frame loop, and the boundary moves toward the device as compression and NPUs improve.**

---

## 9. Limitations of this report

1. **No end-to-end measurement.** Every performance claim is per-component, on the hardware its
   authors used. Cross-component budget arithmetic is labelled *derived* and rests on three
   `[UNVERIFIED]` stage estimates (§6.2).
2. **Vendor data dominates device specifications.** Only Vision Pro's latency has an independent
   check [R34]. Power, thermals, hand/gaze accuracy and per-stage latency are unpublished for all
   shipping headsets.
3. **Benchmark protocols differ.** Tables carry dataset/metric/modality/hardware columns and `†`
   markers precisely because the numbers are not portable. No cross-dataset ranking is implied.
4. **A2 (cutoff 2026-11-29) excludes later work.** The rendering line in particular moves fast;
   the mobile-GS results cited here are 2026 and will likely be superseded.
5. **Thin vertical evidence.** Outside surgery and manufacturing, no tier-1 quantitative outcome
   study was located; those verticals are described structurally, with `[UNVERIFIED]` on benefit.
6. **Contradictions retained, not resolved.** X-01 (20 GB vs 16 GB), X-02 (3 ms vs 20 ms) and
   X-03 (capture vs budget) are reported as findings. Smoothing them would have produced a
   cleaner but false report.

---

## 10. Appendix — audit trail

| Artifact | Path |
|---|---|
| Scope, research questions, glossary | `workspace/research-plan.md` |
| Section drafts (4, all PASS) | `workspace/drafts/` |
| Evidence ledgers (4, ~113 claims) | `workspace/evidence/` |
| Reviews (4 + gate summary) | `workspace/reviews/` |
| Handoff chronology | `logs/handoffs.md` |
| Blockers and decisions (B-001…B-005) | `logs/blockers.md` |
| Bibliography (72 entries) | `reports/references.md` |

**Claim count:** 36 spatial, 42 interaction, 39 hardware, 18 application — **135 ledgered claims**,
of which 2 remain explicitly `UNVERIFIED` (shipping hand and gaze accuracy) and 9 carry `†`-class
`PARTIAL` protocol caveats.

**Review gate:** all four sections passed at weighted 4.00–4.70. Three required one revision
round (2.70–3.40 before); section 04 passed first time as `PASS_WITH_NOTES`, and its three notes
are carried into §7 and §8 (`workspace/reviews/review-summary.md`).
