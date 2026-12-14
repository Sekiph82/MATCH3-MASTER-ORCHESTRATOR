# Match3 lead session | 2026-12-14

Real outcomes of the 2026-12-14 interactive Claude Code session. Source of truth stays each repository's own `TASKS.md`; this file only links and summarizes. Local evidence files (Unity XML/logs, assert receipts) live on the owner machine and are referenced by SHA-256 only. No GitHub Actions, paid CI, cloud runs, store, ads/IAP or production keys were used. All commits carry `[skip ci]`.

## Process used

- Builders: Claude specialist subagents (`.claude/agents/*`), one writer per repository, each in its own git worktree (owner checkouts untouched). They push only to `claude/<task>` branches, fast-forward, never force.
- QA: separate read-only `qa-manager` subagent per change; verdicts below are its words.
- Lead: re-runs tests itself (headless Unity `-batchmode -nographics`, Python suites), then fast-forwards `main` only after independent QA PASS (or CONDITIONAL with conditions met by the lead's own evidence).

## Eight repositories: `main` start of day -> end of day

| Repository | Start | Now | Commits |
|---|---|---|---|
| [MATCH3_ENGINE](https://github.com/Sekiph82/MATCH3_ENGINE) | c1c6118 | d137e15 | 65 |
| [Match3-Level-Factory](https://github.com/Sekiph82/Match3-Level-Factory) | 142aa3a | a44faf1 | 52 |
| [MATCH3-Visual-UI-Factory](https://github.com/Sekiph82/MATCH3-Visual-UI-Factory) | 48ce7a9 | 9dec6c2 | 9 |
| [Coral_Rescue](https://github.com/Sekiph82/Coral_Rescue) | e629dc4 | 5e1bb0c | 2 |
| [Garage_Legends](https://github.com/Sekiph82/Garage_Legends) | 197af95 | 50f1ef3 | 2 |
| [Dino_Islands](https://github.com/Sekiph82/Dino_Islands) | ecb095a | 51678c7 | 2 |
| [Wonder_Pop](https://github.com/Sekiph82/Wonder_Pop) | 71665d0 | 2258c20 | 2 |
| [The_Fractured_Realms](https://github.com/Sekiph82/The_Fractured_Realms) | 980e50e | e1d2d04 | 8 |

## Engine (MATCH3_ENGINE)

| Task | Merged at | Lead evidence | Independent QA |
|---|---|---|---|
| ENG-M20-009/011/013/015 (signed LiveOps config, ES256, QA matrix, timed+endless per title) | 2683ca3, 0913494, ed3dcce | Unity EditMode 2949/2949, 2974/2974, 2976/2976 | CONDITIONAL (conditions met) |
| ENG-M14-006 (rewarded-ad interruption/timeouts) | 9e060e2..c3fcfad (v6) | Unity 2974/2974 | CONDITIONAL (conditions met) |
| TASKS sync (009/011/015 -> IMPLEMENTED_PARTIAL) | 7284e20, 7f78c3e | diff = TASKS.md only | PASS |
| **ENG-M24-001** core mechanics regression (41 cases x 5 real profiles, real SDK solver, no mocks; fail-closed assert script) | 92631bb, 635298c | Unity 3017/3017; assert PASS (full SHA) | CONDITIONAL (met) |
| ENG-M24-001 hardening 1 (independent refill/gravity/cascade oracles, real FailClosed digest, clean-tree receipts) | a82ff8a | Unity 3017/3017; assert PASS | CONDITIONAL (met) |
| ENG-M24-001 hardening 2 (named exemptions, compile-define hash, all code hashed) | de86831 | Unity 3017/3017; assert PASS, tree clean | CONDITIONAL (met) |
| ENG-M24-001 hardening 3 (exemption = ProjectAuditorSettings.asset only, more compile settings hashed, ignored files/index flags = dirty, `why=` field) | 4606371 | Unity 3017/3017 (XML sha256 6abd920e...); assert PASS, why=none | CONDITIONAL (met) |
| **ENG-M24-006** LiveOps/content rollback slice (36 cases x 5 profiles: signed config promotion with owner approval, tamper/wrong-key rejection keeps last-known-good, v2->v1 rollback, offline fallback, expiry window edges, owner kill switch) + M24-001 nits | c450f4c..f637e45 | Unity 3053/3053 twice (XML sha256 529f1d79...); 006 and 001 asserts PASS; post-run diff: 0 compile-settings keys changed | CONDITIONAL (both conditions met) |
| ENG-M24-006 follow-ups (pack rejections through real stage/promote flow, explicit reason asserts, until+1 edge, honest NOT_VERIFIED for trusted time and gate wiring) | 59c6f3b..74202f5 | Unity 3053/3053; 006 and 001 asserts PASS; 0 compile-settings keys changed | CONDITIONAL (met) |
| **ENG-M17-012 + ENG-M17-006** progress/collection field-level merge (`ProgressMergeGate`, opt-in; per-level max stars, graph-checked unlock union, collection prefix-only, RewardLedger key union with balance rebuild; fail closed on premium/iap/ad_ssv (`PremiumReconciliationOnHold`), grant-time conflict, oversize merge; Wonder_Pop always `WonderPopMergeProhibited`) | d2b53ef..a21cadc (2 QA rounds) | Unity 3084/3084; M17 (31 cases), M24-006, M24-001 asserts PASS, tree clean; real-Unity mutations A/B/C/G killed | round 1 CONDITIONAL (blocking B1: paid keys auto-merged) -> round 2 PASS |
| ENG-M17-012 nits (iap/ad_ssv checks split; per-sub-check real-Unity mutations G1/G2/G3 killed, G4 shown equivalent because the ledger balance never decreases; round-1 mutations A/B/C rerun at final SHA; closed paid-flow source set pinned (case 07); TASKS known limitations N3/N5/N6) | b0ad3d6, 22d3159 | Unity 3089/3089; M17 (36 cases), M24-006, M24-001 asserts PASS, tree clean | CONDITIONAL (met) |
| **ENG-M24-011** five-game feature matrix / no-gap acceptance (31 cases x 5 real profiles, 140 rows classified from runtime behaviour: 45 always-on core enabled, 82 implemented but disabled by shipped policy, 8 `GATE_PERMITS_ADULT_CONSENT_ACTIVATION_NOT_VERIFIED` (ad-eligibility and analytics-consent gates for the four general-audience titles under the 2026-10-23 business-profile decision; no SDK or serving; activation owner-reserved), 5 `GATE_ONLY_FEATURE_NOT_IMPLEMENTED` (friends/invites); child profiles stay suppressed with backend flags forced on; Wonder_Pop assert-only, all gates refuse) | 3698b75..b512929 (2 QA rounds) | Unity 3120/3120; M24-011, M24-001, M24-006, M17-012 asserts PASS, tree clean; `GO_LIVE_BLOCKERS=ads_eligibility_gate,analytics_consent_gate,friends_invites`; real-Unity mutations M1-M3, B1a, B2a, B2b killed | round 1 CONDITIONAL (B1 ads/telemetry overstated as enabled, B2 friends had no runtime) -> round 2 CONDITIONAL (met) |
| **ENG-M24-005** account/cloud consistency matrix (37 cases x 5 real profiles; guest offline play -> queued actions -> reconnect/replay -> link -> reinstall/second device -> merge conflict -> export/deletion through real runtime gates; test-side stand-ins disclosed: cloud store, deletion executor, queue payloads, diff application, sync commit, entitlement classification; eligible profiles: lost=0, double_grant=0, byte-exact restore, tampered cloud copies refused, premium/iap/ad_ssv stay ManualRequired; deletion across 11 devices and 8 cloud branches leaves no remnant in the runtime stores; Wonder_Pop refused everywhere; store restore and authoritative premium balance excluded on owner hold) | b4f1cbb..a41dccb (2 QA rounds) | Unity 3157/3157; all 5 asserts PASS, tree clean; 64 tampered-XML negatives; real-Unity mutations M1-M8 killed | round 1 CONDITIONAL (B1 TASKS overstated runtime coverage) -> round 2 CONDITIONAL (met) |
| ENG-M24-005 nits (deletion-API check covers overloads, statics and 11 purge prefixes; exact store counts before/after deletion; second-player control asserts presence before Clear) | 2b6ffce | Unity 3157/3157 builder; lead 3188/3188 at 840a79c | PASS |
| **ENG-M24-009** five-game demo contract (31 cases x 5 profiles through real runtime planners/gates: navigation Home->World->Chapter->Level->Result->Map, goals/moves/score, stars and unlock incl. 2-star gate, tasks, daily streak, soft economy; no ad or IAP step needed under shipped defaults; Wonder_Pop assert-only; five neutral Engine-authored demo packs, not Level Factory output; test-side stand-ins disclosed: chapters, prerequisites, star thresholds, scripted moves with no real board, verified flag, task/daily definitions, coin amounts) | e6d7af8..840a79c | Unity 3188/3188; 6 asserts PASS, tree clean; 66 negatives; runtime mutations D1-D5 killed | PASS (IMPLEMENTED_PARTIAL; backend/store sandbox and Drive evidence still open) |
| ENG-M24-009 nits (adult ad-eligibility gate asserted as permits-but-not-activated for the four titles, matching M24-011; graph-construction refusal counted apart from navigation refusals; pack SHA and pack-neutrality tamper negatives built in a scratch clone; TASKS evidence at the merge SHA) | cd8f85e, 89be3c9 | Unity 3188/3188; 6 asserts PASS, tree clean; 72 negatives; 3 pack negatives | CONDITIONAL (met) |
| **ENG-M24-004** telemetry and consent validation, source-only part (31 cases x 5 profiles over the real taxonomy, funnel, KPI, consent-analytics and tracking-denial gates with shipped defaults; zero transmission in 13 scenarios incl. default, consent denied, opt-out, ATT denied, child/minor and foreign consent record; consent withdrawn mid-session drops queued events and never resends them; adult explicit consent for the four titles reaches a test-only counting transport and is classified gate-permits/activation-not-verified, nothing activated; Wonder_Pop sends nothing; payload types carry no personal-data fields; the engine has no telemetry dispatcher, so the session composing the gates and the drop-on-withdrawal step are test-side and disclosed; plus M24-009 negative-script path hardening) | 6af54c2..3ccc1e3 | Unity 3219/3219; 7 asserts PASS, tree clean; 67 negatives; runtime mutations T1-T5 killed | PASS (IMPLEMENTED_PARTIAL) |
| ENG-M24-004 QA nits N1-N6 (consent_denied fails on its own under the mutation; Wonder_Pop refusals of the tracking-denial and event-pipeline gates checked directly; finding 5 widened to randomized loot packs, social rank and forced store prompts; new finding 7: no runtime path maps the age model to the analytics consent basis; limits of the reflection and source-text checks stated; tests and TASKS only) | d137e15 | Unity 3219/3219; 7 asserts PASS, tree clean | CONDITIONAL (met) |

Mutation checks (deliberately broken mechanics) failed the matrix as expected: L/T detection off -> 10 cases; refill empty -> 25; refill RNG drift -> 20; diagonal tie-break inverted -> 5 (real Unity); single-stage cascade -> 5 + 3 golden (real Unity). Negative receipts (define added, allowUnsafeCode flipped, ignored .cs) all FAIL the assert in real Unity.

**ENG-M24-001 status: IMPLEMENTED_PARTIAL, not accepted.** Still NOT_VERIFIED: release-candidate SHA rerun, per-profile PlayMode SDK DemoGame replay, LFX solver parity, redacted Drive evidence, final independent QA. Refill oracle transcribes the engine PRNG (guards drift, not design); scores 397/568/942 are regression pins.

ENG-M24-011: IMPLEMENTED_PARTIAL, merged at b512929. Go-live blockers reported by the matrix: ad-eligibility gate and analytics-consent gate (activation owner-reserved, no SDK), friends/invites (no runtime). Still NOT_VERIFIED: mode/content UI, real ad/IAP/analytics/Game Center/Play Games/friends/leaderboard SDKs or backends, devices, Drive, Factory schema parity.

ENG-M17-012/006: IMPLEMENTED_PARTIAL, merged at a21cadc. Still NOT_VERIFIED: real Cloudflare save transport, two real devices, store/backend sandbox receipts, premium/purchase reconciliation (on hold, owner-reserved), redacted Drive evidence, legal/privacy sign-off.

ENG-M24-006: IMPLEMENTED_PARTIAL. Real-Unity mutations: signature check skipped -> 18 failures; kill switch ignored -> 14. NOT_VERIFIED: real CDN/backend, devices, RC SHA rerun, Drive, trusted time for pack/event expiry, production wiring from accepted bundle to feature/event gates. Found: existing Engine tests (signed native bundle build, Addressables content build) write ProjectSettings/Addressables files during the run; hygiene follow-up queued. ENG-M24-003 (rewarded ads) held back because it borders owner-reserved monetization policy.

## Level Factory (Match3-Level-Factory)

| Task | Merged at | Lead evidence | QA |
|---|---|---|---|
| LFX-M07-006 load-independent CPU-budget test | 80dc9f9 | Python suite | see LFX TASKS.md row |
| LFX-M14-005 offline release-package leak scanner (+2 QA rounds) | 764e0fc..2cfb878 | Python suite | see LFX TASKS.md row |
| LFX-M14-007 reproducible local suite receipt (+2 QA rounds: redaction, pins) | fb22ff0..452a3b3 | focused 24/24; receipt sha256 5/5 OK, no username | PASS |
| **LFX-M14-003** OTA/offline replay bound to Engine signed-manifest contract (MATCH3-CONTENT-V1, pinned Engine 74202f5; strict stdlib RSA PKCS#1 v1.5 verify with full-encoding compare; Engine-signed Coral starter manifests verify; Release channel refused) | f83d894, c99514b | full Python suite 443 OK (1 skipped) with Engine cross-check enabled; 5 mutations caught (builder) | CONDITIONAL (met) |
| LFX-M14-003 follow-ups (real per-step claim-ledger check, Int32/Int64 bounds and bool guards, sealed VerifiedRelease re-checked in promote, legacy JSON prototype renamed `legacy_*`) | 0909709, 001df7c | full suite 454 OK (1 skipped) with Engine cross-check; 9 mutations caught (builder) | CONDITIONAL (met) |
| LFX-M14-003 follow-ups 2 (seal re-verifies RSA against the recorded pinned key on every promote; docs/TASKS state it is a misuse guard, not a security boundary; claim tests assert the right failure; full log headers; `-W error` run) | 6fa5d90, 69b2e8d | full suite under `-W error` 456 OK (1 skipped) with Engine cross-check; 10 mutations caught (builder) | CONDITIONAL (met) |
| LFX-M14-003 nits 3 (rogue-key rewrite documented, SIGNATURE_VERIFICATION_FAILED asserted, redacted log headers) | 4eec6c6, 22e2629 | in full suite below | PASS (via M14-012 rounds) |
| **LFX-M14-012** optional future capabilities signoff: Engine constants read from pinned C# source (strict fail-closed extractor, 4 vendored files pinned by blob id at Engine a21cadc); timed/endless/competitions/leaderboards bound to Engine flags; ads/IAP/social/targeting `NOT_BOUND_IN_M14_012` (Engine deny gates recorded by blob id, not exhaustive); Wonder_Pop denies all six options even with an approval record; all five titles off; age bands untouched | 6029c7b..a02393a (3 QA rounds) | full suite 495 OK (1 skipped) normal and `-W error` with Engine cross-check; 8 mutations caught (builder) | round 1 CONDITIONAL (B2 wording) -> round 2 CONDITIONAL (B3 receipt field) -> round 3 CONDITIONAL (met) |
| LFX-M14-012 nits (receipt walk matches `wonder_?pop` keys and requires exactly True/None; AgePrivacyMatrixGate and ExperimentAssignment recorded-not-parsed for behavioralTargeting; KidProfileGate IAP note corrected) | 6ff629e, 493077b | full suite 495 OK (1 skipped) normal and `-W error`; 2 mutations + 2 controls | CONDITIONAL (met) |
| **LFX-M14-005** publish-time leak scan (Factory bundles packed into a deterministic in-memory zip and scanned by `release_binary_scan` inside `stage_release`; clean only on exit 0 plus a report matching sha256, member count, kind and empty findings; exit 1/2/3, exceptions and missing or inconsistent reports refuse staging; key-like fixtures built at runtime). Also M14-012 hyphen nit (`wonder[\s_-]?pop`) | 11dd9a4..03cead6 | full suite 514 OK (1 skipped) normal and `-W error`; no key material in diff; 3 mutations + hyphen mutation/control | CONDITIONAL (met) |
| LFX-M14-005 follow-ups (Factory promote requires a sealed scan attestation with bundle rebuild and compare; injected scanners refused at staging; scanner member count mirrors nested-zip recursion; OS-independent bundle bytes; scanner v4 hashed at import; pre-existing key-like test literals built at runtime) | 296f2bf, e805c31 | full suite 534 OK (1 skipped) normal and `-W error`; no key-like literal in Tools/; 5 mutations | CONDITIONAL (met) |
| LFX-M14-005 nits (scan attestation registry: only objects registered after a real clean scan can be promoted, closing the dataclasses.replace seal-carry forgery; documented limit: private-registry access or another process is not covered, misuse guard not a security boundary; member counting enforces all scanner limits; refused steps read clean:false; remaining token-prefix test literals built at runtime) | 2ab497d, e724e03, 259846f | full suite 544 OK (1 skipped) normal and `-W error`; no key-like literal added; 2 mutations | CONDITIONAL (met) |
| **LFX-M14-002** manifest signing writer (re-encodes and signs Engine content manifests through a caller-held in-memory signer; Release channel and META_OFFER refused before signing and re-checked after encoding; offer/commerce keys refused in every JSON-bearing file including Addressables catalogs, with duplicate-key refusal; input snapshotted once; optional pinned-key check refuses a rogue key with the same id; Engine-signed Coral starters re-encode byte-identically and round-trip through verify_manifest/offline_bootstrap_select; no key file/env/network access; production keys LFX-M14-006 still BLOCKED; offer metadata owner-reserved) | 3925d7a..d92f1ed (2 QA rounds) | full suite 566 OK (1 skipped) normal and `-W error`; 9 writer mutations killed; no key material in tree or evidence | round 1 FAIL (B1 catalog JSON not scanned, B2 duplicate keys hid offer keys) -> round 2 CONDITIONAL (met) |
| LFX-M14-002 nits (BOM-prefixed UTF-8/16/32 JSON declared as another kind is now decoded and key-checked, a real gap found by the new tests; trusted_keys read once and capped at 16; Python/C# lower-casing parity and UTF-16-without-BOM recorded as NOT_VERIFIED) | eb6e55a, 47aabd7, 9dc9046 | full suite 570 OK (1 skipped) normal and `-W error`; 2 mutations | CONDITIONAL (met) |
| **LFX-M10-009** wrong-level emergency response drill, offline (stale level detected by byte-identity to a synthetic canonical registry; signed disable release via the M14-002 writer; cached client recovers to last good release, fresh install uses packaged starter, online client shows level disabled with neighbours playable and no reward; re-enable with canonical version; Engine mirror refuses stale-disable replay; double-disable and below-canonical re-enable refused by Factory/drill checks only; all five profiles, Wonder_Pop from its own source rules; signs and promotes directly, not through the publish scan; plus M14-002 nits NB1/NB3/NB4) | f892c9d..e2eefb2 | full suite 591 OK (1 skipped) normal and `-W error` in an isolated lead worktree; 5 drill mutations + 1 nit mutation | CONDITIONAL (met) |
| **LFX-M13-008** remote-publishing dry run, staging only (Dev/FamilyTest; every publish goes writer -> publish scan -> factory_promote; only applied promotions reach an in-memory stand-in labelled NOT R2/NOT CDN with immutable versions and hash-checked fetch; rollback and client replay over fetched bytes; per-version hash receipts; Engine content-fallback gap shown in the rollback receipt; scan refusal, unregistered attestation, wrong channel, tamper, sequence reuse, overwrite and wrong key all refused; no network, disk or credentials; production, keys, R2/CDN, ENG-M24 and owner approval stay BLOCKED) | d249227, b99ff33 | full suite 603 OK (1 skipped) normal and `-W error` in an isolated lead worktree; 5 mutations | CONDITIONAL (met) |
| **LFX-M09-001 + M09-002** immutable signed level pack, offline source step (BLOCKED -> IMPLEMENTED_PARTIAL; the old blocker 'no real signed manifest' is partly lifted by the M14-002 writer; preview-pack LevelDraft input from a neutral PROTOTYPE_ONLY fixture, labelled not certified; donor-derived fixture refused by the publish scan; MATCH3-CONTENT-V1 via writer -> publish scan -> factory_promote, Dev/FamilyTest only, Release refused before signing; deterministic version id; negatives for mixed channels, duplicates, wrong game, Release, tamper, sequence reuse, copied attestation) plus the M13-008 QA nits | e6f6c85, 6d7ca75, a44faf1 | full suite 615 OK (1 skipped) normal and `-W error` in an isolated lead worktree; 7 mutations | CONDITIONAL (met) |

LFX Unity stays NOT_RUN: an earlier Unity startup launched adb.exe; not re-launched until a desktop-only startup is verified. LFX-M14 gate still open.

## Visual Factory (MATCH3-Visual-UI-Factory)

| Task | Merged at | Lead evidence | QA |
|---|---|---|---|
| IMG-V3-01/02 Codex ImageGen adapter + shared queue (ChatGPT login only, no API key fallback) | 9bbd167..fbe33d3 | 50/50 | CONDITIONAL |
| IMG-V3-02 hardening 1-2 (no auto-retry for real provider, stderr-only quota scan) | ac9ce52, f9e0b69 | 67/67, 74/74 | PASS |
| Python + M11 repro receipts in TASKS | aa1e516 | manifest/handoff sha256 match | CONDITIONAL (met) |
| e2e invalid-PNG test (rebased) | e4a15b8 | full suite 672 OK (9 skipped) | PASS |
| Lead Unity EditMode notes on 27 rows | 795c1ca, 9dec6c2 | Unity 187/187, 35 fixtures (XML sha256 4d8a0503...) | PASS (wording narrowed for M07-005, M11-003/005) |

No live ImageGen run (owner session/quota). PlayMode, device and visual acceptance NOT_RUN. VUF-M11 gate still open.

## Five games (documentation only; no game code before gates)

Design-doc drafts for G03 reference objectives plus offline `tools/check_design_docs.py` hygiene checkers. Checkers are hygiene tools, not gates.

| Game | Merged | Checker self-test (lead) | QA |
|---|---|---|---|
| Coral_Rescue | f4613ae, 5e1bb0c | 71/71 | PASS |
| Garage_Legends | 7015398, 50f1ef3 | 63/63 | PASS |
| Dino_Islands | 73853fd, 51678c7 | 76/76 | PASS |
| Wonder_Pop | 84ab26b, 2258c20 | 73/73 | PASS |
| The_Fractured_Realms | 3371e02..e1d2d04 (5 checker rounds after 4 QA FAILs on approval-clause bypasses) | 150/150, probes 47/47 | PASS |

## Gates (unchanged)

ENG-M24, LFX-M14 and VUF-M11 still need independent PASS. No game is integrated or release-ready.

## Owner decisions open

1. ImageGen live smoke test with owner session/quota; `codex-imagegen` vs `codex.exe`; requeue cap 3; native sizes/resize policy.
2. Production signing keys and custody; max LiveOps record age.
3. VUF `CURRENT_OWNER: CODEX` field.
4. Daltonbr MIT licence use; creative proposals and trademark checks (Jurassic Jungle, Concord).
5. Wonder Pop G07-009 age bands / LFX-M14-004; catch-up flag default OFF.
6. G00-007 Drive policy.
7. LFX-M14-002 offer metadata; summed mode reward caps; endless tournament bound.
8. ENG-M11-008 Addressables: committed M11 QA group uses Remote paths (owner commit 1836a65, 2026-10-19), but NeutralOfficialAddressablesEditModeTests switches it to Local on every run and rewrites content_state.bin. Owner to choose which is authoritative. Until then the lead restores Assets/AddressableAssetsData and ProjectSettings before each Unity run (no owner file changed).
9. Engine business profile (ENG-M13-005, 2026-10-23 decision): `MonetizationEnabled=true` for the four general-audience titles conflicts with the restrictive `IapRestrictionPolicy.Default`; which one governs? (No policy value is changed by the lead.)
10. Engine premium/purchase reconciliation for cloud save merge (ENG-M17-012 holds iap/ad_ssv/PremiumGems as ManualRequired until decided).
11. **Privacy (ENG-M24-005, open, no decision):** Wonder_Pop deletion gates disagree. `DataExportRetentionGate` permits a user-initiated deletion request, while `DeletionFlowGate` and `SaveSnapshotGate` refuse Wonder_Pop, so the Engine has no tested way to delete a Wonder_Pop player's data. Which behaviour is intended?
12. **Privacy/backend (ENG-M24-005):** the Engine has no deletion executor, no per-player purge (shared stores only clear everything; two stores are keyed per game) and no deletion tombstone (a device offline at deletion could re-upload). Needs a design decision for the Cloudflare backend before any release.
13. **Map design (ENG-M24-009 finding):** the Engine `UnlockPlanner` treats a prerequisite level as met once it is unlocked, even if never cleared, and `requiredStars` defaults to 0, so one win can unlock a whole chain up to the next star gate; `NavigationPlanner` also does not check unlock state. The written ENG-M08-003 row does not forbid this. Is this intended map behaviour, or should prerequisites require a clear?
14. **Monetization policy coverage (ENG-M24-009 finding):** the content receiver's forbidden-key list has no ad/placement/rewarded terms; an `x-adPlacement` key is silently dropped rather than refused (no personal data involved). Should ad keys be added to the forbidden list?
15. **Minor protection / privacy (ENG-M24-004 findings, confirmed by QA in source; no decision taken):** (a) Engine `ChildProfileRestrictionsGate` enforces child restrictions only for Wonder_Pop and takes no age input, so for the four general-audience titles behavioural profiling, randomized loot packs, social rank and forced store prompts are not restricted by that gate for child profiles (other gates still refuse analytics for child profiles); (b) no runtime path maps the age model to the analytics consent basis, so child zero-transmission depends on each game mapping a child profile correctly; (c) an adult analytics grant sets `AnalyticsEnabled` in the Wonder_Pop save, although every analytics gate still refuses Wonder_Pop. Which child-protection behaviour should the Engine enforce for the four general-audience titles?
16. **Channel semantics (technical/design, not commercial):** no source defines how the Factory preview channels map to Engine release channels (`development` -> Development, `staging` -> FamilyTest is a labelled Factory assumption in LFX-M09-001; LFX-M01-003 channel semantics is still BLOCKED). Content in those packs is prototype test data only and nothing is published.

**Engine safety finding (technical, no owner decision; queued for the Engine specialist):** found by the LFX-M10-009 drill and confirmed by QA in the C# runtime. After a remote disable, the content-release state keeps the known-bad release as `PreviousValid`, so a later recovery restores the wrong level; after recovery the client stays on it until a release with a higher sequence arrives. There is no known-bad/revocation list.

## Master repository housekeeping

The local master folder was not a git checkout and had diverged from GitHub since 2026-11-10. It is now linked to this repository on `main`. The diverged local content is preserved verbatim on branch `archive/local-snapshot-2026-11-10` (1de2bac); nothing was deleted.

## Owner-local checkouts synchronized (owner request, 2026-12-14)

All eight owner folders now sit on their repository's `origin/main` (ahead/behind 0/0). Nothing deleted: each previous HEAD is kept as local branch `backup/pre-sync-2026-12-14`; stashes untouched; uncommitted owner edits kept.

| Repository | Before | Now | How |
|---|---|---|---|
| MATCH3_ENGINE | e3f4606 (1 unpushed, 71 behind) | 4606371, later d137e15 | e3f4606 already upstream as an identical patch (`git cherry` = `-`); `reset --keep`. 7 untracked files that collided with new tracked files moved to an owner-local backup folder (4 differed from upstream). |
| Match3-Level-Factory | 7bb6504 (14 behind) | 452a3b3, later a44faf1 | Fast-forward. 49 local edits kept; local LFX-M14-003 QA note in TASKS.md re-applied on top of upstream's new LFX-M14-002 note (3-way, backups of all versions kept). |
| MATCH3-Visual-UI-Factory | e590b04 | 9dec6c2 | Fast-forward. |
| Coral_Rescue | fb6280e | 5e1bb0c | Fast-forward; local CLAUDE.md edit kept. |
| Garage_Legends | 1535189 | 50f1ef3 | Fast-forward; local CLAUDE.md edit kept. |
| Dino_Islands | f5a4342 | 51678c7 | Fast-forward; local CLAUDE.md edit kept. |
| Wonder_Pop | dac333e | 2258c20 | Fast-forward; staged CLAUDE.md edit and stash kept. |
| The_Fractured_Realms | 3814cf3 | e1d2d04 | Fast-forward; local CLAUDE.md edit kept. |
