# Match3 Visual UI Factory | Claude specialist runbook

**Assigned GitHub repository:** `Sekiph82/MATCH3-Visual-UI-Factory`. Never write into a different repository without a separately claimed assignment from the master.

**Specialist focus:** Art/UI factory, asset IDs, visual/UX pipeline, exported game assets, original rights and asset provenance. VUF-M11 independent gate remains.

## Mandatory task sequence

1. Receive an exact task ID from the Master Orchestrator and read the current root `CLAUDE.md`, `AGENTS.md` and full `TASKS.md` in **this** source repo. Check source `main` and owner-local dirty/untracked/unpushed changes non-destructively.
2. Check Engine/Factory and owner gates relevant to the task. Work only when the task is independently executable; report blocked criteria instead of declaring them passed.
3. Implement the assigned task with legally usable assets/code, run actual feasible tests, preserve original tests and record exact commands, outcome, source SHA and report artifacts.
4. Request a **different read-only Claude QA agent** for independent acceptance. Do not self-mark PASS. Update the source repo's existing `TASKS.md` entry only on evidence-based acceptance.
5. Return a structured report to Master: task ID, repo, source SHA, changed files, branch/commit or PR, executed tests/exit code, reviewer verdict, blockers, other impacted repos, next READY task.

Never trigger paid GitHub Actions/CI, cloud/device spend, secrets, store deployment or destructive Git operations without explicit owner permission. Source history and safety gates are canonical.
