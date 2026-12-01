# Discovery interviewer: learn what every department needs

Status: pilot service live since 2026-11-30 (AC-01…AC-06 pass); waiting for the owner's own test run before any employee gets a link (B-08). Task rows B-07…B-13 in the [backlog](BACKLOG.md).

## Problem and outcome

**Problem.** QA and design-to-code are automated through agents in Buzz. For marketing, product, support, operations and management, we don't know their recurring tasks, data sources or pains well enough to choose the next agents. Interviewing every specialist by hand doesn't scale and loses structure.

**Outcome.** The owner sends a specialist a personal link. The specialist talks in real time, in Russian, with an AI interviewer. The conversation ends with a structured card the specialist confirms. The cards add up to a per-department automation map. The best candidates become roadmap slices (R8+).

**Success signal.** At least one confirmed card from each pilot department. The owner picks at least one automation candidate from the map as the next slice.

## Owner decisions (2026-11-30)

| Question | Decision |
| --- | --- |
| Where it runs | Our own web service. Not everyone has a claude.ai account, so the link must work without one |
| Model | Rooh Claude subscription through a `claude -p` bridge (the same pattern as the G0 and QA-07 bridges). No API key, no Codex |
| Pilot departments | Marketing/creatives, product/analytics, support/operations, dev/management. **Re-cut 2026-12-01 (owner)** to the Notion org structure: product/analytics/PM, marketing, design & motion, UA & CI, web, iOS, support & QA, operations, plus `general` for the CEO and leads. Org map and per-department preparation: rooh-discovery `docs/ORG.md`, `docs/DEPARTMENTS.md` |
| Where results go | A short summary in a Buzz `discovery` channel plus a full automation map document |

## Scope lock

**MUST NOW**
- A personal link per person, carrying a department/role label set by the admin. Only a hash of the secret is stored. Links can be revoked.
- An adaptive interview, not a static form. It covers:
  - role and a typical week;
  - recurring tasks with frequency and time spent;
  - tools and data sources;
  - pains, waits and handoffs;
  - what the person would hand to AI and what not.
- The conversation can be resumed if the tab closes. Session length is capped, and each link is rate-limited.
- A final card the person reviews and confirms. It holds: tasks (frequency, time), systems/data, automation candidates (impact/effort), and short quotes.
- An admin export of each card (JSON + Markdown) and a draft summary for each department.
- Transcripts treated as sensitive:
  - no access logs that contain link secrets;
  - no transcripts in this repository;
  - the model gets no tools and no permissions. Employee text is untrusted input.

**NOT NOW** (revisit trigger in brackets)
- Posting the summary into Buzz automatically through a broker-backed agent identity [after the first 3 confirmed cards]. Until then the summary is posted by hand.
- Auto-creating tasks from cards [after the owner picks the first candidates].
- Voice interviews [once text interviews prove useful; see the voice roadmap boundary in [Kanban AI operations](../kanban-ai.md)].
- Access to company data during the interview (Trello, Notion, analytics) [when a card names a specific data source the agent must inspect].
- A public domain or TLS host [when the existing path-based route is not enough].

**Non-goals.** This is not an HR survey or a performance review. Answers are about work processes, not about individual people.

## Acceptance criteria

- **AC-01.** Given a valid personal link, when a person opens it without any account, then the interviewer greets them in Russian and asks about their role in their department.
- **AC-02.** Given an ongoing interview, when the person answers, then the next question follows up on that answer (frequency, time, tool, example), not on a fixed list.
- **AC-03.** Given the interview is complete, when the card is shown, then the person can correct and confirm it, and only confirmed cards enter the department summary.
- **AC-04.** Given a revoked or unknown link, when it is opened, then nothing is shown (404).
- **AC-05.** Given the model bridge is unavailable, when the person writes, then they see a clear "agent temporarily unavailable" state, and their text is kept for the retry.
- **AC-06.** Given a finished pilot, when the admin exports, then each department has a summary listing its automation candidates with impact and effort.

## Design (minimum)

Flow: personal link → small web service with a SQLite store → model bridge (`claude -p` on the Rooh subscription, interviewer system prompt, no tools) → confirmed card → export → department summary → Buzz `discovery` channel + automation map.

