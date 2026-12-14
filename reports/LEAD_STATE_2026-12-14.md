# Lead state snapshot | 2026-12-14 (resume point)

Process rule: builders push only to refs/heads/claude/<task>; lead fast-forwards main only after independent qa-manager PASS at exact SHA + lead-verified Unity receipts. No force push; rebases get new branch name (-v2/-v3).

## origin/main (fetched 2026-12-14)
ENGINE c1c6118 | LFX 142aa3a | VUF 48ce7a9 | Coral e629dc4 | Garage 197af95 | Dino ecb095a | WonderPop 71665d0 | Fractured 980e50e
All 8 last commit 2026-11-25 owner "Append owner-directed ImageGen V3 integration tasks" -> must read before dispatch.
Engine main moved b728956 -> c1c6118 (owner commit(s)); check whether only TASKS.md changed.

## Engine review branches (unmerged)
- claude/eng-m14-006-interruption (aa3e163) QA FAIL -> superseded
- claude/eng-m14-006-interruption-v2 (db2b966) builder 2811/2811; needs rebase onto c1c6118 + lead verify + QA
- claude/eng-m20-009-011 (aef545d) builder 2830/2830; needs rebase + QA incl. crypto review (hand-rolled ECDSA P-256)
- claude/eng-m20-013-followups: builder stopped by rate limit; status unknown
- claude/eng-m20-015-followups (64ddf79): v2 (exclusivity lift + rebase) never pushed
- claude/eng-m20-013-qa-round: merged (b728956)

## Sessions
No Match3 sessions linked to this one. Other local sessions belong to unrelated projects -> do NOT wake without explicit owner OK per project.
Old subagents (build-m20-015, build-m16-011-m20-013) from 2026-11 likely not resumable -> start fresh engine builders.

## Open owner decisions
(a) LFX-M14-002 offer metadata vs Engine forbidding offer keys; (b) child profiles excluded from all rollouts incl. bug-fix; (c) Wonder_Pop catch-up flag default OFF; (d) production signing approach vs hand-written ECDSA.

## Load-sensitive tests to recheck idle
LFX test_bounded_benchmark.test_windows_job_object_stops_cpu_over_budget_process; Engine PlayMode M11_008 Addressables.
