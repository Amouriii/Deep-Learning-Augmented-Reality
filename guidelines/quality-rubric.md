# Quality Rubric

The reviewer scores each draft on six axes, 1–5, then computes a weighted total.
A section ships only at **weighted ≥ 3.5** with **no axis < 2**.

## 1. Axes and weights

| Axis | Weight | 1 (fail) | 3 (adequate) | 5 (excellent) |
|---|---|---|---|---|
| **Technical depth** | 0.25 | Restates abstracts; no mechanism explained | Explains what each model family does and why it fits an AR stage | Explains failure mechanisms, assumptions, and where the method breaks under AR constraints |
| **Evidence rigour** | 0.25 | Numbers without sources, or sources that do not contain the number | Most numbers sourced, hardware stated | Every number traceable to a table/figure; conflicts surfaced; gaps declared |
| **AR-specific grounding** | 0.20 | Generic ML survey with "AR" appended | Connects models to AR pipeline stages | Quantifies the connection against latency/power/thermal/optics budgets |
| **Internal consistency** | 0.15 | Contradicts its own tables or another section | No contradictions | Cross-checks its numbers against other sections and flags tension explicitly |
| **Completeness vs. scope** | 0.10 | Missing assigned subtopics | Covers the assigned scope | Covers scope and names what is deliberately out of scope |
| **Clarity** | 0.05 | Unreadable, undefined terms | Readable, terms defined | A competent non-specialist can follow the argument |

## 2. Automatic failure conditions

Any one of these is an immediate `REVISE`, regardless of weighted score:

1. A fabricated or unresolvable reference (an R-ID not in `references.md`).
2. A number attributed to a source that does not contain it.
3. An unlabelled `[UNVERIFIED]` figure presented as fact.
4. A cross-section contradiction left unflagged (e.g. a model's FLOPs versus a stated power budget).
5. Comparison of latencies measured on different hardware without a hardware column.
6. Missing the assigned evidence file.

## 3. Verdict definitions

| Verdict | Meaning | Next action |
|---|---|---|
| `PASS` | Weighted ≥ 3.5, no axis < 2, no auto-fail | Section may be integrated |
| `PASS_WITH_NOTES` | Weighted ≥ 3.5 but with named residual risks | Integrate; carry the notes into limitations |
| `REVISE` | Below bar or auto-fail | Return to the owning agent with a numbered fix list |
| `BLOCKED` | Cannot be assessed because a required source or decision is missing | Escalate per `escalation-policy.md` |

## 4. Reviewer obligations

- Every finding names the file, the section, and the exact claim.
- Every finding states **why it fails**, not just that it is wrong.
- Fix lists are ordered by severity, numbered, and actionable without further interpretation.
- The reviewer does not rewrite the draft. It writes findings only.
- The reviewer must attempt to falsify at least three specific numeric claims per draft by opening the cited source.
- Max two revision rounds per section. A third failure escalates to the user.

## 5. What "actionable" means

Not actionable: "The latency section is weak."
Actionable: "§3.2 claims 20 ms end-to-end for on-device VLM inference; the cited source [R22]
reports 11 tokens/s decode on a Pixel 9 Pro, which is ~90 ms/token, not 20 ms. Either restate as
per-token latency or cite a measurement that supports 20 ms end-to-end."
