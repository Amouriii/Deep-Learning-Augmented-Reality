# Skills Manifest

Discovered at `/Users/ONouh/.agents/skills/` on 2026-11-29.
Inventory: **218 entries**, of which **123** contain a `SKILL.md` definition (the remainder are
asset-only or empty directories, e.g. `token-optimizer/` has no `SKILL.md` and is therefore
**not** assignable).

Several entries are symlinks into `/Users/ONouh/.orchestra/skills/<category>/<name>`. The
`/Users/ONouh/.agents/skills/...` path resolves correctly and is the path agents must use.

## 1. Assignment table

| Agent | Required skills (invoke in this order) | Exact path | Why |
|---|---|---|---|
| `agent-orchestrator` | `orchestrating-swarms` | `/Users/ONouh/.agents/skills/orchestrating-swarms/SKILL.md` | Dispatch contracts, single-owner files, QA loop limits |
| | `planning-and-task-breakdown` | `/Users/ONouh/.agents/skills/planning-and-task-breakdown/SKILL.md` | Decompose scope into verifiable tasks with acceptance criteria |
| | `handoff` | `/Users/ONouh/.agents/skills/handoff/SKILL.md` | Context compaction across agent boundaries |
| | `git-workflow-and-versioning` | `/Users/ONouh/.agents/skills/git-workflow-and-versioning/SKILL.md` | Commit granularity and message discipline |
| `agent-spatial` | `research` | `/Users/ONouh/.agents/skills/research/SKILL.md` | Primary-source-first investigation method |
| | `ml-paper-writing` | `/Users/ONouh/.agents/skills/ml-paper-writing/SKILL.md` | Citation verification rules (see its "Never Hallucinate Citations" section) |
| | `academic-plotting` | `/Users/ONouh/.agents/skills/academic-plotting/SKILL.md` | Optional: pipeline/taxonomy diagrams |
| | `verification-before-completion` | `/Users/ONouh/.agents/skills/verification-before-completion/SKILL.md` | No claim without fresh evidence |
| `agent-interaction` | `research` | `/Users/ONouh/.agents/skills/research/SKILL.md` | Primary-source-first investigation method |
| | `ml-paper-writing` | `/Users/ONouh/.agents/skills/ml-paper-writing/SKILL.md` | Citation verification rules |
| | `writing` | `/Users/ONouh/.agents/skills/writing/SKILL.md` | Prose discipline; avoid AI-tell phrasing |
| | `verification-before-completion` | `/Users/ONouh/.agents/skills/verification-before-completion/SKILL.md` | No claim without fresh evidence |
| `agent-systems` | `research` | `/Users/ONouh/.agents/skills/research/SKILL.md` | Primary-source-first investigation method |
| | `systems-paper-writing` | `/Users/ONouh/.agents/skills/systems-paper-writing/SKILL.md` | Systems framing: budgets, trade-off tables, measurement caveats |
| | `verification-before-completion` | `/Users/ONouh/.agents/skills/verification-before-completion/SKILL.md` | Its `references/performance-measurement.md` governs how latency numbers are reported |
| `agent-applications` | `research` | `/Users/ONouh/.agents/skills/research/SKILL.md` | Primary-source-first investigation method |
| | `brainstorming-research-ideas` | `/Users/ONouh/.agents/skills/brainstorming-research-ideas/SKILL.md` | Structured frontier/roadmap generation |
| | `creative-thinking-for-research` | `/Users/ONouh/.agents/skills/creative-thinking-for-research/SKILL.md` | Distinguish engineering gaps from fundamental research gaps |
| | `writing` | `/Users/ONouh/.agents/skills/writing/SKILL.md` | Prose discipline |
| `agent-reviewer` | `document-review` | `/Users/ONouh/.agents/skills/document-review/SKILL.md` | Structural + accuracy review; claim tracing |
| | `verification-before-completion` | `/Users/ONouh/.agents/skills/verification-before-completion/SKILL.md` | Verdicts must rest on checked evidence, not on impression |
| | `writing` | `/Users/ONouh/.agents/skills/writing/SKILL.md` | Audit for AI-tell language and vague hedging |

## 2. Supporting reference files agents must open

| Skill | Reference | Used for |
|---|---|---|
| `research` | `research/agents/openai.yaml` | Background-agent invocation format |
| `document-review` | `document-review/references/reader-test.md` | Zero-context readability test |
| `writing` | `writing/references/language-and-patterns.md`, `writing/references/audit-workflow.md` | Prose audit |
| `systems-paper-writing` | `systems-paper-writing/references/` | Trade-off table and evaluation framing |
| `verification-before-completion` | `verification-before-completion/references/performance-measurement.md` | Reporting measured vs. cited performance |
| `orchestrating-swarms` | `orchestrating-swarms/references/dispatch-contract.md`, `.../review-and-delivery.md` | Objective / owned files / acceptance criteria per worker |

## 3. Skills deliberately **not** assigned

| Skill | Reason |
|---|---|
| `ml-training-recipes`, `deepspeed`, `trl-fine-tuning`, `unsloth`, `vllm` | Training/serving engineering; the deliverable is an analysis, not a trained model |
| `frontend-design`, `landing-page-design`, `animate*`, `gestures` | No UI artifact in scope |
| `token-optimizer` | Empty directory — no `SKILL.md`; not invocable |
| `security-audit`, `test-driven-development` | No executable code in this repository |

## 4. Invocation contract

Every output file begins with a metadata block naming the skills actually invoked:

```
> Agent: agent-spatial
> Skills invoked: research, ml-paper-writing, verification-before-completion
> Guidelines read: AGENTS.md, research-standards.md, skills-manifest.md, STATUS.md, research-plan.md
```

If a skill cannot be loaded, record it in `logs/blockers.md` and continue with the guideline
that covers the same ground — do not invent skill content.
