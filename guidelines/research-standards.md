# Research Standards

Binding on every agent. A draft that violates these rules fails review regardless of prose quality.

## 1. Source hierarchy

Use the highest tier available for each claim. Never cite a tier-3 summary when a tier-1 source exists.

| Tier | Source type | Examples |
|---|---|---|
| 1 | Peer-reviewed paper, official benchmark leaderboard, standards body, vendor technical documentation | NeurIPS/CVPR/ICLR proceedings, BOP leaderboard, 3GPP TR 26.928, Apple tech specs, Qualcomm product briefs |
| 2 | Author preprint of a tier-1 paper, official project repo/model card | arXiv HTML of a published paper, `facebookresearch/sam2` README, Hugging Face model card |
| 3 | Reputable secondary reporting, surveys, blog posts from the originating lab | Vendor engineering blog, third-party survey paper |
| 4 | News, marketing pages, aggregators | Product landing pages, press coverage |

Tier 4 is acceptable **only** for product specifications that exist nowhere else (e.g. a weight
in grams), and must be labelled `(vendor marketing)` in the citation.

## 2. Citation format

Inline: `[R07]` — a stable ID that resolves in `reports/references.md`.
Every reference entry carries: authors or organisation, title, venue/publisher, year, URL, and
the **date it was fetched**. No entry without a URL.

Permitted composite form when one sentence rests on two sources: `[R12][R13]`.
Never write a bare author-year in the body without an R-ID; the R-ID is what the reviewer checks.

## 3. Evidence verification

For every quantitative claim, the agent records in its evidence file:

| Field | Meaning |
|---|---|
| Claim | The sentence as it will appear |
| Value | The number, exactly as the source states it |
| Unit | ms, FPS, mAP, mm, %, MB, W |
| Hardware | The exact device/GPU/CPU the number was measured on |
| Source | R-ID + the table/figure/section it came from |
| Tier | 1–4 |
| Status | `VERIFIED` \| `PARTIAL` \| `UNVERIFIED` |

`PARTIAL` means the source states the number but not the full context (e.g. hardware unstated).
`PARTIAL` claims must carry their missing context inline in the prose as well.

## 4. Anti-hallucination rules

1. **Never** generate a reference from memory. If it is not in the fetched set, it is not a reference.
2. **Never** interpolate a number between two measured points. Report both points.
3. **Never** convert units silently (FPS → ms, or per-eye → per-display) without showing the arithmetic and flagging it as a derived figure.
4. **Never** compare numbers measured on different hardware in the same column without a hardware column.
5. If a needed number does not exist, write `[UNVERIFIED — no primary source found]` and say what would be needed to verify it.
6. If two tier-1 sources disagree, report both, name both, and do not average them. Log the conflict in `logs/blockers.md`.
7. Marketing figures (vendor "up to", "12 ms") are quoted with attribution and never presented as independent measurement.

## 5. Handling benchmark numbers

Benchmarks are only comparable within their own protocol. Therefore every benchmark table states:

- dataset and split,
- metric definition (ATE RMSE with/without scale alignment, AR vs. AR_C, mAP50-95 vs. mAP50),
- input modality (RGB / RGB-D / IMU),
- hardware and batch size where the source provides it,
- whether the number is the authors' own measurement or copied from a baseline paper.

A table cell that violates this gets a `†` and a footnote explaining what is missing.

## 6. Claim strength language

| Evidence state | Allowed wording |
|---|---|
| Measured, replicated, tier 1 | "reports", "measures", "achieves" |
| Single unreplicated measurement | "reports" (never "achieves at scale") |
| Extrapolated | "would require", "implies", "if X holds" — never a bare present-tense fact |
| No source | Do not write the sentence |

Banned in the final report: "revolutionary", "seamless", "game-changing", "cutting-edge",
"it is well known that", "studies show" (without naming the study).

## 7. Conflict and gap handling

A gap is a finding. `workspace/evidence/*` files end with a **Gaps** section listing what could
not be verified and why (paywall, no public benchmark, hardware undisclosed). The final report
carries these forward in its limitations section rather than dropping them.
