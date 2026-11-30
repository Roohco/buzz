# R5 live evidence — scoped Figma-to-QA handoff across groups

Date: 2026-11-24. Gate: ROADMAP §8 (R5), DoD slice 4 items. Two identities on the real pilot relay and brokers ([PILOT-deploy.md](../PILOT-deploy.md)); not a synthetic container test.

## Setup

- Sender: Figma2Code agent, generation `008ce442…` (g2). Recipient: QA-07 agent, generation `94866a18…` (g2). Both attested by the human owner key since 2026-11-19.
- Grant `312a58ed…`: sender generation → QA-07, channel `figma-qa`, capability `qa.review_candidate`, state active.
- Figma side: harness `898ba0c`. QA side: qa-agent `3c10753` in an adapter container built on the Playwright image.
- Relay `9d961908…` (rev `434c40a11`), brokers `c12e6867…`.

## Happy path

Pipeline `r5-bts-step1-b`: Figma2Code posted a signed `job.request` (kind 43001, request `624f98b1…`) for the [R3](R3-live-evidence.md) candidate; the QA agent accepted and returned a signed result (kind 43004) `c9bdeaff…` = **PASS** for the same SHA `78b885a2…` and verified bundle digest `6e1649fc…`. The Figma side moved to `awaiting_human` and posted owner notice `dae8aee6…`. The owner verdict on that notice is pending.

The first attempt, `r5-bts-step1-a`, was BLOCKED `composite_error` because the QA host had no Chromium libraries for the composite step; the Figma side stopped `qa_blocked` as designed. Fix: run the adapter in the Playwright image.

## Negative and edge cases

| Case | Result |
| --- | --- |
| Ungranted capability, recipient or channel | broker `unauthorized` ("no active peer grant"), nothing reaches the relay |
| Reverse direction (QA to Figma) | broker `unauthorized` |
| Fenced generation (old QA g1 bearer, `job.admit`) | broker `unauthorized` (active authority and matching host signer required) |
| Stale candidate SHA | BLOCKED `bundle:candidate_sha_mismatch`, denied before browser/model, no work dir |
| Unknown bundle digest | INPUT_INCOMPLETE `input_missing:preview_bundle`, pre-browser |
| Pipeline without configured reference | INPUT_INCOMPLETE `input_missing:reference`, pre-browser |
| Budget 20 s, deadline in the past | denied at admit, no work dir |
| Duplicate, same broker request bytes | broker replays the same 43001 event |
| Duplicate, pipeline rerun | no second request or notice; same ledger |
| Sender cancel mid-review | cancel event (43005) `a615178d…`; QA aborts, ledger `cancelled`, no result, no capture container left |
| Crash of both sides mid-review | QA restart: BLOCKED `run_interrupted` (no second review); Figma restart reads result `d5e83a51…` of the same request and stops `qa_blocked` |

## Not shown or open

- Owner verdict on `dae8aee6…` is pending; the owner (not an agent) must decide.
- Relay-acknowledgement loss is covered by the broker/relay tests, not reproduced live in this run.
- The adapter container uses the host container socket to start the capture container; that is acceptable on this pilot host but is not the final isolation design.