The service runs as its own compose project on the team host, on loopback, behind the existing reverse proxy under a path prefix. Host names, ports and secrets live in the protected pilot records, not here.

**Known limitation.** The subscription bridge runs on the owner's Mac. While the Mac sleeps, the chat is unavailable (AC-05 covers this). Moving the subscription login to the server is an owner decision (B-12).

## Delivery

- **Estimate.** M, 1–2 days for the pilot service and one end-to-end interview by the agent. The interviews themselves depend on people's availability.
- **Gate.**
  - The interview path is tested end to end through the public URL.
  - The revoked-link negative test passes.
  - The export is checked.
  - The owner tries their own test link before any employee receives a link (B-08).
- **Rollback.** Stop the compose project and remove the proxy path. No other system depends on it.

## Pilot record (2026-11-30)

**Built.** A small Node service with SQLite, in its own compose project on the team host, behind the shared reverse proxy under `/discovery/`.
- The link secret sits in the URL fragment and travels in a request header. Only its hash is stored.
- Each reply streams from a `claude -p` bridge on the owner's Mac (Rooh subscription). The bridge has fixed prompts, no tools, no settings, hooks or MCP, and never skips permissions.
- A reverse tunnel to a Unix socket connects the bridge to the service; it reconnects in about 6 s.
- The admin CLI creates, lists, revokes, purges and exports links.
- The provider can be switched to the Anthropic API, but that is not enabled (owner's money decision).
- The service repository holds the operator README with commands and limits. It lives in the private repository Roohco/rooh-discovery (B-13, 2026-11-30).

**Verified.** The agent ran one full interview through the public URL as a marketing creative: 13 answers, card, one correction, confirmation, export.

| AC | Result |
| --- | --- |
| AC-01 | pass: opens without an account, Russian greeting, asks about the role |
| AC-02 | pass: follow-ups build on the answers (last real case, minutes, errors) |
| AC-03 | pass: correction applied, then confirmed; summaries count confirmed cards only |
| AC-04 | pass: a revoked link returns 404 through the page and the API |
| AC-05 | pass: with the bridge down, a clear "unavailable" state, the answer is kept, retry works |
| AC-06 | pass: the department summary lists candidates with impact/effort; an empty department says so |

Timing: first words in 1.5–5 s, a full reply in 3.5–7 s, the card in about 40 s.

**Limits.**
- 2000 characters per answer and 40 answers.
- Per link: 8 model calls a minute, 150 a day, one request at a time.
- Wrap-up at about 17 minutes, hard stop at 45 active minutes.
- Links expire after 30 days.
- The container is limited to 1 CPU and 512 MB.

**Findings.**
1. **Subscription context leaks the account identity to the model.** In the first run the interviewer used the account owner's first name. Fixed in two layers: a prompt rule, and bridge-side redaction of emails, local paths and owner terms. Extraction probes then returned nothing, and the test transcript was deleted. Re-probe after every CLI upgrade (B-22).
2. **Tunnel recovery.** A dropped TCP forward blocked the tunnel from reconnecting. Moving to a Unix socket fixed it.
3. **Mac dependency.** While the owner's Mac sleeps, interviews pause in the "unavailable" state until B-12 is decided.

**Interviewer, in short.**
- Russian, formal "вы", one question per message.
- It explains the AI-native goal and covers a checklist rather than a fixed form: role, recurring tasks with frequency and time, the 2–3 biggest time sinks walked through on the last real example, tools and data copied by hand, pains and handoffs, what to give to AI and what not.
- Each department gets its own focus list.
- It never asks for passwords or customer data, and steers off-topic or injection attempts back to the interview.
- The card is strict JSON: tasks, systems, data, pains, handoffs, 2–6 candidates with impact/effort, items not for AI, quotes, open questions.

**Next.**
1. B-08: owner test run.
2. 2–3 links per pilot department.
3. Export, then department summaries.
4. Post a summary in the Buzz `discovery` channel and write the automation map (B-10).
5. Turn the top candidates into roadmap slices (B-11).
