# Executive Summary — Deep Learning in Augmented Reality

**Audience:** technical leadership deciding what to build on-device, what to offload, and what to
wait on.
**Basis:** 72 verified sources; four independently reviewed technical sections; full report at
`reports/dl-in-ar-deep-research.md`.

---

For the indoor AR application, start with native tracking and depth, then evaluate the named learned
depth and object-mask candidates against the headset's quality and performance requirements. [AR model architecture decision](ar-model-architecture-decision.md)

## The one-paragraph answer

Deep learning has already won the *understanding* layer of AR — detection, segmentation, depth,
and lighting estimation all have mobile-viable variants with published measurements. It has not
won the *tracking* layer under a headset budget: the most accurate learned SLAM systems need
20 GB of VRAM and run at 20 FPS [R13], while headsets ship 8–16 GB and need 90 Hz [R37][R33].
And it is only starting to win the *interaction* layer: on-device vision-language models decode at
about 11 tokens/s on a flagship phone, which makes a 40-token answer cost roughly 4.4 seconds
(derived from [R22]). The practical consequence is a three-tier architecture: hard-real-time
tracking stays local and classical-plus-learned; understanding is local and lower-rate; generative
assistance is bursty and either offloaded or asynchronous.

## Five findings that change decisions

**1. The 20 ms motion-to-photon target is not met by the camera path, and that is normal.**
3GPP specifies under 20 ms end-to-end [R35], yet Meta documents 20–40 ms of capture latency in
its own passthrough API [R36]. Headsets close the gap with pose prediction and late reprojection,
not faster cameras — raw motion-to-photon measures 21–42 ms, dropping to 2–13 ms after prediction
[R66]. Any latency budget that does not explicitly account for prediction is wrong.

**2. Frame-rate claims for neural rendering are monocular and low-resolution.**
3D Gaussian Splatting achieves 116 FPS on a Snapdragon 8 Gen 3 at 1600×1063 [R03], which is real
progress. But AR needs two views, and a Quest 3 eye is 2064×2208 [R37]. Adjusting for stereo
roughly halves the frame rate (derived), and the pixel count is ~2.7× higher than the demo
resolution. The honest state: neural rendering is viable for objects and mid-size scenes at
reduced resolution today, not for full-field photoreal passthrough.

**3. INT8 quantisation is a solved default; below INT8 it is not.**
QAT recovers MobileNetV3 from a catastrophic 34.5% post-training result to 74.4% [R42], while
EfficientNet-B0 loses 0.05 points at INT8 [R46]. Uniform 4-bit collapses the same network to 23%
[R46]. Budget engineering effort for QAT pipelines; do not plan on 4-bit weights for vision
backbones.

**4. Two verticals have evidence; the rest have narratives.**
Surgical AR has a systematic review with a 2.58 mm weighted mean positional error — accompanied by
the review's own finding that all but two contributing studies were very low certainty [R52] — and
a prospective markerless study at 3.9 mm median [R53]. Industrial maintenance has a nine-company
field evaluation averaging 23.61% process-time saving [R54]. For automotive, retail, education and
collaboration we found no comparable tier-1 quantitative result, and this report does not invent
one.

**5. Privacy and latency point the same way.**
On-device inference keeps a head-mounted camera stream local. The models that are cheap enough to
run on-device (sub-1 B parameters, 18.8 h on a 2,000 mAh battery in a research prototype [R23])
are also the models that avoid streaming bystanders' faces to a server. Offloading is a capability
decision with a privacy cost, not just a latency trade.

## What to do differently

| If you are… | Do this | Because |
|---|---|---|
| Building a tracking stack | Keep classical VIO as the 90 Hz backbone; use learned methods at keyframes and for relocalisation | ORB-SLAM3 already delivers 3.5 cm stereo-inertial on EuRoC [R11]; dense learned SLAM costs 20 GB [R13] |
| Choosing a segmentation model | Start with a distilled promptable model (MobileSAM-class, 4.15 ms decoder on NPU [R70]) | Full SAM is 10–64× larger [R15] and does not fit the perception slot |
| Planning an AR assistant | Design for streaming partial output and bursty interaction; treat 4 s as the baseline answer time | 11 tok/s decode + 0.8 s image encode [R22] |
| Specifying rendering | Set a resolution and stereo requirement before quoting a frame rate | Published FPS numbers are monocular at demo resolutions [R03][R06] |
| Choosing a headset class | Separate OST and VST budgets; they are inverted | VST is compute-rich/latency-poor; OST is compute-poor/latency-fast [R33][R41] |

## What is still genuinely unknown

1. **No vendor publishes sustained power or thermal-throttling data for any shipping headset.**
   Every architecture recommendation is therefore conditional.
2. **No public benchmark evaluates a complete AR pipeline** — tracking, understanding, rendering
   and display together on fixed hardware. The field's tables, including this report's, are
   stitched across machines.
3. **Hand and eye tracking accuracy on shipping devices is unpublished.** Sensor counts are
   documented; error distributions are not.

## Confidence

High on: quantisation behaviour, per-component latency, benchmark ordering within a dataset,
surgical registration accuracy, industrial process-time savings.
Medium on: cross-component budget arithmetic (derived, labelled), 3DGS viability at headset
resolution, VLM latency on headsets (phone and Orin proxies only).
Low / no claim on: sustained thermal behaviour, per-vertical ROI outside surgery and manufacturing,
shipping hand/gaze accuracy.
