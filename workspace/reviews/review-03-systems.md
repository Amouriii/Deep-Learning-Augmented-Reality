# Review — 03 Edge Systems

> Agent: agent-reviewer
> Skills invoked: document-review, verification-before-completion, writing
> Draft under review: `workspace/drafts/03-edge-systems.md` rev.1
> **Verdict: REVISE**

## 1. Scores

| Axis | Weight | Score | Weighted |
|---|---|---|---|
| Technical depth | 0.25 | 5 | 1.25 |
| Evidence rigour | 0.25 | 2 | 0.50 |
| AR-specific grounding | 0.20 | 3 | 0.60 |
| Internal consistency | 0.15 | 3 | 0.45 |
| Completeness vs. scope | 0.10 | 4 | 0.40 |
| Clarity | 0.05 | 4 | 0.20 |
| **Total** | | | **3.40** |

Just below bar, with two automatic failures. The technical content is the strongest in the set;
the sourcing is the weakest.

## 2. Falsification attempts

| # | Claim checked | Source opened | Result |
|---|---|---|---|
| 1 | MobileNetV3 PTQ 34.5% | R42 Table 1 | Matches |
| 2 | ResNet50 184.01 → 48.73 ms | R42 | Matches, Galaxy S21 single-thread CPU |
| 3 | Vision Pro 16 GB unified | R33 | Matches |
| 4 | DROID-SLAM 20 GB vs Vision Pro 16 GB | R13, R33 | **Contradiction the draft did not flag** |

## 3. Findings

**F1 — Headset power figure is invented (auto-fail §2.3).**
§6 states a headset "draws roughly 5 W under load". No source states this for any headset. The
5 W figure comes from a phone measurement [R71]. *Why it fails:* a measured phone number has been
silently transplanted onto a different thermal system.
*Fix:* attribute the 5 W / 4.3 W to the OnePlus 12 measurement explicitly, mark headset values
`[UNVERIFIED]`, and add the caveat that phone thermals are not headset thermals.

**F2 — OST and VST are treated as one budget.**
The budget table is VST-only but §4 discusses OST glasses as if the same arithmetic applies. On
OST there is no camera round-trip, so the capture row is zero and the display row dominates.
*Fix:* split the regime table (already implicit in the hardware table) and state the inversion:
VST is compute-rich/latency-poor; OST is compute-poor/latency-fast.

**F3 — Quantisation table mixes hardware without a column (auto-fail §2.5).**
T4 numbers and Galaxy S21 CPU numbers appear in one table. *Fix:* hardware column, and label T4
rows as non-mobile.

**F4 — Unflagged contradiction (auto-fail §2.4 for the report as a whole).**
DROID-SLAM's 20 GB VRAM [R13] exceeds Vision Pro's 16 GB unified memory [R33]. The draft cites
both in different sections and does not connect them. *Fix:* add an explicit cross-check table.

## 4. What is good (keep)

- The observation that Meta's passthrough capture alone (20–40 ms [R36]) exceeds the 20 ms MTP
  target [R35] is the best framing in the whole repository. It explains *why* prediction exists
  rather than treating latency as a single number.
- Labelling the budget allocation as derived rather than measured is exactly right. Keep it and
  keep the `[UNVERIFIED]` markers on the three estimated rows.

## 5. Fix list

1. Attribute power figures to device; mark headset power `[UNVERIFIED]`.
2. Split OST/VST budget treatment; state the compute/latency inversion.
3. Hardware column in the quantisation table; mark non-mobile rows.
4. Add cross-check table including the DROID-SLAM / Vision Pro memory contradiction.
5. Revision log.
