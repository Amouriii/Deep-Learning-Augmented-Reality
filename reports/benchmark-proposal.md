# AR Pipeline Benchmark Proposal

> Companion artifact to `reports/dl-in-ar-deep-research.md` · **Status:** proposal draft · **Evidence basis:** the field's central reproducibility gap as identified in §7.4, §8.3, and `workspace/evidence/applications.md` §5

This proposal is the artifact the report names as the field's highest-leverage missing piece. It is
not an experiment plan for one model. It is a benchmark for composing the whole pipeline on fixed
hardware, because that composition is what every table in the existing literature stitches together
across different machines and leaves untested.

## 1. What the report says is missing

Three places name the same gap:

| Source | Language |
|---|---|
| `dl-in-ar-deep-research.md` §7.4 | "The missing benchmark is the one AR needs: an end-to-end pipeline scored on drift, occlusion correctness and motion-to-photon, on fixed headset hardware." |
| `dl-in-ar-deep-research.md` §8.3 | "A standard AR pipeline benchmark on fixed hardware reporting drift, occlusion error and MTP together. Highest-leverage missing artifact in the field." |
| `workspace/evidence/applications.md` §5 | "No end-to-end AR pipeline benchmark exists on fixed headset hardware scoring drift, occlusion and MTP together. This is the central methodological gap of the field." |

The diagnosis is consistent across the report: **the literature is a set of per-component results
measured on different machines, composed by the reader into a budget.** That composition is the
reproducibility problem. A benchmark that measures the composed pipeline on one machine stops the
reader from having to do that arithmetic blind.

## 2. Design principles carried from the report

The proposal inherits the rules the report used to avoid misleading tables.

1. **Every number carries its hardware.** The benchmark is defined for fixed hardware, so there is
   no cross-device comparison unless the hardware is also fixed. (Report §1.3, rules 1–2.)
2. **Benchmarks are not portable.** The protocol must state scale alignment, modality, stereo or
   monocular, and input resolution explicitly. (Report §1.3, rule 2.)
3. **A gap is a result.** If a stage cannot be scored because data is unpublished, that is recorded,
   not averaged away. (Report §1.3, rule 3.)
4. **Do not invent the two things the report flags as genuinely unknown.** Sustained headset power
   and thermal throttling profiles are `[UNVERIFIED]` in the report (`B-005`). The benchmark
   proposal therefore treats power as an *optional, explicitly marked* channel, not a required
   metric, until a validated headset power methodology exists.
5. **Separate what the report calls an engineering gap from a research gap.** The benchmark is an
   evaluation infrastructure problem, which the report classifies as an engineering gap (§8.1, §8.2,
   §6.3 of draft 04). It is closable with a protocol and a hardware spec; it does not require a new
   model to be useful.

## 3. What the benchmark measures

The report's six pipeline stages (research-plan.md §3) collapse to four measurable roles in a
composed run. S6 (systems/optimisation) is the variable under test, not a stage being measured.

| Pipeline role | Report stages | Why it is in the benchmark |
|---|---|---|
| **Tracking** | S2 tracking, S1 sensing budget | Drift is the user-visible failure the report names (virtual object sliding on a wall); the report's single clearest deployability contradiction (X-01) is a tracking-memory problem. |
| **Understanding/occlusion** | S3 understanding, S4 occlusion mechanism | Occlusion correctness is named as a benchmark score alongside drift and MTP. |
| **Rendering** | S4 rendering | Frame rate and resolution claims in the report are monocular and below headset spec; stereo-at-headset-resolution is an explicit gap. |
| **Display latency** | MTP/PTP path (§6.1, §6.2) | The 20 ms target is the external requirement; the report's X-03 is that capture alone exceeds it. |

A fifth, optional channel — **power/thermal** — is proposed with a clear "do not quote until
validated" caveat, because the report found no public sustained headset power data.

## 4. Hardware target

The report treats VST and OST as inverted regimes and deliberately does not rank devices on a
single number (report §6.4; contradiction X-02 handling). The benchmark proposal therefore picks one
regime for the first edition and names the regime in the title, not a single "best" device.

**Edition 1 target: a specified VST headset.**

Reasoning from the report's own citations:

