# MATCH3 MASTER ORCHESTRATOR

**One Claude Code lead. Eight independent GitHub repositories. Eight specialist Claude agents plus a read-only QA reviewer. No game source is stored here.**

## Scope

This repository contains **instructions, repository manifests, task-routing rules and report templates only**. It is not a service, a game engine, a scheduler daemon, a dashboard application or a replacement for any child's `TASKS.md`.

GitHub repository metadata does not automatically connect, execute, synchronize, grant write access, or continuously monitor the other eight repositories. Coordination runs **only while an authorized Claude Code session is active**, with actual GitHub credentials, accessible working trees and permissions. Agent Teams are experimental; the included `.claude/settings.json` enables them where supported. See `CLAUDE.md` for the execution contract.

## Managed repositories

- `Sekiph82/Match3-Level-Factory`
- `Sekiph82/MATCH3_ENGINE`
- `Sekiph82/MATCH3-Visual-UI-Factory`
- `Sekiph82/Coral_Rescue`
- `Sekiph82/Garage_Legends`
- `Sekiph82/Dino_Islands`
- `Sekiph82/Wonder_Pop`
- `Sekiph82/The_Fractured_Realms`

The eight source repositories remain independent, with their own histories and canonical root `TASKS.md` files. No submodules or source duplication are needed.

## One-time GitHub installation

1. Create the empty repository **`Sekiph82/MATCH3-MASTER-ORCHESTRATOR`** in GitHub. Choose visibility deliberately; private is recommended while planning and evidence may contain sensitive information. Do not initialize with a README if publishing the entire prepared folder as an initial commit.
2. Publish **the contents of this directory** (not the ZIP itself) at the root of that new repository. Preserve hidden `.claude/` and nested directories. Git commit and push, or GitHub's upload interface if it preserves the folder structure.
3. On the owner's machine, make the master and eight repositories accessible to Claude Code. Detect existing Windows checkouts first. Do not overwrite or re-clone a dirty owner project. Verify all `git remote -v` targets and account permissions.
4. Start **interactive Claude Code in the master repository**, with access to the approved sibling repositories. Then instruct: **"Act as Match3 Master Orchestrator. Audit all eight repositories; build the dependency-aware task plan; delegate ready tasks to the matching Claude agents; require independent Claude QA; and send me one consolidated status report. Respect every safety and release gate."**

Agent configuration does not bypass Claude tool permissions. If sibling paths are not available, authorize them using Claude Code's directory-access controls or start from an approved common workspace. Do not store tokens/passwords here.

## Authority and documents

- `CLAUDE.md`: lead agent's operating agreement.
- `REPOSITORIES.yaml`: exact eight repositories and assigned agents.
- `DEPENDENCIES.yaml`: cross-repo dependencies and release gates.
- `ORCHESTRATOR_RULES.md`: assignment, audit, safety and reporting policy.
- `.claude/agents/*.md`: actual Claude Code subagent definitions with frontmatter.
- `agents/*.md`: role runbooks referenced by the subagents.
- `orchestrator/*.md`: six human-readable operating procedures, **not executable code**.
- `TASKS.md`: setup/coordination tasks for this master ONLY; per-project tasks stay in their own repositories.
- `state/`, `reports/`, `dashboards/`: lightweight Markdown templates; no database, background job or web app is deployed.

**Owner precedence:** only the owner can approve purchases, live cloud/device tests, licensing exceptions, monetization or release. Work must respect any narrower source-repository restrictions and independently verified evidence gates. No GitHub Actions/paid CI are authorized.
