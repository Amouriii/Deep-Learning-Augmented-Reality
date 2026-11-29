# Review — 02 Semantics & Interaction

> Agent: agent-reviewer
> Skills invoked: document-review, verification-before-completion, writing
> Draft under review: `workspace/drafts/02-semantics-interaction.md` rev.1
> **Verdict: REVISE**

## 1. Scores

| Axis | Weight | Score | Weighted |
|---|---|---|---|
| Technical depth | 0.25 | 4 | 1.00 |
| Evidence rigour | 0.25 | 2 | 0.50 |
| AR-specific grounding | 0.20 | 3 | 0.60 |
| Internal consistency | 0.15 | 3 | 0.45 |
| Completeness vs. scope | 0.10 | 4 | 0.40 |
| Clarity | 0.05 | 4 | 0.20 |
| **Total** | | | **3.15** |

Below bar; three automatic-failure conditions (rubric §2.3, §2.5, §2.2).

## 2. Falsification attempts

| # | Claim checked | Source opened | Result |
|---|---|---|---|
| 1 | Gemini Nano 11 tok/s decode | R22 | Matches — but the draft called the resulting interaction "near real-time" |
| 2 | MobileSAM 12 ms | R69 | Matches, **GPU**, not mobile NPU — now clarified by R70 |
| 3 | SAM 2 ~44 FPS | R16 | The repo table shows 91.2 FPS for hiera-tiny on A100; the 44 FPS figure is Ultralytics' framing. Draft quoted a number without hardware |

## 3. Findings

**F1 — "Near real-time" VLM latency is unsupported and unlabelled (auto-fail §2.3).**
§5 states the assistant responds "in near real-time". R22 reports 11 tokens/s decode plus 0.8 s
image encoding on a Pixel 9 Pro. "Near real-time" is not derivable from that; a 40-token answer
is ~4.4 s. *Why it fails:* an unverified characterisation is presented as fact, and it is the
section's central conclusion. *Fix:* show the arithmetic explicitly, label it derived, and state
how many seconds a typical answer costs.

**F2 — SAM 2 speed quoted without hardware (auto-fail §2.5).**
"91.2 FPS" is an A100 number. *Fix:* add hardware column; prefer EdgeTAM's iPhone measurement
[16 FPS, R17] as the AR-relevant figure.

**F3 — Hand-pose accuracy asserted without source (auto-fail §2.2).**
§3 implies millimetre-level hand tracking on shipping hardware. No source states this for Quest 3
or Vision Pro; the sensors are documented [R33][R37] but not their error. *Fix:* replace with
`[UNVERIFIED]` and explain that vendors publish sensor counts, not error distributions.

**F4 — Lighting latency hardware unstated.**
"Real-time lighting estimation" is attributed to [R49] without hardware; [R50]'s <20 ms is a
laptop mobile GPU. *Fix:* state hardware per row; note that angular errors across methods are
not comparable and must not be averaged.

## 4. Cross-section check

The occlusion mechanism (mask + surface proxy) is consistent with §01's conclusion that dense
depth is too expensive. **Keep this.** If §01 is revised to mandate dense depth, this section
must change with it.

## 5. Fix list

1. Add derived token→latency arithmetic in §5 with inputs visible.
2. Add hardware column to the segmentation table; lead with the phone measurement.
3. Downgrade hand/gaze accuracy to `[UNVERIFIED]` with the reason.
4. Add hardware to every lighting row; forbid averaging angular errors across methods.
5. Revision log naming each fix.