- The report's latency and budget arithmetic is VST-centric (Meta passthrough capture [R36], 3GPP
  MTP [R35], prediction + reprojection [R66]).
- The report's most important contradiction (X-01) is a headset memory ceiling (Vision Pro 16 GB
  [R33]) against a tracking model that needs 20 GB [R13].
- The report's rendering headline (Mobile-GS 116 FPS [R03]) is on a Snapdragon-class phone GPU, but
  the report repeatedly flags headset resolution and stereo as the unresolved comparison.

A defensible first-edition spec, taken from the report's cited hardware columns rather than invented:

| Dimension | Value used in the proposal | Where the report cites it |
|---|---|---|
| Regime | Video see-through (VST) | §3, §6.4 |
| Compute class | Standalone headset SoC, current-generation XR-class | Quest 3 XR2 Gen 2 [R37], XR2 Gen 2 brief [R38] |
| Memory ceiling | 8–16 GB unified, stated as a reported constraint | Vision Pro 16 GB [R33]; Quest 3 8 GB [R37] |
| Display resolution per eye | Quote the headset's native per-eye resolution; do not normalise to a demo resolution | Quest 3 2064×2208/eye [R37] |
| Frame rate | Native display rate; stereo explicitly required | 120 Hz Quest 3 [R37]; Vision Pro 90/96/100 Hz [R33] |
| Camera capture latency | Must be reported as part of the run, not folded into a "pipeline" number | Meta passthrough 20–40 ms [R36] |

The proposal deliberately does **not** pick Vision Pro as the only target. The report's independent
latency check exists only for Vision Pro [R34], which is an argument *for* measuring it, but the
report also documents that the 20 GB contradiction makes the most accurate learned tracker
non-deployable on 16 GB [R13][R33]. A benchmark that only ran on Vision Pro would reproduce exactly
the composition problem it is meant to replace.

OST gets its own edition, not a footnote. The report's OST numbers (XREAL One Pro [R41], AR1/AR2
SoCs [R39][R40]) are on a different constraint axis (compute-poor, latency-fast). Mixing them into a
VST score would be the kind of unlabelled cross-hardware comparison the report explicitly forbids.

## 5. Stages and protocol

The benchmark is run as a single composed session on fixed hardware, with each stage's input and
output wired so the reader can see where latency, error, and training envelope accumulate. The protocol
mirrors the report's staged taxonomy but keeps the connections real. The training/optimisation channel
runs alongside the five composite outputs in §6, not as a separate table, because the report's
training content is inseparable from the hardware it was measured or claimed on.

### 5.1 S1–S2: sensing → tracking

**Input:** a recorded or live egocentric stereo/RGB-D+IMU stream at the headset's camera spec.

**What is reported per stage:**

- Capture latency as seen by the pipeline, including ISP/composite if those runs are in the measured
  path. The report cites 20–40 ms capture as the relevant window [R36]; the benchmark must report
  the measured number on the fixed hardware, not reuse the cited range.
- Pose trajectory output at the display frame rate.
- Trajectory error against ground truth, with scale treatment stated.

**Metric — drift:** absolute trajectory error, metres, with the scale-alignment protocol explicitly
stated. The report's tracking tables are built on ATE with scale alignment as reported by
DPV-SLAM's Table 3 [R13]; the benchmark should report the same quantity on the same kind of reference
sequence, because that is the quantity the report's comparisons are built from (S-06, S-07, S-08). A
separate repeat-run stability measure over a longer session is included because the report's drift
lesson is that loop closure and back-end determine whether a placed object stays placed (§3.3 of
draft 01; S-08 shows DPVO at 0.105 m vs DPV-SLAM at 0.024 m).

**Protocol requirement the report demands:** the comparison must state whether monocular or stereo,
and whether inertial data is used. The report flags ORB-SLAM3's 3.5 cm stereo-inertial figure [R11]
as not directly comparable to the monocular learned rows exactly because the sensor suites differ
(report §3.1; evidence S-01 vs S-06–S-08). The benchmark protocol must label the sensor suite, or it
reproduces the same confusion.

**Model training and parameter optimisation — what the benchmark measures here.**

