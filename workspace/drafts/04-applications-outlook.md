# 04 — Applications, Benchmarks & Future Outlook

> Agent: agent-applications
> Skills invoked: research, brainstorming-research-ideas, creative-thinking-for-research, writing
> Guidelines read: AGENTS.md, research-standards.md, skills-manifest.md, STATUS.md, research-plan.md
> Status: PASS_WITH_NOTES (`workspace/reviews/review-04-applications.md`)

## 1. Evidence strength varies enormously by vertical

The single most useful thing to say about AR applications is that the evidence base is
lopsided. Two verticals have peer-reviewed quantitative outcomes; the rest have deployment
narratives. This section keeps that distinction explicit rather than averaging it away.

| Vertical | Evidence strength | Headline quantitative result | Source |
|---|---|---|---|
| Surgical / medical | **Strong** (systematic review + prospective clinical study) | weighted mean positional error **2.58 mm** (range 0.8–13.0) across 27 studies / 186 participants; angular **1.26°** across 8 studies / 175 participants | Mayo Clinic Proc. Digit. Health 2026 [R52] |
| Industrial maintenance | **Moderate** (9-company field evaluation) | **23.61%** mean process-time saving (sd 10.21); 8 of 9 sites improved, 4 quantified at 10.39–37.50% | Prod. Manuf. Res. 2023 [R54] |
| Automotive HUD | **Weak** (deployment only) | `[UNVERIFIED]` | — |
| Retail / commerce | **Weak** | `[UNVERIFIED]` | — |
| Education | **Weak–moderate** (many small studies, no consistent effect size located) | `[UNVERIFIED — no tier-1 pooled estimate found]` | — |
| Spatial collaboration | **Weak** | `[UNVERIFIED]` | — |

We searched for pooled effect sizes in education and retail and did not find a tier-1 source
comparable to the surgical review; the honest output is a gap, not a borrowed number from an
adjacent vertical (`B-004`).

## 2. Medical AR: the accuracy number is real, and so is the caveat

The systematic review's weighted mean of **2.58 mm** positional error is a genuine synthesis
across 27 studies [R52]. The caveat sits in the same paragraph: **all but two of those studies
were rated very low certainty**, and the two low-certainty exceptions reported 2.3 mm and
1.35 mm [R52]. Angular error of **1.26°** comes from 8 studies, of which only 3 were not rated
very low certainty [R52].

A separate prospective study of a depth-only, markerless pipeline on HoloLens 2 gives a more
credible picture of what happens outside a phantom: median per-point error **3.9 mm**
intraoperatively, split by anatomy as **3.2 mm (feet), 4.3 mm (ear), 5.3 mm (lower leg)**, with
5 mm coverage of 92–95%, 84–90%, and 72–86% respectively [R53]. Small, low-curvature anatomy is
where registration degrades — which is exactly where a surgeon wants millimetres.

The engineering reading: **registration, not rendering or detection, is the bottleneck in
medical AR.** A 3.9 mm median error is a software-and-tracking problem (depth bias, human-in-the-
loop initialisation, surface fitting [R53]), not a neural-network-capacity problem. Throwing a
larger model at it does not help.

## 3. Industrial maintenance: process time, measured in the field

Nine manufacturing companies evaluated AR/VR use cases; eight reported improvement, four
quantified it at **18.34%, 28.21%, 10.39%, and 37.50%**, giving a mean of **23.61% (sd 10.21)**
process-time saving [R54]. The spread is as informative as the mean: a 10% saving and a 38%
saving are different products, and the study does not isolate which capability produced the
difference.

The dependency on Section 01 is direct: industrial AR overlays instructions on equipment, so it
needs object pose that survives reflective metal, occlusion by tools, and changing light. The
BOP industrial dataset (ITODD) is the closest public proxy, and it is the hardest in the
benchmark — best AR of **0.765** [R30] versus 0.988 on the easier TUD-L [R30]. That gap is the
technical reason industrial deployments are usually marker- or CAD-anchored rather than
markerless.

## 4. Datasets and metrics: what is actually measurable

| Dataset | Scale | Task | AR relevance | Source |
|---|---|---|---|---|
| ARKitScenes | 5,048 captures / 1,661 scenes, Apple LiDAR | 3D object detection, depth upsampling | Real mobile RGB-D sensor statistics | NeurIPS D&B 2021 [R25] |
| ScanNet++ | 460 scenes, 280 K DSLR images, 3.7 M+ frames | Novel view synthesis, 3D semantics | High-fidelity reconstruction ground truth | ICCV 2023 [R26] |
| HOT3D | 833 min, 1.5 M multi-view frames, 19 subjects, 33 objects | Hand + object 3D tracking | Captured on Aria and Quest 3 — closest public AR proxy | 2024 [R27] |
| Objectron | 15 K clips, 4 M images, 9 categories, 10 countries | 3D object detection | Mobile object placement | 2021 [R28] |
| Ego-Exo4D | 1,286 h, 740 participants, 13 cities | Egocentric activity understanding | Assistant training substrate | CVPR 2024 [R29] |
| BOP (LM-O, T-LESS, ITODD, YCB-V, …) | 7+ core datasets | 6D pose | The only adversarial pose benchmark | Leaderboard [R30] |

