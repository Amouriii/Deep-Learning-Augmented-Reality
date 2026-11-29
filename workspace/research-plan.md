# Research Plan

> Agent: agent-orchestrator
> Skills invoked: planning-and-task-breakdown, orchestrating-swarms
> Status: APPROVED for Phase 2

## 1. Question

How is deep learning actually used across the augmented-reality pipeline, what does it cost in
latency, power and memory, and where does it still fail?

The report is written for a technical reader who must make build-vs-buy and
on-device-vs-edge decisions: an ML engineer or technical lead shipping an AR system, not a
first-time reader.

## 2. Scope decisions taken

`E-03` (scope) was resolved with documented defaults rather than a blocking question, because
each default is reversible and none changes a conclusion. All four are restated in the final
report's assumptions section and remain open to override.

| Decision | Default adopted | Rationale | Reversal cost |
|---|---|---|---|
| Report genre | **Engineering-oriented technical survey**: architecture taxonomy + quantitative trade-offs, not a paper-style literature review | The deliverable standards demand latency/power/hardware trade-offs and benchmark tables, which a pure survey would not carry | Low — sections are structured to survive re-framing |
| Publication cutoff | **2026-11-29** (everything fetched on that date) | Matches the working date; later work cannot be verified | Low — additive |
| Hardware coverage | **Both OST glasses and VST headsets**, treated as distinct constraint regimes | The two have different latency and power physics; covering only one would misstate the other | Low |
| Depth of maths | Mechanism-level explanation, no derivations | Decision-making needs the *why*, not proofs | Low |

## 3. Taxonomy (approved)

Six pipeline stages. Every model family is mapped to a stage, and each stage has a hard budget.

```
 S1 SENSING          S2 TRACKING            S3 UNDERSTANDING        S4 RENDERING
 cameras, IMU,   ->  VIO/SLAM, 6DoF pose, -> detection, segmentation,->  raster / splat /
 depth, eye gaze     depth, occlusion        hands, gaze, VLMs        reprojection
                          |                      |                       |
                          +------ S5 INTERACTION (gesture, speech, gaze, agent) ----+
                          |
                     S6 SYSTEMS LAYER (compression, NAS, scheduling, split inference)
```

| Stage | Primary model families | Budget driver |
|---|---|---|
| S1 Sensing | CNNs for ISP/denoise, learned stereo matching | sensor readout + ISP, 20–40 ms passthrough capture [R36] |
| S2 Tracking | CNNs, transformers, GNNs (pose graphs), implicit maps | pose-to-render, sub-20 ms motion-to-photon [R35] |
| S3 Understanding | CNNs (YOLO family), ViT (SAM/DINO line), VLMs | 10–30 Hz semantic refresh is often sufficient |
| S4 Rendering | NeRF MLPs, 3DGS rasterisation, learned reprojection | frame rate × display resolution × stereo |
| S5 Interaction | VLMs, ASR, gesture classifiers | conversational latency, not frame latency |
| S6 Systems | quantisation, pruning, distillation, NAS, partitioning | total power/thermal envelope |

## 4. Research questions

| ID | Question | Owner | Evidence file |
|---|---|---|---|
| RQ1 | Which learned components replace or augment classical geometry in tracking, and at what accuracy/compute cost? | agent-spatial | `spatial-benchmarks.md` |
| RQ2 | Is neural rendering (NeRF/3DGS) viable inside an AR frame budget, on which hardware, at which resolution? | agent-spatial | `spatial-benchmarks.md` |
| RQ3 | What is the real on-device cost of the perception stack (detect/segment/depth/pose)? | agent-interaction | `interaction-models.md` |
| RQ4 | Can a VLM run as an AR assistant within a usable interaction latency? | agent-interaction | `interaction-models.md` |
| RQ5 | How much of the latency/power budget does each optimisation (PTQ, QAT, pruning, distillation, NAS) actually recover? | agent-systems | `hardware-constraints.md` |
| RQ6 | When does split edge/cloud inference beat on-device inference, and what does it cost in robustness? | agent-systems | `hardware-constraints.md` |
| RQ7 | Where has AR demonstrably shipped with measured benefit, and what accuracy did it achieve? | agent-applications | `applications.md` |
| RQ8 | Which limitations are engineering problems and which are fundamental? | agent-applications | `applications.md` |

## 5. Section ownership and acceptance criteria

| File | Owner | Acceptance |
|---|---|---|
| `workspace/drafts/01-spatial-vision.md` | agent-spatial | Every benchmark in a table with dataset/metric/hardware; ≥1 falsification-resistant claim per subsection; explicit statement that 3DGS desktop FPS ≠ headset FPS |
| `workspace/drafts/02-semantics-interaction.md` | agent-interaction | Model-size/latency matrix; VLM token-rate arithmetic shown; occlusion mechanism consistent with §01 |
| `workspace/drafts/03-edge-systems.md` | agent-systems | Worked latency budget labelled as derived; quantisation table with accuracy deltas; OST vs VST distinguished |
| `workspace/drafts/04-applications-outlook.md` | agent-applications | Vertical-by-vertical evidence strength; dataset table; roadmap split into engineering vs. research |

## 6. Glossary (binding across sections)

| Term | Definition used here |
|---|---|
| **OST** | Optical see-through: user sees the real world through optics; virtual light is added |
| **VST** | Video see-through: cameras capture the world, the display shows a composited image |
| **MTP** | Motion-to-photon: head movement to the corresponding change in emitted light |
| **PTP** | Photon-to-photon: real-world event to its displayed representation (VST-specific) |
| **ATE** | Absolute trajectory error, metres (state whether scale-aligned) |
| **AR / AR_C** | Average recall over BOP pose metrics, averaged over datasets |
| **PTQ / QAT** | Post-training quantisation / quantisation-aware training |
| **MOE / MMAP** | Not used — avoid ambiguous abbreviations |

## 7. Known risks

| Risk | Mitigation |
|---|---|
| Vendor performance claims presented as measurements | Mark as `(vendor)` and pair with independent measurement where one exists [R34] |
| Mixing GPU and mobile numbers | Mandatory hardware column in every table |
| Comparing 3DGS FPS at different resolutions | Resolution column mandatory; state whether stereo |
| VLM latency framed as end-to-end when sources report token rates | Show the conversion arithmetic and label it derived |
| Thin evidence for education/retail/automotive | Lower claim strength; explicit `[UNVERIFIED]` rather than borrowed numbers |

## 8. Model training follow-up

The [training follow-up](../reports/model-training-and-optimization.md) extends RQ1, RQ3, RQ4 and RQ5.
It traces how each candidate was trained, which newer approaches address an AR workload, and how to
test training and deployment settings separately. The proposed first experiment uses indoor
video see-through occlusion on one headset and measures quality, temporal stability and device cost
on held-out clips. Streaming geometry and gesture-aware assistance are additional candidate tests.
