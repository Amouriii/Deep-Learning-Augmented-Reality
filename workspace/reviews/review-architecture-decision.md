> Skills invoked: document-review, verification-before-completion, writing
> Agent: agent-reviewer
> Guidelines read: AGENTS.md, research-standards.md, skills-manifest.md, STATUS.md, research-plan.md

# AR model architecture decision review

**Verdict** `PASS_WITH_NOTES` (4.45/5). The reviewed report has Git blob `4d29fac972fb7e8bf52565cabd67ab649d1e1291`. It recommends the native Quest 3 stack first, then a frozen metric Depth Anything V2 Small export if native depth misses the quality target. Decoder fine-tuning addresses quality failures when the frozen model fits the device budget. FastDepth addresses a persistent budget failure. Cutie-small and LR-ASPP have separate roles for selected-instance and fixed-class masks. This is a decision about build and training order. Export compatibility and headset performance remain acceptance tests. [Architecture decision](../../reports/ar-model-architecture-decision.md).

## Source checks

| Report section | Checked claim and result |
|---|---|
| Runtime composition and Training choices | The official model card confirms the indoor Small checkpoint and its listed licence. The metric code uses a 518-pixel input-size target with aspect-preserving dimensions in multiples of 14. The trainer can select Hypersim or Virtual KITTI 2 for training and filters warm-start keys to the backbone. The report correctly requires a separate full-checkpoint load for decoder fine-tuning. The Hypersim loader converts radial distance to camera-axis depth. [R99][R100][R113][R118] [Model card](https://huggingface.co/depth-anything/Depth-Anything-V2-Metric-Hypersim-Small), [metric model](https://github.com/DepthAnything/Depth-Anything-V2/blob/main/metric_depth/depth_anything_v2/dpt.py), [trainer](https://github.com/DepthAnything/Depth-Anything-V2/blob/main/metric_depth/train.py), [Hypersim loader](https://github.com/DepthAnything/Depth-Anything-V2/blob/main/metric_depth/dataset/hypersim.py). |
| Training choices, Cutie | The upstream main-training configuration gives a learning rate of `1e-4`, a backbone multiplier of `0.1`, and eight-frame sequences. The trainer supports the stated model, stage, and weight overrides. The sampler requires a nonempty first frame and selects instance IDs from that frame. Later masks can be empty. [R103][R116][R117] [Training guide](https://github.com/hkchengrex/Cutie/blob/main/docs/TRAINING.md), [configuration](https://github.com/hkchengrex/Cutie/blob/main/cutie/config/train_config.yaml), [sampler](https://github.com/hkchengrex/Cutie/blob/main/cutie/dataset/vos_dataset.py). |
| Training choices, deployment feasibility | Qualcomm’s EdgeTAM reference runs memory attention on the CPU and manages the recurrence around the three exported components. Cutie’s author ONNX package targets the browser and manages memory and recurrence in host code. These sources establish the porting scope. [R107][R112] [Qualcomm reference](https://github.com/qualcomm/ai-hub-models/blob/main/src/qai_hub_models/models/edgetam/app.py), [Cutie export notes](https://huggingface.co/hkchengrex/Cutie-onnx/blob/main/README.md). |
| Training choices and The selection rule, step 3 | Meta documents CPU and GPU backends for the Unity Inference Engine path on Quest. Unity documents converting UInt8 weight values back to higher precision before computation. The comparison now reserves calibrated INT8 and quantisation-aware training for a backend that executes integer operations. [R97][R111] [Meta inference guide](https://developers.meta.com/vr/documentation/unity/unity-pca-sentis/), [Unity quantisation guide](https://docs.unity3d.com/Packages/com.unity.ai.inference%402.4/manual/quantize-a-model.html). |

## Findings

1. **Closed, Runtime composition and The selection rule.** The revised report distinguishes RGB capture pose, native depth geometry, and predicted render views. It exercises missing-access fallbacks and counts withheld content. Deadline failures now enter the latency distribution. Frozen and adapted Cutie share a seed, depth source, and state policy. The separate user prompt comparison measures the practical cost of acquiring a seed.
2. **Retained note, The selection rule, steps 2 and 4.** Before collecting pilot results, record the success deadline, minimum success rate, coverage limit, device budgets, and a sustained-session protocol for the intended app. If rooms overlap across development and test, report the test as held-out sessions in known rooms and limit generalisation claims accordingly.
3. **Retained note, Training choices, deployment feasibility.** Qualcomm’s reference EdgeTAM app exposes point coordinates and labels. The author predictor implements box and mask inputs. Verify those input paths in the headset port if the product requires them. [R17][R107] [Author predictor](https://github.com/facebookresearch/EdgeTAM/blob/main/sam2/sam2_video_predictor.py), [Qualcomm reference](https://github.com/qualcomm/ai-hub-models/blob/main/src/qai_hub_models/models/edgetam/app.py).

## Rubric

| Axis | Weight | Score | Basis |
|---|---:|---:|---|
| Technical depth | 0.25 | 4.5 | Explains model inputs, metric supervision, state handling, and export feasibility. |
| Evidence rigour | 0.25 | 4.5 | Key claims trace to author code and technical documentation. The device outcome is open. |
| AR-specific grounding | 0.20 | 4.5 | Grounds occlusion and scheduling in stereo reprojection, native fallback, and sustained device cost. |
| Internal consistency | 0.15 | 4.5 | Uses matched controls and separates weight storage from integer execution. |
| Completeness vs. scope | 0.10 | 4.0 | Covers the reference build and optional branches. The pilot still requires app-specific thresholds. |
| Clarity | 0.05 | 4.5 | The prerequisites and first training choice are easy to locate. |
| **Weighted total** | **1.00** | **4.45** | **PASS_WITH_NOTES** |