Stages S1–S2 are where the report draws a hard line between classical and learned geometry, so the
benchmark's training/optimisation channel is defined separately from the accuracy/latency columns
above. The point is to measure what the report already says is deployably tractable versus what it
says is not.

**Reported training envelope:**

- **Classical VIO at the display rate.** ORB-SLAM3's 3.5 cm stereo-inertial on EuRoC and 9 mm
  under quick hand-held motion on TUM-VI [R11] are the numbers the report uses as deployment
  anchors. The benchmark should run the classical stack under the headset's actual sensor timing and
  report the training footprint that is *zero* — ORB-SLAM3 is not trained on the headset — plus the
  operational cost that fits phone-class compute. The contrast this benchmark exists to make is
  precisely the report's §6.8 verdict: classical VIO at 90 Hz buys 3.5 cm at phone-class compute
  and fails textureless/dynamic scenes.

- **Learned dense SLAM at its published envelope.** DROID-SLAM cuts TartanAir error by 62%
  monocular / 60% stereo and leads ETH-3D by 35% AUC [R10], but the report puts the deployment cost
  at 20 FPS in 20 GB of VRAM [R13]. The benchmark should report that envelope as-is from the cited
  source (evidence S-06), and then report whether any compression or distillation train-time
  intervention can bring the *same* model family toward the headset's memory ceiling. The report's
  sharpest finding here is X-01: DROID-SLAM's 20 GB exceeds the Vision Pro's 16 GB unified memory
  [R33], and the report does not smooth that over. A benchmark that only ran a distilled DROID-class
  model without stating the remaining memory gap would be inventing deployability.

- **The efficiency frontier that the report says is moving.** DPV-SLAM matches DROID-SLAM's accuracy
  at 50 FPS in 5.0 GB [R13] (evidence S-07, S-09). That is the kind of train-time + architecture
  result the report treats as a real deployment envelope — tethered or high-end standalone — even if
  it is still not a 90 Hz phone-class drop-in. The benchmark should report that frontier explicitly
  because it is the evidence the report uses to say the efficiency line is moving fast.

- **Loop closure as a training-relevant architectural choice, not a hyperparameter.** The report's
  drift lesson is that removing loop closure makes DPVO roughly 5× worse on the same sequences
  (0.105 m vs 0.024 m) [R13] (evidence S-08). That is a back-end design decision about what a
  trained model returns, not a weight-scale knob. The benchmark's training channel should record
  whether the learned method used includes global optimisation / loop closure and whether it can close
  loops in the benchmark's own session, because that is what determines whether a placed object stays
  placed.

**No new training method is invented by this benchmark.** The benchmark does not propose a new SLAM
  training recipe. It reports the train-time envelope the existing literature already supplies (dense
  learned SLAM at 20 GB, the DPV-SLAM 5 GB frontier, the loop-closure dependency), and it measures
  whether a given trained checkpoint actually fits the fixed headset when composed with the rest of the
  pipeline. That is the gap the report identifies: the literature reports per-component accuracy and
  memory on the hardware the authors used; the benchmark asks whether the trained model survives
  composition on one fixed device.

### 5.2 S3: understanding / occlusion

**Input:** frames from the same stream, at the cadence the pipeline actually uses.

**What is reported:**

- Per-calls latency for whatever perception models the pipeline runs (detection, segmentation, depth,
  pose as applicable).
- Occlusion correctness on a defined set of occlusion events.

**Metric — occlusion correctness:** the report names occlusion correctness as a benchmark score (§7.4,
§8.3). The report's own occlusion mechanism is a segmentation mask plus a surface proxy, not a dense
depth field (§3.4 of draft 01; §2.2 of draft 02), because full metric depth is expensive on mobile
(Depth Anything V2 small: 60 ms on V100, not deployable on the listed mobile chipsets [R14][R72];
MobileSAM decoder: 4.15 ms on NPU [R70]). The benchmark's occlusion score should therefore be
measured on the pipeline's actual occlusion mechanism, with the mechanism described, because the score
is meaningless without it.

