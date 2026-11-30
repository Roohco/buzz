# Rooh Buzz pilot deployment

Status, 2026-11-30: **pilot in progress; live gates R2–R6 have evidence, owner verdicts are pending.** Relay and two broker signers run on the team host; the R2 bridge publishes real QA-07 results and records reviewer verdicts (thread replies and ✅/❌/🔁 reactions). The human owner uses the separate Buzz Rooh desktop build ([desktop-rooh-build.md](desktop-rooh-build.md)). Evidence: [R2](plans/R2-live-evidence.md), [R3](plans/R3-live-evidence.md), [R4](plans/R4-live-evidence.md), [R5](plans/R5-live-evidence.md), [R6](plans/R6-live-evidence.md). The Figma → QA pipeline is still started by hand (see [Pending](#pending)); since B-17 both sides run on the team host.

This is a public repository: the document names no host, credential or private payload. Pubkeys, image digests and loopback ports are public by nature. The exact host, channel UUIDs and grant IDs live in the operator README on the host (`~/rooh-buzz/README.md`, `channels.env`).

## What runs

Compose project `rooh-buzz` on one shared Linux host, its own network `rooh-buzz_buzz-net` and volumes `rooh-buzz_*`. Everything binds `127.0.0.1` only; there is no reverse proxy and no public port. Every client uses `127.0.0.1:3130`, never `localhost`: the relay selects the community by `Host`, and the broker canonicalizes `localhost` to `127.0.0.1`.

| Service | Image (pinned by digest) | Revision | Listens |
| --- | --- | --- | --- |
| relay | `ghcr.io/roohco/buzz@sha256:9d961908a1024af2c84bcaab537eefdbf3787ab71696cf013dc5e78d4067b37b` | `434c40a11` (R5 job kinds, cross-channel reaction guard, upstream advisories) | `127.0.0.1:3130` HTTP/WS |
| relay rollback (N-1, not running) | `ghcr.io/roohco/buzz@sha256:df84f2635ccf2c45925931609671320c6c52a4b87ac33bd6e8986a67617eda7d` | `d50079403` | — |
| broker (QA-07 signer) | `ghcr.io/roohco/buzz-broker-host@sha256:c12e68672868292ac68b264f4987b6cab4284e23343888f8373e8cc93a17f8bb` | `434c40a11` (R5 grants, `job.outcome`, `channel.read` + `reactionsTo`, relay rejection fails the effect) | `127.0.0.1:3140` `/v1/action` |
| broker-figma (Figma2Code signer) | same digest | `434c40a11` | `127.0.0.1:3141` `/v1/action` |
| broker rollback (N-1, not running) | `ghcr.io/roohco/buzz-broker-host@sha256:61525cc218f2d1e3a63fd394fc6b073b15d5eacaf06304fe31040a66de56187a` | `d06f1a7a6` (`reactionsTo`, without the rejection fix) | — |
| postgres / redis / silo | as pinned in `deploy/compose/compose.yml` | — | internal network only |

Relay settings: `BUZZ_REQUIRE_AUTH_TOKEN=true` (REST needs NIP-98), `BUZZ_REQUIRE_RELAY_MEMBERSHIP=true`, `BUZZ_ALLOW_NIP_OA_AUTH=true` (an agent with a valid owner attestation from a relay member is admitted without its own membership row).

### Why two broker processes

One `serve` holds exactly one signer (agent key + owner auth tag) and refuses bearers whose `executorAgentPubkey` differs. The pilot has two agents, so it runs two `serve` processes on one shared authority SQLite state, the same topology as the R5 real-relay proof (`crates/buzz-broker-host/tests/real_relay_e2e/r5_peer.rs`). The shared state holds both generations, the effect ledger and the peer grant. Both containers use `network_mode: host` (`serve` refuses non-loopback binds), run as UID 1000 with `cap_drop: ALL` and `no-new-privileges`, and each mounts only its own signer directory read-only.

| Agent | Role | Broker | Uses |
| --- | --- | --- | --- |
| QA-07 | R2 result publisher; R4/R6 QA recipient (`job.admit`, `job.result`) | `:3140` | `message.post`/`message.reply`, job recipient actions |
| Figma2Code | R3 candidate poster; R5/R6 requester (`job.request`, `job.outcome`) | `:3141` | `message.post`, job sender actions |

## Identities (public keys only)

| Identity | Pubkey | Notes |
| --- | --- | --- |
| Human owner (relay admin, admin in all three channels, sole verdict reviewer, NIP-OA owner of both agents since 2026-11-19) | `5b585245a1beaac9642f8c0979609172398781f59feea091f0b08b0d712b2de2` | Buzz Rooh desktop build key. Replaced the owner key used 2026-11-18, which was exposed and removed from the relay and channels on 2026-11-19. |
| Pilot operator (`RELAY_OWNER_PUBKEY`, channel creator) | `cc9450f6580aca6afa8466f5315a3e8dc9d20710b623afa187408b8768e8b7ac` | Generated on the host by `buzz-admin generate-key`. No longer the NIP-OA owner of the agents (re-attested under the human owner on 2026-11-19). |
| QA-07 agent | `785b9ccc6cd88a454503fdafa3a20bf62889914008bbb550704c9ce8fcbbacfb` | Generation g2 `94866a18…` (g1 `3dda9543…` fenced 2026-11-19) |
| Figma2Code agent | `e2cee768b8e65a2485a898c99b688e15619cfd8d823181e78a0fcb8e36890a4d` | Generation g2 `008ce442…` (g1 `92b922df…` fenced 2026-11-19) |

Owner attestations (NIP-OA, `buzz_sdk::nip_oa` format) for both agents were issued by the key of the human owner on 2026-11-19 (generation rotation to g2) and carry **no kind restriction** (job kinds are not kind 9) and, as set up, the expiry `created_at<1802649600` (**2027-02-15T00:00:00Z**), as ARCHITECTURE.md requires for handoff agents (both g2 tags re-read on the host on 2026-11-30: `created_at<1802649600`). Reissue before that date (see [Rotate](#rotate-an-agent-key-or-attestation); backlog B-23). Each `serve` re-verifies its attestation with `buzz_sdk::nip_oa::verify_auth_tag` at start; both are healthy, and owner-attested posts from both agents were read back from the relay on 2026-11-19.

Keys never leave the host: agent keys and auth tags are 0600 files under `broker/signing/<agent>/` (dir 0700); bearers are 0600 under `broker/credential/`. The only copy of a bearer is the QA-07 one, delivered by file to the QA-07 deployment on the same host (`~/rooh-qa07/secrets/buzz-broker.bearer`, 0600).

## Channels and grant

All channels are private streams created by the pilot operator (kind 9007, then kind 9000 per member). The operator is their owner/admin.

| Channel | Members besides the operator | Purpose |
| --- | --- | --- |
| `qa-results` | QA-07, human owner | R2: one top-level message per completed QA-07 run that needs a person (bugs, unverified steps or incomplete input); verdicts as thread replies or reactions |
| `figma-candidates` | Figma2Code, human owner | R3: pinned Figma candidates for human review |
| `figma-qa` | Figma2Code, QA-07, human owner | R5/R6: scoped Figma → QA handoff |

R5 grant (in broker state, `peer-status` shows it): sender = Figma2Code generation g2 `008ce442…`, recipient = QA-07 pubkey, channel = `figma-qa`, capability `qa.review_candidate`, state `active`. Current grant id `824db3f7…`; earlier grants (`4ced2871…` for g1, `312a58ed…` revoked in the 2026-11-24 auto-dispatch rehearsal) are revoked. No other active grant exists, so any other sender, recipient, channel or capability is denied by the broker.

## Evidence (2026-11-17)

- `./health.sh`: relay liveness/readiness 200, relay/postgres/redis/silo healthy, `broker` and `broker-figma` healthy (`/v1/action` answers 405 to GET).
- Broker smoke, `message.post` through each signer: QA-07 → `qa-results` event `62cccc58a740524db70f024d0ddb1f5061a173c0fa86849f804a8aba47dbaec7`; Figma2Code → `figma-candidates` event `7873b2e88095f828fb5e86ce7d5990c2e76942340fee1ea4d2ca9294f363bfa3`. Both read back from the relay with `/query`: kind 9, author = the agent pubkey, event signature valid, NIP-OA `auth` tag valid for owner `cc9450f6…` with the expiry above. Resending the identical QA-07 request returned the same event id with `replayed: true`.
- QA-07 bridge reachability: the deployed QA Agent client (`Roohco/qa-agent` main `27c4543`) in a host-network container returned `authority.status` = `active` for the QA-07 generation.
- R2 task event (operator, kind 9 in `qa-results`): `d60018e9239744ec9a06819679df2a9ee1caeaad792874e640d1c497497a4871`. Bridge results are `message.reply` to it.

## Operate

On the host, from `~/rooh-buzz` (wrapper `./bz` = `docker compose -p rooh-buzz` with the pinned env files):

```bash
./deploy.sh                                              # relay stack up --wait + health
./bz --profile broker up -d --wait broker broker-figma   # both signers
./health.sh
./bz --profile broker logs --tail 100 broker broker-figma
B='./bz --profile broker run --rm --no-deps broker --state /broker/state/authority.db'
$B peer-status
```

Never `./bz down -v` (deletes the pilot volumes). The host is shared with other production services: touch only `rooh-buzz*` containers, volumes and networks; stop processes by exact container or PID.

Operator helpers on the host (not in this repository): `pt` (NIP-OA tag, operator events and NIP-98 `/query` with signature and NIP-OA verification, run in a throwaway `node:22` container on the host network; never prints keys), `setup-agent.sh <name> <expiry>` (key via `buzz-admin generate-key`, auth tag, authority JSON, `issue`), `broker-call.sh <agent> <request.json>` (one broker action; bearer never in argv or output).

### Fence a generation

```bash
$B quiesce --authority-file /broker/authority/<agent>-g1.json
$B drain   --authority-file /broker/authority/<agent>-g1.json \
           --signing-key-file /broker/signing/agent.key --auth-tag-file /broker/signing/owner.auth-tag
$B fence   --authority-file /broker/authority/<agent>-g1.json
```

`drain` needs the agent's own signer, so run all three through the matching service: `broker` for QA-07, `broker-figma` for Figma2Code (replace `broker` with `broker-figma` in `$B`). Each service mounts its own `broker/signing/<agent>` at `/broker/signing`. A fenced generation stays dead. A successor needs a new authority JSON (new `taskId`/`generation`) and a new bearer file; issue never overwrites an existing credential path. Re-issuing the Figma2Code generation also needs a new peer grant (grants bind the exact sender generation).

### Rotate an agent key or attestation

1. Fence the agent's generation (above).
2. Move `broker/signing/<agent>` aside, run `setup-agent.sh <agent> <new-expiry>` (new key, new `owner.auth-tag`, new authority, new bearer; rename the `-g1` files first or extend the script to a new generation suffix).
3. Add the new pubkey to the agent's channels (kind 9000 by the operator) and remove the old one (kind 9001).
4. Restart the matching broker service; deliver the new QA-07 bearer to the QA-07 deployment by file (0600).

To re-attest only (same key, new expiry), replace `owner.auth-tag` and restart that broker service; bearers and generations stay valid.

### Revoke the R5 grant

```bash
$B grant-revoke --grant-id <grantId>    # new requests under it are denied
```

### Rollback

- Broker to N-1: set `BROKER_IMAGE` to the rollback digest above in `images.env` (or export it for a one-off), then `./bz --profile broker up -d --wait broker broker-figma`. N-1 (`d06f1a7a6`) shares the authority state format; it only lacks the relay-rejection fix. Rehearsed 2026-11-18.
- Relay: set `BUZZ_IMAGE` back to the rollback digest above and `./bz up -d --wait relay`. Migrations are forward-only; take a `pg_dump -Fc` first (the 2026-11-18 upgrade added none).
- Switch R2 off without touching Buzz: remove `~/rooh-qa07/buzz-bridge.env` (or the bearer) on the host; the bridge pass exits 0 without them.

### Backup

`pg_dump -Fc` of the relay database, a copy of `authority.db` **and its `-wal` file** taken with both brokers stopped (the broker does not checkpoint on exit, so the pair is the consistent state), and a tarball of `secrets/`, `broker/{signing,authority,grants,credential}` and the channel/task files. All stay on the host in `backups/` (0600). The first post-setup backup was taken on 2026-11-17 after the grant and smoke.

## Live gate summary (2026-11-20 to 2026-11-25)

| Gate | Result | Record |
| --- | --- | --- |
| R3 candidate | `candidate_ready` in 170 s, published to `figma-candidates` | [R3](plans/R3-live-evidence.md) |
| R4 independent QA | PASS after four blocked attempts (contract, model outage, uncertainty under owner exclusions, stale capture) | [R4](plans/R4-live-evidence.md) |
| R5 scoped handoff | PASS on the real relay; negatives denied before browser/model work | [R5](plans/R5-live-evidence.md) |
| R6 bounded loop | auto-dispatch off/on, one-repair and second-defect-stop fixtures, metrics | [R6](plans/R6-live-evidence.md) |

Besides the two brokers and the relay, the pilot's QA side runs the QA-07 deployment on the same host. Since 2026-11-30 the QA job adapter is the compose service `job-adapter` in the QA-07 stack, at qa-agent `3dd367c`. It is enabled by `QA07_JOB_DIR`/`QA07_JOB_CHANNEL_ID` in the QA-07 env file and has a heartbeat healthcheck. Since 2026-11-30 (B-16) `QA07_JOB_DIR` is the stable job root `jobs/` next to the QA-07 checkout: `store/` (candidate bundles, written by the Figma side), `state/` (ledger, lock, heartbeat), `export/` (QA evidence, read by the Figma side), `refs/` and `pipelines.json` (operator-owned references). The dated R5 directory is archived as R5/R6 evidence. Rollback to the old hand-started container (stopped, kept until B-21): stop `job-adapter`, start the old container, remove the two env lines; it runs on the archived directory, whose ledger does not know jobs admitted after the switch, so only roll back while no job is in flight. To roll back only the root, point `QA07_JOB_DIR` back to the archived directory and recreate `job-adapter`. Since 2026-11-30 (B-17) the Figma side runs on the same host as the compose one-shot project `rooh-figma-runner` (figma2code `deploy/team-host`, #349): a tools-only image, the harness at a pinned clean revision mounted read-only, the Figma read token and the G0 bridge token as read-only 0600 files, host loopback networking (so `broker-figma` is reached directly, without a tunnel), 2 CPU / 3 GB, one run at a time and a start only while Strands reports idle. It writes candidate bundles straight into the job root's `store/` and reads QA evidence from `export/` read-only, so the store and evidence sync loops are gone. G0 sandboxes (build, preview, browser) are sibling containers through the host container socket, each with its own harness limits. G0 uses the team-host Claude bridge (B-15) once it is logged in; until then a generation stops at G0. Rollback: point the runner's harness pin back to the previous checkout, or run the Figma side from the runner host again. Since 2026-11-30 the bridges report real token usage. Claude cost is recorded as a subscription equivalent (API list price, not an invoice); Codex reports tokens only, so its cost stays null.

## Owner onboarding

1. Tunnel the relay: `ssh -N -L 3130:127.0.0.1:3130 <pilot-host>` (host name in the operator README).
2. Buzz Desktop relay URL: `ws://127.0.0.1:3130` (not `localhost`).
3. Send the operator your Buzz pubkey (hex or npub). The operator runs
   `./bz exec relay buzz-admin add-member --pubkey <hex> --role admin`
   and adds you to `qa-results`, `figma-candidates` and `figma-qa` (kind 9000 from the operator key).

## Monitoring and evidence (2026-11-18)

- Alerting: a host cron runs `health.sh` and checks the QA-07 bridge log every 10 minutes; one message per new problem set and one recovery message go to the team's QA alert Slack channel.
- Broker rollback rehearsed on the pilot (current → N-1 → current, each step healthy in under a minute); decision intake through the broker worked after the restore.
- Live negative tests: a non-member key gets 403 on read and write; each agent reads an empty page for a channel it is not in; `reactionsTo` for another channel's message is refused; a broker post into a non-member channel now fails cleanly (`action_failed`, relay reason) instead of blocking the generation; a reaction whose `h` names another channel is refused by the relay.
- R2 latency (QA-07 completion → Buzz message): median 3.4 min, max 4.8 min over 18 results (5-minute bridge cron), all published on the first attempt.
- Daily telemetry report (duration, model, error and decision rates) is written on the host; token usage is not available from the QA runner.

## Pending

Open items are tracked in the [backlog](BACKLOG.md), which is the single list. The main ones for this pilot:
- B-01: owner verdicts on the pipeline notices.
- B-23: reissue both agent attestations before 2027-02-15 (owner signs).
- B-15 to B-20: R7, the pipeline without hand-run parts.
- P-01: team access without the SSH tunnel.
