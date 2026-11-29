# 02 — Semantic Understanding & Human–AR Interaction

> Agent: agent-interaction
> Skills invoked: research, ml-paper-writing, writing, verification-before-completion
> Guidelines read: AGENTS.md, research-standards.md, skills-manifest.md, STATUS.md, research-plan.md
> Status: rev.2 — PASS (`workspace/reviews/review-02-interaction.md`)

## 1. The asymmetry that defines this layer

Tracking (Section 01) must run every frame. Understanding does not. A user does not need object
labels refreshed at 90 Hz; they need them when they look at something, and they need a
conversational answer in about a second. That asymmetry is the single most important design fact
in this section: **the perception model can be 10× more expensive than the tracker if it runs at
3 Hz instead of 90 Hz.**

Two costs are therefore tracked separately below: per-inference cost (what one call costs) and
refresh cost (what the cadence costs per second).

## 2. Detection and segmentation

### 2.1 Detection is cheap; segmentation is not

| Model | Task | Params | mAP50-95 (COCO) | Latency | Hardware | Source |
|---|---|---|---|---|---|---|
| YOLO11n | detect | 2.6 M | 39.5 | 56.1 ms | CPU (ONNX) | survey, Table 3 [R18] |
| YOLO11n | detect | 2.6 M | 39.5 | 1.5 ms | T4 TensorRT | survey, Table 3 [R18] |
| YOLOv8n | detect | 3.2 M | 37.3 | 80.4 ms | CPU (ONNX) | survey, Table 3 [R18] |
| YOLOv8n | detect | 3.2 M | 37.3 | 0.99 ms | T4 TensorRT | survey, Table 3 [R18] |
| MobileSAM | promptable seg | 10.1 M | — (not mAP) | ~12 ms | GPU | Ultralytics docs [R69] |
| MobileSAM (decoder) | promptable seg | 6.16 M (decoder) | — | 4.149 ms | Snapdragon 8 Gen 3 NPU | Qualcomm AI Hub [R70] |
| EdgeSAM | promptable seg | 9.58 M | — | — | — | SAM-variants survey [R15] |
| SAM 2 (hiera-tiny) | video seg | 38.9 M | — | 91.2 FPS / ~11 ms | A100 | SAM 2 repo [R16] |
| EdgeTAM | on-device track-anything | — | — | 16 FPS / 62.5 ms | iPhone 15 Pro Max, unquantised | CVPR 2025 [R17] |

Three readings matter for AR:

1. **The CPU/GPU gap is enormous and is the real mobile signal.** YOLO11n is 37× slower on CPU
   than on a T4 [R18]. A headset without an NPU path is not running detection at 30 Hz.
2. **Promptable segmentation is usable only in its distilled forms.** MobileSAM's 10.1 M
   parameters and 12 ms GPU figure [R69], and its 4.15 ms NPU decoder [R70], are what make
   tap-to-select viable. The full SAM family is 10–64× larger (SAM-H: 641 M parameters
   [R15]).
3. **Video-object tracking on-device is the recent unlock.** EdgeTAM runs promptable tracking at
   16 FPS on an iPhone 15 Pro Max without quantisation, claimed 22× faster than SAM 2 [R17].
   That is the first credible "stick a mask to a moving object" primitive for phone AR.

### 2.2 Segmentation is also the occlusion mechanism

Section 01 concluded that full metric depth is expensive. The cheaper occlusion path is:
segment the occluder, estimate a coarse depth ordering or plane fit, and depth-test the virtual
object against it. This is consistent with the pipeline described in §01.4 — a mask plus a
surface proxy, not a dense depth field. The engineering consequence is that a segmentation
model's mask **boundary quality** matters more than its mAP; a 1–2 px halo around a hand is
visible as light leaking over fingers.

## 3. Hands, body and gaze

