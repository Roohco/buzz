# R7 — durable Figma → QA pipeline

Status: proposed 2026-11-30 (backlog B-04). Scope: where each piece of the R6 pipeline lives so that it runs without an operator session, a sleeping Mac or hand-started processes. Gates R2–R6 already passed ([R6 live](R6-live-evidence.md)); R7 changes hosting, not the trust model. Like the rest of this directory, the document names no host, credential or connection detail; the operator README on the team host has those.

## 1. What runs by hand today

| Piece | Where it runs now | Why it is fragile |
| --- | --- | --- |
| Relay, `broker` (QA signer), `broker-figma` | team host, compose `rooh-buzz` | durable already |
| QA-07 (watcher, browser, model bridge, R2 bridge cron) | team host, compose `rooh-qa07` | durable already |
| QA `qa.review_candidate` job adapter | team host, container started by a shell script (`--loop`) | no restart policy, no healthcheck, not recreated on deploy, dated paths |
| Figma2Code generation and R6 driver (`figma2code:pipeline`) | owner's second Mac (runner host), started by hand per pipeline | needs a person; runner host sleeps or reboots without a console session |
| G0 model (Claude, `claude -p` bridge) | owner's Mac, started from a session, reverse-tunnelled to the runner host | stops when the Mac sleeps or the session ends |
| QA review model (Claude bridge) | owner's Mac launchd bridge, reverse-tunnelled to the team host | stops when the Mac sleeps |
| Runner host → `broker-figma` | SSH tunnel loop from a session | dropped silently once (`deadline_expired`) |
| Bundle store and QA evidence | two add-only rsync loops from a session (bundles runner → team host, QA export → runner) | racy (1–8 s); currently not running |

Five of the eight pieces depend on a person's session or on a Mac being awake.

## 2. Decisions

Principle: fewest moving parts, everything on the team host as compose services or one-shot compose runs, no cross-host file sync, no tunnel that a session has to keep alive.

| Piece | Durable home | Notes |
| --- | --- | --- |
| QA job adapter | `rooh-qa07` compose service `job-adapter` (profile), restart `unless-stopped`, heartbeat healthcheck, recreated by every QA-07 deploy | slice 1, qa-agent PR #164 |
| Figma2Code generation + R6 driver | team host, one-shot compose run `figma2code-pipeline` (pinned harness revision, 2 CPU / 3 GB, one pipeline at a time) | §3 |
| Bundle store, QA evidence | one host-local job root: the Figma side writes `store/<digest>` directly, the QA side reads it read-only; QA exports `export/<run_id>/job-evidence.json`, the Figma side reads it read-only | sync loops are deleted, §4 |
| `broker-figma` access | host loopback, as the QA adapter does | tunnel deleted |
| Claude model (G0 + QA review) | one subscription bridge container on the team host with its own login volume, loopback only | owner decision, §5 |
| Pipeline start | first: operator runs one compose command; later: a Figma2Code intake that starts a pipeline from an owner task in Buzz, with A1 frame confirmation as an owner reaction | B-19 |

The runner host stays as a fallback for heavy test gates, not for the production path.

## 3. Generation on the team host — feasible

- Capacity (2026-11-30): 8 vCPU, 31 GB RAM with about 21 GB available, 188 GB free disk, load under 1.5. QA-07 services, including the job adapter, are capped at about 6 CPU / 7 GB in total; Strands prod and stage use roughly 6 GB without limits.
- Load profile of one generation: A1–A3 are Figma REST calls and asset processing; G0 is a remote model call plus one static build; measured 170 s end to end on the runner host. The candidate bundle is under 3 MB (store total 21 MB after R3–R6).
- Guard rails: CPU and memory limits on the run; one pipeline at a time (the R6 ledger lock already enforces one driver per ledger dir); start only when the Strands API reports idle (the QA-07 nightly uses the same check). G0 container mode needs the docker socket, the same privilege the QA adapter already has for its capture sandbox.
- Inputs that move to the host: the Figma read token as a 0600 secret file (the owner issued it as a server token on 2026-11-25; confirm before copying), the harness at a pinned revision (archive, like QA-07 deploys, because org policy disables deploy keys), and the owner's A1 confirmation per run.
- Strands already runs a Figma-to-code toolchain on the same host, so no new class of workload is added.

