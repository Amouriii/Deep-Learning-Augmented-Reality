# Review — 04 Applications & Outlook

> Agent: agent-reviewer
> Skills invoked: document-review, verification-before-completion, writing
> Draft under review: `workspace/drafts/04-applications-outlook.md` rev.1
> **Verdict: PASS_WITH_NOTES**

## 1. Scores

| Axis | Weight | Score | Weighted |
|---|---|---|---|
| Technical depth | 0.25 | 4 | 1.00 |
| Evidence rigour | 0.25 | 4 | 1.00 |
| AR-specific grounding | 0.20 | 4 | 0.80 |
| Internal consistency | 0.15 | 4 | 0.60 |
| Completeness vs. scope | 0.10 | 4 | 0.40 |
| Clarity | 0.05 | 4 | 0.20 |
| **Total** | | | **4.00** |

Above bar, no automatic failures. Three notes to carry into synthesis.

## 2. Falsification attempts

| # | Claim checked | Source opened | Result |
|---|---|---|---|
| 1 | 2.58 mm weighted mean | R52 | Matches; **and the same paragraph rates all but 2 studies very low certainty** — draft omitted this |
| 2 | 23.61% mean saving, sd 10.21 | R54 §5.1.1 | Matches; 9 companies, 8 improved, 4 quantified |
| 3 | 3.9 mm median per-point | R53 | Matches; anatomy breakdown 3.2/4.3/5.3 mm |

## 3. Notes (not blocking)

**N1 — The certainty caveat must travel with the 2.58 mm.** The draft's §2 gives the number
prominence and adds certainty only as a following sentence. In the integrated report the caveat
must be in the same sentence or the same table cell, because that number will otherwise be
quoted alone.

**N2 — Education and retail were originally implied to have benefit.** Fixed in rev.2 with
`[UNVERIFIED]`. Good. Do not let synthesis reintroduce a soft claim like "studies suggest
improved engagement".

**N3 — The roadmap needs falsifiable milestones.** rev.2's "what would change the picture" is the
right structure. In synthesis, keep the three items concrete (published thermal profile; standard
pipeline benchmark; 1 B VLM at ≥50 tok/s on headset NPU) rather than abstract "future work".

## 4. Cross-section check

- The ITODD 0.765 vs TUD-L 0.988 comparison is consistent with §01's BOP table. Good.
- §6.2's "learned SLAM best case is 20 FPS at 20 GB" correctly reuses §01's numbers.
- The privacy argument aligns with §02's on-device VLM reasoning. Consistent.

## 5. Disposition

Ship as-is for integration. Three notes must appear in the final report's §7 (limitations) and
§6 (roadmap). Reviewer will verify at synthesis time that all three survived.