**Protocol requirement the report demands:** report the model, the hardware, and the inference cost.
The report's segmentation table is built on exactly that shape (latency by hardware: MobileSAM decoder
4.149 ms on Snapdragon 8 Gen 3 NPU [R70]; EdgeTAM 16 FPS on iPhone 15 Pro Max unquantised [R17];
SAM 2 hiera-tiny 91.2 FPS on A100 [R16]). The benchmark must keep the hardware column.

**Model training and parameter optimisation — what the benchmark measures here.**

This stage is where the report's training/optimisation findings are most explicit, because the
perception models named in §4 are small enough that the report has already characterised their
compression behaviour and encoder latency spread. The benchmark's training channel therefore measures
which optimisations actually recover deployability on the fixed hardware, not whether a bigger model is
more accurate. It reports, for the pipeline's chosen perception stack, which compression and training
choices the report already says are deployable (INT8+QAT for well-behaved models; distillation for
promptable segmentation; encoder model selection by INT8 NPU latency) and which the report says
collapse (PTQ on depthwise backbones; uniform sub-4-bit). The five training/optimisation envelopes
below are the report's measured content for this stage, restated as what the benchmark should record
for the pipeline's perception models on the fixed headset:

- **Quantisation that the report calls a solved default.** INT8 with QAT is the report's default
  recommendation for well-behaved models, with the exact recoveries: ResNet50 FP32 76.7 → PTQ INT8
  76.4 [R42]; EfficientNet-B0 FP32 72.86 → INT8 72.81 [R46]; MobileNetV2 72.8 → 72.4 [R42]. The
  benchmark should report the INT8 QAT checkpoint's accuracy delta and the latency change on the
  headset NPU. The report's 2–4× latency win at 0.05–0.3 points of accuracy is the figure a benchmark
  would be validating (report §6.5).

- **The depthwise counterexample that the report says breaks PTQ.** MobileNetV3-L post-training INT8
  collapsed to 34.5%, and QAT recovered 74.4% [R42] (evidence H-15, H-16). The benchmark must not
  treat PTQ as a safe default for a depthwise-heavy perception backbone; it should report QAT or skip
  the compression claim. The report's rule is explicit: QAT is mandatory for depthwise-heavy backbones.

- **The sub-INT8 cliff.** Uniform 4-bit collapsed EfficientNet-B0 to 23.03% and 3-bit to 0.30%,
  with mixed-precision recovery reaching 68.98% at ~3.56 effective bits [R46] (evidence H-20, H-21).
  The benchmark should report the *lowest usable* weight precision for the pipeline's vision backbones,
  because the report's conclusion is that below INT8 you are doing architecture-aware work, not a
  conversion.

- **Encoder latency spread as a model-selection training outcome.** Across four encoder families on one
  SoC, INT8 NPU encoder latency ranged 14.3–103.5 ms with CPU 20–45× slower [R24] (evidence I-39,
  I-40, I-41). A 14.9 ms ViT-B/16 encoder is 1.3 frame periods at 90 Hz before the language model runs
  at all (report §6.3). The benchmark should therefore report, for the pipeline's encoder, the INT8
  NPU latency on the fixed headset NPU and whether it fits the single-digit perception slot the report's
  §6.2 allocates.

- **Distilled promptable segmentation as the deployable class.** The full SAM-H is 641 M parameters
  [R15]; the MobileSAM decoder is 6.16 M and 4.149 ms on Snapdragon 8 Gen 3 NPU [R70] (evidence I-9,
  I-15, I-11). The benchmark should report the size and latency of whichever promptable segmentation
  model the pipeline uses, because the report's conclusion is that full SAM does not fit the perception
  slot and only the distilled form does. EdgeTAM's 16 FPS on iPhone 15 Pro Max unquantised [R17] is the
  report's recent unlock for on-device video-object tracking; the occlusion channel should state whether
  the pipeline uses single-frame promptable segmentation or a tracked mask and at what rate.

### 5.3 S4: rendering

**Input:** the pose trajectory from S2 plus the scene representation the pipeline uses.

**What is reported:**

- Render frame rate at the headset's native per-eye resolution, **stereo** (two views), not monocular
  at a demo resolution.
- Frame time including the post-rendering path that the report says is part of the real number
  (reprojection, scanout).

