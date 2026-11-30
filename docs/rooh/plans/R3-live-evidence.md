# R3 live evidence — one real Figma screen to a pinned candidate in Buzz

Date: 2026-11-20 (run), 2026-11-22 (publication). Gate: ROADMAP §6 (R3), DoD slice 2 items. Deployment shape: [PILOT-deploy.md](../PILOT-deploy.md).

Short hashes and event ids are quoted with a trailing `…`; full values live in the protected run artifacts.

## The run

| Item | Value |
| --- | --- |
| Run id | `f2c-r3-bts-step1-excl-20261116` (one screen, 390x844 onboarding frame, Figma node `1525:7664`, file version pinned in the run manifest) |
| Harness | Figma2Code G0 bridge at `ffed8010…` |
| Generator | `claude-opus-5-5` through the Claude subscription bridge (Claude Code CLI 2.1.326) |
| Result | `candidate_ready`, generation 170 s |
| Candidate git tree | `78b885a2…` |
| Preview bundle digest | `6e1649fc…` |
| G0 build receipt / dist inventory | `69c34836…` / `de7961b5…` |
| Manifest status | `outcome=generated_not_release_validated`, `browser=not_run`, `visual=not_run`, `release=not_run` |
| Excluded nodes | `1525:7665`, `1525:7683`, `1525:7834` (owner-confirmed, see below) |

The three excluded nodes are the Safari status/address bar, the Safari tab bar and the "Compatible with any Apple Watch" footer line; the exclusion list is carried unchanged into the R4 request. Per the R6 notes, the owner's frame confirmation is dated 2026-11-20.

## The Buzz event

Published on 2026-11-22 as event `ecfc6555…` in the `figma-candidates` channel, signed by the Figma2Code agent through its own broker. The candidate is published as `generated_not_release_validated`, not as shipped.

## What this shows

- One real screen reached a candidate with pinned Figma and source identities; the protected bundle and file-hash manifest were retrievable for the exact tree and build receipt (R4 verified every served file against them, see [R4](R4-live-evidence.md)).
- The product repository, its PRs and deployments were not touched.

## Not shown or open

- Model cost: the subscription bridge reports no token usage, so dollar cost is not measurable (see [R6](R6-live-evidence.md), gap list).
- Owner review of the candidate itself in Buzz is not recorded; the owner verdicts that exist are on QA results and are still pending.
- The pipeline is hand-run: each step was started by an operator command, not by a scheduler.
