# R6 live evidence — bounded Figma, QA, one repair, human decision

Date: 2026-11-24 to 2026-11-25. Gate: ROADMAP §9 (R6), DoD slice 5 items. Builds on [R5](R5-live-evidence.md).

Revisions: relay `9d961908…` (rev `434c40a11`), brokers `c12e6867…`, qa-agent `3c10753`, Figma2Code harness `898ba0c` (24.11) and `0b42ec1` (25.11). Fixes made during the gate: Figma2Code PRs #345, #346, #347 and qa-agent PR #155.

## Real screen end to end

Pipeline `r5-bts-step1-b` (the R5 happy path): Figma to QA PASS to owner notice `dae8aee6…` in `figma-qa`. Owner decision pending. A fresh screen end to end takes about 3.5 minutes.

## Negative tests

- Cross-group read: QA-07 reading `figma-candidates` and Figma2Code reading `qa-results` get 0 messages while their own channels return messages (the relay hides non-member channels without an error code).
- Self-approval: both agents replied "decision: approved" to the owner notice; decision intake ingested only the owner as reviewer (recorded 0, ignored `not_reviewer` 2).
- Effects: broker actions `deploy.release` and `payment.charge` return HTTP 400 (no such action). No merge, deploy or payment action exists in the broker action set.

## Auto-dispatch off and on

Grant `312a58ed…` revoked: a new `job.request` was `unauthorized` while the QA adapter, watcher and both brokers kept running. A new grant `824db3f7…` was issued and a request was accepted again (`a3437cb0…`). Disable = `grant-revoke`, enable = `grant-issue`; project harnesses were not stopped.

## Defect fixtures (2026-11-25)

The owner's frame confirmation from 2026-11-20 was re-bound to each new run id; source bytes are identical, only the run path and acquire time in the A1 manifest change.

| Pipeline | Path | Outcome |
| --- | --- | --- |
| `r6-fx-swap-b` | QA DEFECT `c3caa480…` (2 defects) → one repair (new SHA `bc779720…`, digest `f3e1908e…`) → fresh QA PASS `1758623b…` | `awaiting_human`, owner notice `d3c48445…`. **Disclosure:** the fixture reference (a yellow Continue button) was swapped to the real frame after attempt 1, so this proves the repair → fresh QA → PASS mechanics, not that a model repaired a genuine defect. |
| `r6-fx-repair-e` | DEFECT `5968c856…` (3 defects) → repair `5b8df138…` fixed two → DEFECT `96ada917…` (button stays white per Figma) | stop `second_defect`: no second rework, owner required |
| `r6-real-repair-a` | real frame reference → PASS `d8c45666…` first time (38 s request to notice) | `awaiting_human`, owner notice `a478b503…` |

## Metrics

| Measure | Value |
| --- | --- |
| Generation | 170 s (`claude-opus-5-5`, G0 bridge) |
| Request to QA result | 30 s (review 21 s, capture 2.4 s) |
| Result to owner notice | about 7 s |
| Blocked rate | 1 of 2 real reviews (QA host lacked Chromium; fixed), plus 1 deliberate crash |
| Model cost | not measurable: subscription bridges report 0 tokens |
| QA quality | waits for owner decisions |

## Infrastructure findings (not product verdicts)

- The broker tunnel from the runner host dropped silently once, so a stop was `deadline_expired` with the DEFECT never read. The tunnel now auto-reconnects.
- The pre-sign guard blocked a repaired candidate with `secret:high_entropy`: the 33-character repair run id looked like a secret (run ids are exempt only if hex/UUID). Harness bug; workaround is short run ids; follow-up open.
- Figma moved image fills to a new asset host, so A3 rejected the URL; fixed in Figma2Code #346.
- Three fixtures ended INPUT_INCOMPLETE because the repaired bundle reached the QA host after the request. The harness assumes a shared bundle store; a temporary sync loop works around it but is racy (1 to 8 s). A harness-level transfer is needed.

## Open items

- Owner verdicts on `dae8aee6…`, `a478b503…` and `d3c48445…` are pending.
- The pipeline is still hand-run; no scheduler starts it.
- Cost is unmeasured.
- Cross-host bundle transfer and the run-id guard issue above.
