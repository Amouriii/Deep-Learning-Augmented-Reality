# Deep Learning in Augmented Reality — Research Repository

A file-based multi-agent research workspace that produced a technical report on how deep
learning is applied across the AR pipeline, what it costs in latency, memory and power, and
where it still fails.

## Deliverables

| Document | What it is |
|---|---|
| [AR model architecture decision](reports/ar-model-architecture-decision.md) | Recommended build, trainable checkpoints, alternatives and on-headset selection rules |
| [`reports/dl-in-ar-deep-research.md`](reports/dl-in-ar-deep-research.md) | **Full report** — taxonomy, quantitative comparisons, system trade-offs, bottlenecks, roadmap |
| [`reports/executive-summary.md`](reports/executive-summary.md) | One-page synthesis for technical leadership |
| [`reports/model-training-and-optimization.md`](reports/model-training-and-optimization.md) | Training recipes, newer model approaches, parameter trade-offs and a proposed headset experiment |
| [`reports/references.md`](reports/references.md) | Sources for the survey and follow-ups, with evidence tiers and fetch dates |

## Start here

- **New to the repo?** `AGENTS.md` — roster, rules, workflow graph.
- **Using the headline figures?** Read the [first source checks](reports/primary-source-follow-up.md) for corrections and measurement context.
- **Reviewing the research?** `workspace/research-plan.md` for scope, then `workspace/reviews/review-summary.md` for what was challenged.
- **Checking a number?** `workspace/evidence/` maps every claim to value, unit, hardware and source.

## Structure

```
dl-in-ar-research/
├── AGENTS.md                  # entrypoint: agents, rules, workflow
├── guidelines/                # orchestration, research standards, rubric, escalation, skills
├── workspace/
│   ├── STATUS.md              # task board
│   ├── research-plan.md       # scope, RQs, taxonomy, glossary, decisions
│   ├── drafts/                # four reviewed sections
│   ├── evidence/              # claim-level ledgers
│   └── reviews/               # adversarial reviews + gate summary
├── reports/                   # final deliverables
└── logs/                      # handoffs + blockers
```

## Method in one paragraph

Five specialists worked from shared guidelines rather than shared memory: four researchers wrote
one section each with a parallel evidence ledger, and a reviewer attempted to falsify every
quantitative claim against the cited source. Three of the four sections needed one revision
round (2.70–3.40 before, 4.00–4.70 after); the fourth passed first time with notes carried
forward. Numbers that could not be traced are marked
`[UNVERIFIED]`; contradictions between sections are reported rather than smoothed over.

## Headline findings

1. Deep learning has won the *understanding* layer; it has not won *tracking* under a headset
   budget (best learned SLAM needs 20 GB, headsets ship 8–16 GB).
2. The 20 ms motion-to-photon target is exceeded by camera capture alone (20–40 ms); headsets hide
   it with prediction, not faster sensors.
3. Neural-rendering frame rates are monocular at demo resolutions — stereo and headset resolution
   are not yet demonstrated together.
4. INT8 + QAT is a solved default; sub-4-bit collapses vision backbones without architecture-aware
   recovery.
5. Only surgery and industrial maintenance have tier-1 quantitative outcome evidence.

## Scope

Engineering-oriented technical survey; evidence cutoff 2026-11-29; both optical see-through
glasses and video see-through headsets. See `workspace/research-plan.md` §2 for the four scope
decisions and how to reverse them.