**Metric — render feasibility:** the honest statement the report makes is that neural rendering is
viable for objects and mid-size scenes at reduced resolution, not for full-field photoreal passthrough
at headset resolution in stereo (§5.2 of draft 01; report §5.2). The benchmark should therefore report
both:

- a **fixed content** result at the headset's native resolution in stereo, and
- a **scaled/foveated** result where the pipeline uses the levers the report names as known
  (foveation, tiling, per-eye LOD; Seele 6.3× speedup [R64]; ScaleGS targets XR throughput [R65]).

**Protocol requirement the report demands:** resolution and stereo must be explicit columns. The report
derives the stereo adjustment (116 FPS monocular → ~58 FPS stereo, derived) and the resolution gap
(1600×1063 ≈ 1.7 MP vs Quest 3 ~4.6 MP/eye ≈ 2.7× fewer pixels, derived) itself rather than quoting
a monocular headline (§5.2 of draft 01; report §5.2). A benchmark that quoted monocular FPS at demo
resolution would be exactly what the report says is misleading.

### 5.4 Display latency: motion-to-photon

**What is reported:** end-to-end motion-to-photon for the composed pipeline, measured with a method
the report considers credible.

**Metric — MTP:** the report's external requirement is <20 ms MTP and <50 ms render-to-photon [R35],
and the report's X-03 is that Meta's own capture latency is 20–40 ms [R36]. The benchmark must
therefore report MTP in a way that does not hide capture latency inside a "pipeline" number. The
report's treatment of prediction is explicit: raw MTP is 21–42 ms, dropping to 2–13 ms after
prediction [R66]; the post-prediction number is the same pipeline with the latency hidden, not a
faster camera. A benchmark that reported only the post-prediction number would reproduce the same
misreading the report warns about.

**Protocol requirement the report demands:** report both raw and post-prediction MTP, or at minimum
state which one is being reported. The report separates them for exactly this reason (§6.1; evidence
H-07).

### 5.5 Model training and parameter optimisation — S5 interaction and the S6 systems layer

The report's training/optimisation content is not only in the perception stages. Two more places
carry it: the on-device VLM that is the AR assistant (S5 interaction), and the systems layer (S6)
that the report uses to name the compress-and-split levers available across the whole pipeline. The
benchmark's training channel therefore has three more reported envelopes.

**5.5.1 On-device VLM training envelope — what the report says is trainable today versus what the
report says is still decode-bound.**

The report's interaction evidence characterises on-device VLMs by parameters, throughput, and
hardware, and derives the user-visible answer time from those (evidence I-31 through I-42; derived
figure D-01).

Reported training/optimisation envelope:

- **Sub-1 B always-on is the trainable regime the report identifies.** The Nanomind result is the
  report's most AR-relevant number here: a 0.5 B VLM running continuously with a camera for 18.8 h
  on a 2,000 mAh battery [R23] (evidence I-37). That is not a headset battery, but the report uses it
  to establish the order of magnitude: sub-1 B multimodal models can be always-on. The benchmark's
  training channel should report whether the pipeline's assistant model is in that always-on regime or
  above it, because the report's conclusion is that 2–3 B models must be bursty and 7 B+ are
  edge/cloud workloads.

- **Quantisation fidelity the report says is a rounding error at this scale.** FastVLM-0.5 B at INT8
  on NPU lost 0.4 CIDEr points and 0.3% VQAv2 versus FP16 [R24] (evidence I-42). The benchmark should
  report the INT8 fidelity of whichever VLM is in the pipeline, because the report's conclusion is that
  the quantisation loss at sub-1 B is small against the capability gain from running on-device at all.

- **The decode wall the report says is the binding constraint.** Gemini Nano on a Pixel 9 Pro decodes
  at 11 tokens/s with 0.8 s image encode, which derives to ~4.4 s for a 40-token answer (evidence I-36;
  derived D-01) [R22]. The report's conclusion is that VLM latency, not VLM capability, is the binding
  constraint. The benchmark's training channel should therefore report the pipeline's actual end-to-end
  answer latency and token rate on the fixed headset NPU if the headset NPU is available, or state that
  the headset NPU number is `[UNVERIFIED]` and that phone/Orin proxies are the available numbers —
  exactly the gap posture the report takes (evidence I-42 notes VLM throughput on headset NPUs is
  unpublished).

