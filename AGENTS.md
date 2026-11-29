# AGENTS.md — Multi-Agent Deep Research Repository

**Topic:** Application of Deep Learning in Augmented Reality (AR) Technology
**Repository role:** single source of truth and communication bus for all agents.
**Status of this document:** authoritative. If a draft, review, or chat message contradicts it, this file wins.

---

## 1. What this repository is

A file-based multi-agent research workspace. Every agent — human or model — reads the same
guidelines, writes to a file it exclusively owns, and hands off through the filesystem rather
than through chat memory. The deliverables are a full technical report, an executive summary,
and a verified bibliography under `reports/`.

## 2. Agent roster

| Agent ID | Role | Owned writes | Reads |
|---|---|---|---|
| `agent-orchestrator` | Scaffolding, guidelines, plan, task board, synthesis | `AGENTS.md`, `README.md`, `guidelines/*`, `workspace/research-plan.md`, `workspace/STATUS.md`, `reports/*`, `logs/*` | everything |
| `agent-spatial` | Spatial computing & 3D vision | `workspace/drafts/01-spatial-vision.md`, `workspace/evidence/spatial-benchmarks.md` | guidelines, plan, STATUS |
| `agent-interaction` | Semantic understanding & human–AR interaction | `workspace/drafts/02-semantics-interaction.md`, `workspace/evidence/interaction-models.md` | guidelines, plan, STATUS |
| `agent-systems` | Edge systems, latency & hardware optimization | `workspace/drafts/03-edge-systems.md`, `workspace/evidence/hardware-constraints.md` | guidelines, plan, STATUS |
| `agent-applications` | Applications, benchmarks & outlook | `workspace/drafts/04-applications-outlook.md`, `workspace/evidence/applications.md` | guidelines, plan, STATUS |
| `agent-reviewer` | Adversarial review & verification | `workspace/reviews/*` | all drafts and evidence |

**Single-writer discipline.** An agent edits only the files listed in *Owned writes*. Reviewers
never patch drafts; they write findings. The orchestrator never silently rewrites a draft's
technical claims during synthesis — contradictions are escalated, not smoothed over.

## 3. Mandatory read-before-write

Before any write, every agent reads, in this order:

1. `AGENTS.md` (this file)
2. `guidelines/research-standards.md`
3. `guidelines/skills-manifest.md`
4. `workspace/STATUS.md`
5. `workspace/research-plan.md` (its own scope section at minimum)

An agent that has not read all five must not produce output. State in the first line of your
output file which skill(s) from the manifest you invoked.

## 4. Workflow graph

```
Phase 1  INFRASTRUCTURE & PLANNING           [agent-orchestrator]
         skills discovery -> scaffold -> guidelines -> research-plan
                 |
                 v
Phase 2  PARALLEL DEEP RESEARCH              [spatial | interaction | systems | applications]
         each: read 5 docs -> gather primary sources -> draft + evidence table
                 |
                 v
Phase 3  ADVERSARIAL REVIEW & REVISION       [agent-reviewer] -> PASS | REVISE
         REVISE returns to the owning agent only; max 2 rounds per section
                 |
                 v
Phase 4  SYNTHESIS & DELIVERY                [agent-orchestrator]
         integrate -> executive summary -> references -> README + STATUS
```

Gates: Phase 2 does not start until all five guidelines files exist. Phase 4 does not start
until every section carries a `PASS` verdict in `workspace/reviews/review-summary.md`.

## 5. Handoff protocol

Every handoff writes three things:

1. **The artifact** (draft, evidence table, review) at its owned path.
2. **A row in `logs/handoffs.md`**: timestamp, from, to, artifact path, one-line state, open questions.
3. **A row update in `workspace/STATUS.md`**: task moved between Pending / In Progress / In Review / Blocked / Done.

A handoff is not complete until all three exist. Chat messages are never the record.

## 6. Research rules (summary — full text in `guidelines/research-standards.md`)

- Primary sources only: papers, benchmark leaderboards, vendor technical documentation, standards bodies.
- Every quantitative claim carries a reference ID from `reports/references.md`.
- A number you cannot trace to a fetched source is written as `[UNVERIFIED]`, never estimated and never rounded into existence.
- Never merge numbers measured on different hardware into a single "performance" figure without labelling the hardware.
- Conflicting sources are reported as a conflict, with both values and both sources.

## 7. Quality bar

Scored against `guidelines/quality-rubric.md` on six axes. A section ships only at **≥ 3.5/5
weighted** with no axis below 2. Two consecutive failures on the same section escalate to the
user per `guidelines/escalation-policy.md`.

## 8. Skills

Global skills live at `/Users/ONouh/.agents/skills/`. The mapping of skill → agent, with exact
paths and the specific reference files each agent must open, is in
`guidelines/skills-manifest.md`. Do not invoke a skill that is not assigned to you.

## 9. Current state

See `workspace/STATUS.md` for the live board and `logs/handoffs.md` for the chronological record.