Not chosen: keeping the runner host as the generation host. It needs a logged-in console session, shares disk with CI, and forces the cross-host transfer that §4 removes.

## 4. Bundle transfer — the sync loops can go

qa-agent #155 added a bounded wait (`QA_JOB_BUNDLE_WAIT_SECONDS`, default 60 s): an admitted job waits for `store/<digest>` before it answers `INPUT_INCOMPLETE`. With generation on the same host the pipeline writes the bundle into the store before it sends `job.request`, so the wait never triggers; it stays as a safety net. QA evidence for the repair step is read from the export root on the same host. No loop, no new trust boundary: the store is still written only by the Figma side and mounted read-only into QA.

Fallback only if generation must stay on the runner host: the pipeline pushes the one digest directory to the team host and verifies its manifest hash before `job.request` (a harness change), and pulls only `export/<run_id>/job-evidence.json` after the result. Shipping bundles through broker storage is a new trust boundary and stays out of R7.

## 5. Model path without the Mac

| Option | What it needs | Trade-off |
| --- | --- | --- |
| **A (recommended).** Claude subscription bridge on the team host: one container, its own `claude` login in a volume, the existing bridge scripts (QA bridge for review, G0 bridge for generation), loopback only | owner logs in once (device code); same decision as B-12 for Discovery | same models as the live gates (`claude-sonnet-5-5` review, `claude-opus-5-5` G0); one login to watch |
| B. Codex for both via the QA-07 Codex bridge that already runs on the host | no owner input for QA (adapter `QA_PROVIDER=codex`, bridge reachable on loopback); G0 Codex container mode needs its own device login | quota shared with Strands prod; G0 Codex path not re-proven since R3 |
| C. Keep the Mac bridges | nothing | the pipeline stops whenever the Mac sleeps |

Recommendation: A, decided together with B-12 (one login serves QA-07, the job adapter, G0 and Discovery). Until then the adapter keeps the current Mac bridge, and its provider and bridge URL are environment settings, so the switch is configuration only.

## 6. Slices

Tracked as backlog rows (see [BACKLOG](../BACKLOG.md)); estimates are engineering days with working access.

| Row | Slice | Size | Depends on |
| --- | --- | --- | --- |
| B-05 | QA job adapter as compose service | 0.5 d, done in code | — |
| B-15 | Claude subscription bridge on the team host (QA + G0), retire the Mac bridges and tunnels; done 2026-12-01 (QA and Discovery switched, G0 runner on the bridge; the Mac qa07-model-bridge stays until Vuppi has its own, B-20) | 1–1.5 d | owner login (B-12) |
| B-16 | Stable job root on the team host (out of the dated R5 directory) shared by both sides; done 2026-11-30, `jobs/` next to the QA-07 checkout | 0.5 d | B-05 deployed |
| B-17 | Figma2Code runner on the team host: image, pinned harness, Figma token file, compose one-shot with limits and Strands-idle wait, writes the shared store; done 2026-11-30 (figma2code #349, `deploy/team-host`), verified with G0 through a temporary Mac bridge | 2–3 d | B-16; owner OK for the token file |
| B-18 | G0 through the team-host bridge (or Codex container mode) and one live pipeline end to end on the team host | 1 d | B-15, B-17 |
| B-19 | Pipeline start from Buzz: Figma2Code intake service, A1 confirmation as an owner reaction, one pipeline at a time | 3–5 d | B-18 |
| B-20 | Ops: deploy idle check counts adapter jobs, alerts for the Figma runner, remove Mac/runner-host leftovers | 0.5–1 d | B-18 |

Order: B-05 → B-16 → B-17 (can run with the Mac bridge meanwhile) → B-15 when the owner logs in → B-18 → B-20 → B-19.

## 7. Done when

A fresh pipeline (owner task → candidate → QA → optional repair → owner notice) completes on the team host while the owner's Macs are asleep; every process involved is a compose service or a compose one-shot with limits; no rsync loop or SSH tunnel exists; a host reboot brings the pipeline back without a person except the owner's verdict.