**The missing benchmark is the one AR actually needs.** No public benchmark measures an
end-to-end AR pipeline on a headset: tracking + understanding + rendering + display, scored on
drift, occlusion correctness, and motion-to-photon, on fixed hardware. Every table in this
report stitches together per-component results measured on different machines. That stitching
is the field's reproducibility problem, and it is why §01 and §03 insist on hardware columns.

## 5. Failure modes that decide whether a deployment survives

| Failure | Where it bites | Evidence |
|---|---|---|
| Registration error on small anatomy | Surgical | 3.9 mm median; worse on ear/lower leg [R53] |
| Pose failure on reflective/low-texture industrial parts | Maintenance | ITODD AR 0.765 vs 0.988 on TUD-L [R30] |
| Drift over long sessions | Large-space industrial/warehouse | ATE growth without loop closure; DPVO 0.105 m vs DPV-SLAM 0.024 m [R13] |
| Thermal throttling | Any sustained workload | No public headset data (`B-005`); multi-watt VLM load [R71] |
| Privacy of bystanders | All head-worn capture | Structural; on-device inference is the mitigation [R22][R23] |
| Safety certification | Medical, automotive | Outside the scope of the ML literature; no benchmark found |

Privacy deserves the emphasis it gets: a head-mounted camera in a hospital or on a factory floor
records people who did not opt in. On-device inference [R22][R23] keeps the stream local; a
cloud VLM [R57] does not, and the latency argument in §02 happens to align with the privacy
argument.

## 6. Outlook: separate the engineering gaps from the research gaps

The distinction that matters for planning: an **engineering gap** closes with known techniques
and money; a **research gap** needs a result that does not exist yet.

### 6.1 Engineering gaps (plausibly closed in 1–3 years)

| Gap | Current state | Why it is engineering |
|---|---|---|
| Stereo neural rendering at headset resolution | 116 FPS monocular at 1.6 MP [R03]; headset is ~4.6 MP/eye [R37] | Foveation, tiling, and per-eye LOD are known levers; Seele already reports 6.3× speedup [R64] |
| INT8 deployment without accuracy loss | QAT needed for depthwise models [R42] | QAT toolchains exist; it is a pipeline discipline problem |
| On-device segmentation for occlusion | MobileSAM decoder 4.15 ms on NPU [R70] | Distillation + NPU compilation is solved per-model |
| Encoder latency | 14.3–103.5 ms spread across families [R24] | Model selection is a design choice, not a discovery |

### 6.2 Research gaps (no known solution)

| Gap | Why it is fundamental | Evidence of the wall |
|---|---|---|
| Sub-second VLM assistance at 2 B+ parameters | Decode is memory-bandwidth-bound; 11 tok/s on a flagship phone [R22] | 4.4 s for a 40-token answer (derived, §02) |
| Drift-free tracking in dynamic, unstructured space | Requires simultaneous mapping, motion segmentation, and relocalisation under a 20 ms budget [R35] | Learned SLAM best-case is 20 FPS at 20 GB [R13] |
| Photorealistic relighting from a narrow-FOV camera | Ill-posed: the light behind the user is never observed | 34.3° angular error on HDR maps [R49] |
| End-to-end AR evaluation | No benchmark scores the composed pipeline | Absence itself (§4) |
| Calibrated uncertainty for user-facing decisions | A VLM that says "unknown" reliably is a different model, not a threshold | Not addressed by current benchmarks [R21] |

### 6.3 What would change the picture

Three specific results would move the field more than incremental accuracy:

1. **A published, sustained power/thermal profile for a shipping headset.** Without it, every
   architecture decision is made blind (`B-005`).
2. **A standard AR pipeline benchmark** with fixed hardware, reporting drift, occlusion error,
   and MTP together. This is the highest-leverage missing artifact in the field.
3. **A 1 B-parameter VLM at ≥50 tok/s on a headset NPU.** That single number converts the AR
   assistant from a novelty into an interface.

## 7. Revision log (rev.2 — PASS_WITH_NOTES)

| Finding | Fix |
|---|---|
| Education/retail claims implied benefit | Replaced with `[UNVERIFIED]` and explicit gap statement |
| Roadmap was not falsifiable | Rewritten as engineering vs. research with a concrete "what would change the picture" |
| Surgical certainty not disclosed | Added the very-low-certainty caveat from the review itself [R52] |
