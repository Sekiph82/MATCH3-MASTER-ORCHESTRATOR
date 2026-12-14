# Cross-Repository Coordination Rules

1. **Single lead:** Master Claude orchestrator alone prioritizes and dispatches cross-repository AI work; owner decisions override everything. Assign **one Claude Code specialist per relevant repository**. Other agents/tools cannot independently create competing task plans.
2. **Eight independent repositories:** Keep source, histories, build settings, tests, art assets and authoritative root `TASKS.md` in each original repo. This ninth repo contains no game source, duplicate trackers or cross-repo code changes.
3. **Claim and release:** Before implementing, record `repo / source TASKS ID / current SHA / assigned agent / status` in the session's task board. Enforce max one writer per repo/worktree. Permit simultaneous work in separate repos when no unverified dependency or shared file conflict exists.
4. **Original tasks win:** Never mark a checkbox completed solely to make the dashboard green. Status, criteria and owner block conditions remain on the source repo's same task row; master's reports are links/summaries only.
5. **Cross-repo handoff:** If changes affect engine-facing schemas, boosters, levels, art/UI or build pipelines, verify compatibility, request follow-ups in affected repos and demand integrated tests. Do not update dependent games before the real prerequisite is ready.
6. **Independent read-only QA:** Use a different Claude reviewer/session. Require original assertion inspection, source SHA provenance, reproducible executed tests, failures/skips and actual runtime screenshots where relevant. If acceptance needs devices/cloud/rights/owner approval that are unavailable, mark **BLOCKED / NOT_VERIFIED**. Builder self-review is never independent PASS.
7. **Safety:** No paid CI/GitHub Actions, force-push, destructive reset/clean, owner-file overwrite, real cloud/device runs, secret access, new SaaS spending, store release, real ad/IAP or privacy-impacting feature changes without explicit owner approval. Preserve existing local uncommitted work and evidence.
8. **Recovery:** After interruption, re-read live remote and existing local worktrees. Do not assume a task report or cached Markdown is an accurate source SHA. Do not silently retry an already published change.
9. **Costs/concurrency:** Spawn only needed agents; cap parallel agents to actual machine/resources/tool capacity; avoid simultaneous heavyweight Unity tests. Never claim 24/7 execution: the repo alone is not a scheduler.
10. **Reporting:** Lead reports every completed task by source ID and commit/PR, genuine test outcomes, separate QA verdict, unmet dependencies and next safe READY work. Record blocked tasks as blockers, not failures of the agent to work.

## One task assignment envelope

- Repository (exact owner/name) and source `TASKS.md` task ID
- Purpose/acceptance/forbidden scope
- Branch and current source SHA; owner-local dirty-state check
- Dependencies and independent acceptance gates
- Assigned single-writer specialist; target reviewer
- Evidence/test commands and output location
- Completion report with exact commit/PR and PASS/FAIL/NOT_VERIFIED

## Project-specific caveat

Each original project's *latest direct owner override* is read first. In particular `ENG-M24`, `LFX-M14`, `VUF-M11` are non-optional dependent release gates. A master role description is not permission to falsify those gates or exceed existing cost/device authorizations.