| Signal | Public data | Deployed sensors | Verified accuracy on AR hardware |
|---|---|---|---|
| Hand pose | HOT3D: 833 min, 1.5 M multi-view frames, 19 subjects, 33 objects, captured on Project Aria and Quest 3 [R27] | Quest 3 head + hand tracking, controller-free [R37] | `[UNVERIFIED — no published mm-level error on Quest 3]` |
| Body pose | Ego-Exo4D: 1,286 h, 740 participants, 13 cities, ego+exo video with gaze/IMU/point clouds [R29] | Vision Pro: 6 world cameras, 4 IMUs [R33] | `[UNVERIFIED]` |
| Eye/gaze | HOT3D includes Aria eye-gaze signal [R27] | Vision Pro: four eye-tracking cameras [R33]; Quest Pro: eye tracking [R37] | `[UNVERIFIED — vendor accuracy unpublished]` |
| 3D object boxes | Objectron: 15 K clips, 4 M annotated images, 9 categories, 10 countries [R28] | Vision Pro LiDAR [R33] | `[UNVERIFIED]` on-device |

The honest summary is that **the datasets exist and the sensors exist, but the accuracy of the
shipping implementations is not published.** Any claim of "sub-degree gaze" or "millimetre hand
tracking" on a specific headset should be treated as marketing until measured. This is a real gap
in the literature, not a gap in our search: vendors disclose sensor counts [R33][R37] and
withhold error distributions.

What the data does establish is the *evaluation* substrate. HOT3D's choice of Aria and Quest 3 as
capture devices makes it the closest public proxy for AR egocentric hand–object tracking [R27];
Ego-Exo4D's synchronized ego/exo views with gaze and IMU are the natural training set for
"what is the expert doing" assistance [R29].

## 4. Gesture and speech interfaces

Gesture recognition in shipping AR is a small classifier over hand landmarks, not a large
network: the landmark model does the heavy lifting, and the gesture head is milliseconds. The
engineering constraint is **false-positive rate**, because a misread pinch triggers an action.
No tier-1 benchmark for AR gesture false-positive rates was found; treat published gesture
accuracy as `[UNVERIFIED]` unless it specifies the rejection rate at a fixed false-accept rate.

Speech is the one interaction modality already solved by commodity components: on-device ASR is
mature, and the interesting budget question is not recognition but **round-trip latency through
a language model**, which §5 quantifies.

## 5. On-device VLMs as the AR assistant

### 5.1 The models

| Model | Params | Measured throughput | Hardware | Source |
|---|---|---|---|---|
| MobileVLM (1.4 B / 2.7 B) | 1.4–2.7 B | 21.5 tok/s | Snapdragon 888 **CPU** | 2023 [R19] |
| MobileVLM (1.4 B / 2.7 B) | 1.4–2.7 B | 65.3 tok/s | Jetson Orin GPU | 2023 [R19] |
| MobileVLM V2 1.7 B (4-bit) | 1.7 B | 51.63 tok/s, 4.96 s total | Jetson Orin, llama.cpp | 2024 [R20] |
| MobileVLM V2 3 B (4-bit) | 3 B | 30.80 tok/s, 8.38 s total | Jetson Orin | 2024 [R20] |
| Qwen2-VL-2B | 2 B | not published for mobile | — | 2024 [R21] |
| Gemini Nano (image-to-text) | not disclosed | 510 tok/s prefill + **0.8 s image encoding**, 11 tok/s decode | Pixel 9 Pro | 2025 [R22] |
| LLaVA-OneVision-Qwen2-0.5 B | 0.5 B | 18.8 h runtime on a 2,000 mAh battery | Nanomind prototype | 2025 [R23] |

### 5.2 The arithmetic nobody prints

Google's own reference numbers give the clearest picture: **11 tokens/s decode, plus 0.8 s to
encode one image**, on a Pixel 9 Pro [R22]. A 40-token answer therefore costs

```
0.8 s encode + 40 / 11 tok/s ≈ 0.8 + 3.6 = 4.4 s   (derived, not measured)
```

Four seconds is acceptable for "what is this?" and unacceptable for "where do I put this bolt?"
while the user's hands are occupied. This is the core interaction finding of the section: **VLM
latency, not VLM capability, is the binding constraint for AR assistants today.**

