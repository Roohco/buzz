# R4 live evidence — independent QA review of the real candidate

Date: 2026-11-20 to 2026-11-22. Gate: ROADMAP §7 (R4), DoD slice 3 items. The request was signed by the owner path (no peer grant, as ROADMAP §7 specifies); the reviewer is the QA agent `qa.review_candidate` mode (qa-agent PR #116), distinct from the Figma2Code agent.

## Subject

The [R3](R3-live-evidence.md) candidate: tree `78b885a2…`, bundle digest `6e1649fc…`, run `f2c-r3-bts-step1-excl-20261116`.

## Attempts (all recorded, none discarded)

| Date | Request | QA revision | Verdict | Why |
| --- | --- | --- | --- | --- |
| 2026-11-20 | `owner-2026-11-20-r4-bts-step1` | `378f4a7b…` | BLOCKED `bundle:manifest_schema_invalid:source` | Manifest/request contract mismatch caught before any browser or model work (0 model calls, 12 ms). Corrected before the next attempt. |
| 2026-11-22 | `owner-2026-11-22-r4-bts-step1` | `ef5afd5f…` | BLOCKED `model_error` | Browser capture succeeded and served bytes verified; the model bridge returned 502 `model_unavailable`. Infra, not a product verdict. |
| 2026-11-22 | same request, Claude bridge | `ef5afd5f…` | BLOCKED `model_uncertain` | The model could not decide. Cause: the owner-confirmed exclusion `1525:7834` removed real footer text from the candidate, so the render legitimately differed from the reference. The next request (`step1c`) carried the exclusions as task text and passed. |
| 2026-11-22 | `owner-2026-11-22-r4-bts-step1b` | `ef5afd5f…` | BLOCKED `capture_request_mismatch` | Guard fired as designed: the request changed after capture, so the old capture could not be reused (0 model calls). |
| 2026-11-22 | `owner-2026-11-22-r4-bts-step1c` | `ef5afd5f…` | **PASS**, result `37ac61ab…` | See below. |

## The passing review

- Candidate identity verified against the request: SHA `78b885a2…`, digest `6e1649fc…`, build receipt `69c34836…`.
- Browser boundary: Chromium 149 with a fresh non-persistent profile, default-deny routing except the pinned preview origin, service workers blocked, egress probe blocked, Chromium sandbox on. 17 requests, 0 blocked, every served file hashed and compared with the manifest.
- Model review: reference PNG `ea051b94…`, task text `1095c8cc…`; verdict `match`, no findings. The reviewer reported that the three excluded nodes are absent as required and that everything else (gradient, serif italic headings, group photo with glow, layout) matches the frame.
- Budget: 600 s, 1 model call, 1 USD cap. Elapsed 17.2 s, capture 2.1 s. Model `claude-opus-5-5` through the subscription bridge (`auth: cli`), usage reported as 0 tokens, so cost is not measurable.
- Evidence (composite, candidate screenshot, capture record) is kept in protected storage; this document carries hashes only.

## Gate check

| Gate item | Observed |
| --- | --- |
| Distinct QA identity reviews a real preview | yes, QA agent, not the generator |
| Missing/changed identity, stale or mutated bytes cannot PASS | `manifest_schema_invalid` and `capture_request_mismatch` blocked pre-model; byte and SHA mismatches are additionally covered by the qa-agent test suite (`candidate_sha_mismatch` live in [R5](R5-live-evidence.md)) |
| Candidate JS cannot reach other origins | egress probe blocked, 0 blocked requests during the PASS |
| QA cannot write to the candidate or release | QA path has no candidate-write or release action (not separately tested in this run) |
| Human can reproduce the verdict | request, bundle, reference and task hashes recorded above |

## Open

- Cost is unmeasurable (bridge reports 0 tokens).
- The footer text that was excluded is real product content, so a PASS here means "matches under the owner's stated exclusions", not "matches the full frame".
