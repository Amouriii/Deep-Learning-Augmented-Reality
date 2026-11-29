# Orchestration Protocol

## 1. Dispatch contract

Every task handed to a sub-agent carries all six fields. A task missing any field is malformed
and must be returned.

```
Objective:        one bounded outcome, one sentence
Owned files:      exact paths this agent may write (nothing else)
Interface:        shared identifiers (R-IDs, table schemas, section numbering) it must honour
Acceptance:       3-5 testable conditions
Out of scope:     what it must not cover, even if tempting
Validation:       which checks it must run before declaring done
```

## 2. Task states

`Pending → In Progress → In Review → Done`, with `Blocked` reachable from any state.
Transitions are recorded in `workspace/STATUS.md`; there is no transition without a matching
row in `logs/handoffs.md`.

A task is `Done` only when its artifact exists at the owned path, its evidence table is
populated, and its review verdict is `PASS` or `PASS_WITH_NOTES`.

## 3. Parallelism rules

Parallel dispatch is permitted because every draft file has exactly one writer and no agent
performs git operations except the orchestrator. The conditions that make a shared tree safe:

1. Committed baseline before Phase 2.
2. Exclusive write sets (see the roster in `AGENTS.md`).
3. No sub-agent runs `git add`, `commit`, `reset`, or `checkout`.
4. One aggregate verification (the reviewer + orchestrator) at the end of the wave.
5. Rollback limited to attributable paths — a bad draft is rewritten by its owner, never reverted globally.

If any condition breaks, serialise the wave instead.

## 4. Dependency map

```
guidelines/* ──────────────┬──> 01-spatial-vision ─────┐
research-plan.md ──────────┤                           │
                           ├──> 02-semantics-interaction ──> review ──> synthesis
                           ├──> 03-edge-systems ────────┤
                           └──> 04-applications-outlook ┘
```

Hard dependencies:
- `03-edge-systems` consumes the latency and parameter figures from `01` and `02`. It may start in
  parallel but must reconcile its budget arithmetic against their final tables before handoff.
- `04-applications` consumes the failure-mode list from `01` and `02`.
- Synthesis consumes only `PASS`/`PASS_WITH_NOTES` sections.

Softer dependency: `02` uses the depth/occlusion output of `01` to motivate segmentation-driven
occlusion. Both must state the same occlusion mechanism or the reviewer flags it.

## 5. Revision loop

1. Reviewer writes `workspace/reviews/review-<NN>-<section>.md` with a numbered fix list.
2. Owning agent revises **only its own** draft and appends a "Revision log" section naming each fix and what changed.
3. Reviewer re-checks only the open findings, plus one new falsification attempt.
4. Two rounds maximum. Third failure → `E-05` escalation.

## 6. Synthesis rules

The orchestrator may:
- reorder, compress, and cross-reference;
- normalise terminology to the glossary in `research-plan.md`;
- move a detail into an appendix;
- add transitions and a synthesis narrative.

The orchestrator may **not**:
- change a number;
- drop a `[UNVERIFIED]` flag;
- resolve a cross-section contradiction by deleting one side — it must be stated in the report;
- add a claim that no draft or evidence file supports.

## 7. Naming and cross-references

- Section files: `NN-slug.md` (zero-padded, stable).
- Review files: `review-NN-slug.md`.
- Reference IDs: `R01`…`R72` in this project, allocated in `reports/references.md`, never reused.
- Tables: `T-<section>-<n>` so a reviewer can cite a cell.

## 8. Failure handling

| Situation | Action |
|---|---|
| Agent produces output but skips its evidence table | Task stays `In Review`; reviewer issues `REVISE` on completeness |
| Agent claims a source it did not open | Auto-fail condition 2; section returned, incident noted in `logs/blockers.md` |
| Two agents claim the same file | Orchestrator reassigns ownership before any write; never merge by hand |
| Reviewer and author deadlock | Orchestrator adjudicates by re-reading the cited source, records the ruling |