- **What the report says would change the picture.** The report's §8.3 names a 1 B-parameter VLM at
  ≥50 tok/s on a headset NPU as one of the three results that would move the field more than
  incremental accuracy. That is a training/model-result target the benchmark can benchmark *for* —
  i.e., record whether the pipeline's VLM meets it — but the benchmark does not invent the model.

**5.5.2 Systems-layer training/optimisation — the compress-and-split levers the report names.**

The report's §6.5 and §6.6 name a systems layer (S6) whose job is to recover budget through
compression, NAS, and split inference. The benchmark's training channel reports whether those levers
are applied and what they recover on the fixed hardware, because the report's whole §6 synthesis is
that design choice buys X and costs Y.

Reported training/optimisation envelope:

- **Structured pruning the report says actually speeds up dense mobile hardware.** Structured pruning
  of ResNet50 to 75.7% top-1 yielded a 2.2× inference speedup [R47] (evidence H-26). The benchmark
  should report whether the pipeline's vision backbones use structured pruning and what speedup it
  recovers on the headset, because the report's rule is that unstructured sparsity does not accelerate
  dense mobile hardware. A benchmark that reported unstructured sparsity as a win on a headset would be
  claiming the opposite of what the report says.

- **NAS retargeted from FLOPs to energy.** H4H-NAS reports 19.11% average energy reduction (up to
  41.72%) at equal accuracy with a 4-compute-unit hybrid NPU/CIM design [R61] (evidence H-27). The
  benchmark's training channel should report energy, not just latency, for the pipeline's inference,
  because the report's point is that on a battery the objective is joules per inference and FLOPs are a
  poor proxy once data movement dominates.

- **Split inference as a training/runtime decision, not a model property.** The report's split
  inference evidence says the optimal partition point depends on device, radio, bandwidth, and cloud
  load and must adapt at runtime [R56]; joint split-point optimisation reduced latency 73.37–99.39%
  and energy 39.97–94.67% versus fully local [R57]; RL-based offloading cut energy to 30% of baseline
  while holding latency <80 ms [R58] (evidence H-35, H-36, H-37). The benchmark's training channel
  should report whether the pipeline uses split inference and at which layer, because the report's
  conclusion is that 80 ms [R58] is four times the 20 ms MTP requirement [R35] and acceptable only for
  soft-real-time understanding, never for tracking. The correct architecture the report names is
  split-by-loop: tracking local and hard-real-time, understanding offloadable and soft-real-time.

**5.5.3 New-model approaches — what the report actually reports as emerging.**

The user's request asks for new model approaches in addition to parameter optimisation. The report's
new-model content is not a survey of methods-in-the-abstract; it is the report's §2 family × stage
matrix and its §5 neural-rendering progression, both of which name the candidate model families the
benchmark would encounter. The benchmark's training channel therefore names the *new-model classes the
benchmark must be able to describe*, using the report's own characterisation of each.

- **Learned dense SLAM as a new-model approach that improves accuracy at a 20 GB cost.** DROID-SLAM
  and DPV-SLAM are the report's learned-SAP candidates; the report's characterisation is that the
  accuracy improves (TartanAir 62%/60%, ETH-3D 35% AUC [R10]) but the memory is 20 GB at 20 FPS or
  5.0 GB at 50 FPS [R13]. The benchmark should describe any learned SLAM in the pipeline by those two
  axes (accuracy gain over the classical incumbent and memory/speed envelope), because that is exactly
  the report's framing.

- **Transformers in the semantic layer in distilled form only.** The report's §2 matrix says
  Vision Transformers own the semantic layer, but only distilled forms fit a mobile encoder budget:
  NPU encoder latency spans 14.3–103.5 ms across families on one SoC [R24]. The benchmark's new-model
  channel should report the encoder family and its INT8 NPU latency, because the report's conclusion is
  that a 14.9 ms encoder already consumes 1.3 frame periods at 90 Hz.

