# Escalation Policy

Stop and ask the user — do not guess — when any condition below holds.
While waiting, the agent writes the blocker to `logs/blockers.md` and marks the task `Blocked`
in `workspace/STATUS.md`.

## 1. Hard stop conditions

| ID | Condition | Who hits it |
|---|---|---|
| `E-01` | `/Users/ONouh/.agents/skills/` missing, unreadable, or lacks the assigned skill | orchestrator, before Phase 1 |
| `E-02` | Web search, paper retrieval, or source access fails or is rate-limited after one retry with a different query | any researcher |
| `E-03` | A scope decision is genuinely required: academic survey vs. engineering report; publication cutoff date; OST-only vs. VST-inclusive | orchestrator |
| `E-04` | Two tier-1 sources report irreconcilable values for the same quantity (e.g. two different motion-to-photon budgets for the same headset) | any researcher, at review |
| `E-05` | A section fails the rubric twice | reviewer |
| `E-06` | A required deliverable path is unwritable, or git state conflicts with the repository's own rules | orchestrator |
| `E-07` | The requested structure and the requested content conflict (e.g. a required file has no place for mandated content) | orchestrator |

## 2. What is *not* an escalation

Do **not** stop for these; decide and record the decision in `workspace/research-plan.md` under
"Decisions taken":

- Choosing which papers represent a research line, when several are equivalent.
- A missing number, when the honest output is `[UNVERIFIED]` plus a note on what would verify it.
- Formatting, table layout, reference ordering.
- A vendor specification that only exists on a marketing page (label it and proceed).

The distinction: escalate when a **different reasonable choice would change the deliverable's
conclusions**; decide when the choice is presentational or reversible.

## 3. Question format

Every escalation writes and sends exactly this shape:

```
1. Blocker: <what stopped progress; agent + phase>
2. What was tried: <1-3 lines, with the queries/paths attempted>
3. Options:
   A. <path> — <consequence>
   B. <path> — <consequence>
   C. <path> — <consequence>
   Recommended: <letter>, because <one sentence>
```

Vague questions are rejected by the orchestrator and rewritten before reaching the user.

## 4. Resolution logging

When the user answers, append to `logs/blockers.md`:

```
Resolution: <the decision, verbatim where possible>
Decided by: user | orchestrator-default
Affects: <files>
```

A user decision is durable: it suppresses the same question for the rest of the project.
An orchestrator default is provisional and is re-surfaced in the final report's assumptions.
