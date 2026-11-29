# Review — 01 Spatial Vision

> Agent: agent-reviewer
> Skills invoked: document-review, verification-before-completion, writing
> Draft under review: `workspace/drafts/01-spatial-vision.md` rev.1
> **Verdict: REVISE**

## 1. Scores

| Axis | Weight | Score | Weighted |
|---|---|---|---|
| Technical depth | 0.25 | 4 | 1.00 |
| Evidence rigour | 0.25 | 2 | 0.50 |
| AR-specific grounding | 0.20 | 2 | 0.40 |
| Internal consistency | 0.15 | 2 | 0.30 |
| Completeness vs. scope | 0.10 | 3 | 0.30 |
| Clarity | 0.05 | 4 | 0.20 |
| **Total** | | | **2.70** |

Below the 3.5 bar. Two automatic-failure conditions triggered (rubric §2.3 and §2.5).

## 2. Falsification attempts

| # | Claim checked | Source opened | Result |
|---|---|---|---|
| 1 | DROID-SLAM 0.022 m avg ATE, 20 FPS, 20 GB | R13 Table 3 | Matches |
| 2 | ORB-SLAM3 3.5 cm stereo-inertial EuRoC | R11 abstract | Matches, but modality is stereo-inertial — draft compared it to monocular learned systems without stating this |
| 3 | Mobile-GS 116 FPS | R03 Fig. 1 | Matches, **at 1600×1063 monocular** — draft did not say so |
| 4 | 3DGS "≥30 FPS" | R01 abstract | Matches, **1080p desktop GPU** — draft implied generality |

## 3. Findings (ordered by severity)

**F1 — Desktop and headset frame rates are conflated (auto-fail §2.5).**
§5 presents 3DGS at ≥30 FPS [R01] and mobile-GS at 116 FPS [R03] in a way that reads as one
capability curve. R01's figure is a desktop GPU at 1080p; R03's is a phone at 1600×1063
monocular. A reader will conclude 3DGS "runs in AR" when the actual headset requirement is two
views at ~4.6 MP each [R37]. *Why it fails:* the comparison is not like-for-like and no
hardware/resolution/stereo axis exists.
*Fix:* add hardware, resolution and stereo columns to the rendering table; state explicitly that
stereo roughly doubles raster cost (label derived).

**F2 — ARKitScenes referenced as a fact without an R-ID.**
§2 uses "mobile AR datasets" to support a realism claim but names no source. *Why it fails:*
rubric §2.1 (unresolvable support).
*Fix:* either cite [R25] or move the dataset discussion to Section 04 where it belongs.

**F3 — Mobile SLAM is absent.**
The section establishes DROID-SLAM's 20 GB VRAM requirement [R13] and stops. It never discusses
whether any learned SLAM fits a mobile envelope, which is the reader's actual question. *Fix:*
add the DPV-SLAM envelope (50 FPS, 5.0 GB [R13]) and say what that implies for a tethered vs.
standalone device.

**F4 — Hardware claim unsourced.**
"Depth sensors provide metric scale" is asserted without naming a device. *Fix:* cite Vision Pro
LiDAR [R33] and Quest 3 depth sensor [R37], or delete the sentence.

## 4. What is good (keep)

- The distinction between ATE and the user-visible failure (object sliding on a wall) is the
  right frame for an AR audience.
- The BOP table's honesty about 0.25–0.37 s inference being outside a 30 Hz slot is exactly the
  kind of conclusion this report needs.
- Sourcing ORB-SLAM3's own accuracy before presenting learned alternatives avoids the strawman.

## 5. Fix list

1. Rendering table: add hardware, resolution, stereo columns; add stereo-doubling note.
2. Remove or cite the dataset claim (F2).
3. Add mobile SLAM paragraph with DPV-SLAM numbers and deployment implication (F3).
4. Cite or delete the depth-sensor sentence (F4).
5. Add a revision log naming each fix.

Re-review will check only F1–F4 plus one new falsification attempt. Max one more round.
