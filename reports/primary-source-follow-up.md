> Skills invoked: orchestrating-swarms
> Agent: agent-orchestrator
> Guidelines read: AGENTS.md, research-standards.md, skills-manifest.md, STATUS.md, research-plan.md

# Deep learning in AR — first source checks

**Research date:** 2026-11-29. This follow-up checks claims in the [technical report](dl-in-ar-deep-research.md) and [executive summary](executive-summary.md) that affect tracking, latency, rendering and interaction budgets. The source IDs resolve in the [bibliography](references.md).

## Tracking and memory

| Claim checked | Value and unit | Hardware and protocol | Source | Status |
|---|---|---|---|---|
| DROID-SLAM monocular tracking on EuRoC MAV | 0.022 m average absolute trajectory error †, 20 FPS, 20G GPU memory as reported | NVIDIA RTX 3090 for timing. The DPV-SLAM authors measured the baseline memory with DROID-SLAM's open-source code. | [R73] §4, Table 3 (tier 1) | VERIFIED as reported |
| DPV-SLAM monocular tracking on the same EuRoC sequences | 0.023 m †, 50 FPS, 5.0G GPU memory as reported | NVIDIA RTX 3090 for timing. The authors' own method. The v1 preprint gives 0.024 m. | [R73] §4, Table 3 (tier 1), [R13] §4, Table 3 (tier 2) | VERIFIED as reported, version-specific |

† The source's benchmark table states the metric in metres and leaves the trajectory alignment details unspecified there. Keep comparisons within that table. [R73]

The proceedings comparison gives **2.5× the throughput** (`50 ÷ 20`) and **one-quarter of the GPU memory** (`5.0 ÷ 20`). The technical report's prose gives 2× and one-third. The DPV-SLAM table row in the report reproduces the preprint's 0.024 m. Use 0.023 m when citing the proceedings version and record both when discussing version differences. [R73][R13]

Treat the 20G result as one DROID-SLAM benchmark configuration. The authors' repository lists 11G for its demos and says its EuRoC and TUM evaluation scripts can run on a GTX 1080 Ti. Apple's listed 16 GB is total unified memory on Vision Pro M5. A deployment assessment needs a port and an application memory trace under the intended workload. [R74][R33]

## Latency

| Quantity | Value and unit | Device or setup | Source | Status |
|---|---|---|---|---|
| Head-motion-to-display target for visual presence | Under 20 ms | XR quality-of-experience guidance in a 3GPP technical report | [R35] §4.2.1, p. 20 (tier 1) | VERIFIED as a design target |
| App-facing image-capture latency | 20–40 ms | Quest 3 and 3S, Passthrough Camera API via Android Camera2 | [R36], camera specification table (tier 1) | VERIFIED as vendor documentation |
| See-through photon-to-photon latency | Approximately 11 ms on Vision Pro and 35–40 ms across three comparison headsets | OptoFidelity LED test. The authors report the minimum observed for each device. | [R34], test method and results (tier 3, original measurement) | VERIFIED as test minima |
| Controller-motion-to-display latency | 21–42 ms at movement onset and 2–13 ms later in the movement with prediction | HTC Vive, Oculus Rift, Oculus Rift S and Valve Index controllers | [R66], discussion, first two paragraphs (tier 1) | VERIFIED |

Use the app-facing camera range to budget perception input age on Quest 3 and 3S. Measure optical passthrough with a real-world light change and measure head-motion response with controlled headset motion. The cited controller experiment shows how prediction affected apparent controller lag in its own setup. The survey's comparison of these figures cannot establish a shared headset frame budget or a causal relationship between app camera latency and reprojection. [R35][R36][R34][R66]

## Rendering and interaction

| Claim checked | Value and unit | Hardware and protocol | Source | Status |
|---|---|---|---|---|
| Mobile-GS rendering on Bicycle | 116 FPS at 1600 × 1063 px | Snapdragon 8 Gen 3 GPU, single mobile view of the Bicycle scene | [R03], Figure 1a (tier 1) | VERIFIED |
| Quest 3 display and default app render resolutions | 2064 × 2208 px physical and 1680 × 1760 px at default render scale, per eye | Meta Quest 3 | [R76], screen resolution table (tier 1) | VERIFIED |
| SqueezeMe stereo avatar animation and rendering | Three avatars at 72 FPS | Standalone Quest 3, Vulkan, shared sorting across both eyes. The cited demo's per-eye render resolution was not identified. | [R75] §§4.3, 5 and 7 (tier 2) | PARTIAL, per-eye resolution missing |
| Built-in hand tracking position error | 1.22 cm for Quest Pro and 1.73 cm for Quest 3 | Robot-based evaluation of markerless tracking. Each value is the average error in the best-performing conditions. | [R77], abstract (tier 1) | VERIFIED within the reported conditions |
| Vision Pro gaze position error | 1.06° using the accessibility pointer and 0.52° averaged across two Unity rounds | Apple Vision Pro, fixation task. Accessibility used an indirect pointer proxy in see-through mode. Unity sampled at pinch events in immersive mode. | [R78] §§8–9 (tier 1) | VERIFIED for these two methods |

The headline 2.7× pixel comparison uses the physical Quest 3 panel (`2064 × 2208 ÷ (1600 × 1063)`). The default app render target is approximately **1.74×** the phone benchmark pixels per eye (`1680 × 1760 ÷ (1600 × 1063)`). Use these ratios to compare pixel counts. SqueezeMe demonstrates stereo avatar rendering on standalone hardware and shows one way to share work between eyes. [R03][R76][R75]

The hand and gaze studies replace the executive summary's blanket claim that shipping-device tracking accuracy is unpublished. Keep the device, task and method attached to the figures. The Vision Pro study leaves raw gaze precision, data loss and latency open. [R77][R78]

## On-device inference

The [independent inference review](../workspace/reviews/review-follow-up-inference.md) traces the Pixel 9 Pro response estimate, the Nanomind battery estimate, two quantisation examples and the MobileSAM decoder to their source measurements. Its findings distinguish component timing from application latency and describe the workloads behind the estimates. [R22][R23][R42][R46][R70][R80]

## Gaps

- A sustained workload profile that measures power, achieved frame rates and thermal throttling on the same headset is still needed to quantify deployment headroom. Meta documents thermal management and on-device profiling. Its developer guidance provides no workload-specific sustained power curve. [R79]
- A native-resolution, passthrough-composited AR workload with stereo splatting and sustained frame-time data remains outside the evidence found in this pass. The mobile phone and headset avatar demonstrations cover specific rendering workloads. [R03][R75]
