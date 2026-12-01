# Backlog: Rooh AI Native Organization

Status: living document, started 2026-11-30. This is the single task list for the Rooh Buzz program. GitHub issues are disabled on this fork, and the private Kanban AI `Buzz` project tracks the separate operator roadmap (see [Kanban AI operations](../kanban-ai.md)); if Rooh work moves there, this file becomes a pointer, not a second copy. Every agent or session that starts, finishes or blocks a task updates its row in the same PR as the work. Product intent lives in [PRD](PRD.md), gates in [DoD](DOD.md), sequence in [roadmap](ROADMAP.md).

Like the rest of this directory, the backlog holds no credentials, private payloads, internal hostnames or connection details. Operational detail stays in the protected pilot records.

## Resume here (state on 2026-12-01)

Read this section first when you come back to the program.

**Running now.**
- The pilot relay and both brokers run on the team host.
- QA-07 is deployed at qa-agent `3dd367c`, with token-usage telemetry.
- The QA job adapter is the compose service `job-adapter`. Since B-16 it runs from the stable job root `jobs/` next to the QA-07 checkout (store, ledger, exports, references); the dated R5 directory is archived as R5/R6 evidence. The old hand-started container is stopped and kept for rollback (B-21).
- The Discovery interviewer is live. No employee has a link yet.
- figma2code `develop` is at `53dd118` (#349, team-host runner files on top of `03c560d`, bridge usage telemetry).
- The Figma side runs on the team host since B-17: compose one-shot project `rooh-figma-runner` (pinned harness `03c560d`, 2 CPU / 3 GB, one run at a time, starts only while Strands is idle). It writes candidate bundles straight into the job root's `store/`; no sync loop and no broker tunnel. Its G0 model URL points at the team-host bridge (B-15), which has been logged in since 2026-12-01.
- The Claude subscription bridge (B-15) runs on the team host and is logged in; QA-07, the QA job adapter, Discovery and G0 all use it. The Mac Discovery and QA tunnels are retired.

**Waiting on the owner.** Nothing below proceeds without these:
- B-01: verdicts on three pipeline notices.
- B-08: try the Discovery test link and approve sending links.
- Forwarding the Discovery pilot links to employees (after B-08).
- B-23: signing the reissued attestations.

**Next agent work, in order.**
1. B-18: add the broker variables to the runner's `runner.env`, add a `pipelines.json` entry, then run one pipeline end to end on the team host with the Macs asleep. The owner login (B-15) is done.
2. B-21: remove the old adapter container after a few clean days.
3. B-23: reissue both agent attestations before 2027-02-15 (the owner signs).
4. After B-08: B-09 interviews, then B-10 summary, then B-11 roadmap slices.

**Where things are.**
- Pilot operations: [PILOT-deploy](PILOT-deploy.md) and the operator README on the host.
- Discovery: [DISCOVERY](DISCOVERY.md) and the service README, which holds the operate commands and the pilot log.
- R7: [plan](plans/R7-durable-pipeline.md).
- Evidence: `plans/R*-live-evidence.md`.

**Known environment gotchas.**
- The owner's Mac had a slow downlink on 2026-11-30 (about 50–150 KB/s). A G0 job body (about 4 MB) through a reverse tunnel to a Mac bridge then misses the bridge's 60-second body deadline (`408`); the B-17 verification used a temporary loopback buffering proxy on the Mac. The team-host bridge (B-15) removes this path.
- The runner host (mac2) was unreachable on 2026-11-30. The qa-agent gate then ran in a throwaway Playwright container on the team host. There, 8 `review-candidate` tests fail because the container has no Chromium sandbox; they fail the same way on main.
- Figma2Code PRs fail CI `verify` unless the body cites the program's Trello card.
- Deploy QA-07 once, after the last merge. Two concurrent deploys broke compose on 2026-11-24.

## Program goal

Every Rooh department runs its routine through agents coordinated in Buzz, with humans keeping decision authority. The first two departments were QA (the QA-07 agent) and design-to-code (the Figma2Code agent). Roadmap R0–R6 connected them into one bounded pipeline. The next step is to learn what the other departments need, through the [Discovery interviewer](DISCOVERY.md).

## Status legend

`todo` · `doing` · `blocked:owner` (waits for an owner-only input) · `done` · `parked` (deliberately deferred)

## Done so far (summary)

| Item | Result | Evidence |
| --- | --- | --- |
| R0 fork CI and provenance | done | [R0 canary](plans/R0-broker-canary.md) |
| R1 real-relay agent proof | done | [R1 real relay](plans/R1-real-relay-proof.md), [R1 CI proof](plans/R1-ci-proof-evidence.md) |
| R2 QA-07 result in Buzz | done, owner ✅ on 2026-11-19 | [R2 live](plans/R2-live-evidence.md) |
| R3 one-screen Figma candidate | done live 2026-11-20/22 | [R3 live](plans/R3-live-evidence.md) |
| R4 independent candidate QA | done live 2026-11-22 | [R4 live](plans/R4-live-evidence.md) |
| R5 scoped Figma → QA handoff | done live 2026-11-24 | [R5 live](plans/R5-live-evidence.md) |
| R6 bounded pipeline with one repair | done live 2026-11-24/25 | [R6 live](plans/R6-live-evidence.md) |
| B-02 R3–R6 evidence docs and PILOT-deploy refresh | done 2026-11-30 | PR #23 |
| B-04 R7 durable pipeline design | done 2026-11-30 | [R7 plan](plans/R7-durable-pipeline.md) |
| B-06 R7 remaining slices defined | done 2026-11-30, split into B-15–B-20 | [R7 plan §6](plans/R7-durable-pipeline.md#6-slices) |
| B-03 Real token usage/cost from model bridges (null, not 0; Claude cost = subscription_equivalent) | done 2026-11-30 | figma2code #348, qa-agent #165, buzz #26; deployed QA-07 3dd367c |
| B-05 QA job adapter as compose service `job-adapter` | done 2026-11-30, switched over and healthy on the pilot | qa-agent #164; hand-started container stopped, kept for rollback |
| B-16 R7 stable job root on the team host | done 2026-11-30: store, ledger (21 records, all terminal), exports and references copied with sha256 verification into `jobs/` next to the QA-07 checkout; `QA07_JOB_DIR` switched; adapter healthy and its ledger still knows every earlier request id; dated R5 directory archived as evidence | configuration only, no code change; QA-07 stays at `3dd367c` |
| B-14 g2 attestation expiry re-read on the pilot host | done 2026-11-30: both g2 owner auth tags on the host carry `created_at<1802649600` (2027-02-15 00:00 UTC) | [PILOT-deploy](PILOT-deploy.md); reissue tracked as B-23 |
| B-17 R7 Figma2Code runner on the team host | done 2026-11-30: compose one-shot `rooh-figma-runner` (tools-only image, harness `03c560d` mounted read-only, Figma token and G0 bridge token as read-only 0600 files, host loopback, 2 CPU / 3 GB, one run at a time, Strands-idle wait). Run `f2c-b17-bts1-1201b`: A1 source identical to the R6 input, owner confirmation of 2026-11-20 re-bound, A1→A3 on the team host, G0 `claude-opus-5-5` through a temporary Mac bridge → `candidate_ready` in 175 s, bundle `d5cb9247…` written into the shared store and visible to the QA adapter; dry run, nothing published. G0 URL now points at the team-host bridge (B-15) | figma2code #349 `53dd118`; [R7 plan](plans/R7-durable-pipeline.md) |
| B-07 Discovery interviewer pilot service | done 2026-11-30, AC-01…AC-06 pass | [DISCOVERY](DISCOVERY.md); Roohco/rooh-discovery |
| B-13 Discovery service repository on GitHub | done 2026-11-30: private Roohco/rooh-discovery | — |
| Buzz Rooh desktop flavor, owner key, re-attested agents | done 2026-11-18/19 | [desktop build](desktop-rooh-build.md), [pilot](PILOT-deploy.md) |

## Open tasks

| ID | Task | Status | Who | Done when |
| --- | --- | --- | --- | --- |
| B-01 | Owner verdicts ✅/❌ on the three R5/R6 owner notices in the figma QA channel: `dae8aee6…` (R5/R6 happy path), `a478b503…` (real repair-fixture PASS), `d3c48445…` (swap fixture, reference swap disclosed) | blocked:owner | owner | Each notice has a reaction, and the intake ledger records it |
| B-21 | Remove the stopped hand-started adapter container after the compose service has run cleanly for a few days | todo | agent | Container removed; adapter healthy |
| B-22 | Discovery bridge: Claude subscription context leaks the account email/name to the model — prompt rule + bridge redaction shipped; recheck after any CLI upgrade | done 2026-12-01 (re-probe after any CLI upgrade) | agent | One probe per CLI upgrade returns no account identity |
| B-23 | Reissue both agent attestations before 2027-02-15 (owner signs) | todo | owner signs, agent installs | New `owner.auth-tag` on both brokers with a later expiry; both brokers healthy; PILOT-deploy updated |
| B-15 | R7: Claude subscription bridge on the team host (qa-agent #166 1c09371, compose rooh-claude-bridge: qa 127.0.0.1:8797 (8790 for the QA path), g0 127.0.0.1:8798, discovery Unix socket; own login volume, CLI 2.1.332) | done 2026-12-01: owner logged in, `status.sh` rc=0 and every service login=ok (token expires 2026-12-28, the CLI refreshes it; if the login is lost, run `login.sh` again). G0 isolation smoke passed and the team-host Figma runner uses the G0 bridge. QA switched: Mac qa07-claude-tunnel booted out and disabled, `QA_PORT=8790`, real model calls from the QA browser (through the relay) and the job adapter returned 200 with usage. Discovery switched: Mac discovery tunnel and bridge booted out and disabled, socket health ok. Bridge action names must match `/^[a-z][a-z0-9_]{0,39}$/` (no hyphens). Mac qa07-model-bridge not retired (see B-20) | owner (login), agent (switch) | Adapter, QA-07, Discovery and G0 calls succeed with the Mac asleep; the G0 pipeline run with the Macs asleep is B-18 |
| B-18 | R7: G0 through the team-host bridge (or Codex container mode) and one live pipeline end to end on the team host with the Macs asleep. 1 d | todo | agent | Evidence record for that run |
| B-19 | R7: pipeline start from Buzz — Figma2Code intake service; A1 frame confirmation as an owner reaction; one pipeline at a time. 3–5 d | todo | agent | Owner task in Buzz starts a pipeline without an operator |
| B-20 | R7: ops — deploy idle check counts adapter jobs, alerts for the Figma runner, retention for the runner's G0 workspaces (`tmp/`, about 75 MB per run), remove Mac/runner-host leftovers. The Mac qa07-model-bridge must stay up while Vuppi depends on it (Vuppi reaches it through a reverse tunnel), so retiring it waits until Vuppi has its own bridge. The old Mac plists (QA tunnel, Discovery tunnel and bridge) are disabled, reversible with `launchctl enable gui/<uid>/<label>`, and can be removed here. 0.5–1 d | todo | agent | Nothing of the pipeline runs from a session or a Mac |
| B-08 | Owner tests the Discovery interviewer (own test link) and approves sending links | blocked:owner | owner | Owner confirms; first 2–3 pilot links issued |
| B-09 | Discovery pilot interviews in the 8 org-structure departments (product, marketing, design, ua, web, ios, support, ops; re-cut 2026-12-01), wave 1 ua/support/product/web/design, wave 2 marketing/ios/ops — plan in rooh-discovery `docs/DEPARTMENTS.md` | todo | owner sends links; agent follows up | ≥1 confirmed card per department |
| B-10 | Discovery summary to a Buzz `discovery` channel plus an automation map document. Prep done 2026-12-01: `admin.sh export` writes `_automation-map.md` (rooh-discovery #2 `7f178f8`); all 8 departments passed a simulated interview (rooh-discovery `docs/DEPARTMENTS.md` «Пробные прогоны»). System names need a manual merge before posting | todo | agent | Summary posted by a broker-backed agent identity; map lists candidates with impact/effort |
| B-11 | Turn the top automation candidates into roadmap slices (R8+) | todo | agent proposes, owner picks | Owner-approved slices added to the roadmap |
| B-12 | Discovery model path without the owner's Mac being awake | done 2026-12-01 (covered by B-15) | owner (login) | Closed by the B-15 login |

## Parked

| ID | Task | Why parked |
| --- | --- | --- |
| P-01 | Team access to Buzz without the SSH tunnel (TLS host or Tailscale) | Only the owner uses Buzz today; needs a DNS record and nginx changes on a shared host. Revisit when a second person needs access |
| P-02 | Full upstream sync / move to block/buzz-app (Buzz 1.0) | 65 conflicts, 55 migration commits; Buzz Rooh stays frozen until then |
| P-03 | mesh-llm 0.80 port for the zip 8.6 advisory; tauri-plugin-updater with zip 9 | Owner choice; no exploitable advisory in our use |
| P-04 | Golden set for QA review after ~20 human reviews | Needs review volume |
| P-05 | Broker change so QA verifies signed job requests itself | Follow-up hardening after R7 |
| P-06 | G0 bridge sandbox-exec and repair-via-bridge hardening | Follow-up hardening |

## How to update

1. Change the row in the same PR as the work; add the PR number in the "Done when" cell when closing.
2. Move a finished row to "Done so far" with its evidence link.
3. New owner decisions go to [decision records](decision-records.md) or an ADR, not here; this file only links to them.