Two mitigations are visible in the data. First, encoder choice dominates: across four model
families on one mobile SoC, INT8 NPU encoder latency ranged **14.3 ms to 103.5 ms** — a 7×
spread, larger than any backend-switch gain — and CPU was 20–45× slower than NPU [R24]. Second,
streaming/partial output hides decode latency: a first token at ~0.9 s with progressive text is a
different experience from a 4.4 s freeze, even with identical total time.

Quantisation fidelity on the smaller models is good: FastVLM-0.5 B at INT8 on NPU lost **0.4
CIDEr points** and **0.3% VQAv2** versus FP16 [R24]. That is a rounding error against a
capability gain from running at all.

### 5.3 What a headset-class budget allows

The Nanomind result is the most AR-relevant number in this table: a **0.5 B** VLM running
continuously with a camera for 18.8 hours on a 2,000 mAh battery [R23]. That is not a headset
battery, but it establishes the order of magnitude: sub-1 B multimodal models can be always-on;
2–3 B models must be bursty; 7 B+ models are an edge/cloud workload.

## 6. Lighting estimation

Photorealistic insertion needs an environment map, and the metrics are FID (perceptual) and
angular error of light direction (physical).

| Method | Output | FID ↓ | Angular error ↓ | Latency | Source |
|---|---|---|---|---|---|
| EnvMapNet (Apple) | HDR env map from narrow-FOV LDR | 52.7 | 34.3° ± 18.5 | real-time (claimed) | CVPR 2021 [R49] |
| Lighthouse | 3D lighting volume from stereo | — | 4.71° | not reported | CVPR 2020 [R48] |
| Garon et al. | 5th-order SH, spatially varying | — | — | <20 ms on a laptop mobile GPU | CVPR 2019 [R50] |
| CleAR | generative env map, mobile AR | 86.3 full / 44.31 selected regions | — | mobile-targeted | 2024 [R51] |

The angular-error figures are not directly comparable — Lighthouse reports error for a
spatially-varying volume, EnvMapNet for a full HDR map — and we do not average them. What is
comparable is the trend: **full HDR environment maps remain hard (34° angular error), while
low-dimensional SH estimation is cheap enough to be free (<20 ms)** [R49][R50]. Production AR
therefore tends to use SH for diffuse shading plus a small number of explicit light sources,
reserving generative maps for capture-and-share flows rather than live relighting.

## 7. Failure modes

| Failure | Mechanism | Why AR amplifies it |
|---|---|---|
| Domain shift | Indoor-trained detector sees sunlight/industrial lighting | Head-mounted camera sees what the training set never did |
| Long tail | Open-vocabulary objects absent from COCO | AR is used precisely on specialised equipment |
| Hallucinated assistance | VLM answers confidently about an object it misidentified | User acts physically on the answer |
| Privacy | Continuous camera + microphone stream | Bystanders are captured without consent |
| Occlusion halo | Mask boundary error | Visible light leak at object edges |
| Latency cliff | Thermal throttling under sustained inference | Interaction feels broken, not slow |

The privacy point is structural, not incidental: a head-mounted always-on camera with on-device
inference is the only architecture that avoids streaming bystanders' faces to a server. That is an
argument for on-device VLMs independent of latency.

## 8. Bridge to Section 03

Everything here is a compute request. Section 03 converts these requests into a budget and asks
which optimisation pays for them.

## 9. Revision log (rev.2)

| Finding | Fix |
|---|---|
| Token-rate arithmetic absent | Added §5.2 derived calculation with inputs shown |
| SAM 2 speed quoted without hardware | Added hardware column (A100) and distinguished from EdgeTAM's iPhone measurement |
| Hand/gaze accuracy asserted | Replaced with explicit `[UNVERIFIED]` and explanation of why the gap exists |
| Lighting latency hardware unstated | Added hardware to Garon et al. row and noted non-comparability of angular errors |
