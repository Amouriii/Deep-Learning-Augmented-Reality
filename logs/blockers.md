# Blockers and Clarifications

Format per `guidelines/escalation-policy.md`. Newest last.

---

## B-001 — E-03 scope decisions (resolved by default, not by user)

**Blocker:** The mission requires an academic survey *or* an industry engineering report, a
cutoff year, and a choice between OST glasses and VST headsets. None was specified.
`agent-orchestrator`, Phase 1.

**What was tried:** Re-read the mission's deliverable standards (§6). They mandate quantitative
comparison tables, system-level trade-offs against motion-to-photon latency and thermals, and a
research roadmap — which is engineering-report shaped, not literature-review shaped.

**Options:**
- A. Ask the user and pause the build.
- B. Adopt defaults: engineering-oriented technical survey, cutoff 2026-11-29, both OST and VST.
- C. Assume academic survey, ost-only.

**Resolution:** B. The deliverable standards already constrain the genre; the remaining choices
are reversible and do not change any conclusion.
**Decided by:** orchestrator-default (provisional — user may override; see
`workspace/research-plan.md` §2).

---

## B-002 — Benchmark numbers are not portable across harnesses

**Blocker:** SLAM and pose benchmarks report ATE/AR under different protocols (scale alignment,
loop closure, input modality). A single "best" table would be misleading. `agent-spatial`, Phase 2.

**What was tried:** Located the protocol statement in each source; where it is absent, the cell is
marked `†`.

**Options:**
- A. Report one headline number per method.
- B. Report per-dataset numbers with dataset/metric/modality/hardware columns and `†` footnotes.

**Resolution:** B. Adopted as a repository-wide rule (`guidelines/research-standards.md` §5).
**Decided by:** orchestrator-default.

---

## B-003 — Vendor photon-latency figures are not comparable measurements

**Blocker:** Apple states 12 ms photon-to-photon for Vision Pro [R33]; XREAL states 3 ms
motion-to-photon for One Pro [R41]. These are different quantities (PTP vs. M2P) measured by
different parties, and the XREAL figure is a vendor claim about a 3-DoF display pipeline, not a
full 6-DoF AR stack.

**What was tried:** Found one independent measurement for Vision Pro (~11 ms, OptoFidelity [R34])
and none for XREAL One Pro.

**Resolution:** Both figures quoted with attribution and quantity labels; no cross-device ranking
is drawn from them. Independent measurement preferred wherever it exists.
**Decided by:** agent-systems + agent-reviewer.

---

## B-004 — No primary source for per-vertical ROI outside manufacturing and surgery

**Blocker:** Education, retail, and automotive HUD deployments lack a tier-1 quantitative
evaluation comparable to the surgical-accuracy and manufacturing-time studies. `agent-applications`, Phase 2.

**What was tried:** Searched for peer-reviewed outcome studies per vertical; only manufacturing
process-time and surgical registration accuracy had usable primary measurements.

**Resolution:** Those verticals are described by deployment pattern and constraint, with
`[UNVERIFIED]` on any claimed benefit. No borrowed numbers from adjacent verticals.
**Decided by:** agent-applications, accepted by agent-reviewer.

---

## B-005 — Thermal and wattage data for shipping headsets is not published

**Blocker:** No vendor publishes sustained power draw or thermal throttling curves for Quest 3,
Vision Pro, or AR glasses. `agent-systems`, Phase 2.

**What was tried:** Vendor briefs [R38][R39][R40] give platform capabilities, not measured draw.
Found an independent phone-SoC measurement (Qwen 1.5B under 5 W, 3B ≈ 4.3 W during decode on a
OnePlus 12 [R71]) which is the closest published analogue.

**Resolution:** Report the phone measurement as an analogue with its device named; mark headset
sustained-power figures `[UNVERIFIED]`. Do not convert phone watts into headset budgets.
**Decided by:** agent-systems, accepted by agent-reviewer.
