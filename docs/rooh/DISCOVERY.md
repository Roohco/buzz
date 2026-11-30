# Discovery interviewer: learn what every department needs

Status: pilot in progress, started 2026-11-30. Task rows B-07…B-13 in the [backlog](BACKLOG.md).

## Problem and outcome

**Problem.** QA and design-to-code are automated through agents in Buzz. For marketing, product, support, operations and management, we don't know their recurring tasks, data sources or pains well enough to choose the next agents. Interviewing every specialist by hand doesn't scale and loses structure.

**Outcome.** The owner sends a specialist a personal link. The specialist talks in real time, in Russian, with an AI interviewer. The conversation ends with a structured card the specialist confirms. The cards add up to a per-department automation map. The best candidates become roadmap slices (R8+).

**Success signal.** At least one confirmed card from each pilot department. The owner picks at least one automation candidate from the map as the next slice.

## Owner decisions (2026-11-30)

| Question | Decision |
| --- | --- |
| Where it runs | Our own web service. Not everyone has a claude.ai account, so the link must work without one |
| Model | Rooh Claude subscription through a `claude -p` bridge (the same pattern as the G0 and QA-07 bridges). No API key, no Codex |
| Pilot departments | Marketing/creatives, product/analytics, support/operations, dev/management |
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