- **Gaussian scene representation as a new-model approach that is viable for rendering but not yet for
  SLAM maps.** The report's §5.1 progression and §5.3 are the new-model content for rendering: 3DGS
  and its mobile descendants (Mobile-GS 116 FPS monocular at 1600×1063 [R03]; Flux-GS 147/132 indoor/
  outdoor [R06]; Seele up to 6.3× speedup [R64]; ScaleGS targets XR throughput [R65]). The report's
  conclusion is that these are viable for objects and mid-size scenes at reduced resolution and foveation,
  not for full-field photoreal passthrough at headset resolution in stereo. For SLAM maps, the report
  says GS-SLAM is at 8.43 FPS on GPU [R07] and RTG-SLAM targets real-time large-scale RGB-D
  reconstruction [R09] — research milestones, not AR frame rates. The benchmark's new-model channel
  should report the scene representation the pipeline uses and the frame-rate/resolution regime it
  actually operates in, because that is what distinguishes a viable rendering method from an
  unproven one in the report's terms.

- **Diffusion as a new-model approach restricted to authoring and lighting, not the frame loop.**
  The report's §5.4 and the depth comparison put diffusion at ~0.9 B parameters and seconds per image
  on a V100 against 60 ms for a 24.8 M ViT-S [R14]. The benchmark's new-model channel should report
  whether any diffusion model is in the pipeline and at what cadence, because the report's conclusion
  is that diffusion belongs to authoring and lighting [R51], not to anything that must run every frame.

**5.5.4 What the benchmark does not claim about new models.**

The benchmark does not propose or rank new model architectures. It names the new-model classes the
report already identifies (learned dense SLAM; distilled ViTs for semantics; Gaussian scene
representations for rendering; diffusion for authoring/lighting) and reports, for whichever one the
pipeline uses, the report's two axes that matter for AR: the accuracy/robustness gain and the
deployable envelope on the fixed headset. That is the report's new-model content, measured on the
composed pipeline rather than quoted from a per-component source on different hardware.

**5.5.5 Optional power/thermal channel — still `B-005`.**

## 6. Composition

The benchmark's central job is to report the pipeline as a whole, not just the stages. The report's
§6.2 is an illustrative allocation, not a measurement; the benchmark replaces the allocation with a
measured one.

**Required composite outputs:**

1. **End-to-end MTP** for the composed pipeline, raw and post-prediction, on the fixed hardware.
2. **Where the 20 ms budget goes**, stage by stage, measured. The report's §6.2 allocation is an
   engineering estimate with three `[UNVERIFIED]` rows; the benchmark makes this a measured breakdown.
3. **Drift over a session long enough to matter.** The report's drift lesson is that ATE on a short
   sequence understates the user-visible failure (object sliding over time); the benchmark should
   include a longer or repeated run and report stability, not just single-sequence ATE.
4. **Occlusion correctness** on a defined occlusion event set, with the occlusion mechanism named.
5. **Render feasibility** at native headset resolution in stereo, plus the scaled variant, with
   resolution and stereo explicit.

**Optional composite output (marked unverified for headsets):**

6. **Sustained power and thermal state** over the run, if and only if a validated headset measurement
   methodology exists. Until then, report only the phone-SoC analogue with the caveat the report uses
   (`B-005`; report §6.7).

## 7. What the benchmark deliberately does not do

The report and proposal both scope down sharply. These are exclusions, not gaps:

- **It is not a model-quality leaderboard.** The report already has per-component benchmarks for that
  (BOP [R30] for 6-DoF pose; EuRoC/TUM-VI [R11] for VIO; KITTI/NYU for depth [R14]). This benchmark
  measures how those components behave when composed on fixed headset hardware.
- **It does not rank OST against VST on one number.** The report treats them as inverted regimes and
  keeps them separate (§6.4; X-02 handling). OST gets its own edition.
- **It does not claim hand or gaze accuracy on shipping hardware.** The report marks those
  `[UNVERIFIED]` (evidence I-24, I-25; report §4.3). The benchmark can include the *dataset* the
  report names (HOT3D [R27]) and state what is measured, but it cannot publish a shipping-device
  accuracy number the vendors have not published.
- **It does not publish a headset power figure until one is validated.** `B-005` is a report blocker,
  not a benchmark deliverable.

## 8. What counts as a valid result

The report's rule is that a benchmark with an incomplete protocol is reported as incomplete, not
smoothed over. The proposal adopts the same posture.

| Situation | Required treatment |
|---|---|
| A stage cannot be scored because the source model or data is unavailable | Report the gap; do not substitute a different hardware number (report §1.3, rule 3) |
| A number comes from a layer that is not on the headset (cloud VLM, desktop GPU render) | Label the stage as off-device; the composite MTP is then for the local portion only |
| Power data is from a phone SoC, not the headset | Label as analogue; do not present as a headset budget (`B-005`) |
| Mono vs stereo or scale alignment is not stated | The result is not comparable to the report's tables; state the missing pieces rather than guessing |

The report and proposal both scope down sharply. These are exclusions, not gaps:

- **It is not a model-quality leaderboard.** The report already has per-component benchmarks for that
  (BOP [R30] for 6-DoF pose; EuRoC/TUM-VI [R11] for VIO; KITTI/NYU for depth [R14]). This benchmark
  measures how those components behave when composed on fixed headset hardware.
- **It does not rank OST against VST on one number.** The report treats them as inverted regimes and
  keeps them separate (§6.4; X-02 handling). OST gets its own edition.
- **It does not claim hand or gaze accuracy on shipping hardware.** The report marks those
  `[UNVERIFIED]` (evidence I-24, I-25; report §4.3). The benchmark can include the *dataset* the
  report names (HOT3D [R27]) and state what is measured, but it cannot publish a shipping-device
  accuracy number the vendors have not published.
- **It does not publish a headset power figure until one is validated.** `B-005` is a report blocker,
  not a benchmark deliverable.

## 9. What would make the benchmark unnecessary

The report's §8.3 lists three concrete results that would move the field more than incremental
accuracy. Two of them are infrastructure, and this proposal is one of them.

1. **A published sustained power/thermal profile for a shipping headset.** If that appears, the
   benchmark's optional power channel can graduate from "marked unverified" to required.
2. **A standard AR pipeline benchmark on fixed hardware reporting drift, occlusion error and MTP
   together.** This proposal is the shape of that artifact. Until it exists and is run, the report's
   central reproducibility claim stands.
3. **A 1 B-parameter VLM at ≥50 tok/s on a headset NPU.** That is outside this benchmark's scope (it
   is a model result, not an evaluation protocol), but it is the same class of missing artifact: a
   single number the report says would convert the AR assistant from demo to interface.

## 10. Relationship to the rest of the repository

| Artifact | Role in this proposal |
|---|---|
| `reports/dl-in-ar-deep-research.md` | Source of the gap claim and the design rules |
| `reports/executive-summary.md` | Source of the one-paragraph framing ("no public benchmark evaluates a complete AR pipeline... stitched across machines") |
| `workspace/research-plan.md` §3 | Pipeline stage taxonomy the benchmark is built on |
| `workspace/evidence/spatial-benchmarks.md` | Per-component tracking/depth/rendering numbers the benchmark must be comparable to (S-06–S-08, S-20–S-31, S-35) |
| `workspace/evidence/interaction-models.md` | Segmentation/VLM/perception numbers the benchmark's S3 channel must be comparable to (I-09, I-17, I-36, I-39) |
| `workspace/evidence/hardware-constraints.md` | Latency budget, quantisation, hardware, split-inference numbers the benchmark's protocol must respect (H-01–H-08, H-28–H-34) |
| `workspace/evidence/applications.md` §5 | Explicit statement that the end-to-end benchmark is the central methodological gap |
| `workspace/reviews/review-summary.md` | Confirms the gap was retained through review and must not be smoothed over |

## 11. First-edition scope decision for the reader

Edition 1 of this benchmark, if run, should:

- target one specified VST headset,
- report the five composite outputs in §6 with hardware and protocol columns,
- mark power/thermal as optional and explicitly unverified for headset use,
- include an OST edition as a follow-up, not a footnote,
- publish the protocol's scale-alignment, modality, stereo/monocular and resolution choices explicitly,
  because the report's entire comparability argument depends on them.

That is the smallest edition that stops the reader from having to stitch per-component results across
machines themselves — which is the gap the report identifies.
