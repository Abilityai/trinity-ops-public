# Trinity Ops Agent

> A universal, single-instance operator for [Trinity](https://github.com/abilityai/trinity) — autonomous agent orchestration infrastructure.
> Manage Trinity anywhere — laptop, any VPS, any cloud — with one `.env` file.

---

## Quick Start

```bash
# 1. Copy credentials template
cp .env.example .env

# 2. Fill in connection details (see .env.example for all options)
#    Leave SSH_HOST empty for a local installation
nano .env

# 3. Test connection
./scripts/status.sh
```

Access Trinity at `http://<SSH_HOST>:<FRONTEND_PORT>` (or `http://localhost:80` if local).

---

## Connection Modes

This agent works in two modes depending on `SSH_HOST` in `.env`:

| Mode | `SSH_HOST` | How commands run |
|------|-----------|-----------------|
| **Local** | *(empty)* | `eval` directly on this machine |
| **Remote** | IP or hostname | SSH (key or password) |

For remote access, `scripts/run.sh` automatically picks key vs. password auth from `.env`.

---

## Operations Guide

### Health Check

```bash
./scripts/status.sh
```

Or ask the agent: "what's the status of my Trinity instance?"

The agent will check:
- Docker container states (`trinity-backend`, `trinity-frontend`, etc.)
- HTTP health endpoints (backend `/health`, frontend, scheduler)
- Redis ping
- Current git version

The backend `/health` body is `{"status":"healthy", …}`. Since v1.1.0 (#4809) it answers **503 `unhealthy` with a `migrations` block** when the PostgreSQL schema is behind the image's Alembic head, and `GET /health/ready` (no auth) probes the database, Redis, Docker and the schema (`ready` / 503 `not_ready`) — use it to tell which dependency is down.

### View Logs

```bash
# Backend (most useful)
./scripts/run.sh "sudo docker logs trinity-backend --tail 100"

# Scheduler
./scripts/run.sh "sudo docker logs trinity-scheduler --tail 50"

# Agent container
./scripts/run.sh "sudo docker logs agent-myagent --tail 50"

# Errors only
./scripts/run.sh "sudo docker logs trinity-backend --tail 500 2>&1 | grep -iE 'error|exception|traceback'"
```

### Restart Services

```bash
./scripts/restart.sh

# Or a specific container
./scripts/run.sh "sudo docker restart trinity-backend"
```

**Never `docker compose down` on a Trinity host (v0.9.5, #2541).** Agent containers are now created with `restart: unless-stopped` (constant, not tunable). `down` recreates `trinity-agent-network` with a new id, so every agent then fails `docker start` with `network … not found` and dockerd retries it in a backoff loop — the roster normalises `restarting` to `stopped`, so the fleet reads quiescent while churning. Use `docker compose stop` (upstream's `scripts/deploy/stop.sh` does this and picks the right compose file from the running stack's label). If it already happened: `docker rm -f` the flapping `agent-*` containers (workspace volumes are untouched), then start them via `POST /api/agents/{name}/start` or `POST /api/ops/fleet/restart`.

### Update Trinity

Pulls the latest code, rebuilds Docker images, restarts services, and verifies health:

```bash
./scripts/update.sh
```

**v0.9.0 upgrade notes (#1814 / #1809 / #1860 / #1816):** `start.sh` never rebuilds platform images, so an in-place `git pull` leaves the *previous* build running the *new* code. `update.sh` rebuilds the four platform images for you; check `GET /api/version` afterwards — `version` is the code in service, `image_version` the build it runs inside, and **if they differ the image is stale**. The agent **base image** is separate: when `docker/base-image/` changed in the pulled range, run `./scripts/deploy/build-base-image.sh` on the server, then **stop and start** each agent (or Operating Room → Restart All / `/rebuild-agent`). Since v0.9.0 a cold stop/start detects the rebuilt image and recreates the container itself (`recreate_reason: "image_drift"`); a start of an already-*running* agent never image-recreates it. `update.sh` prints a reminder when the pulled range touched the base image.

**v0.9.5 upgrade notes (0.9.0 → 0.9.5):**

1. **`CREDENTIAL_ENCRYPTION_KEY` must be set before the backend boots** (ent#435 / #2330). A one-shot data migration (`secret_settings_encryption` / Alembic `0041`) moves `anthropic_api_key`, `github_pat`, `google_api_key`, `slack_app_token`, `slack_client_secret`, `slack_signing_secret` out of plaintext `system_settings` rows into AES-GCM `<key>_encrypted` envelopes and **deletes the plaintext**. The backend **refuses to boot** (`MissingEncryptionKeyError`) if the key is empty while such rows exist; only installs that never ran `start.sh` can hit this. Afterwards **rotate every credential that was entered via Settings** — old backups and DB free pages still hold the plaintext (VACUUM runs nightly 04:30 UTC). If you ever rotated the key before, re-run `rotate-credential-key.py --apply` once with the old key in `_SECONDARY`: `elevenlabs_api_key_encrypted` and `a2a_outbound_endpoints_encrypted` were never rewrapped by earlier rotations. Runbook on the server: `docs/migrations/SECRET_SETTINGS_ENCRYPTION_2026-08.md`.
2. **Rebuild the agent base image and cold-recreate every agent.** Agent-side fixes only ship in the image: arm64 native Claude Code binary (#2537, build now *fails* on a stub), guardrail hooks moved to root-owned `/etc/claude-code/managed-settings.json` (ent#345/#2299), pre-installed Trinity plugin (ent#411/#2284), Codex API-key `auth.json` (#2333), wedge diagnostics (#2503), the 11-tool headless deny list (#2476), the sanitizer ReDoS hotfix (#2398, 40s CPU per key on the old image), parked-call `pending_ids` (#2435), the `git-credential-trinity` helper (ent#615 — see item 9; the backend also installs it into old-image containers), the lock-free `git status` read (#2742), and the comma-separated `allowed-tools` parse (#2850 — on the old image every such skill shows "No description available"). After the wave grep agent logs for `GUARDRAILS: ERROR` — a stale image reports it every boot and runs **no** hooks.
3. **Restart-policy sweep, once** (#2541). Pre-upgrade agent containers keep `RestartPolicy=no` until recreated, so they still die on a host reboot. `docker update --restart unless-stopped` on a *stopped* container changes the policy without starting it:
   ```bash
   ./scripts/run.sh "for c in \$(sudo docker ps -a --format '{{.Names}}' | grep '^agent-'); do [ \"\$(sudo docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' \$c)\" = no ] && sudo docker update --restart unless-stopped \$c; done"
   ```
   Runbook: `docs/migrations/AGENT_RESTART_POLICY_2026-09.md`. New consequences: "High restart count" operator alerts fire for the first time (a crash loop re-runs `startup.sh` each retry), and a daemon-driven restart skips the start ladder, so a config-drifted agent returns on stale config after a reboot — `POST /api/ops/fleet/restart` re-runs the ladder.
4. **PostgreSQL: check `alembic heads`.** Revisions `0043` and `0044` briefly forked; `0045` merges them. Two heads ⇒ `alembic upgrade head` applies nothing, silently. The 0.9.5 range is `0039` → `0063` on one head; `0063` widens `agent_sync_state.git_dir_bytes` to BIGINT (#2800).
5. **Platform images:** frontend now builds on `node:26-alpine`; the backend image gains `src/backend/shared_sessions` (rooms moved to OSS core, ent#443 — a custom Dockerfile without that `COPY` dies at import); nginx proxies `/mcp` → `trinity-mcp-server:8080` (#2475). All need the `update.sh` rebuild.
6. **Retention rows are now seeded for every install at boot** (#2432): each retention key with no `system_settings` row gets one at the value already in force. Inert today, but upgraded installs stop inheriting future code-default changes — widening is a deliberate `PUT /api/settings/ops/config` from now on.
7. **Hosted (prebuilt-image) installs upgrade by re-running `start.sh --hosted`**, never `docker compose pull` alone — the agent base image is not a compose service (see [Install modes](#install-modes-source-build-vs-hosted-images-2280)).
8. `GET /api/version` gains `install_source` (#2380); `POST /token` answers a 2FA-deferred login with **403** instead of `200 + access_token: null` (#2357) — see [API Access](#api-access).
9. **Git remotes lose their embedded token — automatically; then rotate the platform GitHub token** (ent#615 / #2757). Remotes become `https://github.com/<org>/<repo>.git` and git asks a root-owned credential helper instead. Nothing to run: a leader-locked boot sweep (~20s after backend start) covers every *running* agent, the start hook covers each start, and `startup.sh` covers new-image containers. Watch `ent#615: remote-token sweep for <agent>: {...}` in the backend log and the operator queue for `ent615-git-token-scrub-*` items (see [Troubleshooting](#git-fetchpush-fails-or-an-ent615-token-scrub-alert-after-upgrade)). Then **rotate the platform token** (Settings → GitHub; propagates to every agent's `.env` without a restart, then revoke the old one) — it sat in `.git/config`, process listings, log archives and `/data/skills-library/*/.git/config` (inside every backup of the data dir). Rotation is **mandatory** if any sweep reports `gitmodules_hits` > 0 (the token was committed). Runbook: `docs/migrations/GIT_REMOTE_TOKEN_SCRUB_2026-09.md`.
10. **Operator-resume is human-only to enable** (#2860): `PUT /api/agents/{name}/operator-resume` 403s an agent-scoped key (a prompt-injected agent could otherwise switch on its own paid wake-ups); the GET stays agent-reachable.
11. **`WORKSPACE_ENABLED` is retired** (#2836) — removed from all compose files and read by nothing; delete it from `.env`.
12. **Re-login and reconnect MCP clients** after the upgrade — sessions rotate on backend restart. The first headroom sweep after upgrading may raise critical `_sub-headroom` items for every subscription that is over its limit: readings above 100% used to parse as ~1% (#2419). History rows written before the fix cannot be repaired.

**v1.0.0 upgrade notes (0.9.5 → 1.0.0, released 2026-10-20):** `v1.0.0` is on `main`, published to GHCR and is `latest`. Release doc on the server: `docs/releases/1.0.0.md` (the "Behavior changes / upgrade notes" section); user summary `docs/user-docs/whats-new/v1.0.0.md`. The throwaway `1.0.0-aws.N` and `-rcN` pre-releases are superseded; move any instance pinned to one onto `v1.0.0`. Enterprise instances: bump the submodule pin to `982735f`.

0. **Before upgrading: raise operators off the `user` role** (ent#837). Platform role `user` now means **Workspace-only**: every operator route (REST, MCP, `/ws/events`) answers 403 `{"code":"workspace_only"}`, and its MCP keys work only on the Workspace API. No migration promotes anyone. List: `SELECT username,email,last_login FROM users WHERE role='user'`; raise with Settings → Access or `PUT /api/users/{username}/role {"role":"operator"}` (admin **JWT session**; every key refused; audited `role_change`). With SSO, set the provider's default role to `operator` if new sign-ins are operators. Sharing an agent or approving an access request no longer writes a login-whitelist row — give a platform account from the Email Whitelist (role picker, default `user`). A lowered role bites on reconnect; restart the backend to force it. Runbook: `docs/migrations/WORKSPACE_ONLY_USER_ROLE_2026-10.md`.
1. **Hosted installs bundle PostgreSQL** (#3159). `docker-compose.hosted.yml` gains a `trinity-postgres` service and needs `POSTGRES_PASSWORD` to render at all; `start.sh --hosted` generates it. An install that already has `trinity-data/trinity.db` **stays on SQLite**: `start.sh` writes `DATABASE_URL=` (empty) and an idle `trinity-postgres` starts beside it. Nothing is migrated. Run `start.sh --hosted` once before any bare `docker compose -f docker-compose.hosted.yml …`. See [Database Backend](#database-backend-sqlite-default--postgresql-300).
2. **PostgreSQL: `pg_trgm` must be creatable.** Alembic `0064` runs `CREATE EXTENSION IF NOT EXISTS pg_trgm` and **fails the boot** if it cannot. On a managed PostgreSQL whose deploy role lacks that privilege, have an admin create the extension before upgrading. The range is `0064` → `0100` on one head (the only merge is still `0045`).
3. **Sign-in emails become unique** (ent#720, Alembic `0085`). Per `lower(email)` the earliest-created account keeps the address; the others are cleared and lose email sign-in until they re-bind. After the upgrade: `docker logs trinity-backend 2>&1 | grep 'ent#720'`.
4. **Grant your orchestrator agents** (ent#164 / ent#596, Alembic `0072`). An agent key now needs a capability grant to change skills, another agent's schedules, instructions, or to create/delete/reconfigure agents. No agent holds any grant after the upgrade, so automation that did these things with an agent key gets 403 `…_not_permitted`. Grant with an admin **JWT**: see [Self-change grants](#self-change-grants-and-person-only-routes-v100-ent164--ent596--2996).
5. **Machine paths narrowed.** Creating and listing MCP keys needs a signed-in JWT session, for every scope (#3043 / #3045). Operator-queue `respond`, `cancel` and `bulk-cancel` are person-only (ent#611). `PUT /api/agents/{name}/{api-key-setting,autonomy,capabilities,capacity}` are person-only, and the `system` key is refused there too (#2996). This agent's `POST /token` flow is unaffected.
6. **Rebuild the agent base image and cold-recreate every agent.** Image-side in this range: Claude Code pinned to `2.1.281` (#3013; `claude-opus-5-5` needs ≥ 2.1.280, and the old `@latest` install was layer-cached), `gemini-cli@0.62.0` (#2971; every Gemini turn failed at argument parsing on the unpinned image), pinned agent-server dependencies (#3106; FastAPI 0.142 killed the agent server on OTEL-enabled agents while the container stayed Up), the in-container pull loop and live auto-sync gate (ent#703, #3010, #3011), the `.claude/settings.json` content guard (ent#708), retained results (#2947), `is_error` chat results (#3153), own-session resume (#2958), sanitizer fixes (#3311 / #3312), exec-form guardrail hooks and the sudo deny patterns (ent#787, #3113), the skill-gate hook (ent#752), and the agent `/health` guardrail fields. The build now fails on its own smoke tests instead of shipping a broken image.
7. **Operator queue is reshaped at boot.** Alembic `0089` cancels all but the newest flood-alert row per agent, `0090` collapses platform alerts to one pending row per subject, and `0093` heals rows stuck in `responded`. The `~/.trinity/operator-queue.json` file channel is deprecated in favour of the `ask_operator` MCP tool ("kept for two releases").
8. **Git sync.** Alembic `0087` turns the new container-side pull on wherever `auto_sync_enabled=1`. The divergence clocks (`0082`) start at the first post-upgrade poll, so the new 24h-divergence freeze cannot fire for a day. See [Scheduled runs silently skipped](#scheduled-runs-silently-skipped-while-git-sync-is-failing).
9. **Hosted upgrades need the checkout moved too**: pin `TRINITY_IMAGE_TAG` in `.env` **and** `git fetch --tags && git checkout <tag>`, then `start.sh --hosted`, so the compose file and the mounted `config/` match the images. `scripts/update.sh` does this.
10. **Orphan agent volumes** (#3214 / #3231). Agent volumes are now labelled `trinity.instance=<installation_id>` and the #1581 sweep reclaims only its own. Unlabelled pre-upgrade orphans are never reclaimed, only named in a WARNING (`[#3214] N unlabelled agent volume(s) with no owner`); delete them by hand.
11. The bundled skills pin moves to `trinity-skills v0.5.0` (#3123 / #3430; v0.3.0 dropped `add-backlog`, `add-project-management`, `add-canon`, `add-orchestrator`; v0.4.0/v0.5.0 add `project-status` and `update-status`), fresh installs only. `ADMIN_USERNAME` other than `admin` now gets its system agent and starter fleet (#3262); it never did before.
12. **Peer skill grants** (ent#662, Alembic `0099`). An `agent_permissions` edge now exposes only the skills the target **declares itself**; a library-assigned skill on another agent needs a per-skill grant, and nobody holds one after the upgrade. A peer call without it gets 403 `skill_not_granted` (audited `peer_skill_refused`; 503 `peer_surface_unavailable` when the check cannot read its data — fails closed). **Right after upgrading** read `GET /api/skills/peer-grants/drift` (Settings → Agents: the last 30 days of calls that are now refused, each with a Grant button) and grant the legitimate pairs. See [Peer skill grants](#peer-skill-grants-and-agent-key-reach-v100-ent662--ent629--ent872).
13. **Agent keys reach less** (ent#629 / ent#872). An agent key reaches itself, its edge targets and the agents it spawned — on fleet routes too (executions, notifications, activities, systems, tags, event subscriptions, slots, telemetry, subscriptions, operator queue). An orchestrator that read siblings with its own key now sees 404 or an empty list: add an edge, or move the automation to a `user` key.
14. **Every inbound A2A call needs a credential** (ent#885). The keyless trusted-network path that shipped on the `-aws.N` pre-release is gone; `a2a_scope` / `a2a_keyless_internal` are inert. `PUT /api/settings/a2a-trusted-networks` now only allowlists private / plain-HTTP **outbound** endpoints. Keyless tailnet callers must be given a key. The per-agent outbound A2A endpoint form is retired (ent#898): endpoints registered there were never callable — re-register them under Settings → Integrations (`PUT /api/settings/a2a-endpoints`).
15. **Files are tiered per verb** (ent#819 / ent#820 / ent#823). Reading credential-class files (`.env*`, `.mcp.json*`, `.ssh`, `.git/config`, `*.pem`, cloud CLI configs, …) needs the owner or an admin as a person (403 `owner_tier_path`); share holders can no longer write instructions, `.claude/**` or shell/git init files, nor see hidden files. Runtime configs (`~/.claude.json`, `.claude/.credentials.json`, `.gemini/settings.json`, `.tmp/codex/*`) are write-denied for everyone. Until an agent runs the 1.0 image, non-owners get 403 `agent_restart_required` on reads.
16. **Rebuild the base image again** if you last rebuilt on an `-aws.N`/`-rc` build. Image-side in the final stretch: the `.env` seed no longer overwrites injected credentials on restart (#3710), the never-working startup `.credentials.enc` auto-import is gone (the backend imports it once the agent is ready, #3510), the files tier policy above, per-spawn credential override for SUB-003 (#3470), concurrent tool-id cross-wiring (#3712), real API error text instead of the OOM guess (#3340). Pins unchanged: Claude Code `2.1.281`, `gemini-cli@0.62.0`, `@openai/codex@0.147.0`. Until an agent is recreated, the Skills tab shows a gated skill as **"not enforced"** (it reads the agent `/health` `skill_gate_hook`; `predates` = old image) and operator-queue write protection (#2915 CAS write-back) is absent.
17. Smaller: `0097` lets an agent replace one of its own pending asks and `withdraw_ask` ends one (ent#901); pending asks sort **oldest first** (#3679); an expired non-gate approval ends with `disposition_reason='outcome_unknown'` (ent#844). `0098` makes `agent_sharing.allow_proactive` tri-state (NULL = never asked, existing 0s become NULL; only 1 allows messaging). `0100` clears a PostgreSQL admin's `email = username` so the first-run "Sign-in email" step appears (#3554). Renamed agents need one **cold** stop/start to re-bake `AGENT_NAME` (#3813). Delegated work reports back into the asking Slack/Telegram/Workspace conversation (`MCP_REPORT_BACK_ENABLED=false` to stop); Telegram group context is on for existing groups (per-group off switch).

**v1.0.5 upgrade notes (1.0.0 → 1.0.5).** Released 2026-11-17 as tag `v1.0.5`; release doc on the server: `docs/releases/1.0.5.md`. The final tag differs from `-rc4` only in `VERSION`, docs and the DigitalOcean script's default tag, so everything below holds for the release. Wherever v1.0.0 and v1.0.5 differ, the rest of this file says which is which; an instance still on v1.0.0 behaves as documented outside these v1.0.5 notes. Alembic range `0101` → `0124_execution_continues_execution_id`, one head. Enterprise instances: submodule pin `a26e522`. The `TRINITY_ALLOW_SQLITE` escape hatch in item 1 exists on v1.0.5–v1.1.0 only; v1.1.1 retired it (see the v1.1.1 notes).

1. **PostgreSQL is mandatory; SQLite is refused at boot** (#4175, 2026-11-06). Every compose file (dev, prod, hosted) now runs a bundled `trinity-postgres` (`postgres:16-alpine`, platform network only, **no host port**; dev lost its `--profile postgres`, prod gained the service), and `POSTGRES_PASSWORD` is required for *any* of them to render (`start.sh` generates it, even on a run that goes on to refuse). The backend and scheduler images bake `TRINITY_REQUIRE_POSTGRES=1`: an empty `DATABASE_URL=` boots only with `TRINITY_ALLOW_SQLITE=1` beside it ("this release only"), and a PostgreSQL with no `users` rows beside a non-empty `trinity.db` is refused outright (`Refusing to start: PostgreSQL has no users and this install has a SQLite database …`) — `TRINITY_ALLOW_SQLITE` does **not** lift that one. A refused backend shows as an unhealthy container whose workers respawn; read `docker compose logs backend`. **`start.sh` refuses *before* pulling** (`❌ Refusing to start: SQLite reached end-of-support on 2026-09-01.`) and prints the copy command; it no longer writes `DATABASE_URL=` for an existing SQLite install. Upstream now ships the copy: stop `backend scheduler`, get the new images (`compose pull backend` hosted / `compose build backend frontend mcp-server scheduler` source — #4547: building only the backend left the other three on the old release while the stack read healthy), then `docker compose <-f …> run --rm backend python -m db.sqlite_to_postgres` — snapshots `trinity.db` beside itself, brings the snapshot to head, runs Alembic on PG, copies every table in one transaction, verifies rowcounts, writes `trinity.db.copied-to-postgres` (read by `start.sh`); the source file is never written. Exit 1 usage · 2 rowcount mismatch · 3 schema drift, or an enterprise module's SQLite migrations failing on the snapshot (named; #4312 — the copy now runs them, as a SQLite boot would) · 4 load error / NUL byte / target already holds rows. Both the `start.sh` refusal and the copy command now tell an install with an empty `DATABASE_URL=` line to remove it. **A v1.0.0 hosted install that stayed on SQLite must delete the `DATABASE_URL=` line 1.0.0 wrote** after the copy, or step 5 refuses again. `TRINITY_POSTGRES_VOLUME=<name>` adopts a hand-run PostgreSQL volume with no copy. Rollback: previous release + `DATABASE_URL=` + delete the marker. A hosted install on the bundled PG cannot roll below v1.0.0 (no postgres service there). Upstream's guide (`docs/migrations/SQLITE_TO_POSTGRES.md`, rewritten) no longer references this repo's `/migrate-to-postgres`; that skill still stands up its *own* `trinity-postgres` container, which collides with the bundled one on dev — use the upstream command on a dev-range install.
2. **Upstream has its own update command** (#3007 / #3767): `scripts/deploy/update.sh [--check] [--to <tag>] [--verify] [--rollback] [--shape dev|prod|prod-enterprise|hosted] [--allow-downgrade] [--accept-port-change] [--skip-base-image|--rebuild-base] [-y]`. Shape is read from `trinity-backend`'s compose label (the enterprise overlay is never dropped). Preflight exits 1 having changed nothing: `CREDENTIAL_ENCRYPTION_KEY` set, clean tracked files, ≥ 5 GB free (`TRINITY_UPDATE_MIN_FREE_GB`), target not older than HEAD, hosted refuses a branch target. Backup through the live backend for both backends (`update-db.py`: `pre-migration-<ts>.db` or `pre-update-<ts>.dump`), records the schema position, **aborts if a published host port would move**, then verifies `/health` (300 s) and the published URL (`FRONTEND_URL` or `--url`: hashed `/assets/*` + `/api/auth/mode`, 120 s). `--rollback` **refuses a code-only rollback when the schema moved** and prints the restore steps (PG: `DROP SCHEMA public CASCADE` + `pg_restore --no-owner`, then `--rollback --db-restored`); state in `~/.trinity/update/`. First run on an older checkout: `git show <tag>:scripts/deploy/update.sh > /tmp/trinity-update/update.sh` (plus `update-db.py`) and run it with `--dir`. It cannot do the #4175 copy (it restores the old checkout on the refusal) — do that by hand first. This repo's `scripts/update.sh` is the older pull-and-rebuild flow; prefer upstream's when the checkout has it.
3. **Client address behind a proxy — a third network and four new env keys** (ent#873 / #3934, prod + hosted only). `trinity-proxy-network` `${TRINITY_PROXY_PREFIX:-172.30.0}.0/24` (refused if it overlaps `172.28/16`, `172.29/16` or an existing Docker network; `start.sh --hosted` stops before pulling: `the ingress network … cannot be created`), reserved addresses frontend `.2`, cloudflared `.3`, backend `.4`, mcp-server `.5`. uvicorn runs `--no-proxy-headers`; only the bundled nginx and cloudflared are trusted. `TRUSTED_PROXIES` (comma/space IPs or CIDRs) names *your* reverse proxies on **other** hosts — the backend refuses to start on wildcards, a default route, loopback, or anything overlapping the platform networks (`TRUSTED_PROXIES entry '…': …` in the backend log). A proxy on the **same host** must speak PROXY protocol v2 to the new frontend listener `127.0.0.1:${CADDY_PROXY_PORT:-18082}` (container `:8082`); `FRONTEND_BIND_ADDRESS=127.0.0.1` keeps the plain `FRONTEND_PORT` off the public interface (`--provision` sets it). On a managed-Caddy host `start.sh --hosted` now **re-renders the Caddyfile itself** after the stack is healthy, probing the listener with `scripts/deploy/probe-proxy-listener.sh` and falling back to plain `127.0.0.1:8081` with `⚠️ Caddy: the web container's PROXY-protocol listener … is not answering` (old web image). The frontend image renders nginx at start (`render-nginx: TRINITY_PROXY_GATEWAY='…' is not an IPv4 address; refusing to start` = a bad `TRINITY_PROXY_PREFIX`). Symptom of nothing configured: every sign-in shares one rate-limit bucket and audit rows show the proxy's address. Tailscale and the bundled tunnel need nothing.
4. **Caddy render refuses an edited Caddyfile** (#4149 / #4176): operator sites belong in `/etc/caddy/Caddyfile.d/*.caddy` (imported last; must be readable by `caddy`). A `/etc/caddy/Caddyfile` Trinity did not write is left alone (`❌ … has been edited since Trinity wrote it, so it was NOT replaced`) and the upgrade still finishes; `--caddy-overwrite` (or `TRINITY_CADDY_OVERWRITE=1`, keeps `Caddyfile.bak-<ts>`) replaces it, `--dry-run` works only with `--provision --caddy-only`. AWS `--refresh-ip` after this change: run it once with `--caddy-overwrite`. Rolling a Caddy-fronted host back below this range leaves Caddy pointed at `:8082` — re-render with `--caddy-only` from the old checkout.
5. **External MCP access is off by default on fresh installs** (ent#1101 / #4264). `MCP_BIND_ADDRESS` (all three compose files: `${MCP_BIND_ADDRESS:+…:}8080:8080`; the new `.env.example` and `--provision` write `127.0.0.1`; **an upgraded `.env` without the key keeps publishing `:8080` on every interface**, read at container creation). Admin switch `GET/PUT/DELETE /api/settings/mcp-external-access` (`{"enabled": bool}`; row wins, then `MCP_EXTERNAL_ACCESS=true` env opt-in, then **off**); Settings → MCP Keys. The mcp-server refuses every **off-box** request (loopback and `172.28.0.0/16` minus the gateway are on-box; nginx `/mcp`, the tunnel, host Caddy and the published port are off-box) with 403 `external_mcp_access_off`, or 503 `external_mcp_access_unverified` + `Retry-After: 5` while it cannot get a verdict (backend down, `INTERNAL_API_SECRET` unset). Agents on the Docker network are never affected. Alembic `0118` backfills the row **ON** for an install that already has users, so upgrades keep working; a fresh install needs the switch before this agent's `MCP_API_KEY` or `/trinity:connect` can reach it.
6. **Agents wake by default now** (ent#1108 / #4261, ent#1102 / #4269). `agent_ownership.operator_resume_enabled` is tri-state (NULL = instance default **ON**); `0116` moves every `0` to NULL except agents whose latest audited `operator_resume_config` said `enabled:false`, so **the whole pre-upgrade fleet wakes on an answered or cancelled ask** (expiry no longer wakes — reversed from v1.0.0). `0121` adds `agent_ownership.wake_on_ending`: a `chat_with_agent(async)` callee reaching a terminal wakes its **caller** once (`triggered_by: caller_wake`, audit `caller_wake_dispatch`, one turn per caller per 15 s, `skipped_not_running` for a stopped caller; `chain_depth` still bounds it). Resolver: `wake_on_ending` → `operator_resume_enabled` → `system_settings.wake_on_ending_default` (ON; unreadable = off). A wake that found the agent stopped or at capacity is stored `operator_queue.wake_state='pending'` (`0117`) and **re-dispatched once on the next start**. `PUT /api/agents/{n}/operator-resume` now takes exactly one of `{"mode": "default|on|off"}` or legacy `{"enabled": bool}` (person-only); GET answers `{enabled, mode, effective, source}`. Fleet-wide off: `PUT /api/settings/wake_on_ending_default {"value": "false"}` (generic settings route; no dedicated route or UI) — it silences only agents with no explicit owner value. **Cost: one billed turn per ending and per delegated-run ending, fleet-wide, from the first boot.**
7. **Terms of use gate every browser sign-in once** (ent#1107 / #4263, ent#1054, Alembic `0119` `terms_acceptances`). A shipped default is on when no row exists: every interactive SPA session (admin included) and every Workspace session gets 403 `terms_required` until `POST /api/terms/accept {"version"}`. A bare `POST /token` (this agent), MCP keys and agent credentials are **never** gated. Admin + JWT: `PUT /api/terms {"title"?, "text"? (≤ 200 KB), "required"?: bool}` — a text change stamps a new version and re-asks everyone; `POST /api/terms/restore-default`; `GET /api/terms/acceptances?email=`. Disable instance-wide with `{"required": false}`. Audit `terms_accepted` / `terms_updated` / `terms_restored`.
8. **About 34 more routes are person-only, a dozen JWT-only** (ent#719 / #4040–#4043, ent#840). Now 403 `person_required` for agent, system, connector and ops keys: `PUT /api/agents/{n}/{circuit-breaker,label,mcp-exposed,operator-resume,voice-replies,file-sharing,folders,permissions,access-policy,public-prompt,rename,connector}`, `POST/DELETE …/permissions/{target}`, `PUT …/git/{auto-sync,freeze-schedules-if-failing}`, `POST …/git/initialize`, `PUT/DELETE …/github-pat`, `POST …/credentials/{inject,export}`, `GET …/credentials/env-drift`, `DELETE …/share/{email}`, every public-links and canvas-share route, `DELETE /api/mcp/keys/{id}` and `…/revoke`, `DELETE /api/subscriptions/agents/{n}`, Telegram/WhatsApp/VoIP/Slack binding GET/DELETE/test routes, Workspace client logout/block, `POST /api/systems/apply`. Now **JWT session only** (a `user` key 403s): `POST …/share`, `POST …/share/{email}/invite`, `POST …/access-requests/{id}/decide`, `POST …/credentials/import`, `POST …/git/bind-to-own-repo`, `POST …/connector/key`, `PUT /api/subscriptions/agents/{n}`, `POST /api/nevermined/agents/{n}/config`, the Telegram/WhatsApp/VoIP credential `PUT`s, `POST /api/settings/email-whitelist` (ent#717). Schedule webhook routes are now person-or-`schedules.manage` with **no own-agent exemption**. An agent key naming another agent on a self-acting route is a uniform 403 (ent#840). `GET /api/agents/{n}/executions/{id}/turn-tier` (agent's own key) answers `{tier, kind, shell}` for the ent#926 restricted-turn fence, now confirmed in this range together with per-user execution scoping (ent#875: a share holder lists and steers only the turns they started).
9. **New machine credentials** (#3180, ent#1024). `ops_write` scope (`POST /api/mcp/keys {"scope":"ops_write"}`, interactive admin): exactly `POST /api/agents/{n}/{start,stop,circuit-breaker/reset}` and `POST …/executions/{id}/terminate`; refuses `trinity-system` and ephemeral agents; **409 `ops_write_would_mint_key`** when a start would self-heal a key or rebuild a missing container (a person starts it once); no MCP tools, no `/ws`. The `ops` read key now answers 403 `ops_owner_not_admin` on **every** route once its owner is not an admin (demotion suspends, re-promotion restores; runbook `docs/migrations/OPS_KEY_OWNER_ADMIN_2026-10.md`). An **admin's `user` key** may act as an agent on self-acting routes and MCP tools by sending `X-Trinity-Act-As-Agent: <agent>` (every other principal: 403 `act_as_not_permitted`; audit `acted_as_agent`; `ask_for_credential` excluded). Audit gains `capability_used` / `capability_grant` / `capability_revoke` (ent#871), `circuit_breaker_reset`, `execution_terminate`, `password_changed`.
10. **Rebuild the agent base image and cold-recreate every agent** — image-side in this range: **Node 20 → 24** (#3886; `startup.sh` stamps `~/.trinity/node-major` and drops `~/.npm/_npx` once — npx-launched MCP servers with native addons otherwise die with `NODE_MODULE_VERSION`; run `npm rebuild` in any project `node_modules` yourself); **routing keys are the platform's** (ent#1001: `HTTPS_PROXY`/`NO_PROXY`/`SSL_CERT_FILE`/`NODE_EXTRA_CA_CERTS`, `ANTHROPIC_BASE_URL`, `CODEX_*_URL*`, `GOOGLE_GEMINI_BASE_URL`, … are ignored from the agent's `.env` and pinned by root-owned `/etc/claude-code/managed-settings.d/60-routing-env.json`; a proxy set on the **container** still applies — put internal hosts in the container's `NO_PROXY`; `GUARDRAILS: ERROR — could not pin the routing env` = Claude Code keeps empty pins); Gemini `privacy.usageStatisticsEnabled=false` forced (ent#986); **default turn limit 50 → 200** (ent#471, `max_turns_chat/_task`, still 1–500 via `PUT …/guardrails`); a gated agent refuses `claude`/`codex`/`gemini` in Bash (ent#1002, marker `/opt/trinity/skill-gates-active` synced on every start); non-owner turns spawn with `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` (#4156); `setup.sh` is no longer killed by the orphan sweep and writes `~/.trinity/setup-status.json` (compat check F-014); `/home/developer/.tmp` is emptied at boot except `codex/` (#4002); credential and snapshot writers never follow a link (ent#822); the file guardrail allows `.env.example` (#3868); the turn-tier guard hook (ent#926); Gemini cancel no longer kills the container (#4064); Codex gets its prompt on stdin (#3706); a per-task `max_turns` can only tighten (#2328). Pins unchanged (`2.1.281` / `0.62.0` / `0.147.0`). Added in the rc range: **Claude Code sends Anthropic no usage telemetry, error reports or update/feedback checks** (ent#1093 / #4363; root-owned `/etc/claude-code/managed-settings.d/70-vendor-telemetry.json`, which `.env` cannot override; the model API and the platform's own OTLP export are unaffected; the agent `/health` gains `vendor_telemetry_opt_out`); **agent sshd hardening** (ent#1168: the `developer` password is locked, the sshd policy is a drop-in whose effective values the build asserts, and sshd starts only when an SSH grant is issued — see item 16); a manual Pull (`POST /api/agents/{n}/git/pull`, Git tab, `git_pull` MCP; enforced by the agent server) on an agent pinned to a tag (`github:owner/repo@<tag>`, detached HEAD) answers **400** instead of fast-forwarding it onto the default branch, or with `force_reset`, hard-resetting it there (#4470; old-image agents get the fix on recreate). Scheduler image: APScheduler `3.11.3` (#3940 — `3.11.0` looped forever on a minute cron at a DST fall-back and OOMed two hosts on 2026-10-25).
11. **Every platform alert is a condition now** (#3254 closing slices, `0111` re-sweep at boot): `sync_failing` / `sync_diverged` / `git_bloat_{size,maintenance}`, `db_backup_{failure,stale}`, `log_archive_unwritable`, `retention_refused` (one row per *setting*), `system_seed`, `git_token_scrub_{refused,unreadable}` (one row per agent, no longer per day), `queue_flood`, `alert_budget`, `skill_not_found`, `skills_reconcile_refused` / `skills_fleet_reinject` all **auto-end on recovery**; `poison`, `portal_inbox_collision`, `gitignore_untracked`, `workspace_problem_report` are must-act (never expire, the platform refuses to end them). New kind `dispatch_queue_stalled` (`queue-stall-`, `high`, under the agent) when an agent's oldest queued row waits past `GET/PUT /api/settings/queue-stall-alert-minutes` (`{"value": N}`, default 30, 5–1440). A worse reading breaks a person's snooze (#4048). New reserved prefixes `queue-stall-`, `mention-`.
12. **The untouched default skills source follows the bundled pin on upgrade** (ent#529, `0107`): a seeded `trinity-skills` row no admin ever retargeted moves *forward* to `TRINITY_DEFAULT_SKILL_SOURCE_REF` at boot (+11 s; log `skills library: default source … followed the bundled pin`, audit `skill_source_follow_bundled_pin`), then syncs and re-injects. Hold a pin with `TRINITY_DEFAULT_SKILL_SOURCE_REF=<current tag>` in `.env` or by retargeting the source once (clears `follows_bundled_pin`). Inert until the pin passes `v0.5.0` — it does at v1.1.1 (`v0.5.5`, #4930).
13. **Retrieval memory ships, default off** (ent#1022 / ent#1028 / ent#419 / ent#962; `0108`–`0110`, `0120`). Settings → General `trinity_memory_enabled` (generic `PUT /api/settings/…`); `GET /api/settings/memory` (admin) reports availability. The backend image bakes a 384-d ONNX embedder (**+~390 MB image, ~590 MB RSS per uvicorn worker while on**). Per agent: `GET/PUT /api/agents/{n}/retrieval-memory {"opt_out": bool}`, `…/facts`, `…/events`, `…/search?q=`, `DELETE …/facts/{id}` (person); `POST …/retrieval-memory/search` is the agent door (MCP `search_memory`). Tables `agent_memory_facts` / `agent_memory_fact_events`; no ops-config retention key (2000 facts per scope, 90-day journal, code constants). Person-memory owner view `GET /api/agents/{n}/person-memory[/person|/writes]`, `POST …/writes/{id}/undo`.
14. **Systems can be applied, not just deployed** (ent#695 / ent#1030): `POST /api/systems/apply {"manifest": "<yaml>", "dry_run": true}` (person + creator; `dry_run` **defaults true**) reconciles a live system to its manifest — creates missing members, updates declared fields, adds edges/tags/skills/gates, **never deletes, unassigns, revokes, restarts or `_N`-suffixes** (one exception, ops key `apply_unassign_on_failed_gate`, default true: a declared gate that cannot be written unassigns that skill). Status `valid|invalid|applied|partial`, 409/503 `refused`, 500 `failed`, full report in the body; audit `system_apply`. `GET /api/systems/{name}/manifest?naming=prefixed|bare` exports; `GET /api/systems` lists by tag. MCP `apply_system` (user-scope sessions only); `deploy_system` returns a failed report instead of throwing (#4027).
15. Smaller: `PUT /api/users/me/password {current_password, new_password, revoke_api_keys?}` (JWT; signs every other session out) and **boot re-applies `ADMIN_PASSWORD` only when the `.env` value differs from the one last applied** (#3825) — recovery still works, but by setting a *new* value. `trinity-do-create.sh` on dev asks only region + name and claims the admin in the browser (#3799; the tagged `v1.0.0` script still asks for a password); its default `TRINITY_IMAGE_TAG` is the release it ships with (`v1.0.5` at that tag, `v1.1.1` at v1.1.1, `v1.1.2` at v1.1.2). RAM guidance is **4 GB minimum / 8 GB recommended** with a tier table in `docs/user-docs/guides/deploying/capacity-planning.md` (#3892). `INTERNAL_API_SECRET` also signs MCP session ids so keyed clients survive an mcp-server restart (#4060; rotating it costs every MCP client one reconnect). The orphaned-key sweep skips keys under 10 minutes old and names what it revokes (#4259; repair SQL in `docs/migrations/ORPHANED_KEY_SWEEP_RACE_2026-11.md`). Tool-access profiles `GET/PUT /api/agents/{n}/tool-access {"profile": full|workspace_only|read_only_report|strict_read_only|custom}` (ent#341; read-only mode is now the strict profile). `ALLOW_PDF_UPLOADS=false` (#3283). Workspace Direct calls on by default when a speech key exists (`GET/PUT /api/settings/direct-voice`; `DIRECT_VOICE_ENABLED=false` opts out; `GEMINI_STT_MODEL`, `GEMINI_TTS_MODELS`). Nevermined card funding (`/api/nevermined/organization`, `…/agents/{n}/delegation`, `NEVERMINED_DELEGATION_MAX_INFLIGHT=4`). Room `max_cost_usd` capped at 1000 (#3495). `CANARY_ENABLED` accepts `true/yes/on` (#1988). A turn-limit stop is 422 `X-Trinity-Error-Code: max_turns`, never retried, never a credential failure (#3988 / #3993 / #3984). `GET /api/monitoring/status` counts every agent and reads stale rows as `unknown` (#3950). The "agent's share of a subscription" (#4180) landed and was **reverted** — do not expect a `usage_share` 429. Share response carries `invitation`, `POST …/share/{email}/invite` re-sends (ent#459). `GEMINI_STT_MODEL`, `GEMINI_TTS_MODELS`, `DIRECT_VOICE_ENABLED`, `ALLOW_PDF_UPLOADS`, `MCP_BIND_ADDRESS`, `MCP_EXTERNAL_ACCESS`, `NEVERMINED_DELEGATION_MAX_INFLIGHT`, `TRINITY_ALLOW_SQLITE` are forwarded by all three compose files; `TRUSTED_PROXIES`, `TRINITY_PROXY_PREFIX`, `FRONTEND_BIND_ADDRESS`, `CADDY_PROXY_PORT` by prod and hosted.
16. **Agent SSH ports bind to loopback; sshd starts only on a grant** (ent#1168 / #4355). Agent containers used to publish `22/tcp` (host range 2222–2262) on **every** interface, ahead of ufw, and run sshd from boot. New `AGENT_SSH_BIND_ADDRESS` (all three compose files; read by the backend at agent **create/recreate**): unset/blank = `127.0.0.1`, an IP literal = that interface (a Tailscale address — set `SSH_HOST` to the same value, and every agent start then needs that interface up), `0.0.0.0` = the old behaviour (pair it with `docker-firewall.sh`); anything else falls back to loopback with one ERROR. `--provision` writes `127.0.0.1`. Containers get `ENABLE_SSH=false`; `POST /api/agents/{n}/ssh-access` starts sshd on demand and advertises the host the port is **actually** bound to, with `warnings[]` and `connection.bind_address` (loopback ⇒ a `ssh -J you@host -p PORT developer@127.0.0.1` jump command). **Existing agents keep `0.0.0.0` until recreated**; each backend boot logs the resolved address, names those containers in one WARNING, and stops an idle sshd wherever `ssh_access_enabled` is off. Docker `cannot assign requested address` now names the knob. Runbook: `docs/migrations/AGENT_SSH_BIND_2026-11.md`. Census: see [Agent Management](#agent-management).
17. **`DO_NOT_TRACK` now stops every request to a vendor-operated host** (#4499). It used to cover the operator-intake POST and telemetry sharing only. New run-time switches `BUG_REPORTING_ENABLED` (help widget Bug/Feature/Feedback) and `ASK_TRINITY_ENABLED` (help widget Ask tab **and** the `ask_trinity` MCP tool, which is then not registered), both default `true`, both off under `DO_NOT_TRACK`, forwarded to backend, frontend and mcp-server by all three compose files; a switched-off channel's host is also dropped from the served CSP. Unlike `VITE_BUG_REPORTING_ENABLED` (build-time, inert on published images) they work on hosted installs. `GET /api/version` gains `help`. Recreate backend, frontend and mcp-server after changing any of them. Not covered (no vendor host): your model provider, GitHub, email/channels, the template registry.
18. **Delegation wakes are budgeted and no longer climb the chain depth** (#4357 / #4378, ent#1216 / #4472, #4536). A `caller_wake` turn now stands at the delegator's depth, not callee + 1, so an orchestrator that keeps working through wakes is no longer refused `inter_agent_depth_exceeded` after ~4 rounds. New ops key `caller_wake_max_per_hour` (default **120** per callee→delegator pair, 0–10000, 0 = unlimited; env fallback `CALLER_WAKE_MAX_PER_HOUR`, forwarded empty by all three compose files with the same read-only semantics as `INTER_AGENT_MAX_CHAIN_DEPTH`): a wake past it is skipped and audited, with one alert per window. A wake for the owner's own work is now an **owner turn** — the agent's key keeps its execution reads during it, and auto-memory is on for it. An ending that collides with a running wake's window is parked, not dropped. `schedule_executions.continues_execution_id` (`0124`) records which turn a wake/resume/gate notice continues.
19. **Each agent has its own stored model** (ent#1202, #4442 / #4466, Alembic `0123` `agent_ownership.default_model`). Platform-started turns (schedules, wakes, reminders, push `/chat` with no model) now run on it instead of the platform default. A one-shot boot pass fills a NULL value from the container's `AGENT_RUNTIME_MODEL`, else from the template's `runtime.model`/`model:`; creation seeds it from the template (the `github:` path never did). `PUT /api/agents/{n}/model` now **persists** the accepted value (audit `update_agent_model`; 500 `model_not_saved` when the store fails after the agent accepted it). Expect a model change on scheduled runs of agents whose template declares a model.
20. Smaller: **template allowlist for agent-created agents** (ent#591 / #4311): `GET/PUT /api/settings/agent-creation-allowlist` (admin), entries `local:<name>`, `github:<owner>/*`, `github:<owner>/<repo>[@<ref>]`; empty = unbounded (default). While set, an `agents.manage` holder or a spawning agent gets 403 `template_source_not_allowed` / `template_upload_not_allowed` (audit `template_source_refused`); people and `trinity-system` are never bounded. **Peer skill grants are enforced in-container** (ent#925 / #4313) through the skill-gate hook, so a peer that asks in prose can no longer have the callee load an ungranted library skill; `GET /api/agents/{n}/peer-skills/enforcement` warns when an agent lacks an intact in-agent check (old image, Gemini/Codex). **Per-client channel controls** (ent#21 / #4177, Alembic `0122` `channel_client_blocks`): `POST /api/agents/{n}/clients/{block,unblock,revoke}` (owner/admin, person-only) — a blocked Telegram/WhatsApp/Slack sender is dropped with no reply on every path. The agent **Sharing** tab is renamed **Channels** (ent#225). v1.1.0 removes the tab altogether: chat access and the roster are under Settings › Channels, shared people under Settings › People (#4310). **Invite links use `FRONTEND_URL` only** (ent#1255): with it empty the email carries no link — set it whenever `PUBLIC_CHAT_URL` is set. **Live connections follow the account** (ent#863 / #4426): a deactivated account's terminals and `/ws/events` sockets close (4001). Human-only MCP tools are listed only to keys that can call them, and refusals are audited (#4243). Rooms: a mention chain that hits its depth writes a `chain_paused` row and a person may resume it with `POST /api/rooms/{id}/continue {"seq"}` (#4302). Operator queue: admin `POST /api/operator-queue/{id}/readdress {"to": "rule"|"admin", "reason"}` (person-only) and gate approvals with no addressee now wait on the instance admin (ent#1096). `VOICE_MODEL` default moves to `models/gemini-3.8-live` (#4453, before 3.1 live preview retires). `start.sh --hosted` waits up to 90 s for the PROXY listener before re-rendering Caddy (#4541; before, a fast run left Caddy on the plain listener until the next run). Upstream `update.sh` identifies a stopped prod install by a non-empty data dir, not `trinity.db`. Sign-in code emails on Telegram/WhatsApp/Slack are rate-limited (ent#1253). New MCP tools: `list_platform_files` / `read_platform_file` / `write_platform_file` / `remove_platform_file` (ent#1237), `read_project_context`, `list_project_executions`, `start_project_task`, `set_member_progress`. 5xx bodies no longer carry exception text (ent#1117) — read `docker logs trinity-backend` for the cause.
21. **One alert names the running agents still on an old base image** (#4483 / #4602, rc4). Agents keep the image they were started from until their next cold start (#1809, unchanged), and until now only `trinity-system` said so. A leader-leased check (`fleetimage:leader`, fail-open; first pass 25 s after backend boot, then every 10 min; one container inspect per running agent) keeps **one** platform alert, kind `fleet_base_image_stale`, id prefix `base-image-stale-fleet-`, on `trinity-system`'s queue. It lists the running, non-ephemeral agents whose container no longer runs the image its tag resolves to (`high`), **or** fires alone (`medium`, "The agent base image is older than the platform") when `trinity-agent-base:latest`'s `trinity.base-image-version` label is older than the backend — the update that never rebuilt the image, where no agent drifts although all are behind. It names the fix (`./scripts/deploy/build-base-image.sh` on a source install, `./scripts/deploy/start.sh --hosted` on a hosted one, then a fleet restart), updates as agents are restarted, and ends itself when a pass proves every agent current. Ending it by hand snoozes the same set; a new agent going stale files again. **Read-only: it never stops, starts or recreates anything.** Docker unreadable, a failed comparison or a base image with no parseable version label is "could not check": nothing is filed and nothing is ended — grep `[fleet-image]` in the backend log (`N stale agent(s), base image …` / `could not check: …`). Related: 409 `env_unreadable` from the credential sink or a Nevermined delegation now names the old agent image and the stop/start when the agent's read answer has no `missing` list. Also in rc3: a **credential ask** (`ask_for_credential`, re-address included) is addressed to a person who can open its secret field — the primary when they are on the agent's roster, else the owner, else it is refused by name `role_cannot_open_agent` and nothing is filed (#4579).

**v1.0.6 upgrade notes (1.0.5 → 1.0.6, released 2026-12-05).** A patch release: no migration (Alembic head stays `0124`), no new features, enterprise pin unchanged (`a26e522`). Release doc on the server: `docs/releases/1.0.6.md`. Upstream recommends it for every v1.0.5 install.

1. **The update stops once and asks for `--accept-port-change`** (#4739). `vector` and `otel-collector` no longer publish host ports, and upstream's `scripts/deploy/update.sh` (also reachable as `trinity update`, from the `trinity-cli` package — `pip install trinity-cli`; it only wraps the script) refuses to move a published binding silently. Coming from v1.0.5 or earlier a plain run prints `❌ the target would change where services are published:` with `MOVED … -> [none]` lines, puts the checkout back and changes nothing. Read the list — `vector` and `otel-collector` should be the only services on it — then re-run with `--accept-port-change`. `--check` does not run this comparison and `--yes` stops the same way. The change lives in the compose files and `config/vector.yaml`, not the images: an install that only moves `TRINITY_IMAGE_TAG` keeps the old ports until the checkout moves too.
2. **Five host ports are gone**: `8686` (Vector API), `4317` / `4318` (OTLP), `8889` (collector metrics), `13133` (collector health) are reachable inside the Docker networks only. Vector health: `docker exec trinity-vector wget -q -O - http://127.0.0.1:8686/health`. Collector metrics are served on the platform-network alias `trinity-otel-metrics:8889`; agents still push to `trinity-otel-collector:4317`. A host-side monitor on `localhost:8686/health`, or a kept copy of an older `verify-platform.sh`, reports Vector down after the update. Verify: `docker ps --format '{{.Names}}  {{.Ports}}' | grep -E 'vector|otel'` shows no `->`.
3. **An emailed code is never written to the backend log on prod or hosted installs** (#4739). A provider that is configured but cannot send now reports the mail as **not sent** (ERROR `Email not sent to <to> (subject: …): <why>. The message body is not logged.`) instead of printing it and reporting success. The Login page says the code was not delivered and points at **Admin Login**: sign in with the admin password and configure an email provider. `EMAIL_PROVIDER=console` sends nothing and prints no code; only together with `EMAIL_CONSOLE_LOG_BODY=true` does it print the body, and `docker-compose.yml` (dev) is the only file that forwards that flag. `GET /api/auth/mode` gains `email_code_in_log`.
4. **Stored templates are checked at the first start** (#4756): in `/data/deployed-templates`, a symbolic link that resolves outside its own template directory is removed (the target is untouched) and logged `deployed-templates scan: removed link …`. A template that relied on such a link must carry the file itself and be deployed again.
5. **Local agent deploy refuses some archives** (#4740 / #4939): `400 INVALID_ARCHIVE` (naming the member) for a symbolic link that resolves outside the archive root and for any hard-link member. `find . -type f -links +1` lists hard-linked names; replace the second name with a copy, or pack with GNU `tar --hard-dereference`.
6. **Dev-compose installs end the update with "The update did not verify"** and exit 1 (#4934) because the last check expects the built UI. When the line above it says `… references no hashed /assets/ bundle`, do not roll back: `docker exec trinity-backend printenv VERSION` shows the new version. The same message after a failed build or a silent backend is a real failure. Prod and hosted installs are not affected. Fixed by #4947 in v1.1.0, but an update runs the script of the version being *left*, so it takes effect one update later.
7. The update brings a new agent base image (log lines carry a message's length instead of its first words); running agents keep the old one until stopped and started — the #4483 alert names them.

**v1.1.0 upgrade notes (1.0.6 → 1.1.0, released 2026-12-11).** Release doc `docs/releases/1.1.0.md`; user summary `docs/user-docs/whats-new/v1.1.0.md`. Alembic `0125` → `0127_operator_queue_raise_history`, one head. Enterprise instances: bump the submodule pin to `0487dbc`. Coming straight from v1.0.5, the update crosses the v1.0.6 port stop (item 1 above). On upstream's test install the update took about 4 minutes with the API silent for about 20 seconds.

1. **Stop and start every agent after the update.** Image-side: Claude Code `2.1.281` → `2.1.322` (#4637; Sonnet 5.5, Haiku 5.5 and Fable 5.2 selectable), `opencode-ai@1.18.32` (new), `gemini-cli@0.62.0` / `@openai/codex@0.147.0` / Node 24 unchanged; the image carries a `trinity.claude-code-version` label the backend reads. Also image-side: no shell line runs from a skill or custom command (#4929, item 5), uploaded documents stay out of the agent's repository (#4753 — `/inbox/*/**` and `/uploads/*/**` are ignored; an auto-sync agent picks the rules up at its next start or Push), the guardrail-event forwarder (#4425), the managed-hooks report (#4743), and **the container now lives exactly as long as its agent server** (#4811): a dead agent server ends the container (`ERROR: agent server exited (code N); ending the container so its restart policy applies`), so it shows as a restarting container with a climbing restart count instead of "Up but dead". The image also gains a Docker `HEALTHCHECK` on the agent server's `/health`.
2. **The platform default model is Claude Sonnet 5.5** (#4758; was Sonnet 4.6). An install with a saved platform default keeps it; one with no `platform_default_model` row moves, and an agent gets it once it runs the new image (an older image steps down to `claude-sonnet-4-6`). An agent with a model of its own keeps it. Known issue #5077: an agent that ran a chat turn before the update has that turn's model stored as its own — set its model by hand.
3. **`/health` gates on the schema; `/health/ready` is new** (#4809). `GET /health` stays the liveness probe every compose healthcheck uses: 200 `{"status":"healthy","timestamp"}` (plus `"schema":"unverified"` when PostgreSQL could not be asked — a database blip does not make it unhealthy) and **503 `{"status":"unhealthy","migrations":{"current":[…],"head":[…]}}` when the schema is behind the image's Alembic head**. `GET /health/ready` (no auth) answers 200 `{"status":"ready","checks":{"database","redis","docker","schema"},"loops":{…}}` or 503 `not_ready`; check values are `ok|unreachable|unavailable|timeout`, schema `at_head|behind|unknown`; detail goes to the log only.
4. **A fresh install opens with a Company Brain and a Chief of Staff, not the starter fleet** (#4822): `cornelius` and `corbin` are seeded once after first-time setup. `TRINITY_DEFAULT_SYSTEM_MANIFEST` changes meaning: empty **or** `disabled` = those two and no example fleet; `bundled` = the old starter fleet; a path = that manifest. Existing installs are not touched (an upgrade never adds `corbin`). A failed seed files a `system_seed` alert and is retried at a later boot.
5. **Claude Code runs no shell line from a skill or custom command** (#4929): each such line is replaced by `[shell command execution disabled by policy]` and the rest of the skill loads. Root-owned `/etc/claude-code/managed-settings.d/55-skill-shell.json`. A skill that relied on such a line needs a change. Reaches an agent at its next stop/start.
6. **OpenCode is an agent runtime** (#4663) against Ollama, OpenRouter or an OpenAI-compatible endpoint. At v1.1.0 an OpenCode agent is created from a template whose `runtime:` block selects it, or over the API (v1.1.1 adds a choice in the create dialog). Platform provider settings are admin routes under `/api/settings/opencode-provider` and `/api/settings/api-keys/openrouter` (see [API Access](#api-access)); env fallbacks `OPENROUTER_API_KEY` / `OPENCODE_DEFAULT_PROVIDER_BASE_URL`. **It ships without the Claude guardrail hooks**: a turn for a shared person or a visitor is refused before the CLI starts, read-only mode is applied through per-turn config, and the agent's own `.env` or workspace files cannot change the turn's OpenCode settings (a turn is refused naming the file and key). Known issue #5156: every turn pays the prompt-cache write price (improved in v1.1.1).
7. **Guardrail events reach the platform** (#4425, Alembic `0125` `guardrail_events`). Agents forward events with their own key; `GET /api/agents/{n}/guardrail-events` (owner tier) and `GET /api/ops/guardrail-stats?hours=` (person; an admin sees the fleet) read them; reporting state `never|reporting|stale`. New ops key `guardrail_event_retention_days` (90, `0` disables, ack-guarded sweep). Credential-shaped strings in Bash tool output are replaced with `[REDACTED:<shape>]` before the model sees them. **Managed hooks not applied** (#4743): when Claude Code runs under server-managed settings that bypass Trinity's hooks, the agent `/health` reads `guardrails_registration: skipped`, restricted turns are refused (403 `turn_refused`, "… Only the agent's owner can use it until that is fixed."), and one fleet alert is kept (kind `managed_hooks_skipped`, prefix `managed-hooks-skipped-`, high).
8. **Run limits can be declared and set per agent** (#4953): `PUT /api/agents/{n}/run-limits` (`max_turns_task`, `max_turns_chat` 1–500, `execution_timeout_sec` 60–7200; `restart_required: true`); templates and manifest members take a `run_limits:` map applied at creation. `GET …/guardrails` gains a `run_limits` block with source `default|declared|set_by_hand`. Templates can also declare skills-library skills to assign at creation (#4388).
9. **Schedules say whether they will fire** (#4910): every schedule answer carries `will_fire`, `held_by` (`autonomy_off|schedule_disabled|sync_frozen|workspace_unreachable|agent_stopped`) and `will_fire_reason`; `next_run_at` is null while held. Each schedule also says whose reach its runs get (`runs_as`, `created_by`, `can_take_over`, #4648); the owner takes one over with `POST …/schedules/{id}/take-over` (revokes its webhook), and a restricted run is marked and alerted (kind `schedule_runs_restricted`, prefix `schedule-restricted-`). A second trigger during a run answers 409 `already_running` with `X-Execution-Id`; a duplicate schedule name is 409 `schedule_name_taken` (#4909). `POST …/schedules/{id}/email-me {"enabled"}` mails each run's result to the caller's own address (Alembic `0126`).
10. **Runs survive restarts** (#4808 / #4807 / #4849): a backend shutdown no longer fails a turn the agent is still running, a scheduler restart keeps following runs in flight, and a failed run keeps its transcript and usage. Work for a **stopped** agent is refused up front on `/chat`, `/task`, trigger, fan-out and loops (a starting agent gets 503 + `Retry-After`); a deliberate stop reads `stopped`, not `critical`, in health and the fleet summary (#4908). `cancel_execution` (MCP) ends one run (#4915).
11. **Wakes**: `wake: false` on `/task`, `/chat` and `chat_with_agent` declines the caller wake, and a caller that waited (`caller_wait_ms`) is not woken (#4766); one wake per caller at a time, and a wake refused at capacity is parked (#4745); the wake reply is written into the conversation that delegated (#4606).
12. **Operator queue** (Alembic `0127`): a re-raised agent alert keeps its age and count (`first_raised_at`, `raise_count`, #4795). Sync alerts end on the first poll that proves recovery (#4951). Agent CPU alerts are a percentage of the container's own limit (#4530); business health uses `stuck_execution_threshold` (#5005).
13. **Provisioned hosts: firewall rules** (#4755). `TRINITY-FW` now also drops container traffic that reaches a published port through a host address, and the chain is rebuilt on every run. Applies at the next boot or with `sudo systemctl restart trinity-docker-firewall`. A container that reached another container through a host-published port, rather than by name on a shared network, loses that path.
14. **Hosted installs behind the host proxy** (#5150 / #5152): `start.sh` now probes the PROXY listener reliably, so a fresh or updated install ends on the right frontend listener. Not covered: a Caddyfile changed by hand, which `start.sh` never replaces (#4149).
15. **A rollback needs the database restored first.** `trinity update --rollback` refuses, prints three steps (stop the writers, restore the pre-update copy `pre-update-<date>-<time>.dump`, then `--rollback --db-restored`). Known issue #5078: on the bundled PostgreSQL the printed restore command ends with one `pg_restore` error line about `transaction_timeout` and exit 1 — the restore is complete, go on. A rollback recreates no agent.
16. **Private access (tailnet switch)** (#4869 / #5029). On a Linux host provisioned with `start.sh --provision`, `TRINITY_TAILNET_SWITCH=1` in `.env` (read by `start.sh` only; an interactive `--provision` asks once) installs `trinity-tailnet-switch.path` / `.service`, which let the instance owner move the host onto their own Tailscale tailnet from the private-access panel. Requests land in `<data>/tailnet-request/request`, the answer in `<data>/tailnet-state/state.json` (`waiting|needs_https|joined|join_failed|left|error` with `reason` / `fix`); `journalctl -u trinity-tailnet-switch`. Reopen from the panel, or as root: `tailscale serve --https=443 off`, `tailscale logout`, `tailscale switch <profile in /var/lib/trinity-tailnet-switch/home-profile>`. Remove: set the key to anything but `1` and re-run `start.sh --hosted` (`→ Tailnet switch removed`). Sign in with your **own** Tailscale account: signing in to the tailnet the host already sits on re-homes the node and drops its tags (#5016). Known issue #5122: when `start.sh` refuses to write an edited Caddyfile it still installs the switch, so nothing listens on `18090`. The panel, the assistant and the emailed-link setup are served by the hosted gateway, which upstream had tested against its development gateway only at release.
17. Smaller: `BACKEND_WORKERS` sets the uvicorn worker count on prod and hosted (default 2; keep workers × (`DB_POOL_SIZE` + `DB_MAX_OVERFLOW`) plus the scheduler under PostgreSQL `max_connections`). `TRINITY_CLIENT_HEADER_BUFFER_SIZE` (`8k|16k|32k|64k`, default `32k`) sizes the frontend nginx header buffer; any other value stops the frontend (#4961). An event-loop probe logs what blocked a worker (`[LoopHealth] event loop blocked N ms pid=P at <file:line>`; `EVENT_LOOP_PROBE_ENABLED`, `EVENT_LOOP_STALL_THRESHOLD_MS`, `LOOP_TICK_WARN_MS`, #4677). `GEMINI_IMAGE_MODEL` overrides the image model (#4718). The scheduler's `PUBLISH_EVENTS` is removed (#4816). Platform JWTs are signed with PyJWT (#4614) — existing sessions survive. A repo-token provider seam (#4624 / #4653, Alembic `0131` in v1.1.1) changes nothing with no provider registered. An owner or admin can reuse a deleted agent's name (#4913); `list_deleted_agents` / `recover_agent` MCP tools (#4917). Public links: on an email link `status` and `stream` need the `session_token`, so a tab opened before the update needs one reload (#5041); an anonymous `session_id` must be 1–128 characters of `A-Z a-z 0-9 _ -` (#5052). The agent **Sharing** tab is gone: chat access and the roster are under Settings › Channels, shared people under Settings › People. The dashboard opens in Grid for a person who never chose a view. Known issues at release: a recovered agent whose runtime was set at creation returns on Claude Code (#5118, fixed in v1.1.1); an owner-stopped agent still gets "crashed" / "heartbeat lost" alerts (#5111, fixed in v1.1.1); Gemini turns fail "not available in this container" when `gemini --version` takes over 5 s (#5155, fixed in v1.1.1).

**v1.1.1 upgrade notes (1.1.0 → 1.1.1, released 2026-12-25).** Release doc `docs/releases/1.1.1.md`; user summary `docs/user-docs/whats-new/v1.1.1.md`. Alembic `0128` → `0135_slack_sign_ins`, one head. Enterprise instances: bump the submodule pin to `12f289c`. **No release candidate was cut**: the release went out on CI alone and upstream did not run it through a testing matrix, so take a manual backup first (`./scripts/backup.sh`) and watch the first boot. Upstream recommends every install updates. A rollback needs the database restored first, as in v1.1.0.

0. **Before upgrading: decide whether seated people should get the agent in full** (#5217 / #5253 / #5376). A person seated on an agent (primary, approver, collaborator) gets the agent's full reach in their turns while the guardrails switch "Seated people get the agent in full" is on — and it is **on by default**, so people already seated gain that reach on upgrade. Turn it off per agent in Settings › Guardrails (`PUT /api/agents/{n}/guardrails {"primary_reach": false}`, signed-in session) before the update if that is not wanted. Seats exist only on installs with the seat provider (enterprise).
1. **SQLite is refused, with no escape hatch** (#5236). `TRINITY_ALLOW_SQLITE` is read by nothing and removed from every compose file; `DATABASE_URL=` (empty) always refuses (`Refusing to start: DATABASE_URL is empty, which selects SQLite …`). An install with data in `trinity.db` must be copied with `python -m db.sqlite_to_postgres` (v1.0.5 item 1) before it can start; there is no rollback to SQLite from this release on.
2. **Stop and start every agent after the update** (32 image commits). Image-side: Claude Code `2.1.355` (#5404; `claude-opus-5-6` / `claude-sonnet-5-6` need ≥ 2.1.354), the owner-tier rules for the files an agent runs (item 7), conversations kept out of the agent's repository (#5442: Claude/Gemini/Codex history files are ignored and untracked at an auto-sync agent's start and at Push; untracked files survive git operations, held under `.git/trinity-held-files`; a refused Push or Pull is 423; earlier copies stay in git history), `PYTHONPATH` without an empty entry (item 8), and the OpenCode changes. Until an agent is recreated, a turn outside the agent's own conversation is sent as a task or refused 409 `agent_image_outdated` (#5438).
3. **`visitor_shell` is off for new agents** (#5211, Alembic `0129`). Existing agents keep the shell for visitor turns, and each one still on gets one owner-only alert (kind `visitor_shell_default_changed`, prefix `visitor-shell-default-`, must-act) — expect one per agent at the first boot. A visitor's turn can no longer set up standing work (403 `standing_work_refused`).
4. **Connector keys are narrowed** (#5258 / #5342). A connector key's `POST /api/agents/{n}/chat` may send only `message` and `caller_wait_ms` (anything else: 422 `connector_field_not_allowed`), is answered only the reply and the run's identity, and its turn is rated as a visitor's whoever minted the key. A connector run longer than the tool call answers a receipt (`status: queued_timeout`, `run_id`) and a retry starts no second run (#5218; `GET /api/agents/{n}/connector/receipt?key=`).
5. **Agent keys see less** (#5377): an agent's key has the full view only on its own agent and on its owner's agents it may call; elsewhere it is share tier (403 `owner_tier_path` on credential-class files, execution reads narrowed to its owner's runs). Live event streams (`/ws`, `/ws/events`) carry identifiers only, no turn text (#5382) — a dashboard that read prompts or answers off the socket must fetch them by id.
6. **Approvals are answered only by their addressee** (#5209 / #5441): an approval addressed to the primary is refused for everyone else (403 `not_addressee`, owner and admin included), and an approval is filed only for somebody who can answer it. A seated person can answer from a private Telegram chat (#5423).
7. **More paths take the owner tier to change** (#5278 / #5312): top-level `scripts/`, `.claude` and instruction file names at any depth (including `AGENTS.override.md`), `.agents/skills`, `opencode.json[c]`, `.opencode`, `.codex`, `voice-agent-system-prompt.md`, top-level `template.yaml`. A share holder who edited those through the Files API now gets a refusal. A shared folder is mounted read-write only when the consumer's owner owns the source or is an admin, read-only when that owner holds a share (a write is 409 `read_only_folder`), and ending a share withdraws the mount (#5311).
8. **Scripts started from another folder** (#5257): the image's `PYTHONPATH` loses its empty entry, so `python3 scripts/job.py` run from elsewhere no longer imports modules from the start folder — run it as a module or set `sys.path`. The same change adds owner-allowed commands for every turn (Settings › Guardrails › "Commands for everyone", at most 20; needs the enterprise module to set).
9. **Runtime choice and model source** (#4926 / #4931 / #5293). A new agent's runtime is chosen in the create dialog; the instance default is `GET/PUT /api/settings/agent-defaults/runtime`. `PUT /api/settings/model-source` connects OpenRouter or a local endpoint (probed first; 400 `model_source_refused`), after which an instance with no Claude credential creates OpenCode agents by default. Creating an OpenCode agent with no provider configured is 400 `runtime_not_configured`. Alembic `0132` records each agent's `runtime` / `runtime_model` (filled at boot, log `[#5118] agent runtime boot fill`), so a recovered or rebuilt agent returns on the runtime it had. A new Claude Code agent that names no model starts on `claude-opus-5-5` unless an admin saved a platform default (#5212). An OpenCode agent's `/health` gains `runtime_start_check` (`ok|stalled|failed|refused` — the last three read unhealthy with the reason, #5360); its key is sent a core set of 25 Trinity tools plus a finder (ops key `opencode_core_tool_list`, default on, #5367).
10. **The bundled skills pin moves to `trinity-skills v0.5.5`** (#4930): an untouched seeded default source follows it at boot, syncs and re-injects the fleet (v1.0.5 item 12). Hold with `TRINITY_DEFAULT_SKILL_SOURCE_REF=<current tag>`.
11. **Schedules**: the agent's owner can disable or delete a schedule someone else created without a take-over (#5304; an agent or connector key gets 403 `schedule_created_by_another_person`); a seated person's schedules are theirs, and a schedule whose creator lost access never runs (`schedule_creator_lost_access`, one owner alert per creator, #5330). A Run now has the presser's access only for the version they reviewed (#5310).
12. **Script playbooks** (#5252, Alembic `0130`): a playbook whose `SKILL.md` declares `script: <file>` runs that file with no model in the loop (zero cost; the result is what it printed). Fleet-wide pool `SCRIPT_RUNNER_POOL_SIZE` (8, 1–64; the `script_runner_pool_size` settings row wins; read at backend start); at most 2 per agent; refusal `script_capacity`. The workflow screens and `*_workflow*` MCP tools need the enterprise module.
13. **Sign-in**: verification emails stop at an instance-wide ceiling, `VERIFICATION_EMAIL_MAX_PER_MINUTE` (60) — past it the caller sees nothing different but no mail goes out (log `[email] verification email not sent: the instance-wide limit …`) (#5064). A verified address on Telegram, WhatsApp, a Slack DM, a public link or keyless MCP is rated as the matching account (#5210, Alembic `0128`). Slack: `login you@example.com` in a direct message, then the emailed code (#5446, Alembic `0135` `slack_sign_ins`). The MCP chat's email sign-in obeys the email-login switch (#5364). Using an agent from an app with your own account (#5443) needs the enterprise module; without it nothing is offered. A suspended account gets no session through a public link (#5306).
14. **Tunnel path rules must be anchored** (#5255). Cloudflare path rules are regexes that match on "contains". Replace unanchored rules with the anchored set in `docs/user-docs/guides/deploying/public-access.md` on the server — to the backend: `^/api/public/.*`, `^/api/telegram/webhook/.*`, `^/api/whatsapp/webhook/.*`, `^/api/paid/[^/]+/chat$`, `^/api/paid/[^/]+/info$`, `^/a2a/[^/]+$`, `^/a2a/[^/]+/\.well-known/agent-card\.json$`, `^/api/webhooks/.*`, `^/api/voip/.*`, `^/api/files/.*`; to the frontend: `^/mcp$`, `^/chat/.*`, `^/assets/.*`, `^/icons/.*`; no `/` catch-all.
15. Smaller: one success rate on every surface, success ÷ (success + failed) over finished runs (#5213). The per-participant room wake cap now really refuses a wake past the limit (#5222). An owner's stop raises no "crashed" / "heartbeat lost" alert (#5262). Nightly log archival no longer freezes the backend workers for ~100 s at 03:00 UTC (#5241; a concurrent manual run answers 409). A Nevermined payment that may have charged is never re-settled; it files a must-act alert instead (kind `settle_unknown`, prefix `settle-unknown-`, #5240). An agent keeps its model source through a rebuild, and a turn says so when it is lost ("Restart the agent to fix it", #5462). A renamed agent keeps its shared and public files (#5250). Stored Gemini CLI and Codex conversations nobody can continue are removed after 24 h idle (#5444). Operator-queue columns `answered_via` / `ended_for` (`0133` / `0134`). The DigitalOcean script's default tag is `v1.1.1`.

**v1.1.2 upgrade notes (1.1.1 → 1.1.2, released 2026-12-29).** `v1.1.2` is on `main` and is `latest`. Release doc `docs/releases/1.1.2.md`; user summary `docs/user-docs/whats-new/v1.1.2.md`. One migration, Alembic `0136_agent_ownership_opencode_provider`, one head. Enterprise instances: bump the submodule pin to `f14ae80`. No `.env` or compose key changes. **No release candidate was cut**, as with v1.1.1: take a manual backup first (`./scripts/backup.sh`) and watch the first boot. Upstream recommends every install updates. A rollback needs the database restored first, as in v1.1.0.

1. **Dev-compose installs: recreate the frontend once after the update.** An install started with plain `start.sh` (the default `docker-compose.yml`) keeps the frontend's packages in a volume the update does not renew, so the frontend keeps running the old ones. Run `docker compose up -d -V --no-deps frontend` once. Prod and hosted installs and fresh installs need nothing. Upstream checked this on the frontend service alone and plans to remove the step in the next release.
2. **Stop and start every agent after the update** (13 of the 28 pull requests touch the image). Image-side: the process clean-up no longer ends the agent's own server in the middle of a turn (#5494; before, the container restarted and the running turn was lost), the plugin re-install and `.mcp.json.template` steps at start are no longer cut short (#5418), the agent server's code under `/app` is root-owned (item 8), the git that Trinity runs for an agent runs no repository hook (item 6), the file-tier and file-mention changes (items 4 and 7), and the allowed-tools enforcement (item 9). The image build now ends with a self-test that fails the build unless the agent server starts from the root-owned files and answers `/health`. Pins unchanged (Claude Code `2.1.355`, `gemini-cli@0.62.0`, `@openai/codex@0.147.0`, `opencode-ai@1.18.32`).
3. **OpenCode agents with a provider address in `.env`** (#5424 / #5428). A line `OPENCODE_PROVIDER_<ID>_BASE_URL`, `OPENCODE_PROVIDER_<ID>_NPM` or `OPENCODE_OLLAMA_BASE_URL` in an OpenCode agent's `.env` no longer decides where its model calls go, and nothing copies it into the new setting. Until the owner acts, a turn on such a provider is refused with a reason naming the provider and the setting; an Ollama agent falls back to the platform's Ollama address. Per affected agent the owner enters the provider name and address under Settings → General → "Your own model provider" (`PUT /api/agents/{n}/opencode-provider {"id", "base_url"}`, owner or admin as a person), stops and starts the agent, and removes the line. One provider per agent; the id may not be `anthropic`, `openai`, `openrouter`, `opencode` or `managed`; no key is stored. The backend writes it into the container env at create and recreate, and a cold start recreates a container that no longer matches. Find candidates: `for c in $(docker ps --format '{{.Names}}' | grep '^agent-'); do docker exec $c sh -c 'grep -lE "^OPENCODE_(PROVIDER_.*_(BASE_URL|NPM)|OLLAMA_BASE_URL)=" /home/developer/.env 2>/dev/null' && echo "  ^ $c"; done`.
4. **File mentions** (#5485): a file mention in a message is expanded only in what the owner or an admin types in their own conversation with the agent, or in the text of their own schedule. In every other turn it is sent as plain text and the turn still runs. A schedule or channel prompt that relied on a mention to load a file needs the file read named as an instruction instead.
5. **Reminders, agent keys and admin role** (#5502 / #5490 / #5482). On a shared agent a person lists and cancels only the reminders they set; the owner and admins keep the full view (another id answers 404; the MCP tools mark a narrowed answer `narrowed`). For up to 24 hours after the update a repeated identical create can set a second reminder. In a turn that is not the owner's, an agent's key no longer opens the owner's conversations, shared chat history, activity or logs. When a run was sent with an agent's key, an admin's role counts only on agents that admin owns. Operator-queue reads at the share tier no longer return `execution_id` or the `execution_id` / `continues_execution_id` context keys (#5505).
6. **Git hooks** (#5434): the git Trinity runs for an agent (sync, pull, push, clone at start) runs no repository hook — not `.git/hooks`, not `core.hooksPath`, not husky, not pre-commit. Git the agent runs itself in a turn is unchanged. A repository that relied on a hook during a Trinity push (formatting, generated files, git-lfs upload) no longer gets it: a Trinity push does not upload git-lfs files.
7. **More files at the owner tier** (#5435 / #5505 / #5506). To change: the files an agent's git configuration includes or names for git to run (a git setting that names a script in the home also holds `package.json`, `node_modules/` and `bin/`; the refusal names the file and setting to fix). To read: the run records under `.trinity/retained-results`, `.trinity/pending-results`, `.trinity/pending-pull-results`, OpenCode's runtime folder `.tmp/opencode`, and `.codex/auth.json` / `.codex/.credentials.json`. **Codex login files are no longer synced**: committed copies leave the repository's index at the next start of an auto-sync agent or the next Push, and the owner gets one notice. Earlier commits keep them — check the repositories of agents on which someone ran a Codex login in the terminal, and replace any login found there. The supported place for a Codex login is `CODEX_HOME` (`~/.tmp/codex`).
8. **`/app` in the agent image is root-owned** (#5427): files 0644, folders 0755, bytecode compiled at build. A template or `setup.sh` that wrote under `/app` no longer can (without sudo).
9. **Allowed-tools enforcement, off by default** (#5432). A run can carry a tool list (a narrowed schedule, loop, reminder or fan-out, a skill-gate approval, a visitor's channel turn — default `WebSearch,WebFetch`). Until now no runtime applied it. With the system setting `allowed_tools_enforcement` set to `on` (generic `PUT /api/settings/allowed_tools_enforcement {"value": "on"}`; no dedicated route or UI; unreadable = off) the list is sent to the agent: Claude Code is held to it, Codex and Gemini CLI refuse a listed run before the CLI starts (403 `turn_refused`). Turning it on changes existing agents — a channel agent whose unmatched senders run its scripts stops doing so, and a schedule narrowed on a form that never applied runs with less — so review narrowed schedules and channel agents first. Needs the v1.1.2 agent image. Related, on regardless of the switch: the channel tool list is now attached only to a turn whose sender matched no account; a matched sender's turn is rated as that account.
10. **Connect my computer** (#5483): Settings → MCP Keys → "Connect my computer" gives one line to paste into a person's own coding agent. `POST /api/mcp/connect-codes` (signed-in session; refused while external MCP access is off; one live code per person, 10 minutes, single use, held in Redis — Redis down refuses) issues the code; `POST /api/mcp/connect` (no auth, rate-limited per IP, 429 `connect_rate_limited`) trades it once for one `user`-scope MCP key owned by that person and named after the computer; `GET /api/mcp/connect/instructions` (no auth, static) is the procedure the coding agent follows. The key is written to the coding agent's user-level MCP settings and never shown. Audit rows carry a short reference, never the code or key. `/trinity:connect` (plugin `trinity` 2.16.0) takes the same code.
11. **Results reach a role** (#5480): `report` and `send_message` accept `to: role:<id>`; the person seated in that role on the sending agent receives it, or, when an agent holds the seat, one asynchronous turn starts on that agent. Only the sender's own key in its own running turn may; 10 deliveries per sender and role per hour, content at most 50,000 characters, one run per identical send; a turn that cannot start answers `delivery: not_delivered` with a reason. No holder, no permission and another owner's holder are one refusal. Roles and seats exist only with the seat provider (enterprise). Also: a call the skill gate held now keeps the caller's `wake: false` when the approved run starts.
12. Smaller: turning on emailed schedule results where the instance cannot send mail is refused 422 `email_unavailable` (before: success and no mail), and a schedule read carries `can_email_results` (#4970). `GET /api/monitoring/agents/{n}/history/buckets` returns health history over the whole 7-day window (#4949). `POST /api/agents/{n}/reports` answers the created report plus its delivery (#5480). The assistant never shows a refused change as done (#5426). The DigitalOcean script's default tag is `v1.1.2`. The bundled skills pin stays `v0.5.5`.

### Backup Database

**Trinity backs up its own database since v0.9.0 (#2216)** — nightly at **03:30 UTC**, both backends, default ON, zero setup:

| What | Value |
|------|-------|
| Where | `/data/backups/` in the backend container — `trinity_trinity-data` volume (dev) or `${TRINITY_DATA_PATH}/backups` (prod bind mount) |
| SQLite | `trinity-backup-YYYYMMDD.db` — consistent online copy via SQLite's backup API, `PRAGMA quick_check`-verified before it is kept |
| PostgreSQL | `trinity-backup-YYYYMMDD.dump` — `pg_dump -Fc` (the backend image now bakes `postgresql-client-17`; restore with `pg_restore`) |
| Pre-migration | `pre-migration-YYYYMMDD-HHMMSS.db` — extra boot-time copy taken automatically when a schema migration is about to run (SQLite) |
| Retention | ops setting `backup_retention_days` (default **14**, bounds 1–3650; `0` is *rejected*) via `PUT /api/settings/ops/config`; the newest **3** artifacts are always kept |
| Disable | `DB_BACKUP_ENABLED=false` (turns off the nightly job AND the boot pre-migration copy) |
| Failure visibility | A failed/skipped run raises an operator-queue item under the platform sentinel `_db-backup`; a "backups stale" alarm re-fires weekly while the newest success is > 3 days old |
| Scope | **Same-disk** — protects against corruption, a bad migration, a fat-fingered delete; **not** disk/host loss. Ship `/data/backups/` off-host (rsync/cron after 03:30 UTC, or disk snapshots) for DR |

```bash
# Backup status — last run, last success + age, artifact count/bytes, scope
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/settings/retention | jq .backup

# List the artifacts on the host
./scripts/run.sh "sudo docker exec trinity-backend ls -lh /data/backups/"
```

**Manual on-demand backup** (before something unusually risky):

```bash
./scripts/backup.sh
# Saves ~/backups/trinity-<timestamp>.db on the host (SQLite, via sqlite3 .backup)
# or ~/backups/trinity-pg-<timestamp>.dump when the instance runs the bundled PostgreSQL
```

`backup.sh` uses the SQLite online-backup API — **never `cp` a live `trinity.db`** (a raw copy mid-write, ignoring its journal, can be torn or stale). On a **managed/external PostgreSQL** (`DATABASE_URL` pointing off-box) use your provider's snapshot tooling or `pg_dump -Fc` against the host.

Also back up **`~/trinity/.env` manually** — it holds `CREDENTIAL_ENCRYPTION_KEY`; a database artifact alone does not cover it. On a hosted install with the bundled PostgreSQL (#3159) it also holds `POSTGRES_PASSWORD`, the only password that opens the existing `trinity_postgres-data` volume, and the live data is in that volume rather than in the data directory.

**Restore (SQLite)** — stop **both** DB writers, remove stale journal sidecars, copy the artifact in, start:

```bash
./scripts/run.sh "cd ${TRINITY_PATH:-~/trinity} && sudo docker compose -f ${COMPOSE_FILE:-docker-compose.prod.yml} stop backend scheduler"
./scripts/run.sh "sudo docker run --rm -v trinity_trinity-data:/data -v ~/backups:/backup alpine sh -c 'rm -f /data/trinity.db-wal /data/trinity.db-shm /data/trinity.db-journal && cp /backup/<artifact>.db /data/trinity.db && chown 1000:1000 /data/trinity.db'"
#   (prod bind mount: -v ${TRINITY_DATA_PATH}:/data; an automatic artifact is already inside the volume at /data/backups/<artifact>.db)
./scripts/run.sh "cd ${TRINITY_PATH:-~/trinity} && sudo docker compose -f ${COMPOSE_FILE:-docker-compose.prod.yml} start backend scheduler"
```

`/rollback [commit] [backup]` runs this sequence for you. **External PostgreSQL:** `pg_restore` the `.dump` into an empty database with backend+scheduler stopped, then point `DATABASE_URL` at it.

**Restore (bundled PostgreSQL, hosted or dev profile)** — the client that wrote the dump decides which `pg_restore` can read it. A nightly `trinity-backup-*.dump` comes from the backend image's v17 client, and the server-16 `pg_restore` inside `trinity-postgres` rejects that archive version, so restore it with the backend image. A `scripts/backup.sh` dump was written inside `trinity-postgres` and restores there. Not exercised on a live instance yet; take a fresh `backup.sh` dump first.

```bash
./scripts/run.sh "cd ${TRINITY_PATH:-~/trinity} && sudo docker compose -f ${COMPOSE_FILE:-docker-compose.prod.yml} stop backend scheduler"
# nightly artifact (already under /data/backups in the backend's data mount)
./scripts/run.sh "cd ${TRINITY_PATH:-~/trinity} && sudo docker compose -f ${COMPOSE_FILE:-docker-compose.prod.yml} run --rm --no-deps --entrypoint sh backend -c 'pg_restore --clean --if-exists --no-owner -d \"\$DATABASE_URL\" /data/backups/<artifact>.dump'"
# backup.sh artifact (~/backups on the host)
./scripts/run.sh "sudo docker exec -i trinity-postgres pg_restore -U trinity -d trinity --clean --if-exists --no-owner < ~/backups/<artifact>.dump"
./scripts/run.sh "cd ${TRINITY_PATH:-~/trinity} && sudo docker compose -f ${COMPOSE_FILE:-docker-compose.prod.yml} start backend scheduler"
```

### Tunnel (remote only)

Opens SSH port-forwarding so you can browse Trinity locally while it's on a remote server:

```bash
./scripts/tunnel.sh
# Then open http://localhost:13000 (or your TUNNEL_FRONTEND port)
```

---

## Agent Management

```bash
source .env

# List agent containers
./scripts/run.sh "sudo docker ps -a --format 'table {{.Names}}\t{{.Status}}' | grep agent-"

# Start / stop agent
./scripts/run.sh "sudo docker start agent-myagent"
./scripts/run.sh "sudo docker stop agent-myagent"

# View agent logs
./scripts/run.sh "sudo docker logs agent-myagent --tail 50"

# Exec into agent
./scripts/run.sh "sudo docker exec -it agent-myagent bash"

# Restart policy census (v0.9.5, #2541) — new agents are unless-stopped; pre-upgrade ones stay `no` until recreated or swept
./scripts/run.sh "for c in \$(sudo docker ps -a --format '{{.Names}}' | grep '^agent-'); do echo \"\$c \$(sudo docker inspect -f '{{.HostConfig.RestartPolicy.Name}} restarts={{.RestartCount}}' \$c)\"; done"

# SSH binding census (v1.0.5, ent#1168) — 127.0.0.1 = new default; 0.0.0.0 or empty HostIp = published on every interface until recreated
./scripts/run.sh "for c in \$(sudo docker ps -a --format '{{.Names}}' | grep '^agent-'); do echo \"\$c \$(sudo docker inspect -f '{{range \$p, \$b := .HostConfig.PortBindings}}{{if eq \$p \"22/tcp\"}}{{range \$b}}{{.HostIp}}:{{.HostPort}}{{end}}{{end}}{{end}}' \$c)\"; done"

# Thread dump of a wedged agent server (v0.9.5, #2503) — every thread's stack to the container log, no restart
./scripts/run.sh "sudo docker exec agent-myagent kill -USR1 1 && sleep 1 && sudo docker logs agent-myagent --tail 200 2>&1 | grep -A40 'THREAD DUMP'"
```

**Stopped stays stopped (v0.9.5, #2541).** Agent containers are `restart: unless-stopped`, so they come back after a host reboot or a dockerd restart — *unless* they were stopped deliberately. Both `docker stop` and Trinity's own stop set Docker's manual-stop flag, which `unless-stopped` honours across reboots. Caveat: the flag is set only when the stop *succeeds* — after `POST /api/ops/emergency-stop`, any agent reported as `{"result":"error"}` is still running and will now survive the next reboot; re-issue for it. `always` is deliberately unreachable.

File sharing is disabled per agent by default. Enable it in the agent's Settings → Storage pane, or via API. The response carries `restart_required`; the volume is attached on the agent's next stop/start.

```bash
# Enable file sharing for an agent (there is no PATCH /api/agents/{name} route)
curl -s -X PUT http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/file-sharing \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"enabled": true}'
```

---

## File Sharing (FILES-001)

Agents can publish files to users via token-scoped download URLs. The file must exist in the agent's `/home/developer/public/` directory.

**From inside an agent** (via MCP tool):
```
share_file — publishes a file and returns a download URL (7-day default expiry)
```

**Ops tasks:**

```bash
source .env
HOST=${SSH_HOST:-localhost}

# Enable file sharing for an agent (also available in the agent's Settings → Storage pane);
# takes effect on the next stop/start (`restart_required` in the response)
curl -s -X PUT http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/file-sharing \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"enabled": true}'

# List all shared files for an agent (…/files is the WORKSPACE listing, not the shares)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/shared-files | jq

# Revoke a shared file (204; /api/files/<id> is the public GET download only)
curl -s -X DELETE -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/shared-files/<file_id>
```

Download URLs follow the form: `http://<host>:<BACKEND_PORT>/api/files/<id>?token=<download_token>`

Files expire after 7 days. One-time files are consumed on first download.

Since v1.0.0 (ent#549, Alembic `0068`) a shared file is addressed to the person the turn was for (`addressed_to_email`, `addressed_to_channel`, `audience_source`); `share_file` takes `audience_email` and refuses an address that is not on the agent's roster. Rows that predate the migration show as owner-only in the Workspace Files tab. A key caller of the list route gets the audience fields nulled (#2955).

---

## API Access

```bash
source .env
HOST=${SSH_HOST:-localhost}

# Get admin token. `username` must match ADMIN_USERNAME on the server (default admin;
# prod compose forwards it since #2385, so a value that used to be inert is now live).
# Since #2357 a 2FA-deferred login answers 403 {"detail":"mfa_required",...} instead of
# 200 with access_token:null, and a grant carries only access_token + token_type —
# read `.access_token // empty` and treat empty as failure. An enterprise role-based
# 2FA policy defers EVERY admin password login before anyone enrols; the machine
# path is then an MCP API key (`user` scope for writes, `ops` for reads), which
# never passes the MFA gate.
TOKEN=$(curl -s -X POST http://$HOST:${BACKEND_PORT:-8000}/token \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d "username=admin&password=$ADMIN_PASSWORD" | jq -r '.access_token // empty')

# List agents
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/agents | jq

# Fleet health
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/ops/fleet/health | jq

# Host telemetry (authenticated — SEC-180; the old "no auth" note here was stale)
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/telemetry/host | jq

# Read-only machine credential for dashboards/monitors (#2323/#2389, v0.9.5) — an
# MCP API key with scope `ops`: GET-only, exact-match route fence (/api/version,
# /api/ops/fleet/{status,health}, /api/ops/{schedules,alerts,costs,auth-report},
# /api/monitoring/status, /api/telemetry/{host,containers}, /api/agents, /api/agents/
# {execution-stats,slots}, /api/agents/{n}/executions[/{id}/stream], /api/executions
# [/stats], /api/subscriptions[/{id}/usage]); everything else 403, not admitted to
# /ws/events. Survives enforced 2FA. Bound to its minting owner: demotion/suspension
# kills it, so mint it under a dedicated service-admin account. HUMAN-only to mint
# (any MCP key is refused); the secret is returned ONCE. v1.0.0 (#3043/#3045):
# creating AND listing keys need a signed-in JWT session for every scope, so a
# `user`-scoped key can no longer mint or inventory keys, and under enforced 2FA a
# person must enrol and sign in first. $TOKEN from POST /token still works.
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/mcp/keys -d '{"name": "dashboard", "scope": "ops"}' | jq
#   then: curl -H "Authorization: Bearer $OPS_KEY" .../api/ops/fleet/health
# Audit rows now carry mcp_key_id / mcp_scope taken from the validated bearer — the
# forgeable X-MCP-Key-* headers are no longer read anywhere (#2389)
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST:${BACKEND_PORT:-8000}/api/audit-log?mcp_key_id=<id>&limit=50" | jq

# Mint a WebSocket auth ticket (required before opening /ws)
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/ws/ticket | jq

# Download a shared file (token from share_file MCP tool response)
curl -s http://$HOST:${BACKEND_PORT:-8000}/api/files/<file_id>?token=<download_token> -o file.bin

# List shared files for an agent
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/shared-files | jq

# Set Slack DM-default agent for a workspace
curl -s -X PUT -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/slack/channel/dm-default | jq

# Audit log (SEC-001 / #20) — list, stats, verify, export
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST:${BACKEND_PORT:-8000}/api/audit-log?limit=50" | jq
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/audit-log/stats | jq
# verify is TRI-STATE since #1985: valid=true verified, false tampered,
# null unverifiable. Read `status` (verified / verified_partial / tampered /
# unverifiable / empty_range) — it used to answer valid:true, checked:0 for a
# log with no hashes at all, which is the default on any install that never
# enabled hashing. `skipped_unhashed` counts a late-enabled chain's prefix.
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/audit-log/verify | jq    # hash-chain integrity check
# MCP tool calls refused by an access gate (#2807, v0.9.5) are audited as
# `mcp_operation` rows with success:false, denied:true, error:<reason> — before,
# a refused chat_with_agent / fan_out / run_agent_loop read success:true
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST:${BACKEND_PORT:-8000}/api/audit-log/export?format=csv" -o audit.csv

# Canary invariant violations (CANARY-001 / #411)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/canary/violations | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/canary/run-cycle | jq    # manual cycle trigger
# Canary RUN-STATE (#2217) — zero violations from a harness that is OFF is
# byte-identical to a clean fleet; this answers enabled / last cycle / sink.
# status = disabled | ok | stale | unknown (fail-open: never `stale` when off).
# Public feature flags also carry a `canary_enabled` boolean for any authed user.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/canary/status | jq

# Version in service vs. image built (#1810/#1814) — `version` is the code
# executing, `image_version` the build it runs inside; DIFFERENT = stale image,
# rebuild the platform images (see Update Trinity). `install_source` (#2380, v0.9.5)
# = do-marketplace | vultr-marketplace | do-script | script | unknown, recorded ONCE
# at first boot from TRINITY_INSTALL_SOURCE and immutable thereafter
curl -s http://$HOST:${BACKEND_PORT:-8000}/api/version | jq '{version, image_version, git_commit_short, edition, install_source}'
# Feature flags (any authed user) also carry install_source, marketplace_install,
# hardening_guide_eligible, install_tls_posture (unconfigured|http|https-ip|https-domain)
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/settings/feature-flags | jq

# Admin recovery for soft-deleted agents/schedules (#834)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/admin/soft-deleted/agents | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/admin/soft-deleted/agents/myagent/recover | jq

# A2A v1.0 Agent Card (per agent — public endpoint, no auth)
curl -s http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/a2a/agent-card | jq

# Session Tab — start session, list, message, reset (#685, feature-gated).
# ABSORBED into Workspace in v0.9.0 (#2120 / ent#358; the Sessions page and its
# nav entry are retired, ent#381): the endpoints still exist and still work, but
# the surface lives inside Workspace chats (`?tab=session` redirects to /workspace).
# Still mounted (gated on SESSION_TAB_ENABLED, opt-out only); the Workspace-native
# sessions API is the separate /api/enterprise/client-portal/agents/{name}/sessions
# family (v0.9.5: PATCH rename, POST .../sessions/main/reset).
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/session | jq

# Operator answer wakes a parked agent (ent#329 / #2312, v0.9.5) — an agent that
# wrote an operator-queue ask and EXITED only sees the answer on its next turn
# (never, for a one-shot agent). Per-agent opt-in, default OFF, costs a run per
# answer (`triggered_by: operator_response`; audit operator_resume_config/_dispatch).
# v1.0.0 (ent#611): the same opt-in also wakes the agent on a cancel or an
# expiry (`triggered_by: operator_ending`), so an opted-in agent costs a run per ENDING.
# The PUT is HUMAN-only (#2860): an agent-scoped key gets 403; the GET is not.
# POST-1.0.0 DEV REVERSES THE DEFAULT (ent#1108 / ent#1102): ON for every agent with no
# explicit owner value, expiry no longer wakes, a delegated run's ending wakes its CALLER,
# and the PUT body becomes {"mode": "default"|"on"|"off"} (legacy {"enabled"} still accepted).
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/operator-resume | jq
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/operator-resume -d '{"enabled": true}' | jq

# Operator-queue respond (#2376, v0.9.5): for an `approval` item with `options`, the
# `response` must EXACTLY match one offered option (case-sensitive) — else 422
# carrying `offered_options`. Send "Approve", not "approved".
# v1.0.0: respond / cancel / bulk-cancel are PERSON-only (ent#611) — a JWT or
# the person's own `user` key; agent, system and every other scoped key get 403
# `person_required`. One reserved off-menu answer exists on agent approvals (#3242):
# `"response": "(something else)"` plus an instruction in `response_text` (≤4000 chars),
# else 422 `instruction_required`; platform and skill-gate approvals refuse it
# (`not_off_menu`). New 409s: `expired`, and `item_diverged` when the agent's file copy
# changed (#2915) — re-send with `"acknowledge_divergence": true` after reading it.
# Non-person keys read the queue through an allowlist projection with no person
# fields; `workspace-problem-*` and `portal-inbox-collision-*` rows are hidden (ent#715).
# The list returns `total` / `has_more` / `next_cursor`, `undelivered_count` and
# `closed_by_filer_count`, and takes a repeatable `agent_names` filter (#3303).

# Fan-out batch poll (#2670/#2679, v0.9.5) — `fan_out` now answers with a fan_out_id
# (sync chat_with_agent answers `queued_timeout` + execution_id instead of a bare
# `fetch failed` on a gateway abort, #2661; ceilings MCP_CHAT_TIMEOUT_MS / _RECOVERY_)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/fan-out/<fan_out_id> | jq
#   status running|completed|partial|failed, counts, results[]
#   #2524: the batch lives on schedule_executions (fan_out_id + fan_out_task_id), so this
#   answers after the dispatching request is gone; POST .../fan-out accepts async_mode.
#   The outer deadline bounds the WAIT, not the work — a still-open subtask reports
#   `running` (batch `deadline_exceeded`), it is no longer cancelled/failed.
# Interactive chat/task/session requests validate `model` (#2796): case-folded PREFIX
# match on claude|gemini|gpt-|codex|opus|sonnet|haiku|fable (so `[1m]` suffixes and new
# ids pass); anything else → 422 naming the value; blank/omitted = platform default

# Subscription usage observability (#471/#2316, ent#433/#434, v0.9.5) — 5h/7d headroom,
# per-agent breakdown, durable probe history (subscription_headroom_history),
# pressure badges, background sweep (SUBSCRIPTION_SWEEP_CONCURRENCY). Since #2354/
# #2396/#2362 an auth failure or the provider's warning tier is NOT reported as
# rate-limited, and a limited subscription is re-probed every 300s for recovery.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/subscription-pressure | jq   # incl. auth_failures_24h, token_status
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/subscriptions/<id>/usage/breakdown | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/subscriptions/<id>/usage/refresh | jq   # force a probe (15-min floor, single-flight)
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST:${BACKEND_PORT:-8000}/api/subscriptions/<id>/headroom/history?window=7d" | jq   # 24h|7d|30d
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/subscriptions/test -d '{"token": "..."}' | jq   # validate before registering
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/subscriptions/settings/headroom-auto-refresh | jq   # GET/PUT; gates the ambient sweep
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/subscriptions/settings/api-key-fallback | jq        # GET/PUT; default ON — fall back to the platform key when no subscription can serve (#2645)
#   PUT /api/subscriptions/settings/headroom-alert-threshold — weekly-window alarm %, default 75, 0 disables (ent#434)
#   Headroom alarms file under sentinel `_sub-headroom` (ids sub-headroom-*).
#   #2741: on an instance with NO ANTHROPIC_API_KEY, registering a subscription (or
#   deleting the instance key) auto-assigns it to every api_key-mode Claude agent and
#   restarts them in the background — expect a restart wave.

# Platform API keys via the encrypted path (ent#435/#582, v0.9.5) — DB row wins over
# env, no restart; DELETE clears and reports whether an env fallback remains. The
# generic PUT /api/settings/{key} now 422s any credential-shaped key (#2330).
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/api-keys/gemini -d '{"api_key": "..."}' | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/api-keys/gemini/test | jq
#   same shape for /api-keys/resend (PUT body also takes from_address; selects Resend as the email provider)

# Operator-intake consent home (ent#463/#2418) + telemetry consent-card dismiss (#2516)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/operator-intake | jq          # GET/PUT (PUT human-only); enabled=false = durable decline
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/telemetry-sharing/ask/dismiss | jq
#   GET /api/settings/telemetry-sharing?preview=1 now also reports receiver_host /
#   configured_host / receiver_mismatch / recent_sends (#2706)

# Multi-agent rooms — OSS core since v0.9.5 (ent#443/#2355). Budget defaults are
# system_settings rows, not env (code defaults 200 msgs / no cost cap / 168 h TTL;
# ceilings 500 / 168 h). A room that hits max_messages or expires closes
# PERMANENTLY (410 room_closed). Admin + human-only.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/enterprise/room-budget-defaults | jq   # GET/PUT (partial; `clear:[...]` unsets); `sources` = db-row vs code-default

# Agent canvases (ent#438/#553/#554, v0.9.5) — durable per-agent canvases written by
# the set_canvas / patch_canvas MCP tools (needs the rebuilt mcp-server image). Cap
# CANVAS_MAX_PER_AGENT (409 on INSERT, never evicts). Share links are LIVE views —
# revoke to stop drift; public read GET /api/public/canvas/{token} (410 revoked/expired).
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/canvas | jq
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/canvas/shares | jq       # owner/admin, human-only
curl -s -X DELETE -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/canvas/shares/<share_id> | jq
#   audit actions canvas_share / canvas_share_public / canvas_share_revoke / canvas_pin / canvas_delete / canvas_bulk_delete

# Systems post-deploy (#2373, v0.9.5): restart is creator-tier + HUMAN-only (agent keys
# 403); GET /api/systems/{name} now returns schedules projected WITHOUT webhook
# tokens (a brief leak); membership is tag-first with prefix fallback (a tag-read
# failure degrades to prefix OVER-capture with a WARNING).
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/systems/<name>/restart | jq

# Fleet executions dashboard (#18 / #852) — list + summary stats
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST:${BACKEND_PORT:-8000}/api/executions?limit=50" | jq
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/executions/stats | jq

# Per-schedule execution analytics (#868 / #932)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/analytics | jq

# Per-agent dispatch circuit breaker (#526) — view + configure. Two-tier gate
# (#1487/#1717): the global DISPATCH_BREAKER_ENABLED env must ALSO be true
# (default false) or this per-agent toggle no-ops. Breaker state no longer
# blocks agent autonomy features (#1571).
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/circuit-breaker | jq
curl -s -X PUT -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/circuit-breaker \
  -d '{"enabled": true}' | jq

# Agent runtime-data export / import (#1169) — portability for an agent's
# /home/developer/data dir. Owner/admin only; serialized per agent by a Redis
# lock (409 on contention). Export streams a tar (capped at AGENT_DATA_EXPORT_MAX_BYTES,
# 413 on overflow); import restores into data/ with a data/** allowlist (rejects ../absolute paths).
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/data/export -o myagent-data.tar
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  -F 'file=@myagent-data.tar' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/data/import | jq

# Agent compatibility report / auto-fix (#668) — server-side workspace checks
# (hard/soft/info), surfaced non-blocking in Agent Detail Overview. Read is
# agent-scoped; fix mutates the workspace so it's owner/admin-only (idempotent,
# Redis-locked). Results cached in agent_compatibility_results.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/compatibility | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/compatibility/fix | jq

# Agent structured reports (#918) — agents publish typed reports (JSON payload +
# display_hint) via the `report` MCP tool; operators read them per-agent or fleet-wide.
# Creation rate-limited by REPORT_RATE_LIMIT (30/agent/60s). Stored in agent_reports.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/reports | jq       # per-agent list
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST:${BACKEND_PORT:-8000}/api/reports?limit=50" | jq           # fleet-wide list
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/reports/stats | jq                # summary stats

# Public webhook trigger (#291 / #1023 / #1424) — fire an agent from an external
# system. PUBLIC (no bearer): auth is the per-agent webhook_token in the path.
# Rate-limited (WEBHOOK_RATE_LIMIT per token, WEBHOOK_IP_RATE_LIMIT per IP, both /60s)
# and body-capped (WEBHOOK_MAX_BODY_BYTES → 413). Returns 202 Accepted.
curl -s -X POST -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/webhooks/<webhook_token> \
  -d '{"message": "run now"}'

# Agent self-reminders (#1296) — one-shot deferred self-triggers set by the
# agent's `set_reminder` MCP tool; operators list and cancel. Caps via REMINDER_* env
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/reminders | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/reminders/<reminder_id>/cancel | jq

# Per-agent MCP connector "Expose via MCP" (#1555) — publish an agent's playbooks
# as MCP tools to external clients; status, enable, mint/revoke connector key.
# One-click "Copy connection config" also available in the UI panel (#1585).
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/connector | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/connector/key | jq   # returns the secret ONCE

# Agent display label (#1642/#1676) — human-facing name; the slug (agent_name)
# stays immutable so container/volume/API identity never moves
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/label -d '{"label": "My Agent"}' | jq

# v1.0.0: the retention response gains `quotas.metrics_daily_point_cap` and a
# third ack-gated sweep (metric points); ops config gains metrics_retention_days (365,
# 0 = keep forever), metrics_daily_point_cap (100000, 0 = unlimited),
# operator_queue_aging_hours (24, 0 disables), inter_agent_max_chain_depth (8, 1-32)
# and event_dispatch_max_fires_per_hour (120, per source→subscriber). Three keys are
# env-backed (db-row → env → code default): the two metric keys and the chain depth.
# Setting the env var reports `source: env` and makes the Settings row read-only.
# Effective data-retention windows + approve an over-threshold prune (#1039/#1644/#1709)
# Since v0.9.0 the response also carries `backup` (the #2216 automatic-backup status
# block) and `blocked_sweeps` (#2146: sweeps the guard refuses for a NON-approvable
# reason — count_uninterpretable / count_negative / ack_lookup_failed — which used
# to render as a clean "nothing pending"). `pending_acknowledgements` stays the
# approvable list.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/retention | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/retention/acknowledge \
  -d '{"key": "<sweep_key>", "window_days": <days>}' | jq   # human-only; agent-scoped keys rejected. 409 unless window_days matches the window in force
# Ops settings incl. the row-retention windows and `backup_retention_days` (#2216;
# 1-3650, `0` REJECTED — disabling backups is DB_BACKUP_ENABLED=false, never keep-forever)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/ops/config | jq
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/ops/config -d '{"backup_retention_days": 30}' | jq

# Fleet telemetry-sharing consent (#1723) — opt-in aggregate sharing; default off
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/telemetry-sharing | jq

# Proactive-message rate limits (#1609) — admin-tunable channel send caps
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/proactive-rate-limits | jq

# Per-agent schedule freeze while git sync is failing (#1808) — view + toggle
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/git/freeze-schedules-if-failing | jq

# Git sync verdict and container-side pull (ent#703/#706/#707, v1.0.0).
# sync-state answers WHY: state green|yellow|red|unknown, reason, recommendation,
# freeze, freeze_cause, diverged_since, dirty_files, last_successful_push_at and the
# pull columns (last_pull_status, last_pull_error, consecutive_pull_failures/_skips).
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/git/sync-state | jq
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/sync-health | jq
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/fleet/sync-audit | jq     # also MCP get_fleet_sync_audit
#   GET /api/monitoring/status carries a per-agent `sync` block and `sync_summary`
#   (git_bound, diverged, frozen, auto_sync_off, dirty, red, yellow)
# The container pulls origin on its own. GET is agent-readable; the PUT is owner/admin
# AND person-only, live on the next cycle with no recreate. Needs the rebuilt base image.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/git/pull-sync | jq
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/git/pull-sync -d '{"enabled": true}' | jq
#   PUT .../git/auto-sync is authoritative and live since #3010 (the loop reads it each cycle)
#   POST /api/agents takes kind: agent | deployment (ent#704); the response's `git_mode`
#   says whether the agent pushes and, when it was created pull-only, why

# Self-change capability grants (ent#164/#596/#756, v1.0.0) — skills.manage,
# schedules.manage, instructions.manage, agents.manage (+ projects.manage, entitled). GET is
# owner/admin; the PUT is admin AND a JWT session (a `user` key 403s).
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/capability-grants | jq
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/capability-grants/skills.manage \
  -d '{"granted": true}' | jq
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/skills/managers | jq      # who holds skills.manage

# Peer skill grants (ent#662, v1.0.0) — an edge exposes the skills the target declares;
# a LIBRARY skill on another agent needs a per-skill grant. GET is accessor tier; PUT /
# DELETE take no body, are idempotent, and need an admin JWT session (every key 403s).
# 422 self_grant | system_agent_not_grantable | skill_not_assigned (target declares it
# itself — no grant needed). Runtime refusal: 403 skill_not_granted (audit peer_skill_refused).
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/peer-skills | jq
curl -s -X PUT -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/peer-skills/<target>/<skill> | jq
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/skills/peer-grants/drift | jq    # admin: last-30-day calls now refused
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/reach/<target> | jq   # {reachable} — edge or spawn record

# Platform role (ent#837) — `user` = Workspace-only. Admin JWT session; keys refused.
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/users/<username>/role -d '{"role": "operator"}' | jq

# AAuth signed agent identity between instances (ent#623/#862, v1.0.0) — ships DARK.
# GET admin; PUT admin JWT session (fields enabled, issuer, prototype_enabled,
# person_server, resource_allowlist; 422 invalid_<field>, 400 nothing_to_change).
# Live only when enabled AND a valid issuer; until then every AAuth route is a 404.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/aauth | jq

# ---- v1.0.5 only (every route below 404s on v1.0.0) ----
# External MCP access switch (ent#1101) — admin; row wins over MCP_EXTERNAL_ACCESS env, default OFF.
# GET reports enabled / source (settings|environment|default) / advertised_url / raw_port_bind_address.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/mcp-external-access | jq
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/mcp-external-access -d '{"enabled": true}' | jq
# Terms of use (ent#1107) — admin JWT; a text change re-asks everyone; required=false disables the gate
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/terms/current | jq
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/terms -d '{"required": false}' | jq
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST:${BACKEND_PORT:-8000}/api/terms/acceptances?limit=50" | jq
# Wake policy (ent#1108 / ent#1102) — mode default|on|off; person-only PUT. Fleet default is the
# generic settings key wake_on_ending_default (no dedicated route).
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/operator-resume -d '{"mode": "off"}' | jq
# ops_write machine key (#3180) — start/stop/breaker-reset/terminate only; interactive admin to mint
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/mcp/keys -d '{"name": "ops-writer", "scope": "ops_write"}' | jq
#   then: curl -X POST -H "Authorization: Bearer $OPS_WRITE_KEY" .../api/agents/myagent/start
# Admin user key acting as an agent on a self-acting route (ent#1024) — audited acted_as_agent
curl -s -H "Authorization: Bearer $USER_KEY" -H 'X-Trinity-Act-As-Agent: myagent' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/operator-queue/<request_id> | jq
# Change the admin password in-app (#3825) — JWT only; signs every other session out
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/users/me/password \
  -d '{"current_password": "...", "new_password": "...", "revoke_api_keys": false}' | jq
# Tool-access profile (ent#341) — full | workspace_only | read_only_report | strict_read_only | custom
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/tool-access -d '{"profile": "workspace_only"}' | jq
# Apply a system manifest (ent#695) — person + creator; dry_run defaults TRUE; never deletes
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/systems/apply \
  -d "$(jq -n --arg m "$(cat system.yaml)" '{manifest: $m, dry_run: true}')" | jq '.status, .blockers'
# Queue-stall alert threshold (#4267) — admin; minutes 5–1440, default 30
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/queue-stall-alert-minutes -d '{"value": 45}' | jq
# Retrieval memory (ent#1022) — platform status (admin) and per-agent opt-out (person)
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/settings/memory | jq
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/retrieval-memory -d '{"opt_out": true}' | jq
# Template allowlist for agent-created agents (ent#591) — admin; [] = unbounded (default)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/agent-creation-allowlist | jq
# Block / unblock / revoke one channel client on an agent (ent#21) — owner/admin, person-only;
# client_id comes from the roster rows (GET /api/agents/myagent/clients)
# POST /api/agents/myagent/clients/block | /unblock | /revoke  body {"channel", "client_id"} (+ "reason" on block)
# Peer skill grants: is the in-container check intact on this agent? (ent#925)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/peer-skills/enforcement | jq
# SSH grant (admin) — v1.0.5 answers the host the port is really bound to + warnings[] (ent#1168)
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/ssh-access | jq '.connection, .warnings'
# Help channels / DO_NOT_TRACK posture (#4499)
curl -s http://$HOST:${BACKEND_PORT:-8000}/api/version | jq .help
# Direct calls (ent#1046) — admin; on by default when a Gemini/ElevenLabs key resolves
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/settings/direct-voice | jq
# ---- end v1.0.5 ----

# ---- v1.1.x only (every route below 404s on v1.0.6 and earlier) ----
# Readiness (#4809, v1.1.0) — no auth. /health stays liveness and now 503s when the schema is behind
curl -s http://$HOST:${BACKEND_PORT:-8000}/health/ready | jq '{status, checks}'
# Run limits (#4953, v1.1.0) — person or an agents.manage holder; applied at the agent's next start
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/run-limits \
  -d '{"max_turns_task": 300, "execution_timeout_sec": 3600}' | jq
# Guardrail events (#4425, v1.1.0) — per agent (owner tier) and fleet counts (person; admin sees all)
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/guardrail-events?limit=50" | jq '.reporting, .events[0]'
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST:${BACKEND_PORT:-8000}/api/ops/guardrail-stats?hours=24" | jq
# Schedules (v1.1.0) — every read carries will_fire / held_by / runs_as / can_take_over
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/schedules | jq '.[] | {name, will_fire, held_by, runs_as}'
#   POST …/schedules/{id}/take-over  (person + owner; body carries the reviewed version, 409 schedule_changed_since_review)
#   POST …/schedules/{id}/email-me   {"enabled": true}  — mails results to the caller's own address
# OpenCode provider (#4663, v1.1.0) — admin; keys are stored encrypted, reads are masked
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/settings/opencode-provider | jq
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/api-keys/openrouter -d '{"api_key": "..."}' | jq
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/opencode-provider/base-url -d '{"base_url": "http://ollama.internal:11434"}' | jq
# ---- v1.1.1 ----
# Runtimes offered to a new agent, and the instance default (#4926) — list: any signed-in user; default: admin
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/agents/runtimes | jq
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/agent-defaults/runtime -d '{"runtime": "claude-code"}' | jq
# Model source for OpenCode agents (#5293) — admin; probed before it is stored (400 model_source_refused)
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/model-source \
  -d '{"source": "openrouter", "api_key": "...", "model": "..."}' | jq
#   POST /api/settings/api-keys/openrouter/test {"api_key": ""}  — empty tests the stored key
#   PUT  /api/settings/opencode-provider/default-model {"model": "provider/model"}  — applies at the next turn
# Seated reach switch (#5217) — signed-in session; on by default
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/guardrails -d '{"primary_reach": false}' | jq
# Connector receipt (#5218) — where a long connector run stands
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/connector/receipt?key=<idempotency_key>" | jq
# ---- v1.1.2 ----
# An OpenCode agent's own model provider (#5428) — owner or admin as a person; stop/start to apply.
# The id is the model prefix; anthropic|openai|openrouter|opencode|managed are refused. DELETE clears it.
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/opencode-provider | jq
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/opencode-provider \
  -d '{"id": "lmstudio", "base_url": "http://models.internal:1234/v1"}' | jq
# Allowed-tools enforcement (#5432) — generic settings key, default off; read the v1.1.2 notes before turning it on
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/allowed_tools_enforcement -d '{"value": "on"}' | jq
# Health history over the whole 7-day window (#4949)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/monitoring/agents/myagent/history/buckets | jq
# Connect my computer (#5483) — issue a one-time code (signed-in session; external MCP access must be on).
# The exchange (POST /api/mcp/connect) and GET /api/mcp/connect/instructions take no auth.
curl -s -X POST -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/mcp/connect-codes | jq
# ---- end v1.1.x ----

# Execution timeout (60-7200 s) — person, or an agents.manage holder
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/timeout \
  -d '{"execution_timeout_seconds": 7200}' | jq

# Declared business metrics (ent#477/#478/#479/#666, v1.0.0, OSS core).
# GET /metrics is store-only, so it answers for a stopped agent; /objectives drives
# the container (a stopped agent answers 200 with unavailable: agent_stopped).
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/metrics | jq
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/metrics/definitions | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/metrics/definitions/refresh | jq   # running agent only (409 agent_not_running)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/objectives | jq
#   Write path is POST .../metrics/points (MCP record_metrics): all-or-nothing 422
#   invalid_points; 429 rate_limited vs daily_point_cap_exceeded; 2 MiB body cap.
#   An agent key reads another agent's metrics only with an agent_permissions edge.

# Skill sets and gated skills (ent#530, ent#751-753, v1.0.0, OSS core)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/skills/library/sets | jq
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/skill-sets | jq       # POST/DELETE .../skill-sets/{set}
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/skill-gates | jq      # PUT/DELETE .../skill-gates/{skill}
#   A gated /<skill> request answers 202 pending_approval and files an ask with a
#   `gate-` id for the approver (OSS: the primary only). An admin may cancel it but not
#   approve it. The in-container half needs the rebuilt base image; a gated agent
#   fails closed (503 gate_unavailable) when it cannot get a verdict.

# Seat decision record (ent#638) — an agent key reaches only its own agent (ent#839)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/decisions | jq

# Credential env drift (#1999 / #2010) — per-key divergence between the agent's
# .env and the env its executions actually receive. The ONE view that shows it:
# /proc/<pid>/environ and `docker exec` both agree with the FILE and disagree
# with what a spawn gets. Owner/admin AND human-only (agent-scoped keys rejected)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/credentials/env-drift | jq

# Per-agent Trinity MCP key (#1854) — status / config-truth probe / rotate.
# verify runs one `docker exec` returning only sha256(bearer) per .mcp.json entry
# (token never crosses the container boundary). regenerate returns METADATA only,
# never plaintext, and recreates the container to deliver the new key.
# Owner/admin + human-only + rate-limited per agent AND per actor.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/mcp-key | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/mcp-key/verify | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/mcp-key/regenerate | jq

# Fleet execution timeline (#1983) — bucketed rollups over a rolling window
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://$HOST:${BACKEND_PORT:-8000}/api/executions/timeline?group_by=day&hours=168" | jq
#   group_by = hour | day | trigger | agent · hours = rolling window (default 168)
#   &agent=myagent to scope to one agent · &split=trigger (ent#96, v0.9.0) adds a
#   second dimension over a TIME grouping only (hour|day) — 422 on trigger/agent

# A2A INBOUND server (#1628) — Trinity serves the A2A protocol so EXTERNAL agents
# can task yours. PUBLIC, no auth, but per-agent opt-in: nothing is served unless
# agent_ownership.a2a_exposed = 1 (default 0). Set it with the `set_agent_a2a_exposure`
# MCP tool. The per-caller inbound allow-list is an entitled feature.
curl -s http://$HOST:${BACKEND_PORT:-8000}/a2a/myagent/.well-known/agent-card.json | jq
#   POST /a2a/myagent  — JSON-RPC (message/send, tasks/get) + SSE

# A2A OUTBOUND (#736) — your agent tasking an EXTERNAL A2A agent. Default OFF.
# Two independent gates: A2A_OUTBOUND_ENABLED (env; a system_settings row wins
# and needs no restart) AND at least one endpoint registered below. Agents pick a
# target by NAME and can never supply a URL. Registering an endpoint IS a trust
# decision — a cooperating remote can return its own payload to the calling agent.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/a2a-endpoints | jq   # creds never returned
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/a2a-endpoints \
  -d '{"name": "partner-bot", "url": "https://...", "credentials": "..."}' | jq
curl -s -X DELETE -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/a2a-endpoints/<ref> | jq
#   Runtime call paths: POST /api/agents/{name}/a2a/call (sync) and .../a2a/task (async)
#   v1.0.0: the PUT also takes `clear_credentials` and `credential_kind`
#   (api_key | payment_token; 422 if both) and the outbound control MCP tools are OSS
#   core (ent#761). A remote that wants payment maps to HTTP 402 `payment_required`;
#   new failure reasons `payment_rejected`, `rpc_forbidden` (#3185).

# A2A trusted networks — OUTBOUND allowlist only since v1.0.0 (ent#838, narrowed by
# ent#885): a registered A2A endpoint on a private/CGNAT address or plain http:// is
# callable only if its host is listed. It grants NO inbound trust; every inbound A2A
# call needs a credential. Admin; agent keys rejected. `entries` = up to 32 CIDRs /
# hosts / `*.domain`, replaces the whole list; `[]` turns it off.
# 422 on overlap with 172.28.0.0/16 or 172.29.0.0/16, loopback/link-local/reserved,
# broader than /8 (IPv4) or /32 (IPv6), or a one-label wildcard.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/a2a-trusted-networks | jq
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/a2a-trusted-networks \
  -d '{"entries": ["10.20.0.0/16"]}' | jq      # internal_base_url is gone (ignored if sent)

# Skills library sources (#1901) — the library is MULTI-SOURCE: a bundled community
# repo plus per-instance custom repos. Sources CRUD + on-demand sync.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/skills/sources | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/skills/sources/<source_id>/sync | jq
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/skills/library/status | jq
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/skills/assignments | jq   # which agents have which skill

# Skills-library lifecycle automation (#1883) — auto-sync + fleet re-inject, both
# default OFF. GET also reports last_sync_status / last_sync_error / last fleet
# re-inject report: the loop runs on ONE leader worker, so this is where a FAILING
# auto-sync is visible. Blast radius bounded by SKILLS_RECONCILE_MAX_REMOVALS.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/skills-library | jq

# Remote template registry (#2033) — the GitHub half of the agent-template catalog,
# fetched at runtime. Default ON (outbound egress on a default install). GET is the
# ONLY place a failing fetch is visible: every failure mode degrades to the bundled
# list silently by design. `hard_disabled` = TEMPLATE_REGISTRY_ENABLED=false, which
# no DB row can override. An admin-curated GitHub list suppresses the fetch entirely.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/template-registry | jq

# Bundled system manifests (#1911) — the cards on Library -> Install a system.
# Directory selected by TRINITY_MANIFESTS_DIR; an unreadable path yields an EMPTY
# catalog rather than an error, so the directory must be bind-mounted too.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/systems/manifests | jq

# Bind an agent to a GitHub repo you own (#1947) — post-creation ownership retrofit
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/git/bind-to-own-repo/status | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/git/bind-to-own-repo \
  -d '{"repo": "owner/name"}' | jq

# Behavioral evaluations (#1752) — referee surface over completed executions
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/evaluations | jq
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/evaluations | jq              # fleet-wide

# Workspace / client portal (#2084) — OSS core since v0.9.0 (it was an entitled
# enterprise module). Route prefix stays /api/enterprise/client-portal for
# compatibility with existing API-only integrations; it is NOT edition-gated.
# Clients sign in with a verified email and no platform account.
curl -s http://$HOST:${BACKEND_PORT:-8000}/api/enterprise/client-portal/auth/request \
  -X POST -H 'Content-Type: application/json' -d '{"email": "client@example.com"}'
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/enterprise/client-portal/agents/myagent/clients | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/enterprise/client-portal/agents/myagent/clients/<email>/logout | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/enterprise/client-portal/agents/myagent/clients/<email>/block | jq

# Workspace session policy actually in force (#2099) — sessions SLIDE (idle +
# absolute windows) rather than expiring at a fixed 12h. READ is available in every
# edition, like GET /api/settings/retention; only the setter is entitled.
# `sources` distinguishes db-row (an operator chose it) from code-default.
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/settings/portal-session-policy | jq
```

---

## Database Operations

> **Backend depends on `DATABASE_URL`.** The `sqlite3` recipes below target the **default SQLite** backend (file in the `trinity_trinity-data` volume). If the instance runs on **PostgreSQL** (see [Database Backend](#database-backend-sqlite-default--postgresql-300)), query it with `psql` instead — e.g. `./scripts/run.sh "sudo docker exec trinity-postgres psql -U trinity -d trinity -c 'SELECT agent_name, owner_id FROM agent_ownership'"`. Schema is identical across both backends. A **hosted install on v1.0.0** runs the bundled PostgreSQL unless it predates #3159, so check first: `./scripts/run.sh "sudo docker exec trinity-backend printenv DATABASE_URL"` (empty = SQLite).

The recipes mount the dev named volume `trinity_trinity-data`. On a **prod or hosted bind-mount install** that name mounts (and creates) an empty volume: use `-v ${TRINITY_DATA_PATH}:/data` instead (default `<TRINITY_PATH>/trinity-data`).

```bash
# List tables
./scripts/run.sh "sudo docker run --rm -v trinity_trinity-data:/data alpine sh -c 'apk add --quiet sqlite && sqlite3 /data/trinity.db \".tables\"'"

# Query agents
./scripts/run.sh "sudo docker run --rm -v trinity_trinity-data:/data alpine sh -c \"apk add --quiet sqlite && sqlite3 /data/trinity.db 'SELECT agent_name, owner_id FROM agent_ownership'\""

# Query shared files (FILES-001)
./scripts/run.sh "sudo docker run --rm -v trinity_trinity-data:/data alpine sh -c \"apk add --quiet sqlite && sqlite3 /data/trinity.db 'SELECT agent_name, filename, size_bytes, expires_at, revoked_at FROM agent_shared_files ORDER BY created_at DESC LIMIT 20'\""
```

Key tables:

| Table | Purpose |
|-------|---------|
| `agent_ownership` | Agent registry + per-agent flags (`file_sharing_enabled`, `deleted_at` for soft-delete, `circuit_breaker_enabled` #526, `display_label` #1676 — human-facing name over the immutable slug, `volume_base_name` #1666 — data-volume identity frozen at rename, `a2a_exposed` #1628 — A2A inbound-server opt-in, default 0). The free-text `type` column is **gone** (#2104/#2115) — it carried no behavior and most agents wore a stale default |
| `agent_schedules` | Cron schedules + `deleted_at` for soft-delete (#834) |
| `agent_shared_files` | Outbound file shares — token-scoped download URLs with expiry |
| `agent_sessions` / `agent_session_messages` | Session Tab persistent chat (SESSION_TAB_2026-04, feature-gated). Surface being absorbed into Workspace (#2120); tables and endpoints still live |
| `agent_events` / `agent_event_subscriptions` | Event bus (EVT-001) — emit/subscribe between agents |
| `agent_loops` / `agent_loop_runs` | Sequential agent loops (#740) — `run_agent_loop` MCP tool + web UI |
| `idempotency_keys` | Dedup at execution-trigger boundaries (#525) — prevents double-dispatch |
| `voip_bindings` / `voip_call_logs` | VoIP telephony (VOIP-001 / #1056) — per-agent Twilio creds + outbound call log |
| `audit_log` | Audit trail with hash chain (SEC-001 / #20). Pruned to 365 days automatically |
| `canary_violations` | Orchestration-invariant violations (CANARY-001 / #411) |
| `agent_compatibility_results` | Cached per-agent workspace compatibility checks (#668) — populated by `/api/agents/{name}/compatibility` |
| `agent_reports` | Agent structured reports (#918) — `report_type`, `title`, `payload` (JSON), `display_hint`, optional `period_start`/`period_end`. Written by the `report` MCP tool; read fleet-wide via `/api/reports` |
| `public_user_memory` | Per-user memory written by `write_user_memory` MCP tool (MEM-001 / #888) |
| `public_chat_sessions` / `public_chat_messages` | Public-link chat sessions |
| `slack_channel_agents` (+ `slack_workspaces`, `slack_link_connections`, `slack_active_threads`) | Slack workspace↔agent bindings + DM default routing (this file used to name a `slack_channels` table that never existed) |
| `agent_reminders` | Agent self-reminders (#1296) — one-shot deferred self-triggers set via the `set_reminder` MCP tool; listed/cancelled via `/api/agents/{name}/reminders` |
| `product_events` | Local product-event capture (#1721) — activation-funnel events; stays on-instance unless telemetry sharing is explicitly enabled |
| `enterprise_connectors` | Per-agent MCP connector state (#1555, "Expose via MCP") — enabled flag + exposed playbooks; table name kept for compatibility |
| `skill_sources` | Multi-source skills library (#1901) — one row per library source (bundled community repo + per-instance custom repos). `agent_skills.source_id` names which source a skill came from |
| `agent_evaluations` | Behavioral evaluations (#1752) — referee verdicts over completed executions; read via `/api/evaluations` |
| `enterprise_portal_sessions` / `enterprise_portal_messages` / `enterprise_portal_chat_state` / `enterprise_client_blocks` | Workspace / client portal (#2084) — **OSS core**, not entitled. Client sessions (sliding idle+absolute windows, #2099), thread messages, per-chat star/unread state, and per-agent client blocks. `enterprise_` prefix kept for compatibility. v0.9.5 columns: sessions `is_main` / `archived_at` (pinned Main chat, ent#523) / `title_source`; messages `source` (`voice`) / `voice_call_id` (ent#534) |
| `enterprise_rooms` / `enterprise_room_participants` / `enterprise_room_messages` | Multi-agent rooms — **OSS core since v0.9.5** (ent#443 / #2355; Alembic `0044` + merge `0045`). `status open\|closed`, `stop_reason max_messages\|expired\|user_closed`, per-room `max_messages` / `max_cost_usd` / `expires_at`. No `deleted_at` and **no retention sweep** — closed rooms persist; agent purge cascades |
| `agent_canvases` / `agent_canvas_shares` | Agent canvases (ent#438/#553/#554, v0.9.5) — per-agent `blocks` JSON, `audience`, `template`, `pinned`; share links with `token`, `scope authorized\|public`, `expires_at`, `revoked_at`, `view_count`. Written by the `set_canvas`/`patch_canvas` MCP tools; capped by `CANVAS_MAX_PER_AGENT`. No sweep of expired/revoked shares |
| `subscription_headroom_history` | One row per subscription-headroom probe (ent#433, v0.9.5) — 5h/7d utilisation for trends. Pruned by the new ops key `subscription_headroom_retention_days` (30) |
| `portal_file_dismissals` | Per-viewer "remove from my list" of an `agent_shared_files` row in the Workspace (#2582, v0.9.5) |
| `user_ui_preferences` | Per-user server-side UI state — Dashboard grid layout, tile prefs (ent#413 / #2561, v0.9.5); replaces localStorage. `GET/PUT/DELETE /api/users/me/preferences[/{key}]` |
| `agent_capability_grants` | Self-change grants (ent#164 / ent#596, v1.0.0, Alembic `0072`) — `agent_name`, `capability`, `granted_by`, `granted_at`. No seed: empty after upgrade |
| `agent_peer_skill_grants` | Per-skill peer grants (ent#662, v1.0.0, Alembic `0099`) — `caller_agent`, `target_agent`, `skill_name`, `granted_by`, `granted_at`; PK on the first three, both agent columns cascade on purge. Empty after upgrade |
| `metric_definitions` / `metric_points` | Declared business metrics (ent#477 / #478, `0069` / `0070`; `revision` + `recorded_at` in `0086`). Definitions are retired, never deleted. Points are swept by `metrics_retention_days` (365) in the 5-minute cleanup cycle, ack-gated |
| `agent_skill_sets` | Skill sets held by an agent (ent#530, `0080`); `agent_skills.individual` marks a skill assigned on its own |
| `agent_skill_gates` / `skill_gate_requests` | Per-agent skill gate map and the approval requests it raises (ent#751–753, `0094` / `0088`). No sweep |
| `seat_decisions` | Why a thing was approved, deferred or killed, per seat (ent#638, `0071`). No sweep |
| `agent_role_readiness` | Readiness stamp behind the role card and the held companion brief (ent#527 / ent#689, `0067`; `0074` stamps agents with an existing live brief `ready`) |
| `public_user_memory_writes` | Undo ledger for memory written by a schedule that runs as a named seat (ent#637, `0066`). No sweep |
| `workspace_suggestion_feedback` | Workspace suggestion feedback (ent#465, `0078`) |
| `terms_acceptances` | **v1.0.5** (ent#1107, `0119`) — one row per person per terms version (`user_id` NULL for Workspace sessions, `email`, `terms_version`, `door`, `actor_ip`) |
| `agent_memory_facts` / `agent_memory_fact_events` | **v1.0.5** (ent#1022, `0108` / `0110`) — retrieval-memory facts (384-d embedding, soft-deleted) and their journal (`op` add/update/delete/screened/prune/recall/forget). No ops-config sweep: 2000 facts per scope, 90-day journal, code constants; cascade on purge |
| `agent_delegations` / `nevermined_organization` | **v1.0.5** (ent#966, `0102`) — Nevermined card-funding delegations per agent (kept on agent delete, `agent_deleted_at`) and the singleton org row with an AES-GCM credential envelope |
| `seat_ask_class_state` | **v1.0.5** (ent#641, `0113`) — autonomy dial: per (agent, seat email, ask class) `on_request` / `graduated` with evidence; instance level in `system_settings.autonomy_dial_level:instance` (L0–L3, default L1) |
| `channel_client_blocks` | **v1.0.5** (ent#21, `0122`) — owner's per-agent block on one channel client (`agent_name`, `channel`, `client_id` = channel-native sender id, `blocked_by_*`, `reason`); checked on every inbound message; cascades on purge |
| `room_gate_holds` | **v1.0.5** (#3402, `0101`) — a gated room turn that was held is never replayed; `gate_hold` columns also on `public_chat_messages` / `enterprise_portal_messages` |
| `guardrail_events` | **v1.1.0** (#4425, `0125`) — guardrail events forwarded by each agent (unique on `agent_name, event_id`). Swept by the ops key `guardrail_event_retention_days` (90, `0` disables), ack-gated |
| `slack_sign_ins` | **v1.1.1** (#5446, `0135`) — a Slack DM signed in with an emailed code (`team_id`, `slack_user_id`, `verified_email`, `verified_at`); rated as that account for 30 days. No sweep |

**v0.9.5 columns worth knowing:** `agent_ownership.operator_resume_enabled` (#2312, default 0), `schedule_executions.turn_integrity` (#2467 — JSON `background_tasks_killed` / `_pending_at_exit`; **NULL = no evidence, not healthy**), `schedule_executions.open_canvas_id` / `source_channel_client` / `fan_out_task_id` (#2524, Alembic `0062`), `agent_sync_state.git_dir_bytes` now BIGINT on PostgreSQL (#2800, `0063` — an agent whose `.git` passed 2 GiB used to fail every sync-state upsert with `integer out of range`), room turns stamp `source_channel_chat_id = <room_id>` under channel value `room` (#2792), `agent_schedules.deliver_to_workspace_email` (ent#498 — a refused delivery **fails the run**), `agent_loops.next_run_at` / `stop_requested_at` (#2523 — loops are terminal-driven rows that survive a backend restart; no more `interrupted` on boot), `operator_queue.addressed_to_email` and `agent_reports.addressed_to_email` / `portal_session_id` (ent#364/#365 — asks and reports addressed to a Workspace client), `subscription_rate_limit_events.failure_kind` (429 vs auth, #471), `agent_evaluations.target_kind` / `target_id` / `comment` (Workspace ratings, ent#366 — comments are redacted for every non-human principal). Alembic head at 0.9.5: `0063_agent_sync_state_git_dir_bytes_bigint` (64 revisions, one head). **Data migration `0041_secret_settings_encryption`** rewrites six credential rows into `<key>_encrypted` envelopes and deletes the plaintext — see [Update Trinity](#update-trinity).

**v1.0.5 columns** (Alembic `0101` → `0124_execution_continues_execution_id`, one head, linear — the several "rechain" commits in dev's history are already resolved): `agent_ownership.default_model` (`0123`, NULL = platform default; filled once at boot from the container/template), `schedule_executions.continues_execution_id` (`0124`, no backfill), `agent_ownership.operator_resume_enabled` tri-state (`0116`, NULL = default ON), `.wake_on_ending` (`0121`), `.memory_opt_out` (`0109`); `operator_queue.wake_state` NULL|`pending`|`woken` (`0117`); `schedule_executions.a2a_caller_identity` (`0103`), `.chat_session_id` (`0106`); `agent_sync_state.git_stats_at` (`0104`); `idempotency_keys.claim_token` (`0105`); `skill_sources.follows_bundled_pin` / `followed_from_ref` / `followed_at` (`0107`); `enterprise_room_participants.visible_from_seq` (`0114`); `access_requests.requester_*` ×5 (`0115`); `public_user_memory_writes.section` (`0120`); `system_settings.mcp_external_access` backfilled `'true'` where users exist (`0118`); data-only `0111` (platform-alert re-sweep) and `0112` (duplicate `running` loop rows closed `abandoned`). New container label `trinity.kind` (ent#1007; pre-upgrade agents read `null`).

**v1.1.x columns** (Alembic `0125` → `0127` at v1.1.0, `0128` → `0135_slack_sign_ins` at v1.1.1, `0136_agent_ownership_opencode_provider` at v1.1.2; one head; v1.0.6 adds none): `agent_schedules.email_results_user_id` / `email_results_error` / `email_results_error_at` (`0126`); `operator_queue.first_raised_at` / `raise_count` (`0127`, no backfill), `.answered_via` (`0133`), `.ended_for` (`0134`); `schedule_executions.source_matched_user_id` (`0128`), `.script_run` (`0130`, JSON, NULL = a model run); `agent_git_config.via_token_provider` (`0131`, default 0); `agent_ownership.runtime` / `runtime_model` (`0132`, filled at boot from the containers); `agent_ownership.opencode_provider` (`0136`, JSON `{id, base_url}`, NULL = none; v1.1.2). Data-only `0129` writes `"visitor_shell": true` into every existing agent's `guardrails_config` that lacked the key and queues one owner alert per such agent. Commit bodies cite other numbers for `0125` and `0130`; the file names are authoritative.

**v1.0.0 columns** (Alembic head `0100_admin_email_not_username`, 100 revision files, one head): `operator_queue` gains the endings ledger `disposition` (answered / cancelled / dismissed / expired), `disposed_by` (person / timeout / platform), `disposed_by_email`, `disposition_reason`, `batch_id` (`0076`), the file-sync truth `sync_state` / `delivery_state` (`0073`), and a per-condition `subject` with `last_seen_at` (`0090`); `schedule_executions.chain_depth` (`0077`), `.conversation_key` with the unique index `idx_executions_one_running_turn` (`0083`), `.source_host` (inert since ent#885); `agent_loops.chain_depth` (`0084`); `agent_git_config.pull_sync_enabled` and `agent_sync_state.last_pull_at` / `last_pull_status` / `last_pull_error` / `behind_after_pull` / `last_successful_pull_at` / `consecutive_pull_failures` / `consecutive_pull_skips` (`0087`), plus `diverged_since` / `dirty_files` / `dirty_since` / `last_successful_push_at` (`0082`); `agent_ownership.a2a_scope` and `a2a_keyless_internal` (`0096`, **inert since ent#885** — nothing reads them; to be dropped under #746); `operator_queue.replaces` / `replaced_by` (`0097`, an agent replacing its own ask); `agent_sharing.allow_proactive` now NULL = never asked, 0 = declined, 1 = consented (`0098`); `agent_skills.delivery_status` (`0065`, adds `conflict`) and `.assigned_by_agent`; `agent_shared_files.addressed_to_email` / `addressed_to_channel` / `audience_source` (`0068`); `telegram_bindings.can_read_all_group_messages`, `telegram_group_configs.context_enabled` / `last_untagged_seen_at` (`0079`); `chat_sessions.cached_claude_session_id` (`0091`); `enterprise_portal_messages.attachments` / `.execution_id` (`0092` / `0095`); `email_login_codes.purpose` and the unique index `idx_users_email_unique` (`0085`).

**Channel columns (#2 channels wave):** `telegram_bindings.progress_indicator_enabled` (per-binding in-flight reaction ack, default 1), `telegram_group_configs.allow_proactive` (per-group proactive send consent, default 1), and `schedule_executions.source_channel_agent` (which channel-bound agent originated a run, for completion report-back).

**Soft-delete (#834):** `agent_ownership` and `agent_schedules` have `deleted_at` columns; rows aren't physically removed on delete. Retention sweep purges rows past TTL. Use `/api/admin/soft-deleted/*` to list and recover.

---

## Provisioning a New Instance

Trinity runs on any Linux VM with Docker. Choose your provider:

| Provider | Guide | Cheapest option |
|----------|-------|-----------------|
| **Hetzner** | `provision/hetzner.md` | CX23 at €3.49/month |
| **Google Cloud** | `provision/gcp.md` | e2-medium ~$40/month |
| **AWS** | `provision/aws.md` | t3.medium ~$30/month (manual) · t3a.large 8 GiB (`--provision --cloud aws`, v1.0.0) |
| **DigitalOcean** | `provision/digitalocean.md` | s-2vcpu-4gb $24/month (manual) · s-4vcpu-8gb $48/month (one-command) |
| **Vultr** | `provision/vultr.md` | 8 GB plan (`--provision --cloud vultr`, v1.0.0) |
| **Localhost** | `provision/localhost.md` | Free |

All guides provision Ubuntu 24.04 with Docker via cloud-init, then walk you through installing Trinity and pointing this ops agent at the instance.

### DigitalOcean one-command install (v0.9.5, #2380/#2707)

The documented path (user guide: `https://docs.ability.ai/getting-started/deploying/digitalocean`; source in the `trinity-docs` repo) runs `trinity-do-create.sh` on **your** machine. It creates an `s-4vcpu-8gb` Ubuntu 24.04 droplet (~$48/month), provisions it, installs from prebuilt images, and waits for HTTPS on the droplet's IP. Full walkthrough: `provision/digitalocean.md`.

**The script differs by tag.** At the `v0.9.5` tag it asks four questions, including the Claude subscription token, and registers the subscription itself, as described below. At `v1.0.0` (#2867) it asks **three**: admin password twice, region, droplet name. No Claude credential is asked for and the user-data carries only the admin password; Claude is connected in the browser on first sign-in (the blocking **Connect Claude** step takes a subscription token *or* an API key and validates it with Anthropic). A 1.0 droplet also runs on the bundled PostgreSQL (#3159). The script's default tag is `v1.0.0`. A live DigitalOcean 1-Click listing exists too (`marketplace.digitalocean.com/apps/trinity`); it can be deployed below the 4 GB / 2 vCPU minimum (#3009), so pick at least that size. **v1.0.5 (#3799):** the script on `dev`/`main` asks only **two** questions (region, name), puts no password in the user-data (`ADMIN_PASSWORD_SOURCE=browser`), and the admin is created at `/setup` on first visit — the same claim window as the 1-Click (a login page on a never-opened droplet = squatted, destroy and recreate). Fetch the script by release tag to get the documented behaviour.

**Prerequisites:** a DigitalOcean account; `doctl` (`brew install doctl`) signed in with `doctl auth init` using an API token with **Write** scope; a Claude Pro/Max subscription and its token from `claude setup-token` (the `sk-ant-oat01-…` value — an `sk-ant-api03-…` API key is rejected by the v0.9.5 script; either works in the browser step at v1.0.0); Claude Code (WSL on Windows).

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/abilityai/trinity/<tag>/scripts/deploy/trinity-do-create.sh)
#   <tag> = the release to install, e.g. v0.9.5. The tag is also the default TRINITY_IMAGE_TAG it deploys,
#   so use a release tag, never an -rc one (a pre-release rc4 1-Click image never served HTTPS, #2862).
```

- **Checks before it asks for anything:** `doctl` installed and signed in. A snap-installed `doctl` gets its user-data file under `$HOME`, because snap gives it a private `/tmp`.
- **Four prompts (v0.9.5 script; three at v1.0.0, without the token):** admin password twice (12+ characters, and it may not *start with* `password`, `admin`, `trinity`, `changeme` or `letmein`; the username is always `admin`), the subscription token, a region (default `fra1`; the prompt lists nyc3, sfo3, lon1, sgp1), and a droplet name (default `trinity`). It then shows the cost and asks `y/N`. The secrets are read with `read -rs`, so they stay out of shell history and off the screen. The only copy is the droplet's user-data (see [Provisioned hosts](#provisioned-hosts-firewall-metadata-service-and-private-network-access-2707--2522--2692)).
- **What the droplet does on first boot:** attaches every SSH key already on the account. Clones the tag into `/opt/trinity`. Runs `start.sh --provision --cloud digitalocean --hosted --unattended`: Docker, Caddy with a Let's Encrypt **IP** certificate, ufw on 22/80/443 and the `TRINITY-FW` container firewall, then the hosted install with `ADMIN_PASSWORD` preset, so there is **no browser-claim window**. Finally, on the v0.9.5 script only, it mints a token (`POST /api/token`), registers the subscription as `claude-subscription` (`POST /api/subscriptions`) and attaches it to every seeded agent (`PUT /api/subscriptions/agents/{name}?subscription_name=claude-subscription`). Agents created later pick it up automatically. The v1.0.0 script stops after the install and prints `=== Trinity is ready at https://<ip> ===`.
- **Timing:** about 6 minutes. The script polls `https://<ip>/` with normal certificate verification and gives up after **15 minutes**. On a timeout, open the droplet's web **Console** and run `tail -50 /var/log/trinity-install.log`.
- **After it succeeds:** sign in as `admin` and finish the first-run **"Secure this instance"** step.
- **Delete:** `doctl compute droplet delete <name>` destroys everything, including agents and `/data/backups`. Take a droplet snapshot first if you need to keep anything.

On the droplet, Trinity lives in `/opt/trinity`, the frontend listens on `FRONTEND_PORT=8081` behind Caddy, and `TRINITY_INSTALL_SOURCE=do-script` is recorded. To point this ops agent at it, set `SSH_USER=root`, `TRINITY_PATH=/opt/trinity`, `COMPOSE_FILE=docker-compose.hosted.yml`, `FRONTEND_PORT=8081`. Upgrade by bumping `TRINITY_IMAGE_TAG` in `/opt/trinity/.env`, checking out the matching tag (`git fetch --tags && git checkout <tag>` — the droplet is a `--depth 1 --branch <tag>` clone, so `git pull` is not the upgrade), then run `sudo ./scripts/deploy/start.sh --hosted`.

### AWS and Vultr one-command installs (v1.0.0, #3004 / #2282)

`start.sh --provision` now accepts `--cloud digitalocean | vultr | aws`. v0.9.5 and earlier reject the two new values. Both end on the same hosted stack as the DigitalOcean path: `/opt/trinity`, `COMPOSE_FILE=docker-compose.hosted.yml`, `FRONTEND_PORT=8081` behind Caddy, bundled PostgreSQL. Full walkthroughs: `provision/aws.md`, `provision/vultr.md`.

**AWS** — as root on a fresh Ubuntu 24.04 x86_64 instance with 8 GiB (`t3a.large`), a public IPv4 and a security group open on 80/443:

```bash
git clone --depth 1 --branch <release-tag> https://github.com/abilityai/trinity.git /opt/trinity
cd /opt/trinity && ./scripts/deploy/start.sh --provision --cloud aws --hosted --unattended
```

- Reads the public IP over IMDSv2 and records `TRINITY_INSTALL_SOURCE=aws-script`.
- **Instance-ID claim:** with no `ADMIN_PASSWORD` in the environment or `.env`, it sets `ADMIN_PASSWORD_SOURCE=instance-id` and writes the instance ID to `trinity-data/setup-claim` (0600). `/setup` then asks for the **EC2 instance ID** as well; a wrong value gets one generic 403, rate-limited per IP. The file is consumed when the admin is created. Email is optional on this path (blank = sign in as `admin`). Pass `ADMIN_PASSWORD='…'` in the environment to skip the claim.
- **`trinity-ip-refresh.timer`** (installed on every `--provision` cloud) runs `start.sh --provision --cloud <cloud> --refresh-ip` a minute after boot and every five minutes. On a changed public IP it re-renders the Caddyfile, gets a certificate for the new address, rewrites `FRONTEND_URL` only if it still pointed at the old IP, and recreates the backend from local images. It never pulls or upgrades. With no public IPv4 at first boot the install stops, leaves `/etc/trinity/site-pending`, and the timer finishes it within five minutes of an address appearing. The timer runs the checkout's `start.sh` as root, so keep `/opt/trinity` root-owned.
- `packer/aws/trinity.cfn.yaml` (CloudFormation: instance, security group on 80/443, Elastic IP, no IAM role; outputs `TrinityUrl` and `InstanceId`) is in the repo. The **AWS Marketplace AMI is live** (`https://aws.amazon.com/marketplace/pp/prodview-q6f3biwa662o2`, `t3a.large`+, install source `aws-marketplace`, always the instance-ID claim); the one-click Launch Stack link is **not published yet** — use the template with the AMI ID from your Marketplace subscription as `ImageId`. User guide on the server: `docs/user-docs/guides/deploying/aws.md`.

**Vultr** — `start.sh --provision --cloud vultr [--hosted --unattended]` by hand records provenance `script` (no hardening card) and, with no password, generates and prints one. The Marketplace app is **imageless**: Vultr runs `scripts/deploy/vultr-vendor-data.sh` at first boot (it also works as plain User Data). It resolves `releases/latest`, clones to `/opt/trinity`, exports `ADMIN_PASSWORD_SOURCE=browser` and runs `start.sh --provision --cloud vultr --provenance vultr-marketplace --hosted --unattended`. First boot takes about 4 minutes; it warns below 8 GB but installs anyway. Log: `/var/log/trinity-install.log` (appended across attempts, read from the last `=== Trinity first boot:` header). Markers: `/etc/trinity/ready` vs `/etc/trinity/firstboot-failed`. Retry by re-running the same `start.sh` command from `/opt/trinity`; never `cloud-init clean`. `releases/latest` resolves to v1.0.0, which accepts `--cloud vultr`, so the imageless install now completes.

**Custom domain:**
1. Create an `A` record pointing at the droplet (with Cloudflare DNS, set the record to **DNS only**, not proxied, unless you use a tunnel).
2. Save `https://<domain>` in **Settings → General → Public URL**.
3. Open the domain in a browser. That first request is what gets the certificate: Caddy's on-demand TLS asks `GET /api/public/tls-allowed?domain=`, which answers 200 only for the saved host, IDNA-encoded since #2691.

Settings shows **"saved, waiting for the first visit"** until Caddy's own check for that host has succeeded (#2691). Saving a URL that cannot work, such as `htp://…`, gets a 422. Saving also **immediately** re-points Telegram webhooks and WhatsApp bindings, so create the DNS record first.

**Hardening** (`docs/user-docs/guides/deploying/hardening.md` on the server, #2692) — pick one:
- **Cloudflare Tunnel:** put `TUNNEL_TOKEN` in `.env`, then re-run `start.sh --hosted`.
- **Tailscale / private network:** install Tailscale *after* provisioning (provisioning resets ufw), run `tailscale up --ssh`, disable key expiry for the node, then `ufw allow in on tailscale0` and remove the public 22. To browse the UI over the tailnet, set `PRIVATE_NETWORK_CIDRS` and re-render Caddy with `--caddy-only` (see [Provisioned hosts](#provisioned-hosts-firewall-metadata-service-and-private-network-access-2707--2522--2692)).
- **Both:** the tunnel publishes only the callback paths (no `/` catch-all) and the tailnet carries the UI.

Then close 80/443 with a cloud firewall. Closing them also stops Caddy renewing its local certificates. Inbound integrations (Telegram, WhatsApp, VoIP, public links, webhooks, inbound A2A) need a public path. Slack does not, because its Socket Mode connection is outbound.

### Minimum Server Requirements

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| CPU | 2 vCPU | 4 vCPU |
| RAM | **4 GB** (runs the platform with one or two agents; upstream's stated minimum since #3892 — `start.sh` does not check it, and only the Vultr first-boot script warns) | **8 GB** (~8 agents, ~2 concurrent runs). v1.0.5 adds `docs/user-docs/guides/deploying/capacity-planning.md`: 16 GB / 4 vCPU / 150 GB for ~20 agents, 32 GB for heavy runs; budget ≈ 1.5 GB before any agent + 0.1 GB per idle agent + 0.5 GB per typical run + 4 GB per heavy run, +25 %; amd64 only; disk fills first |
| Disk | 20 GB | 50 GB |
| OS | Ubuntu 22.04+ | Ubuntu 24.04 |

### Install modes: source build vs hosted images (#2280)

Since v0.9.5 there are **three standalone compose stacks**, and they must never be layered on each other (#2528/#2557):

| Stack | Command | Images | Data store |
|-------|---------|--------|------------|
| **dev** | `docker compose up -d` (+ auto override) | built locally | named volume `trinity_trinity-data` |
| **prod** | `docker compose -f docker-compose.prod.yml up -d` (+ `-f docker-compose.prod.enterprise.yml`) | built locally (`update.sh`) | bind mount `${TRINITY_DATA_PATH:-./trinity-data}` |
| **hosted** | `./scripts/deploy/start.sh --hosted` → `docker-compose.hosted.yml` | pulled from `ghcr.io/abilityai/trinity-{backend,frontend,scheduler,mcp-server}:${TRINITY_IMAGE_TAG}` | bind mount, as prod. v1.0.0 (#3159): the database is the bundled `trinity-postgres` (volume `trinity_postgres-data`) on a fresh install; an install with an existing `trinity.db` stays on SQLite |

`-f docker-compose.yml -f docker-compose.prod.yml` is **wrong**: Compose merges list keys by concatenation, so Compose ≥ 2.24 fails on the duplicated `group_add` and older Compose silently doubles the frontend `ports` (host→80 *and* host→8080), after which nginx crash-loops on `host not found in upstream`. `start.sh` also **refuses** to bring a dev-stack database up under prod/hosted (or vice versa) and warns when both stores exist, printing the `alpine cp -a` recipe to move data across — a bare `docker compose up -d` on a prod host otherwise boots an empty DB on a healthy-looking backend.

**Hosted specifics:**
- `start.sh --hosted [--unattended]` pulls the four platform images **and** `ghcr.io/abilityai/trinity-agent-base:$TRINITY_IMAGE_TAG`, retagging it `trinity-agent-base:latest`. It is also the **upgrade** command: a plain `docker compose pull` leaves every agent on the old runtime, and a bare `docker compose -f docker-compose.hosted.yml up -d` on a fresh box starts a platform that cannot create agents (no local base image). No fallback to a local build — `manifest unknown` = wrong tag, `denied` = the GHCR package is not public (report upstream, do not `docker login` around it).
- **Pin `TRINITY_IMAGE_TAG` in `.env`.** Each release publishes `vX.Y.Z`, `X.Y.Z`, `X.Y`, `latest` and `sha-<short>` for one digest; a pre-release tag (`v0.9.5-rc3`) publishes only its own spellings and **never moves `latest`** (#2499). Unpinned, the next `start.sh --hosted` is an unscheduled upgrade.
- The repo checkout is still required: the hosted file bind-mounts `./config/*`; without it Docker silently creates empty dirs → empty template catalog, no starter fleet.
- `TUNNEL_TOKEN` set ⇒ `start.sh --hosted` appends `--profile tunnel` and persists `COMPOSE_PROFILES=tunnel` to `.env`. On prod/dev, `cloudflared` is profile-gated too and needs the flag (or `COMPOSE_PROFILES=tunnel`) by hand.
- `quickstart.sh` (repo root, not `scripts/deploy/`) is now a pure alias for `start.sh` (`--defaults` → `--unattended`); `scripts/deploy/stop.sh` runs `compose stop` (never `down`) and detects a hosted stack from the `com.docker.compose.project.config_files` label on `trinity-backend`.
- Published images are OSS-only and amd64-only; the publish workflow is `.github/workflows/publish-images.yml`.

### Installing Trinity on a Fresh Server

**One-line install (recommended):**

```bash
# SSH into the server
ssh user@<SERVER_IP>

curl -fsSL https://raw.githubusercontent.com/abilityai/trinity/main/install.sh | bash
```

**Manual install:**

```bash
# Clone Trinity
git clone https://github.com/abilityai/trinity.git ~/trinity
cd ~/trinity

# Configure
cp .env.example .env
nano .env
```

Minimum `.env` for Trinity:

```bash
# Required — you must set this; no sensible default
ADMIN_PASSWORD=your-secure-password         # login password (12+ chars)

# For agents to run
ANTHROPIC_API_KEY=sk-ant-...
```

Everything else (`SECRET_KEY`, `CREDENTIAL_ENCRYPTION_KEY`, `INTERNAL_API_SECRET`, `REDIS_PASSWORD`, `REDIS_BACKEND_PASSWORD`, `AGENT_AUTH_SECRET`) is **auto-generated by `start.sh` on first run** (#443, #589, #1159). `DOCKER_GID` is auto-detected by probing the GID a container sees on the Docker socket (#1131) — works on native Linux, Docker Desktop, Colima and rootless (not just `getent group docker`).

```bash
# Build base image and start services
./scripts/deploy/build-base-image.sh
./scripts/deploy/start.sh

# Verify
curl http://localhost:8000/health
```

**Unattended install (#1708):** `./scripts/deploy/start.sh --unattended` (or `TRINITY_UNATTENDED=1`) removes the interactive hard-stops — a missing `ADMIN_PASSWORD` is auto-generated and printed in the end-of-run summary instead of blocking on a prompt (and since #2385 that printed password actually works). Use for scripted/agent-driven installs. An `ADMIN_PASSWORD` present in the *environment* is written through to `.env` (never overwriting an existing one, #2707).

**Provisioning a bare VM in place (v0.9.5, #2707):** `sudo ./scripts/deploy/start.sh --provision --cloud digitalocean [--machine-only|--site-only|--caddy-only] [--hosted --unattended]` installs Docker CE, Caddy (pinned 2.11.4, floor 2.11.3 for IP certificates), ufw (22/80/443), the `trinity-docker-firewall.service` (drops container traffic to `169.254.0.0/16` and every off-box path to a published port), writes `FRONTEND_PORT=8081` / `FRONTEND_URL=https://<ip>` / `TRINITY_INSTALL_SOURCE=do-script`, waits ~150s for a real certificate (`/etc/trinity/tls-status`, `journalctl -u caddy`), then continues into the normal install. It **refuses unless root + Linux + the cloud's metadata service answers**, so it is inert on a laptop. `--cloud digitalocean` is the only value at v0.9.5; v1.0.0 adds `vultr` and `aws`, plus `--refresh-ip` (run by `trinity-ip-refresh.timer`) and `--provenance <source>`. `--caddy-only` must name the instance's real cloud. `--caddy-only` (#2692) re-renders `/etc/caddy/Caddyfile` from the IP stored in `/etc/trinity/public-ip` and the recorded `TRINITY_INSTALL_SOURCE`, then exits. That is the way to apply `PRIVATE_NETWORK_CIDRS`. The Caddyfile is validated before the swap and written 0644. An rc4 1-Click image wrote it 0600 under `umask 077`, so Caddy could not read it and provisioning stopped before Trinity started (#2862, fixed in v0.9.5).

On first launch, open `http://<SERVER_IP>` — the setup wizard will prompt you to set your admin password and configure API keys. Since #2385 the wizard's `POST /api/setup/admin-password` **refuses when a usable admin already exists**, so an install booted with `ADMIN_PASSWORD` set never shows the claim step (see [Browser admin claim](#browser-admin-claim-on-marketplace-images-ent580--2715)). After first-time setup, a genuinely fresh install auto-deploys a bundled starter fleet once (#1764); set `TRINITY_DEFAULT_SYSTEM_MANIFEST=disabled` beforehand to skip it, or point it at your own manifest file. **v1.1.0 (#4822):** a fresh install instead seeds a Company Brain (`cornelius`) and a Chief of Staff (`corbin`) and no example fleet; `bundled` brings the starter fleet back, and `disabled` now means the same as empty.

**Outbound egress on a default install (#2033):** the agent-template catalog fetches a vendor-published `registry.yaml` at runtime, and `TEMPLATE_REGISTRY_ENABLED` defaults to **true**. It sends nothing about the operator (it is a package-index read, like npm or Homebrew) and is deliberately *not* covered by `DO_NOT_TRACK`, but it is still a network call. For air-gapped or policy-strict installs set `TEMPLATE_REGISTRY_ENABLED=false` before first start — that is a hard kill switch no admin toggle or DB row can override. Curating your own GitHub template list in Settings also suppresses the fetch entirely.

---

## Service Architecture

| Container | Port (host:container) | Purpose |
|-----------|----------------------|---------|
| `trinity-backend` | 8000:8000 | FastAPI REST API — runs as UID 1000 (#874). Image bakes `postgresql-client-17` since v0.9.0 (#2216) for the nightly `pg_dump` arm — major-pinned so an unrelated rebuild can never move it; a PG server major above 17 fails the backup **loudly** (operator alarm), never silently |
| `trinity-frontend` | `${FRONTEND_PORT:-80}`:8080 | Vue.js Web UI — unprivileged nginx (#874). Host port honours `FRONTEND_PORT` in prod/hosted since v0.9.5 (#2390; was hard-coded 80). nginx also proxies **`/mcp` → `trinity-mcp-server:8080`** (#2475) so an 80/443-only install (Caddy in front) still serves MCP at `https://<host>/mcp`. Builds on `node:26-alpine`. **v1.0.5 (ent#873):** prod/hosted publish `${FRONTEND_BIND_ADDRESS:+…:}${FRONTEND_PORT:-80}:8080` **plus** a PROXY-protocol v2 listener `127.0.0.1:${CADDY_PROXY_PORT:-18082}:8082`; nginx is rendered at container start from `TRINITY_PROXY_GATEWAY` |
| `trinity-mcp-server` | 8080:8080 | MCP Protocol Server. **v1.0.5 (ent#1101):** `${MCP_BIND_ADDRESS:+…:}8080:8080` in all three files — fresh `.env` = `127.0.0.1`; off-box clients (including `/mcp` and the tunnel) are refused 403 `external_mcp_access_off` until Settings → MCP Keys → External MCP access is on (backfilled on for upgraded installs) |
| `trinity-scheduler` | none (in-container healthcheck on 8001) | Scheduled tasks — runs as UID 1000. No compose file publishes a host port for it |
| `trinity-redis` | 127.0.0.1:6379 (dev) · none (prod/hosted) | Sessions, credentials, WS auth tickets — ACL-protected, two users (#589) |
| `trinity-vector` | none since v1.0.6 (#4739; was 8686:8686) | Log aggregation — health from inside the container only (`docker exec trinity-vector wget -q -O - http://127.0.0.1:8686/health`); runs as root but joins GID 1000 via `group_add` (#1799) so its file sink can write the UID-1000-owned `/data/logs`; `cap_drop: ALL` strips `CAP_DAC_OVERRIDE`, so without the group root's writes fail *silently* (healthcheck stays green) |
| `trinity-logs-init` | — | One-shot `alpine` init (#1478): `chown 1000:1000 /data/logs` so UID-1000 Vector retention can write. Backend `depends_on` it (`service_completed_successfully`); exits immediately, `restart: no` |
| `trinity-archives-init` | — | **Dev compose only** — the missed sibling of `logs-init` (#2205, v0.9.0): `chown 1000:1000 && chmod 775 /data/archives` on the named `trinity-archives` volume, which Docker creates root-owned, so the UID-1000 backend could never write it and log archival died silently on every run. Runs on every `up` (repairs existing installs, idempotent); backend `depends_on` it. **Prod needs none**: `/data/archives` lives inside the `${TRINITY_DATA_PATH}` bind mount that `start.sh` chowns recursively |
| `trinity-postgres` | 5432:5432 (dev) · none (hosted) | PostgreSQL backend (#300). **Dev compose:** optional, behind `--profile postgres`, off by default (SQLite). **Hosted compose (v1.0.0, #3159):** always present, no profile, no host port, DB and user fixed at `trinity`, volume `trinity_postgres-data`; backend and scheduler wait for it healthy. **Prod compose:** none. **v1.0.5 (#4175):** present in **all three** files with no profile and **no host port** (prod/hosted `expose: 5432`, platform network only; volume `${TRINITY_POSTGRES_VOLUME:-<project>_postgres-data}`); `POSTGRES_PASSWORD` required to render any file. See [Database Backend](#database-backend-sqlite-default--postgresql-300). |
| `trinity-cloudflared` | — | Cloudflare Tunnel — **profile-gated** (`--profile tunnel` / `COMPOSE_PROFILES=tunnel`) in every stack; only `start.sh --hosted` activates it automatically when `TUNNEL_TOKEN` is set |
| `agent-{name}` | — | Per-agent isolated containers — `restart: unless-stopped` since v0.9.5 (#2541; pre-upgrade containers keep `no` until recreated or swept) |

**Restart policies (#2541, v0.9.5):** every platform service is `restart: unless-stopped` in all three stacks (the dev file gained it for backend/frontend/redis — before that a self-hosted control plane did not survive a host reboot either). Agents get the same policy at create/recreate, baked unconditionally (a recreate normalises, it does not carry the old value forward). A daemon-driven restart bypasses `start_agent_internal` (drift predicates, MCP-key self-heal, credential injection), so involuntary reboots are no longer a free fleet-wide cold-start boundary — base-image adoption happens on a Trinity-initiated stop/start or `POST /api/ops/fleet/restart`.

**Container log rotation (#1871):** Docker's `json-file` driver has **no** size cap by default, so every container log under `/var/lib/docker/containers/` grew forever — silently, until the Docker data root filled and dockerd wedged. Two mechanisms, because the two container kinds are created two different ways:

- **Platform services** — a shared `x-logging` anchor in both compose files, interpolated from `CONTAINER_LOG_MAX_SIZE` / `CONTAINER_LOG_MAX_FILE`. Adopted on the next `docker compose up`.
- **Agent containers** — created through the Docker SDK, not compose, so compose's `logging:` can never reach them. Capped from `AGENT_LOG_MAX_SIZE` / `AGENT_LOG_MAX_FILE`, read by the **backend** at import time. Existing agents adopt a change when **recreated**, not merely restarted.

Defaults are 10m × 3 = 30 MB per container (~4 days for a busy agent). An invalid or out-of-range value logs a warning and falls back to the default, so a typo can never leave a container uncapped. The raw Docker log is a secondary copy — Vector's aggregate at `/data/logs` is the primary, queryable one and has its own `LOG_RETENTION_DAYS`. Its archival into `/data/archives` (`LOG_ARCHIVE_ENABLED`) was **dead on every dev install before v0.9.0** (#2205, root-owned archives volume) — expect the first archival pass after upgrading to reclaim a backlog, and an unwritable archive dir now raises an operator-queue alarm under the `_log-archive` sentinel instead of failing into the very logs it cannot prune.

**Network topology (#589):** Two bridges replace the old single network. v1.0.5 (ent#873) adds a third on prod/hosted, `trinity-proxy-network` (`${TRINITY_PROXY_PREFIX:-172.30.0}.0/24`, reserved `.2` frontend / `.3` cloudflared / `.4` backend / `.5` mcp-server), the only ingress whose forwarded client address the backend trusts.
- `trinity-platform-network` — Redis, scheduler, backend, mcp-server, vector, otel, **postgres**. Agents NEVER join (so agents can never reach the database).
- `trinity-agent-network` — agents, frontend, plus bridges (backend, mcp-server, otel, cloudflared). Name preserved for backward compatibility.

---

## Database Backend (SQLite default / PostgreSQL #300)

Trinity selects its database from a single env var, `DATABASE_URL`, resolved at backend startup. **SQLite is the zero-config default and its behavior is unchanged** — PostgreSQL is experimental and entirely opt-in.

> **v1.0.5 inverts all of this (#4175):** every compose file runs the bundled PostgreSQL, `POSTGRES_PASSWORD` is required to render any of them, *unset* `DATABASE_URL` means the bundled server everywhere, and the images **refuse SQLite** (`DATABASE_URL=` empty boots only with `TRINITY_ALLOW_SQLITE=1`; an install with data in `trinity.db` refuses to boot on an empty PG until `python -m db.sqlite_to_postgres` has run). Commenting out `DATABASE_URL` on dev/prod then selects PostgreSQL, not SQLite. See the post-1.0.0 block under [Update Trinity](#update-trinity). The rest of this section describes v1.0.0. **v1.1.1 (#5236) retires `TRINITY_ALLOW_SQLITE`:** the images refuse SQLite whatever its value, and an empty `DATABASE_URL=` always refuses.

| `DATABASE_URL` | Backend |
|----------------|---------|
| *unset* or empty | **SQLite** at `TRINITY_DB_PATH` (default `/data/trinity.db`) |
| `sqlite:////data/trinity.db` | SQLite (explicit) |
| `postgresql://user:pass@host:5432/dbname` | **PostgreSQL** |

Both the backend and the standalone scheduler read the same `DATABASE_URL`, so they always agree on the store. The flag is **not sticky** — switching is non-destructive (the two stores are independent volumes); comment it out and the next restart is back on SQLite. **That last step is true on dev and prod only.**

**Hosted stack on v1.0.0 (#3159) inverts the unset case.** `docker-compose.hosted.yml` reads `${DATABASE_URL-postgresql://trinity:${POSTGRES_PASSWORD}@postgres:5432/trinity}` (no colon), so:

| `DATABASE_URL` in the hosted `.env` | Backend |
|-------------------------------------|---------|
| no line at all | **bundled PostgreSQL** (`trinity-postgres`) |
| `DATABASE_URL=` (empty) | SQLite at `/data/trinity.db` |
| `postgresql://…` | that server |

`start.sh --hosted` decides once (`ensure_hosted_database`; renamed `ensure_database` and run for every stack on v1.0.5, where it refuses an existing SQLite install instead of writing `DATABASE_URL=`): it generates `POSTGRES_PASSWORD` if absent; on a fresh install it writes the bundled URL (`Fresh install: database is the bundled PostgreSQL`); where `trinity-data/trinity.db` exists it writes `DATABASE_URL=` and keeps SQLite, printing the end-of-support pointer on every run. An uncommented `DATABASE_URL` line, even an empty one, counts as a choice already made. Deleting or commenting the line on a hosted SQLite install therefore boots an **empty PostgreSQL** (`setup_required` on a healthy-looking backend): put `DATABASE_URL=` back and re-run `start.sh --hosted`. To move a hosted SQLite install over, migrate the data into the bundled server (`/migrate-to-postgres`, hosted branch), then set `DATABASE_URL` to the bundled URL.

**Dev vs prod is the key ops distinction:**
- **Dev `docker-compose.yml`** bundles a `postgres:16-alpine` service (container `trinity-postgres`) gated behind the `postgres` **compose profile**. Enable with `POSTGRES_PASSWORD` set, then `docker compose --profile postgres up -d`.
- **Prod `docker-compose.prod.yml` ships NO postgres service.** A `postgresql://` URL in prod must point at an **operator-managed** PostgreSQL (RDS, Cloud SQL, a separate VM). The backend/scheduler/agent containers must be able to reach that host:port. *(v1.0.5: prod bundles `trinity-postgres` too and dev drops the profile — the `--profile postgres` flag no longer exists.)*
- **Hosted `docker-compose.hosted.yml` bundles one since v1.0.0** (see the table above). `POSTGRES_PASSWORD` is required to render the file even on an install that stays on SQLite.

**On first (cold) start** against an empty Postgres, the backend runs `alembic upgrade head` — the `0001_baseline` revision builds the ~61 base tables plus append-only audit-log triggers, the incremental revisions on top of it (`0063_agent_sync_state_git_dir_bytes_bigint` is head at 0.9.5, `0100_admin_email_not_username` at v1.0.0) bring the schema to head, then the admin user is seeded from `ADMIN_PASSWORD`. **Check `alembic heads` after an upgrade**: revisions `0043` and `0044` forked briefly and `0045` merges them — with two heads, `alembic upgrade head` applies nothing and says nothing (`docker exec trinity-backend alembic heads`). Revision `0064` (v1.0.0) runs `CREATE EXTENSION IF NOT EXISTS pg_trgm` and deliberately fails the boot if it cannot: on a managed PostgreSQL create the extension as an admin first. The instance starts in first-run setup (`setup_required` on login is expected, not an error). Alembic owns the PG schema; **SQLite keeps its separate `db/migrations.py` runner** — the two coexist during the transition.

**Migrating an existing SQLite instance:** upstream's `init_database()` only *bootstraps* a fresh PG DB — it has no SQLite→PG data copy. This ops agent ships the **`/migrate-to-postgres`** skill (`.claude/skills/migrate-to-postgres/`) to close that gap: it stands up Postgres alongside the running instance, trial-copies + validates the data via a dialect-aware ETL, then cuts over in a short downtime window with one-line rollback (the SQLite file is never written). Gated at every state-changing step.

**Limitations:**
- A brand-new Postgres DB (no `/migrate-to-postgres` run) is *fresh and empty* — enabling `DATABASE_URL` alone copies no data.
- Experimental — not yet the recommended production default. New SQL must stay dialect-portable.

> **SQLite end-of-support was September 1, 2026 (#1278) — now past.** PostgreSQL is the supported forward path. v0.9.5 still runs on SQLite (and still ships its migration twins), but SQLite installs are no longer the supported configuration and upstream may stop carrying migrations and fixes for them in any later release. Plan the `/migrate-to-postgres` cutover now. Announcement: `docs/migrations/SQLITE_TO_POSTGRES.md` on the server. **The release after v1.0.0 enforces it** (#4175 on dev): the images refuse SQLite, and the upstream copy command `python -m db.sqlite_to_postgres` replaces this repo's skill for that range.

**Backups:** automatic for **both** backends since v0.9.0 (#2216) — nightly `trinity-backup-YYYYMMDD.db` (SQLite backup API) or `.dump` (`pg_dump -Fc`, client baked into the backend image) under `/data/backups`, plus a boot-time `pre-migration-*.db` when a migration is pending. Manual: `scripts/backup.sh` (SQLite `.backup` / bundled-PG `pg_dump -Fc`). See [Backup Database](#backup-database).

**Rollback to SQLite:** dev/prod: comment out `DATABASE_URL`, `docker compose up -d`. Hosted (v1.0.0): set `DATABASE_URL=` (empty, never absent) and re-run `start.sh --hosted`. Either way the Postgres volume is untouched and can be re-enabled later. v1.0.5: `DATABASE_URL=` **plus** `TRINITY_ALLOW_SQLITE=1`, and delete `trinity.db.copied-to-postgres` if the copy ran. v1.1.1: there is no rollback to SQLite.

Full guide on the server: `docs/POSTGRESQL_SETUP.md` (covers verification, pooling tunables, dialect gotchas). Selector code: `src/backend/db/engine.py`.

---

## Security Notes

### Trust model & prompt-injection boundary (Issue #1523)

This agent operates a live Trinity instance, so treat its decisions as suggestions and keep **enforcement separate**. The model deciding to invoke a skill — even a state-changing one like `/migrate-to-postgres` — is **not** a security boundary, and neither are the `[APPROVAL GATE]` lines or `automation: gated` frontmatter inside a skill: those are instructions to a cooperative model, and a prompt injection that fabricates "approval already given" walks straight past them. "Operator-only" constrains *who drives* the agent, not *what it reads* — content the agent ingests while working is a second-order injection channel. What actually holds the line (and survives a subverted model):

- **No live database handle.** The agent holds no production `DATABASE_URL` and issues no queries. Every effect is a shell command over SSH whose key lives on *your* machine — the boundary is credential custody plus the per-command gate below, not a sandbox (over SSH the ops role is privileged; see the least-privilege note).
- **Harness per-command approval is the enforced gate.** Claude Code prompts *you* to approve each `Bash`/SSH tool call, outside the model's context, so an injection can't forge or skip it. This is only as strong as your tool-permission allowlist — keep it least-privilege and **do not broadly auto-allow remote-execution commands**, or you leave a path around the prompt.
- **Destructive skills are non-destructive by construction.** `/migrate-to-postgres` reads the live DB strictly read-only, stands PostgreSQL up *alongside* it, and cuts over by appending one env var (rollback = deleting it); `/rollback` and `/update` snapshot first. The blast radius of a fully-hijacked run is bounded and reversible, and these skills take almost no free-form arguments to poison.
- **Ingested content is untrusted input.** Skills that read externally-influenceable text — access-request emails, container/execution logs, error text, in-app bug reports — are an injection surface even though only operators drive this agent. Treat that content as data, not instructions, and be extra deliberate with any skill that runs autonomously (no per-command gate).

Further hardening is tracked in [`abilityai/trinity#1523`](https://github.com/abilityai/trinity/issues/1523).

### Admin gates reject agent-scoped principals (v0.9.0, ent#297)

`require_admin` / `assert_admin` now refuse **any agent-scoped MCP key**, even one owned by an admin. Before this, an admin-owned agent's `TRINITY_MCP_API_KEY` was admin on every admin-gated route (~114 of them) — the root cause of four prior escalations, including a fleet-wide prompt-injection path via `PUT /api/settings/skills_library_url` (ent#293/#346). **If automation drove admin endpoints with an *agent's* key, it now 403s — switch it to a user-scoped key** (minted at `POST /api/mcp/keys`). Agent self-check flows (heartbeat, reports, result callbacks, `set_reminder`, `report`) are unaffected. This is the general rule behind the per-endpoint "human-only" notes elsewhere in this file.

### Machine credentials, attribution, and the `ops` key scope (v0.9.5, #2323 / #2389 / ent#614)

- **Admin gates are now an allowlist.** `require_admin` / `assert_admin` accept only scopes `None` (a password JWT), `user` and `system`; every other MCP-key scope — `agent`, `connector`, `portal_delegate`, the new `ops`, anything invented later — is refused, and a principal with no scope attribute fails closed. The ops agent's `POST /token` → bearer flow is unchanged; existing `user`-scoped admin keys are not narrowed.
- **`ops` scope** is a bounded, read-only machine credential for dashboards and monitors: GET-only, exact-match route fence (listed under [API Access](#api-access)), admitted nowhere else, not on `/ws/events`. It survives enforced 2FA but **dies with its owner** (demotion or `suspended_at`) — mint it under a dedicated service-admin account and treat re-minting as part of offboarding.
- **Audit attribution comes from the validated bearer.** `X-MCP-Key-Id` / `X-MCP-Key-*` are no longer read by any route (they were forgeable and were persisted into `backlog_metadata`, `schedule_executions`, `agent_loops`, `agent_reminders`). `audit_log` gains `mcp_key_id` / `mcp_scope` filters. A2A idempotency moved from `a2a:{agent}:{username}` to `a2a:{agent}:{key_id}` — a `messageId` replayed across the upgrade re-executes once.
- **`X-Source-Agent` is honoured only for an agent-scoped key naming itself** (or the backend-vouched event loopback). Any other principal sending it gets **403** on `/chat`, `/task`, `/fan-out`, loops, reminders and manual schedule triggers (ent#614/#2788) — drop the header from user-key or JWT integrations.
- `/ws` now filters live fan-out and replay by the client's accessible agents, failing closed; admins short-circuit (ent#467/#2483).
- **MCP tool surface has one agent-permission gate** (ent#628/#2826). `run_agent_loop`, `get_loop_status` and `stop_loop` now require an `agent_permissions` edge: before this, an agent key could start a loop on any agent with the same owner. `get_loop_status` and `stop_loop` refuse without naming the loop's agent, and the owner can still stop it. Every registered tool declares an access policy, and unknown key scopes are denied. The REST loop routes are unchanged and remain owner-equivalent (ent#629).
- **Refused MCP calls are audited as refusals** (#2807). The row is `success:false, denied:true, error:<reason>`; before, a denied `chat_with_agent` / `fan_out` / `run_agent_loop` was logged as a success. The JSON the caller receives is unchanged.

### Self-change grants and person-only routes (v1.0.0, ent#164 / ent#596 / #2996)

An `agent_permissions` edge no longer implies the right to reshape an agent. An **agent key** now needs a row in `agent_capability_grants` for each of four capabilities, and no agent holds any after the upgrade (no seed, existing and new agents alike). UI since v1.0.0: Agent Settings → Guardrails → Bounds → "Permissions to change itself":

| Capability | What it gates for an agent key |
|---|---|
| `skills.manage` | Assigning, removing or injecting skills on any agent, **its own included**, and file writes under `.claude/skills/**` |
| `schedules.manage` | Schedule create / update / delete / enable / disable and webhook routes on **another** agent (its own schedules are exempt; trigger is not fenced) |
| `instructions.manage` | `CLAUDE.md`, `AGENTS.md` and `.claude/**` through the file routes, plus `git/reset-to-main-preserve-state`. Own included |
| `agents.manage` | `POST /api/agents`, `DELETE /api/agents/{n}`, `deploy-local`, `POST /api/systems/deploy`, and the model / read-only / resources / timeout / public-channel-model / guardrails PUTs. Ephemeral spawn and discard are exempt; `read-only` and `guardrails` stay person-only when the target is the holder itself |
| `projects.manage` | Entitled installs only (v1.0.0, ent#661): starting Workspace projects over MCP (`create_project` / `import_project`). UI label "Start projects" |

- **Who passes without a grant:** a JWT, a `user` key, the `system` key. `connector`, `ops`, `portal_delegate` and unknown scopes are refused outright. A holder reaches only agents its owner owns (404 otherwise).
- **Refusal:** 403 `{"detail":{"code":"skill_management_not_permitted" | "schedule_…" | "instruction_…" | "agent_management_not_permitted", "capability": …}}`, audited as `capability_refused`.
- **Granting is admin and JWT-only** (`PUT /api/agents/{name}/capability-grants/{capability}`, see [API Access](#api-access)); a `user` key 403s, and approving the agent's own permission ask grants nothing. `trinity-system`, ephemeral and calibrating agents cannot be granted (422). UI: Agent Settings → "Permissions to change itself"; Settings → Agents → Skill managers.

Two refusal tiers now sit behind the older "human-only" wording, both answering 403 `{"code":"person_required"}` before any 404:

- **Person** (a JWT or the person's own `user` key): `PUT /api/agents/{n}/{api-key-setting,autonomy,capabilities,capacity}`, `PUT …/git/pull-sync`, operator-queue respond / cancel / bulk-cancel. The `system` key is refused here too.
- **Interactive** (a JWT session only): `POST /api/mcp/keys` for every scope, `GET /api/mcp/keys`, `POST /api/mcp/keys/ensure-default`, the grant PUTs above, `POST /api/users/me/email/code`, `PUT /api/users/me/email`, `PUT`/`DELETE /api/users/me/github-pat`. Under enforced 2FA there is therefore no machine path to mint or inventory keys.

Related hardening in the same range:

- **Chain depth** (#2806 / #2973): an agent-to-agent hop past `inter_agent_max_chain_depth` (default 8, bounds 1–32) on `/chat`, `/task`, `/fan-out`, loop start, schedule trigger, session turn or event emit gets 403 `inter_agent_depth_exceeded`, non-retryable. Webhooks, agent-created crons and reminders stay depth-0 roots. Event dispatch is also budgeted per source→subscriber by `event_dispatch_max_fires_per_hour` (120).
- **Events**: `{{payload.*}}` values in subscriber prompts are credential-sanitized, clamped to 4000 characters and framed as data (#3104); an emit payload over 64 KiB is a 422; `GET /api/events` is scoped to the caller's accessible agents (#3040). Withdrawing a permission edge stops event delivery on the next event and drops the `shared-in/*` mount on the agent's next start (ent#739).
- **Host header** (#3102): scope fences compare the routed path, and a `Host` containing `/ ? # \ @`, whitespace or control characters gets HTTP 400 `Invalid Host header`. A normal `host[:port]` from a reverse proxy is unaffected. The `ops` route fence itself is unchanged.
- **Sign-in email** (ent#720): binding an address is `POST /api/users/me/email/code` then `PUT /api/users/me/email {email, code}`; 409 `email_in_use`, 429 `too_many_codes` / `too_many_attempts`. With no mail provider configured, only an interactive admin may bind without a code (audited `email_bind_unverified`).
- **Open findings worth knowing** (`docs/security-reports/cso-2026-09-30.md` on the server): the prod and hosted compose files publish 8000, 8080, Vector 8686 (unauthenticated) and the OTel ports on all interfaces, and the container firewall ships only with `--provision`, so firewall a hand-run host yourself; the default `TRUSTED_PROXIES` covers the agent network; `POST /api/operator-queue/clear-resolved` is still agent-callable. (v1.0.5: `:8080` binds to loopback on fresh installs and `TRUSTED_PROXIES` is empty and validated — ent#1101 / ent#873.) (v1.0.6, #4739: the Vector and OTel ports are no longer published at all; `8000` still is.)

### Peer skill grants and agent-key reach (v1.0.0, ent#662 / ent#629 / ent#872)

- **Peer skills.** An `agent_permissions` edge lets the caller run the skills the target **declares itself**. A library-assigned skill needs a row in `agent_peer_skill_grants` (`caller_agent`, `target_agent`, `skill_name`, `granted_by`, `granted_at`), empty after upgrade. Exempt: the agent itself, people, schedules, channels, connectors, `trinity-system`, and a parent calling a child it spawned. A #2914 `conflict` row counts as declared. Grant from Settings → Agents (drift list, Grant button) or the API under [API Access](#api-access); refusal 403 `skill_not_granted`, audited `peer_skill_refused`, 503 `peer_surface_unavailable` fails closed.
- **Reach.** An agent key reaches itself, its edge targets and the agents it spawned with its current key, on chat, task, fan-out, loops, A2A inbound, history, logs and git-token routes; anything else is the uniform 404. Manage-tier routes cover only itself and its spawn (an edge never means "may manage"; `skills.manage` keeps owner-wide reach). Fleet routes answer with the key's reach only. Still owner-wide: fleet sync audit and fleet health. `/ws/events` with an agent key is a scoped non-admin client; `POST /api/ws/ticket`, the proactive-share PUT and the system views are person-only; deploying over an agent the caller cannot manage is 403 `NAME_OWNED_BY_ANOTHER_USER`.
- **Workspace-only `user` role** (ent#837): see upgrade step 0 under [Update Trinity](#update-trinity). An agent owned by a demoted `user` keeps only its own runtime routes; its crons, webhooks and channel bots keep running and only an admin can pause them.
- **Files, tier per verb** (ent#819 / ent#820 / ent#823, policy `file_path_policy.py` in both the backend and the image). Download/preview of credential-class paths needs the owner or an admin as a person: 403 `owner_tier_path`, audited `file_read_refused` / `file_read_allowed`. Reads never follow a symlink (`resolved_path_mismatch`) or a second hard link (`hardlinked_file`), owner included. Share holders cannot write `CLAUDE.md` / `AGENTS.md` / `GEMINI.md` / `CLAUDE.local.md`, `.claude/**` or code-running init files (`.bashrc`, `.profile`, zsh init, `.gitconfig`, `.local/bin`, …) and do not see hidden files. Upstream still says "sharing gives full access to the agent's files": share only with people you trust.
- **Other 1.0 gates.** Credentials export/import (`POST /api/agents/{n}/credentials/{export,import}`) are human-only, and the three credential-migration MCP tools are offered to `user`/`system` keys only (#3435). `/ws/events` refuses a key whose owner is suspended or deactivated (close 4001, ent#858). `workspace-problem-*` rating alerts are owner/admin-only (ent#866). Only an OTP-minted Workspace session may self-approve a gated skill (#3404; older sessions re-sign-in). A skill-gate approver who cannot open the agent is refused (422 `approver_cannot_open_agent`; saving the gate warns `approver_not_shared`, ent#881) — share the agent with the approver. A resume turn no longer hands the agent the responder's email (ent#886).
- **SSO / email login** (ent#849, #3655): with "keep email-code login" off, `/api/auth/email/{request,verify}` answer 403 `email_code_disabled` and admin `POST /token` stays the break-glass. `GET /api/auth/mode` carries `email_code_login_enabled` and `email_delivery_available`; when no provider is configured the login page says the code is in `docker logs trinity-backend` — configure Resend or SMTP under Settings → Integrations. Since v1.0.6 (#4739) the code is never written to the log on a prod or hosted install: the page says it was not delivered and points at Admin Login (`GET /api/auth/mode` → `email_code_in_log`).
- **AAuth** (ent#623 / #862) ships dark: `AAUTH_ENABLED` unset = off. Discovery documents `/.well-known/aauth-agent.json`, `aauth-jwks.json`, `aauth-resource.json` are public (60/min/IP) once live; the person-token and resource-call prototypes (`POST /api/agents/{n}/aauth/{person-token,resource-call}`) also need `AAUTH_PROTOTYPE_ENABLED` and accept only the agent's own key (403 `aauth_agent_only`). An empty or malformed `AAUTH_RESOURCE_ALLOWLIST` makes no resource callable. `rotate-credential-key.py` also rewraps `aauth_signing_key_encrypted`.
- **Removed routes** (#3434): `GET /api/observability/{metrics,status}` (use `GET /api/ops/costs`), `GET /api/agents/{name}/activities` and `/api/agents/activities/timeline` (use `GET /api/activities/timeline`), and five unauthenticated `/api/internal/*` routes. Nothing in this runbook used them.

### v1.0.5: person-only sweep, `ops_write`, act-as, external MCP, terms, proxy ingress, agent SSH binding

v1.0.5 tightens the machine surface again. The itemised list is in the v1.0.5 block under [Update Trinity](#update-trinity). The operator-relevant rules:

- **About 34 routes moved to person tier and a dozen to JWT-only** (ent#719 / #4040–#4043). Any automation that shared agents, decided access requests, imported credential archives, assigned subscriptions, bound Telegram/WhatsApp/VoIP credentials, minted connector keys or bound a repo with a `user` key now needs a signed-in session; agent keys lose their own file-sharing / label / operator-resume / git switches, credential inject, public links and their **own schedule webhook** (no grant lifts these). 403 `person_required` for the first group, the interactive refusal for the second.
- **`ops_write`** (#3180) is the only machine credential that may start, stop, breaker-reset or terminate, and only on non-system, non-ephemeral agents; it answers 409 `ops_write_would_mint_key` when a start would self-heal an MCP key or rebuild a missing container. Both `ops` and `ops_write` answer 403 `ops_owner_not_admin` on every route once the owner is demoted (suspension, not revocation; `docs/migrations/OPS_KEY_OWNER_ADMIN_2026-10.md`). Mint under a dedicated service admin, as before.
- **`X-Trinity-Act-As-Agent`** (ent#1024) lets an **admin's `user` key** act as a named agent on self-acting routes and MCP tools (asks, reports, metrics, canvases, projects; not `ask_for_credential`). Every other principal sending it is 403 `act_as_not_permitted`; each admitted request writes an `acted_as_agent` audit row.
- **External MCP access** (ent#1101) is a posture switch, not a port: with it off the mcp-server refuses every off-box caller on every transport (`/mcp` through nginx, the tunnel, host Caddy, the published port), 403 `external_mcp_access_off`. Upgraded installs are backfilled on; fresh installs are off and `:8080` binds to loopback. `MCP_INLINE_AUTH_ENABLED` sits beneath it.
- **Terms of use** (ent#1107) gate interactive and Workspace sessions only; `POST /token` without `client=web`, MCP keys and agent credentials are never asked. Enterprise invite doors share the seam (`invite_expired` / `invite_revoked`).
- **Proxy trust is explicit** (ent#873): the backend reads `X-Forwarded-For` only from the bundled nginx/cloudflared on the new `trinity-proxy-network` and from hosts listed in `TRUSTED_PROXIES`; uvicorn's own forwarded-header handling is off. A missing identity behind a trusted hop is attributed to the proxy (`proxy_fallback`, one shared rate-limit bucket); a malformed one is HTTP 400 / WS close 1008. The CSO "default `TRUSTED_PROXIES` covers the agent network" finding is closed on dev — the variable is empty by default and refuses the platform networks and loopback at startup.
- **Credential handling**: `ask_for_credential` can name a destination agent on another Trinity (ent#1109, needs a registered outbound A2A endpoint); a Workspace person can hand a credential in chat into the agent's `.env` (ent#1066, `POST /api/enterprise/client-portal/asks/{id}/credential`); whole-file `.env` writers refuse an unreadable file (ent#1073); the agent server never writes a credential or snapshot member through a link (ent#822) and refuses `..` on its credential read (#4191); the files policy adds `.npmrc`, `.pypirc`, rclone / terraform credentials and shell history to the owner-read tier (ent#949).
- **Audit additions**: `capability_used` on every grant use, `capability_grant` / `capability_revoke`, `circuit_breaker_reset`, `execution_terminate`, `password_changed`, `acted_as_agent`, `terms_*`, `retrieval_memory_*`, `system_apply`; an MCP tool that *returns* a failure is audited `success:false` (#4026). Open low: audit CSV export writes fields raw (spreadsheet formula injection). Known fail-open: the #3825 session cutoff and password-change limiter when Redis is down, and the tool-access profile check on a malformed `guardrails_config`.
- **Voice sockets** (ent#595) take a single-use ticket in the first frame (`POST /api/agents/{n}/voice/start`), never a JWT in the URL; `/ws` tickets are now scope-checked. Idempotency keys are scoped to the caller (ent#830) and to the turn for `chat_with_agent` / `fan_out` (#3296 / #3944), and a claim left `in_flight` by a dead process is reclaimed (#3298, `0105`).
- **Agent SSH** (ent#1168, rc range): Docker published each agent's SSH port ahead of ufw on every interface, and sshd ran from boot with a known `developer:developer` password (password auth was off, but only by a `sed` over upstream defaults). Now: loopback binding by default (`AGENT_SSH_BIND_ADDRESS`), no sshd without a grant, the password locked, and the effective sshd policy asserted at image build. Pre-1.0.5 containers stay on every interface until recreated — census under [Agent Management](#agent-management).
- **No vendor traffic without opt-in** (rc range): `DO_NOT_TRACK` now covers all five vendor channels (#4499), and Claude Code agents send no usage telemetry (which carried a SHA-256 of each small file read), error reports or update checks (ent#1093), pinned by a root-owned managed-settings drop-in that `.env` cannot override (an agent with passwordless sudo still can).
- **Other rc-range tightening**: peer skill grants enforced at skill load inside the container (ent#925); a template allowlist for agent-created agents (ent#591); deactivated accounts lose live sockets and terminals (ent#863); human-only MCP tools hidden from keys that cannot call them, refusals audited (#4243); 5xx bodies carry no exception text (ent#1117); avatar/staging/template paths contained (ent#1117).

### v1.1.x: seated reach, visitor turns, connector and agent keys, host firewall, private access

The itemised list is in the v1.1.0, v1.1.1 and v1.1.2 blocks under [Update Trinity](#update-trinity). The operator-relevant rules:

- **Whose turn it is decides what it may do.** v1.1.1 rates every turn by the person it is for: the owner, a seated person, a shared person, or a visitor. A seated person gets the agent in full while the per-agent guardrails switch `primary_reach` is on (default **on**; Settings › Guardrails). A verified address on a channel, public link or keyless MCP session is rated as the matching account (#5210). A connector key's turn and a skill run on the shared runner are a visitor's (#5342 / #5422). `visitor_shell` is off for new agents (#5211), and a visitor's turn sets up no standing work.
- **Connector keys** send only `message` and `caller_wait_ms` on chat and are answered only the reply and the run's identity (#5258).
- **Agent keys** have the full view only on their own agent and on their owner's agents they may call (#5377); terminate reaches only the agent itself and its spawn (#4915).
- **Approvals** are answered only by their addressee, and filed only for somebody who can answer (#5209 / #5441). Admins and owners are not exempt.
- **Files.** The scripts and configuration an agent runs take the owner tier to change (#5278 / #5312); uploads are saved under names the path policy allows a share holder (#5282). Shared folders mount with the access the consumer's owner holds (#5311).
- **Guardrails must be running for restricted turns** (#4743). If Claude Code is not applying Trinity's managed hooks, restricted turns are refused and one `managed-hooks-skipped-` alert names the agents; only the owner can use such an agent until it is fixed. OpenCode agents run without the Claude hooks and refuse a shared person's or visitor's turn outright.
- **Skills and commands run no shell line** on the v1.1.0 image (#4929). The owner can allow named commands for every turn (#5257, enterprise setting); `bun`, `deno`, `tsx` and `ts-node` cannot be allowed.
- **Live event streams carry identifiers, not turn text** (#5382).
- **Host firewall** (#4755, provisioned hosts): containers reach each other by name on a shared Docker network only; a path through a host-published port is dropped. Telemetry services publish no host port since v1.0.6.
- **Tunnel rules are anchored** (#5255): see v1.1.1 item 14.
- **Email**: codes are not logged (v1.0.6) and verification mail is capped per minute instance-wide (v1.1.1, `VERIFICATION_EMAIL_MAX_PER_MINUTE`).
- **Private access** (v1.1.0): `TRINITY_TAILNET_SWITCH=1` lets the instance owner move a provisioned host onto their own tailnet from the panel; it is off unless set.
- **v1.1.2 narrows non-owner turns further.** File mentions expand only in the owner's or an admin's own words (#5485); an agent's key opens its owner's conversations, history, activity and logs only in the owner's turn (#5490); an admin's role counts only on agents that admin owns when a run was sent with an agent's key (#5482); reminders follow the person who set them (#5502). Run records, OpenCode's runtime folder and Codex login files are owner-tier reads, and what an agent's git configuration includes or runs is an owner-tier change (#5505 / #5506 / #5435). An OpenCode agent's `.env` no longer sets where its model calls go (#5424). Trinity's own git runs no repository hook (#5434). The agent server's code under `/app` is root-owned (#5427).
- **A run's tool list can be enforced** (v1.1.2, #5432): system setting `allowed_tools_enforcement`, default `off`. See v1.1.2 item 9 before turning it on.
- **Connect my computer** (v1.1.2, #5483) adds one unauthenticated grant exchange, `POST /api/mcp/connect`: it spends a 10-minute single-use code a signed-in person issued and mints one `user`-scope key for that person. It is refused while external MCP access is off, and the person is re-checked (suspension, role, sign-out) after the code is spent.
- **Git**: with a repo-token provider registered (none in the open-source build), an agent container holds no long-lived GitHub token and fetches a short-lived one scoped to its repository at use time (`GET /api/agents/{n}/git/token`, the agent's own key). With none registered nothing changes.

### Git remotes carry no token (v0.9.5, ent#615 / #2757)

Agents used to store `https://oauth2:<PAT>@host/org/repo.git` as `origin`. That left the platform GitHub token in `.git/config` on the workspace volume. It also put the token in the `git-remote-https` command line on every fetch, including the 60s sync-health poll, so it showed up in `ps`, orphan-sweep logs, Vector, host log files and the logs API.

Now remotes are credential-less and git calls a root-owned helper: `/usr/local/bin/git-credential-trinity`, registered in `/etc/gitconfig` as `credential.helper=trinity`, with no host scope. The helper checks the host itself and reads the agent's `.env` first, so a rotated token is picked up without a recreate, then the baked environment.

The backend-host skills-library clones stopped writing the token into `/data/skills-library/*/.git/config` too. Those files were inside every backup of the data directory. `template_service.clone_github_repo`, which passed a token URL on the command line on the host, is deleted.

**Adoption and safety:** a boot sweep, the start hook and `startup.sh` all converge on the same state, and the backend installs the helper into old-image containers too. The sweep **never strips a credential it could not replace**. An agent bound with `git/initialize` on the platform token, with no `.env` copy, has its token rescued into `/home/developer/.trinity/git-credential` (mode 0600) before the URL is rewritten.

**Not closed:**
- An agent can still read its own `GITHUB_PAT` (in its environment and `.env`); ent#558 tracks that.
- The platform token is still one token for the whole fleet. Per-agent, repo-scoped tokens (agent → Git tab) are the only lever that reduces the blast radius.

**Never run `git credential fill` without `>/dev/null`:** it prints the credential.

### Secret settings encrypted at rest (v0.9.5, ent#435 / #2330)

Six `system_settings` credential rows (`anthropic_api_key`, `github_pat`, `google_api_key`, `slack_app_token`, `slack_client_secret`, `slack_signing_secret`; `resend_api_key` and the Gemini key use the same path from birth) are stored as AES-256-GCM envelopes under `<key>_encrypted`; the cleartext row is **deleted** by a one-shot, idempotent migration at first boot on the new code (SQLite runner `secret_settings_encryption` / Alembic `0041`). The read path also lazily migrates cleartext it finds (a restored old backup, a rollback-then-forward). Consequences:

- **Boot refuses** (`MissingEncryptionKeyError`, names ent#435) when `CREDENTIAL_ENCRYPTION_KEY` is empty and rows need encrypting; cleartext is preserved until you set the key.
- **Key loss now also destroys these platform credentials** (plus `elevenlabs_api_key_encrypted`, `a2a_outbound_endpoints_encrypted`). Env-var fallbacks (`ANTHROPIC_API_KEY`, `GITHUB_PAT`, `GOOGLE_API_KEY`, `SLACK_*`) still resolve after the encrypted row.
- **Write guard at the sink:** `db.set_setting` → **422** for any registered secret key *or* any `*_api_key|*_token|*_secret|*_pat|*_password|*_credentials` key, including via the generic `PUT /api/settings/{key}`; use the dedicated `/api/settings/api-keys/*` and Slack routes. A blank write unsets rather than storing an empty envelope.
- **The migration is not the remediation** — historical backups and DB free pages still hold plaintext; rotate every credential that was ever entered via Settings. Verify: `SELECT key FROM system_settings WHERE key IN ('anthropic_api_key','github_pat','google_api_key','slack_app_token','slack_client_secret','slack_signing_secret')` → no rows.

### Browser admin claim on marketplace images (ent#580 / #2715)

A DigitalOcean 1-Click droplet boots with **no admin**: `ADMIN_PASSWORD` is blank and `ADMIN_PASSWORD_SOURCE=browser` (written only by the marketplace image's first `start.sh --hosted`), and the first visitor to `https://<ip>` creates the admin at `/setup`. Anyone who finds the IP first can squat it — an accepted risk (2026-09-10). Mitigations: open it right after creation (~90s first boot), cloud-firewall 443 to your IP until claimed (leave 80 for ACME), or supply the password at create time via `#cloud-config write_files` → `/etc/trinity/admin-password`. A never-opened droplet that shows a **login** page instead of **create admin** was claimed by someone else — destroy and recreate. On a claimed droplet `.env` keeps `ADMIN_PASSWORD` blank on purpose; **forgotten-password recovery** = set `ADMIN_PASSWORD` in `/opt/trinity/.env` and re-run `start.sh --hosted`. `docker-compose.prod.yml` keeps `${ADMIN_PASSWORD:?}` (refuses blank), and the backend 403s a blank-password claim unless the source is `browser` — never set `ADMIN_PASSWORD_SOURCE=browser` on a hand-run install. `/setup` also refuses whenever a usable admin exists (#2385), and `POST /api/auth/email/verify` re-checks the allow-list before redeeming a code.

**Instance-ID claim on AWS (v1.0.0, #3004 / #3083).** `ADMIN_PASSWORD_SOURCE=instance-id` is the AWS answer to the same squatting risk: `/setup` also requires the EC2 instance ID, which provisioning stores in `${TRINITY_DATA_PATH}/setup-claim` (0600, uid 1000, taken atomically and deleted once the admin exists). `GET /api/setup/status` reports `claim_required: "instance-id"`. Someone who finds the IP first cannot claim it without reading the instance ID from your AWS account. `start.sh --provision --cloud aws` sets it automatically when no `ADMIN_PASSWORD` is supplied, and the AWS AMI always uses it. Never set it by hand. The Vultr marketplace script uses `browser`. Since #3237 `/setup` also deploys `trinity-system` in the background once the admin exists; before that a browser-claimed install had no system agent until the next backend restart.

### Guardrail hooks live outside the agent's reach (ent#345 / #2299)

Guardrail hook registration moved from the agent-writable `~/.claude/settings.json` to root-owned, mode 0444 `/etc/claude-code/managed-settings.json` in the **base image**. `startup.sh` asserts it every boot and logs `GUARDRAILS: registration verified` or `GUARDRAILS: ERROR — … MISSING` / `… WRITABLE by the agent user`; it reports and continues, and in the ERROR state **no hooks run**. A legacy in-tree copy on the home volume is removed only when it matches a version the image shipped (an exact `cmp` at v0.9.5, a SHA-256 list since ent#787). Needs the rebuilt base image plus a cold recreate; grep agent logs for `GUARDRAILS:` afterwards. At v0.9.5 there is no `/health` signal.

**v1.0.0 (ent#787 / #3113):** the **agent server's** `/health` (in-container `:8000`, not the backend's) reports `guardrails_registration: ok|missing|not_root_owned|writable`, stat'd on every request, plus `skill_gate_hook` (same values, or `unsupported_runtime`). Nothing in the backend, MCP server or UI reads either field yet, so check by hand: `docker exec agent-x curl -s localhost:8000/health | jq '.guardrails_registration, .skill_gate_hook'`. A sudo rewrite that keeps root:root 0444 still reads `ok`; upstream calls the new sudo deny patterns a speed bump, since `developer` has passwordless sudo. Hooks are now registered in exec form under an isolated interpreter, and read-only mode lives in root-owned `/opt/trinity/read-only-config.json`. The `.claude/settings*` entry in [Protected Files](#protected-files) still applies to the API write paths. v1.0.5 adds two more root-owned drop-ins under `/etc/claude-code/managed-settings.d/`: `60-turn-tier-guard.json` (ent#926, no shell in a shared person's turn) and `60-routing-env.json` (ent#1001, pins proxy and base-URL env to the container's values; `GUARDRAILS: ERROR — could not pin the routing env` means a container-level proxy stops applying to Claude Code), plus the gate marker `/opt/trinity/skill-gates-active` (ent#1002). Read-only mode is then driven by the tool-access profile (`strict_read_only`), same file.

### Provisioned hosts: firewall, metadata service, and private network access (#2707 / #2522 / #2692)

`start.sh --provision` installs `trinity-docker-firewall.service`, which populates a `TRINITY-FW` chain jumped from `DOCKER-USER`: RELATED/ESTABLISHED return → **DROP** container traffic to `169.254.0.0/16` (the cloud metadata service — a `trinity-do-create.sh` droplet's user-data carries the admin password verbatim for the life of the machine, plus the Claude token when created by the v0.9.5 script, and on AWS the same address serves instance-role credentials, so agents must not be able to read it) → return from `docker0`/`br+` → DROP everything else. Inverted rule: **no Docker-published port is reachable off-box**, whatever the port; Caddy on 80/443 is the only public surface. IPv4 only; re-applied on every boot. v1.1.0 (#4755): the chain also drops container traffic that reaches a published port through a host address — containers must reach each other by name on a shared Docker network — and is rebuilt on every run of `docker-firewall.sh` (`TRINITY-FW: rules applied.`); it takes effect at the next boot or with `sudo systemctl restart trinity-docker-firewall`. ufw and `iptables-persistent` must never coexist (apt removes ufw). `GET /api/public/tls-allowed?domain=` is the whole on-demand-TLS security model: it answers 2xx for exactly the host of the saved Public URL and 404 otherwise, failing closed. Only Caddy's own asks record the domain as reached (the latch behind "waiting for the first visit"). A request from anywhere else still gets an answer but changes nothing, so the tick cannot be forged.

**Private network (VPN-only) access (#2692):** `PRIVATE_NETWORK_CIDRS` in `.env` is a space-separated list of CIDRs, for Tailscale `"100.64.0.0/10 fd7a:115c:a1e0::/48"`. It makes Caddy serve **plain HTTP** to connections *from* those ranges. Everyone else is still redirected to HTTPS. Without it, a VPN-only instance has shell access but no URL to browse: sites are matched by hostname, and a tailnet address can never get a public certificate.
- The match is on the **connection's source address**, never a header, and `0.0.0.0/0` or `::/0` is refused.
- It is read only by `start.sh --provision`, not by any container. Apply a change with `sudo ./scripts/deploy/start.sh --provision --cloud digitalocean --caddy-only`, which re-renders only the Caddyfile and does not re-record the address or install source. A plain restart does not pick the variable up, and a full `--site-only` re-run would re-record them.
- The rendered file is checked with `caddy validate` before reload, and an invalid one leaves the running config alone.
- Container ports (`:8081`, `:8000`, `:8080`) stay unreachable over the tailnet, because `TRINITY-FW` is evaluated first. Browse `http://<tailnet-ip>` (80), or use `ssh -L 8443:127.0.0.1:8081 root@<tailnet-ip>`. MCP clients go to `https://<domain>/mcp`.

### Access-control tightening (CSO 2026-08-09, #2081)

Three gates moved up a tier. If a workflow that used to work now 403s, this is why:

- **Agent terminal WebSocket is owner/admin, not accessor tier.** A chat-only shared collaborator could open `/bin/bash` in the container and read `CLAUDE_CODE_OAUTH_TOKEN`, `TRINITY_MCP_API_KEY` and `.env`. It now mirrors the deliberately admin-only SSH endpoint.
- **Schedule enable / disable / trigger are owner-only**, matching update/delete — shared users can no longer flip owner-intent schedule state.
- **`GET /api/event-subscriptions/{id}`** now runs the same ownership check its `PUT`/`DELETE` siblings already enforced.

Also in this pass: `npm install` → `npm ci` in the mcp-server and frontend prod Dockerfiles (restores the tracked lockfile as a supply-chain control), and `permissions: contents: read` on the build/deploy workflows.

### MCP Inline Email Auth (Issue #848)

Off by default (`MCP_INLINE_AUTH_ENABLED=false`), and worth understanding before turning on: with it off, an unauthenticated MCP connection is refused outright. With it on, a connection carrying **no** `Authorization` header opens an anonymous session that can sign in with a 6-digit email code and then use the connector playbooks of agents shared with that address. An *invalid* key is still rejected either way.

**Expose the MCP port over TLS only when this is on (#2035).** A keyless session is held by the `Mcp-Session-Id` header, which the client resends on every request — for this tier that header **is** the credential, and anyone who can read it off the wire has the signed-in session until it expires. A keyless session ends only by expiring (30 min idle / 4 h absolute) or by an mcp-server restart; there is no logout, and clearing the conversation in an MCP client does not end the transport session. Keyed connector clients are unaffected.

Requires `INTERNAL_API_SECRET` — the mcp-server relays login and the resulting agent calls over `/api/internal/mcp-auth/*`, which the backend gates on the verified email's own access per call. See the `INTERNAL_API_SECRET` row in the env reference.

### Outbound A2A is a trust decision (Issue #736)

`A2A_OUTBOUND_ENABLED` turns on the platform's first backend-executed, credentialed, agent-triggerable outbound fetcher. The design bounds it — agents pick a target by **name** from an admin-registered list and can never supply a URL, and stored credentials are never returned by any read — but registering an endpoint grants the remote a channel back into the calling agent: a cooperating remote can return its own payload, and no sanitiser can stop a transformed secret. Register only endpoints you would trust with the agent's context.

**Trusted networks are outbound-only (v1.0.0, ent#838 → ent#885).** `PUT /api/settings/a2a-trusted-networks` (body `{"entries": [...]}`) lets a registered outbound endpoint be private, CGNAT or plain `http://` when its host is listed, re-checked on every call (`endpoint_not_https` / `endpoint_private_address` otherwise). The keyless inbound mode that shipped on the `-aws.N` pre-release was removed before 1.0: **every inbound A2A call needs a credential**, `a2a_scope` / `a2a_keyless_internal` / `source_host` are inert, and `A2A_PROXY_HOSTS` no longer exists. Setting an agent's exposure is still the entitled route. A bearer `tasks/get` / `tasks/cancel` answers only for a task the **same user and key** started over A2A (#3751); a long `message/send` returns a `working` task after ~25s instead of losing the answer to the caller's timeout (#3749). When publishing A2A through a tunnel, anchor the rules (`^/a2a/[^/]+$` and the agent-card path): an unanchored `/a2a/*` also exposes the outbound caller. v1.1.1 (#5255) anchors every tunnel rule in upstream's guide; replace unanchored rules with the set listed in the v1.1.1 upgrade notes. A priced agent's `POST /a2a/{name}` answers 402 without a payment token (ent#679).

### Redis ACL (Issue #589)

Redis runs `requirepass` + per-user ACLs. Two passwords are mandatory; compose refuses to render without both:

- `REDIS_PASSWORD` — admin (`default` ACL user). Recovery and ad-hoc ops.
- `REDIS_BACKEND_PASSWORD` — runtime user (`backend` ACL). Used by backend + scheduler containers. `-@dangerous` denied (no `FLUSHALL`/`CONFIG`/`SHUTDOWN`).

`REDIS_URL` is composed at render time and embeds `backend:<pwd>` — **do not set it manually** in `.env`. The healthcheck pings as the `backend` user so a typo'd ACL keeps Redis unhealthy and gates dependents.

Existing prod deployments must follow `docs/migrations/REDIS_AUTH.md` before upgrading — re-keying populated Redis without that path locks the backend out.

### Agent Auth Secret (Issue #1159)

`AGENT_AUTH_SECRET` is the master from which the backend derives each agent's in-container `:8000` auth token. `start.sh` auto-generates it on first boot if blank (`openssl rand -hex 32`).

- **Stability is critical:** rotating it 401s the entire running fleet until every agent container is recreated. Treat it like `CREDENTIAL_ENCRYPTION_KEY` — set once, don't change.
- **Prod forwards it explicitly:** `docker-compose.prod.yml` passes `AGENT_AUTH_SECRET=${AGENT_AUTH_SECRET:-}` into the backend — a bare `.env` value is inert in prod without it. The backend hard-fails on the first agent call if the secret is unset.

### Credential Key Rotation (Issue #267)

`CREDENTIAL_ENCRYPTION_KEY` encrypts all stored OAuth/MCP/subscription credentials — losing it is unrecoverable, so it's normally set once and never touched. When you *must* rotate it (suspected exposure), the DB still holds ciphertext under the old key, so you need a two-key window:

1. Put the **new** key in `CREDENTIAL_ENCRYPTION_KEY` and the **previous** key in `CREDENTIAL_ENCRYPTION_KEY_SECONDARY` (decrypt-only fallback).
2. Run `scripts/deploy/rotate-credential-key.py --apply` on the server — it re-encrypts every stored credential under the new key. Since v0.9.5 (#2330) that includes a row-keyed `system_settings` pass over every `*_encrypted` platform credential (membership derived from `ENCRYPTED_SETTING_KEYS`). **If you rotated before v0.9.5, run `--apply` once more after upgrading** while the old key is still in `_SECONDARY` — `elevenlabs_api_key_encrypted` and `a2a_outbound_endpoints_encrypted` were never rewrapped by earlier rotations.
3. Remove `CREDENTIAL_ENCRYPTION_KEY_SECONDARY` and restart.

Leave `CREDENTIAL_ENCRYPTION_KEY_SECONDARY` empty in normal operation. Full guide on the server: `docs/migrations/CREDENTIAL_KEY_ROTATION.md`.

### Non-root containers (Issue #874)

Backend, scheduler, and frontend nginx all run as UID 1000.

- **Backend → Docker socket:** backend joins the socket's owning group via compose's `group_add: ${DOCKER_GID:-999}`. The GID to join is whatever a *container* sees on `/var/run/docker.sock`: a Linux bind mount exposes the host `docker` group (Debian/Ubuntu 999, RHEL ~991, Arch 990); **Docker Desktop / Colima / Rancher / rootless present it root-group-owned (GID 0)**. `start.sh` auto-detects on first run by probing the GID a throwaway container sees on the socket (correct on every runtime), falling back to host `getent group docker` only offline. Docker Desktop does **not** ignore `group_add` — assuming it did was the #1131 regression, so the value matters on every runtime.
- **Frontend nginx:** binds 8080 in-container (unprivileged). Host port mapping is `80:8080`, so external URLs are unchanged. `NET_BIND_SERVICE`/`CHOWN`/`SETGID`/`SETUID` removed.
- **Data directory:** `start.sh` chowns `${TRINITY_DATA_PATH:-./trinity-data}` to 1000:1000 on Linux before compose up (otherwise Docker creates it root-owned and UID 1000 can't write `trinity.db`).

### WebSocket Authentication

WebSocket connections use single-use tickets instead of JWT-in-URL. Browser clients must:
1. Call `POST /api/ws/ticket` (with JWT in `Authorization` header) to mint a 30-second opaque ticket
2. Open `/ws?ticket=<ticket>` — the ticket is consumed on first use

Tickets live in Redis (`trinity-redis`). If Redis is down, WebSocket connections will fail.

### MCP Config Validation

`.mcp.json` files written via credential inject are validated by `mcp_validator.py` before reaching the agent container. This prevents RCE-by-config attacks (AISEC-C2). The validator enforces:
- Command allowlist, no shell metachars, no path separators
- HTTPS-only for HTTP/SSE transports with SSRF guard — loopback, RFC 1918, link-local/IMDS, multicast, and since v0.9.0 the RFC 6598 CGNAT range `100.64.0.0/10`, plain and IPv4-mapped (ent#393/#394)
- Env var reference allowlist (no `PATH`, `LD_PRELOAD`, API keys, etc.)
- Bounded: 64KB max, 32 servers max

### Protected Files

The following files cannot be written via `PUT /api/agents/{name}/files` or credential inject:
`.mcp.json`, `.mcp.json.template`, `.credentials.enc`, `.env`, `.env.*`, `.ssh/*`, `.aws/*`, `.gcp/*`, `.claude/settings.json`, `.claude/settings.local.json`, `.trinity/*`, `.git/*`, `.gitignore`, `/opt/trinity/*`, `/etc/*` (including `/etc/claude-code/*`), `/proc/*`, `/sys/*`

v1.0.0 (ent#792): a leading `//` no longer slips past the list, and `DELETE /api/agents/{name}/files` applies it too, including any directory that contains a protected path (403 `Cannot delete protected path: …`). For an agent key, `.claude/skills/**` additionally needs `skills.manage` and the rest of `.claude/**`, `CLAUDE.md` and `AGENTS.md` need `instructions.manage`. v1.0.5: the agent's **own in-container** file guardrail allows `.env.example` (#3868, builder agents); the Files-API tier for `.env.*` is unchanged.

---

## Troubleshooting

### Agent container won't start

Network reference issue — remove and recreate:

```bash
./scripts/run.sh "sudo docker rm agent-myagent"
./scripts/run.sh "sudo docker restart trinity-backend"
# Then start via UI or API
```

Since v0.9.5 the usual cause is a **`docker compose down`** (#2541): agents are `unless-stopped`, the network id changed, and dockerd is retrying each of them in a backoff loop (`docker ps -a` shows `Restarting`, logs say `network … not found`) while the roster shows them *stopped*. `docker rm -f agent-*` (volumes survive), then `POST /api/agents/{name}/start` or `POST /api/ops/fleet/restart`; use `compose stop` next time.

### Agents did not come back after a host reboot

Issue #2541 (v0.9.5) — only containers created on ≥ 0.9.5 carry `unless-stopped`; older ones are still `RestartPolicy=no` until recreated.

```bash
./scripts/run.sh "for c in \$(sudo docker ps -a --format '{{.Names}}' | grep '^agent-'); do echo \"\$c \$(sudo docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' \$c)\"; done"
# fix — safe on a stopped container, does not start it
./scripts/run.sh "for c in \$(sudo docker ps -a --format '{{.Names}}' | grep '^agent-'); do [ \"\$(sudo docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' \$c)\" = no ] && sudo docker update --restart unless-stopped \$c; done"
```

A new **"High restart count"** / "restarting frequently" operator alert after this change is real, not a false positive — `RestartCount` only increments under a policy; read `docker logs agent-x` for the early exit (OOM, bad env, image regression). An agent that returned from a daemon restart on stale config is fixed by `POST /api/ops/fleet/restart` (runs the start ladder).

### Backend refuses to boot after upgrade — `MissingEncryptionKeyError` / ent#435

`CREDENTIAL_ENCRYPTION_KEY` is empty in the server `.env` on an install that has credentials configured via Settings, and the v0.9.5 secret-settings migration (#2330) will not encrypt without a key. Set it (`openssl rand -hex 32`), restart; the cleartext rows are untouched until then. Then rotate the affected credentials — see [Secret settings encrypted at rest](#secret-settings-encrypted-at-rest-v095-ent435--2330). Related: `PUT /api/settings/{key}` answering **422 "secret setting"** means the key is credential-shaped — use `/api/settings/api-keys/*`.

### `POST /token` returns 403 `mfa_required` / 401 after an upgrade

- **403 with `mfa_required`** (#2322/#2357): an enterprise role-based 2FA policy is on and defers every admin password login before enrolment. Enrol the admin, or move automation to an MCP API key (`user` scope for writes, `ops` for reads) which bypasses the MFA gate.
- **401 with the right password**: `grep ADMIN_USERNAME ~/trinity/.env` — prod compose forwards it since #2385, so a previously inert value is now the real username.
- **An MCP key 403s on an admin route it used to reach**: scope is not `user`/`system` (#2389); `ops` only reaches its GET allowlist, and an `ops` key whose owner was demoted or suspended is dead — re-mint under a service admin.
- **`/chat` or `/task` 403 mentioning `X-Source-Agent`**: a non-agent principal is sending that header (ent#614) — remove it.
- **403 `{"code":"workspace_only"}` after the 1.0 upgrade** (ent#837): the account's platform role is `user`, which is Workspace-only now. Raise it: `PUT /api/users/{username}/role {"role":"operator"}` from an admin JWT session (see upgrade step 0).
- **An orchestrator's agent key gets 404 or an empty list for a sibling** (ent#629 / ent#872): agent keys reach only themselves, their edge targets and their spawn. Add an `agent_permissions` edge, or move the automation to a `user` key.
- **403 `skill_not_granted` on an agent-to-agent skill call** (ent#662): the skill is library-assigned on the target. Grant it per pair (`PUT /api/agents/{caller}/peer-skills/{target}/{skill}`, admin JWT) or from the Settings → Agents drift list.
- **403 `owner_tier_path` / `agent_restart_required` on a file read** (ent#819 / ent#820): the path is credential-class (owner/admin only, as a person), or the agent still runs a pre-1.0 image — rebuild the base image and stop/start it.
- **Inbound A2A from another instance stopped working after the upgrade** (ent#885): the caller relied on the keyless trusted-network path, which is gone. Give it a key; the trusted list now only governs outbound calls.

### `start.sh --hosted` fails, or agents stay on the old runtime after a pull

- **`could not pull … manifest unknown`**: `TRINITY_IMAGE_TAG` names a tag that was never published — use a release tag (`v0.9.5` / `0.9.5`); `denied` / `unauthorized` means the GHCR package is private (report upstream).
- **"dev-stack database that --hosted cannot see" / "bind-mounted database that the dev stack cannot see" / "Two databases found"**: `start.sh`'s store guard (#2390). Bring the stack up with the file set it was installed with, or move the data with the printed `alpine cp -a` recipe, then delete the stray store.
- **`services.backend.group_add array items[0,1] must be unique`** or the frontend crash-looping on `host not found in upstream`: you stacked dev + prod/hosted compose files (#2557). Run the prod or hosted file **alone**.
- **Agents still on the old base image after `docker compose pull`**: the base image is not a compose service — re-run `start.sh --hosted` (pulls + retags `trinity-agent-base:latest`), then cold stop/start the agents.
- **`TUNNEL_TOKEN` set but no `cloudflared` container**: the profile is not active — `COMPOSE_PROFILES=tunnel` in `.env` or `--profile tunnel`; hosted: re-run `start.sh --hosted`.
- **MCP unreachable on an 80/443-only host**: `https://<host>/mcp` needs the frontend image with the #2475 nginx proxy — rebuild/pull the frontend.
- **Provisioned droplet serves HTTP or a certificate error**: `cat /etc/trinity/tls-status`, `journalctl -u caddy -n 100`, `caddy version` ≥ 2.11.3, port 80 open for ACME; the IP certificate is `shortlived` (~6 days) and renews only while the machine runs. A custom domain needs the saved Public URL host to equal the domain exactly (`curl 'http://127.0.0.1:8000/api/public/tls-allowed?domain=<name>'` → 200).
- **Agents lost outbound internet on a provisioned host**: `iptables -L TRINITY-FW -n` — the RELATED,ESTABLISHED RETURN must be first; `systemctl status trinity-docker-firewall`, re-run `scripts/deploy/docker-firewall.sh`.
- **`trinity-do-create.sh` timed out after 15 min**: first try `https://<ip>` in a browser. If it does not load, open the droplet's web **Console** and run `tail -50 /var/log/trinity-install.log`. Script errors before the droplet exists:
  - `doctl` missing: `brew install doctl`.
  - Not signed in: `doctl auth init` with a **Write** token.
  - "That is an API key": run `claude setup-token` and use the `sk-ant-oat01-…` value.
  - "Too guessable": the password starts with `password`, `admin`, `trinity`, `changeme` or `letmein`.
- **Droplet from the pre-release rc4 1-Click image never serves HTTPS** (#2862): `ls -l /etc/caddy/Caddyfile` shows `-rw-------` and `journalctl -u caddy` shows a permission error. Provisioning stopped *before* Trinity started, so fixing the mode alone leaves no platform running. Recreate from a v0.9.5 image.
- **Cannot reach the UI after joining a tailnet and closing 80/443**: a tailnet address has no certificate and cannot get one. Set `PRIVATE_NETWORK_CIDRS` and run `start.sh --provision --cloud digitalocean --caddy-only`. `http://<tailnet-ip>:8081` is dropped by `TRINITY-FW` by design. An MCP client pointed at `:8080` fails the same way; use `https://<domain>/mcp`.
- **Telegram / WhatsApp stopped delivering right after saving a Public URL**: saving re-points the webhooks immediately, even if the domain is not live yet. Once the domain loads, **re-save** the Public URL to re-register them. Settings stuck on "saved, waiting for the first visit" means no request has reached that name yet: check the `A` record and that 80/443 are open (a cloud firewall added during the claim window is the usual cause).
- **`PRIVATE_NETWORK_CIDRS: refusing '0.0.0.0/0'`** / **"Generated Caddyfile is invalid — leaving the running config alone"**: `--caddy-only` refused the value. The site keeps serving on the previous config; fix `.env` and re-run.
- **`POSTGRES_PASSWORD must be set in .env`** (v1.0.0, #3159): a bare `docker compose -f docker-compose.hosted.yml …` on an upgraded checkout. Run `start.sh --hosted` once; it generates the password.
- **`the PostgreSQL volume already exists but POSTGRES_PASSWORD is missing from .env`**: the `.env` lost the password that opens `trinity_postgres-data`. Restore the original value from your `.env` backup; a new one cannot open the data.
- **Hosted upgrade lands on an empty database / `setup_required`**: `grep '^DATABASE_URL' .env` shows no line while `trinity-data/trinity.db` exists, so the stack booted the empty bundled PostgreSQL. Add `DATABASE_URL=` (empty) and re-run `start.sh --hosted`. The SQLite file was never touched.
- **`trinity-do-create.sh` asked for no Claude token, or agents cannot run after a fresh install**: the v1.0.0 script no longer takes one (#2867). Sign in and finish the **Connect Claude** step. The "That is an API key" refusal exists only in the v0.9.5 script.
- **`--cloud aws` / `--cloud vultr` rejected**: the checkout is v0.9.5 or older.
- **AWS: site unreachable after a stop/start**: the public IP changed. `systemctl status trinity-ip-refresh.timer`, `cat /etc/trinity/public-ip`; allow five minutes, or run `start.sh --provision --cloud aws --refresh-ip`. An Elastic IP avoids it. **`/setup` says "That instance ID does not match this server"**: use the `i-…` value from the EC2 console; the claim file is `trinity-data/setup-claim` and is gone once an admin exists.
- **`trinity-system` never created on a 2-vCPU host**: it asks for 4 CPUs and Docker refused. Fixed by #3184 (limit capped at the host CPU count; grep `[#2318]`).

### v1.0.5: backend refuses to boot on SQLite, 403 `external_mcp_access_off`, 403 `terms_required`, `ops_owner_not_admin`, agents waking unasked

Only on an instance running v1.0.5 (`/api/version` says `1.0.5` or a `1.0.5-rcN`).

- **Backend unhealthy, uvicorn workers respawning, log says `Refusing to start: … SQLite reached end-of-support`** (#4175): the install has data in `trinity.db`. Stop `backend scheduler`, get the new backend image, run `docker compose <-f …> run --rm backend python -m db.sqlite_to_postgres`, remove any `DATABASE_URL=` line, start. `Refusing to start: PostgreSQL has no users and this install has a SQLite database` is the same condition seen from the PG side. To stay on SQLite for one release: `DATABASE_URL=` **and** `TRINITY_ALLOW_SQLITE=1`. (v1.0.5–v1.1.0 only; v1.1.1 retired the switch — copy the data.) `POSTGRES_PASSWORD must be set in .env` on a dev or prod stack = run `start.sh` once (it generates it).
- **`start.sh --hosted` stops with `the ingress network … cannot be created`** (ent#873): `TRINITY_PROXY_PREFIX=<free /24>`. **Backend exits at import with `TRUSTED_PROXIES entry …`**: fix the entry; loopback and the platform networks are never valid. **`trinity-frontend` restart-loops `render-nginx: TRINITY_PROXY_GATEWAY…`**: the prefix must be three octets.
- **MCP client gets 403 `external_mcp_access_off`** (ent#1101): fresh install — turn on Settings → MCP Keys → External MCP access (`PUT /api/settings/mcp-external-access {"enabled": true}`). **503 `external_mcp_access_unverified`**: the mcp-server cannot ask the backend (down, or `INTERNAL_API_SECRET` unset). `:8080` unreachable from off-box at all: `MCP_BIND_ADDRESS=127.0.0.1` in `.env` — use `/mcp` through the web UI.
- **Every browser sign-in shows a terms screen / API answers 403 `terms_required`** (ent#1107): expected once per person after the upgrade; `PUT /api/terms {"required": false}` disables it. This agent's `POST /token` is never gated.
- **`ops` key answers 403 `ops_owner_not_admin`** (#3180): its owner is no longer an admin; re-mint under a service admin (`docs/migrations/OPS_KEY_OWNER_ADMIN_2026-10.md`). **`ops_write` 409 `ops_write_would_mint_key`**: a person must start that agent once.
- **A `user`-key integration gets the interactive refusal** on share / access-request decide / credentials import / subscription assign / channel binds (ent#719): those routes are JWT-only now; **403 `person_required`** on ~34 more routes means an agent or system key where a person is required.
- **Agents spend turns right after every answered ask or delegated run** (ent#1108 / ent#1102): the new default. `PUT …/operator-resume {"mode": "off"}` per agent or `wake_on_ending_default=false` fleet-wide. A burst at boot is pending wakes being re-dispatched once (`0117`).
- **An agent answers every MCP call 401 right after creation** (#4259 race, pre-fix rows): the orphaned-key sweep revoked a just-minted key; `UPDATE mcp_api_keys SET is_active = 1 WHERE id = …` per `docs/migrations/ORPHANED_KEY_SWEEP_RACE_2026-11.md`, no restart needed.
- **`ADMIN_PASSWORD` in `.env` no longer takes effect** (#3825): the password was changed in-app since that value was applied (`ADMIN_PASSWORD not re-applied … set a different value and restart`). Set a *new* value.
- **Scheduler pegs a core and grows until OOM around a DST fall-back** (#3940): APScheduler 3.11.0; rebuild the scheduler and backend images (3.11.3).
- **`sync_diverged` / `_db-backup` / `_log-archive` items vanish on their own**: expected (#3254) — platform alerts end when the condition clears.
- **Skills library re-syncs and re-injects right after boot** with `followed the bundled pin` in the log (ent#529): the default source moved to the new bundled tag; hold it with `TRINITY_DEFAULT_SKILL_SOURCE_REF`.
- **SSH into an agent stopped working from another machine** (ent#1168): new and recreated agents publish SSH on `127.0.0.1`. Use the jump command the grant returns (`ssh -J you@host -p PORT developer@127.0.0.1`), or set `AGENT_SSH_BIND_ADDRESS` to the VPN address (and `SSH_HOST` to match), then recreate the agent. **Agent start fails `cannot assign requested address`**: that interface is not up on the host (e.g. Tailscale down). **Password login refused**: by design — the `developer` password is locked; key only.
- **An orchestrator's spawned or created agent gets 403 `template_source_not_allowed`** (ent#591): the instance has a template allowlist (`GET /api/settings/agent-creation-allowlist`); add the source or create as a person.
- **A peer call that used to work now stops at a skill load with `skill_not_granted`** (ent#925): the in-container check now catches prose requests too. Grant the pair from Settings → Agents drift list.
- **Scheduled runs changed model or cost after the upgrade** (ent#1202): platform-started turns use the agent's stored `default_model`, seeded from its template; change it in Agent Settings → Model (`PUT …/model` persists now).
- **Share-invite email has no link** (ent#1255): `FRONTEND_URL` is empty; set it and recreate the backend.
- **Help widget or `ask_trinity` missing**: `BUG_REPORTING_ENABLED` / `ASK_TRINITY_ENABLED` false or `DO_NOT_TRACK` set (#4499) — `curl …/api/version | jq .help`.
- **A Pull on an agent built from `repo@<tag>` answers 400** (#4470): expected — the agent is pinned to that release; re-create it from a new tag to move it.
- **Operator-queue item on `trinity-system`: "N agents running an old agent image" / "The agent base image is older than the platform"** (#4483, rc4): expected after any upgrade that changed the base image. Rebuild or re-pull the image if the text says it is older than the platform (`build-base-image.sh` / `start.sh --hosted`), then stop/start the named agents (`/rebuild-agent`, or `POST /api/ops/fleet/restart`); the alert ends itself within 10 minutes of the last one. No alert does **not** prove the fleet current: `docker logs trinity-backend 2>&1 | grep '\[fleet-image\]' | tail -5` shows `could not check` when Docker or the image's version label was unreadable.
- **`ask_for_credential` refused `role_cannot_open_agent`** (#4579, rc3): neither the primary nor the owner can open the agent's secret field — share the agent with the primary, or fix its ownership.

### v1.0.6 / v1.1.x: update stops on a port change, "did not verify", `/health` 503, frontend restart loop, sign-in code missing, OpenCode and model-source errors

Only on an instance running the named version or newer (`/api/version`).

- **`trinity update` / upstream `update.sh` stops with `the target would change where services are published` and `MOVED … -> [none]`** (v1.0.6, #4739): expected once when coming from v1.0.5 or earlier. Confirm `vector` and `otel-collector` are the only services listed, then re-run with `--accept-port-change`. Nothing was built or recreated.
- **Update ends "The update did not verify", exit 1, on an install started with plain `start.sh`** (#4934): if the line above says `references no hashed /assets/ bundle`, the update is applied — check `docker exec trinity-backend printenv VERSION` and do not roll back.
- **A monitor on host `:8686`, `:8889` or `:13133` went dark** (v1.0.6): those ports are no longer published. Vector: `docker exec trinity-vector wget -q -O - http://127.0.0.1:8686/health`; collector metrics: `trinity-otel-metrics:8889` from a container on the platform network, or publish the port yourself in a compose override.
- **Backend container `unhealthy`, `/health` answers 503 with a `migrations` block** (v1.1.0, #4809): the database schema is behind the image. Read `docker logs trinity-backend | grep -i alembic`; `curl …/health/ready | jq .checks` names a dependency that is down (`database`, `redis`, `docker`).
- **`trinity-frontend` restart-loops with `render-nginx: TRINITY_CLIENT_HEADER_BUFFER_SIZE must be …`** (#4961): set it to `8k`, `16k`, `32k` or `64k`. `400 Request Header Or Cookie Too Large` behind a sign-in proxy: raise it.
- **A sign-in code never arrives and is not in the log** (v1.0.6): `curl …/api/auth/mode | jq .email_code_in_log` is `false` on prod and hosted by design. Sign in through Admin Login and configure Resend or SMTP; `Email not sent to …` in the backend log names what the provider lacks. On v1.1.1, `verification email not sent: the instance-wide limit …` means `VERIFICATION_EMAIL_MAX_PER_MINUTE` was hit.
- **`[LoopHealth] event loop blocked N ms … at <file:line>` in the backend log** (#4677): a worker stalled; the line names the blocking call. Report it upstream with the stack; tune `EVENT_LOOP_STALL_THRESHOLD_MS` or set `EVENT_LOOP_PROBE_ENABLED=false` if it is only noise.
- **A fresh v1.1.0 install has no example agents**: expected (#4822) — `cornelius` and `corbin` only. Set `TRINITY_DEFAULT_SYSTEM_MANIFEST=bundled` before first-time setup for the starter fleet.
- **A sidecar or agent that reached a platform port through the host address now times out on a provisioned host** (#4755): `iptables -L TRINITY-FW -n` shows the two `ctstate DNAT` drops. Use the container's name on a shared Docker network. `trinity-docker-firewall` failing with `rebuild refused; the previous rules are untouched` leaves the old rules in force.
- **Scheduled runs moved to Sonnet 5.5 after the v1.1.0 upgrade** (#4758): no platform default was saved, so the new one applies. Save one in Settings, or set the agent's model. An agent that did *not* move despite having no model of its own: #5077 — set it by hand.
- **A schedule exists but never fires**: read `will_fire` / `held_by` / `will_fire_reason` on the schedule (#4910). `agent_stopped` and `autonomy_off` are the usual ones; on v1.1.1 `schedule_creator_lost_access` means the person who created it no longer has the agent — the owner disables or takes it over.
- **`/chat` or `/task` refused for a stopped agent, or 503 + `Retry-After` for a starting one** (#4908): start the agent; the refusal replaces a run that used to fail later.
- **403 `turn_refused` "… its guardrails are not running"** (#4743): Claude Code in that agent is under server-managed settings that skip Trinity's hooks; the `managed-hooks-skipped-` alert on `trinity-system` names the agents. Only the owner can use it until that is resolved in the Claude organisation's settings.
- **One `visitor-shell-default-<agent>` alert per agent after the v1.1.1 upgrade** (#5211): existing agents kept the shell for visitor turns. Turn `visitor_shell` off in the agent's guardrails unless visitors need it, then end the alert.
- **A connector integration gets 422 `connector_field_not_allowed`** (#5258): send only `message` and `caller_wait_ms`. **A connector call answers `queued_timeout` with a `run_id`**: the run outlived the wait — read it with the receipt route or the `get_result` tool; a retry with the same key starts no second run.
- **An orchestrator's agent key gets 403 `owner_tier_path` or fewer execution rows after v1.1.1** (#5377): the key has the full view only on its own agent and its owner's agents it may call.
- **An approval answers 403 `not_addressee` for an admin** (#5209): it is addressed to the primary. Re-address it (`POST /api/operator-queue/{id}/readdress`) or have the primary answer.
- **Creating an agent answers 400 `runtime_not_configured`** (v1.1.1): OpenCode was chosen (or is the instance default) and no provider is configured — `GET /api/settings/opencode-provider` shows `ready` / `fix`.
- **An OpenCode agent reads unhealthy with "Runtime start check: …"** (#5360): its test turn stalled, failed or was refused — `docker logs agent-x | grep '\[OpenCode\] start check'`; usually the provider key, base URL or model. `OpenCode model '…' is on provider '…' but no key is configured` says which.
- **A turn says "This agent lost its connection to the included models after an update. Restart the agent to fix it."** (#5462): stop and start the agent from Trinity; if a rebuild is refused `model_source_not_loaded`, restart the backend first.
- **Push or Pull answers 423** (#5442): the untracked-file guard could not protect the agent's untracked files and refused; read `docker logs agent-x` for `held file could not be put back`.
- **Private-access join stuck or failed** (#4869): `cat <data>/tailnet-state/state.json` (`reason`, `fix`) and `journalctl -u trinity-tailnet-switch`; `systemctl status trinity-tailnet-switch.path` shows whether requests are picked up. `needs_https`: turn on HTTPS certificates for the tailnet. `tailscale is not installed on this host`: install it, then retry.
- **Backend refuses to start on SQLite even with `TRINITY_ALLOW_SQLITE=1`** (v1.1.1, #5236): the switch is retired — run the copy (`python -m db.sqlite_to_postgres`).
- **The UI still serves the old frontend packages after the v1.1.2 update on a dev-compose install**: run `docker compose up -d -V --no-deps frontend` once (v1.1.2 item 1).
- **An OpenCode turn is refused naming a provider and "Your own model provider" after v1.1.2** (#5428): the address was in the agent's `.env`, which no longer counts. The owner sets it in the agent's Settings → General (or `PUT …/opencode-provider`), stops and starts the agent, and removes the `.env` line.
- **A scheduled or channel turn no longer loads a file it mentions** (v1.1.2, #5485): mentions expand only in the owner's or an admin's own words; name the file read as an instruction.
- **A Trinity push no longer runs a pre-commit / husky hook, or git-lfs files are missing on the remote** (v1.1.2, #5434): expected — Trinity's own git runs no repository hook. Run the hook's work in the turn, or push lfs objects from a turn.
- **A shared person no longer sees a reminder someone else set, or cancel answers 404** (v1.1.2, #5502): reminders follow their setter; the owner and admins see all.
- **`POST …/schedules/{id}/email-me` answers 422 `email_unavailable`** (v1.1.2, #4970): the instance cannot send mail — configure Resend or SMTP.
- **Runs are refused 403 `turn_refused` on Codex or Gemini agents, or a channel agent stopped running its scripts, right after `allowed_tools_enforcement` was turned on** (#5432): the run carries a tool list. Widen or clear the list on that schedule / channel, or set the setting back to `off`.
- **"Connect my computer" refuses**: external MCP access is off (`GET /api/settings/mcp-external-access`), the code is older than 10 minutes or already used ("Get a new code"), Redis is down, or the computer cannot reach `/api/mcp/connect` (tunnel rules, firewall). 429 `connect_rate_limited` carries `Retry-After`.

### Agent 503s on its first turn / hooks not running / Codex 401s — stale base image

All three are image-side fixes in v0.9.5 that need `build-base-image.sh` **plus** a cold recreate:

- **`Exec format error` on arm64** (#2537): `docker exec agent-x claude --version` fails — the old image silently shipped a 500-byte stub; the new build fails instead of shipping one.
- **`GUARDRAILS: ERROR — … MISSING / WRITABLE`** in `docker logs agent-x` (#2299): stale image or a tampered `/etc/claude-code`; no guardrail hooks run until rebuilt.
- **Codex API-key agent 401s every turn** (#2208/#2333): `codex exec` reads `$CODEX_HOME/auth.json`, not env; grep `[Codex] could not write API-key auth.json`.
- **An agent pegging a CPU in `credential_sanitizer`** (#2398): quadratic key test on the old image, 40s per key.
- **Playbooks / `/` popup show "No description available"** (#2850): the skill uses Claude Code's comma-separated `allowed-tools: Read, Bash` form, which the old image's scanner rejected, dropping every field. The warning repeats on every skills listing (`GET /api/skills/library`, the agent Skills tab).

v1.0.0 adds four more (already present on the `-aws.N` pre-release), same remedy:

- **Every Gemini turn fails at argument parsing** (#2971), or **`claude-opus-5-5` answers 400 `model_unsupported`** (#3013): the image predates the `gemini-cli@0.62.0` / Claude Code `2.1.281` pins. `docker exec agent-x claude --version` must be ≥ 2.1.280. A refused model is no longer treated as an auth failure, so it stops rotating subscriptions.
- **Agent container Up but the agent server is dead right after boot, OTEL enabled** (#3106): FastAPI 0.142 auto-telemetry. A recreate alone rescues an old-image agent (the backend injects `OTEL_SDK_DISABLED=true`); the rebuild fixes it properly.
- **A gated skill runs without approval, or every gated turn fails closed** (ent#752): `docker exec agent-x curl -s localhost:8000/health | jq .skill_gate_hook` should be `ok`. `missing` = old image.
- **Agent stays behind origin with pull sync on** (ent#703): no `pull loop started` line in `docker logs agent-x` means the old image.

Also fixed image-side in the last 1.0 stretch (after `-aws.2`), same remedy:

- **Credentials you injected revert on every restart** (#3710): the old `startup.sh` copied the template `.env` seed over the workspace `.env`; the 1.0 image only seeds when absent (`Seeding .env if absent...`).
- **Skills tab shows a gated skill as "not enforced"**: the agent `/health` has no `skill_gate_hook` (`predates`) — old image.
- **A failed turn says "no diagnostic output — most likely OOM"** for what was really an API error such as content filtering (#3340); concurrent runs show each other's tool output (#3712).
- **A renamed agent's heartbeat / pull workers 403** (#3813): stop and start it once (cold); a start of a running agent does not repair `AGENT_NAME`.

v1.0.5 image, same remedy:

- **An npx-launched MCP server dies with `NODE_MODULE_VERSION 115`** (#3886): the image moved to Node 24; the new `startup.sh` drops `~/.npm/_npx` once (`[startup] Node major changed (20 -> 24)`), but a project's own `node_modules` needs `npm rebuild`.
- **A container-level proxy or custom CA stops reaching Claude Code** (ent#1001): the routing env is pinned by `/etc/claude-code/managed-settings.d/60-routing-env.json`; `GUARDRAILS: ERROR — could not pin the routing env` in the agent log = the pin is the image's empty one. Values in the agent's `.env` for `HTTPS_PROXY`, `ANTHROPIC_BASE_URL` and friends are logged `ignoring <KEY> from .env` and never applied.
- **A gated agent runs `claude -p` / `codex exec` from Bash** (ent#1002): old image; the new one refuses with `starting a coding-agent CLI … on an agent with gated skills`.
- **A non-owner's "remember this" lands in the shared auto-memory** (#4156): old image ignores the `disable_auto_memory` flag.
- **Cancelling a Gemini run stops the whole container** (#4064), or **a hung Gemini chat never ends** (ent#1003): old image.
- **`setup.sh` killed mid-run by the orphan sweep**, or no `~/.trinity/setup-status.json` / compat check F-014 (#4002): old image. Do not `exec` the last step of `setup.sh`; it drops the protection.
- **A per-task `max_turns` higher than the owner's cap is honoured** (#2328): the backend clamps it since #3970, the image enforces `min()` since #3969.

v1.1.0 / v1.1.1 image, same remedy:

- **A 5.6 model answers `model_unsupported`, or runs step down to Sonnet 4.6** (#5404 / #4758): `docker inspect -f '{{index .Config.Labels "trinity.claude-code-version"}}' agent-x` is empty or below `2.1.354` — old image.
- **A skill's shell lines still execute** (#4929): `/etc/claude-code/managed-settings.d/55-skill-shell.json` is missing in the container.
- **409 `agent_image_outdated` on a non-owner chat turn** (#5438): the image predates v1.1.1.
- **Uploaded documents or conversation history still get committed to the agent's repository** (#4753 / #5442): `docker exec agent-x grep -c keep_untracked_files /app/agent_server/utils/untracked_guard.py` fails on an old image.
- **Guardrail reporting state `never`** (#4425): no `/logs/.guardrails-forwarder.json` in the container.
- **Container "Up" while every dispatch fails** (#4811): the old image keeps a container alive after its agent server died; the new one exits and restarts.
- **`OpenCode CLI is not available in this container`**: `docker exec agent-x opencode --version`; an image older than v1.1.0 has no OpenCode.
- **A Python script that imported modules from the folder it was started in breaks after the recreate** (#5257): expected on the v1.1.1 image — run it as a module or set `sys.path`.

v1.1.2 image, same remedy:

- **An agent restarts by itself and loses its running turn; `docker logs agent-x` shows `SIGKILL cgroup orphan: pid=0`, exit code 137 and a climbing restart count** (#5494): the old image's process clean-up signalled its own group. The new image logs `[OrphanSweep] skipped 1 cgroup entry with no pid in this container (listed as 0): not a signal target` instead.
- **The Trinity plugin or `.mcp.json` from its template is missing after a start** (#5418): the old image's clean-up could stop those start steps.
- **`docker exec agent-x stat -c '%U' /app/agent-server.py` prints `developer`** (#5427): old image; the v1.1.2 image prints `root`. A `setup.sh` that writes under `/app` fails on the new image — write under the home instead.
- **The v1.1.2 file rules for Codex login files and run records do not apply yet** (#5505 / #5506): old image.
- **`allowed_tools_enforcement` is on but a Claude Code run still uses tools outside its list** (#5432): old image.

### Agent shows "Up" but no request completes (wedged agent server)

Issue #2455/#2503 (v0.9.5, image-side). `faulthandler` is armed at agent-server start; an auto-dump `[Diagnostics] THREAD DUMP — <reason>` fires from the stuck-reader branches, and a loop watchdog logs `[Diagnostics] EVENT LOOP STALLED — no beat for Ns` (re-dumps every 5 min, then `event loop RECOVERED`). Trigger one by hand with `docker exec agent-x kill -USR1 1` — every thread's stack goes to the container log, frames only, no restart. Read the dump, restart the agent, file the dump.

### Executions FAILED with 503 / "queued" rows / watchdog text changed

Issue #904 / #2433 / #2435 (v0.9.5). Outbound agent calls are capped per uvicorn worker by `BACKEND_AGENT_CALL_LIMIT` (8; prod runs 2 workers by default, `BACKEND_WORKERS` since v1.1.0 → 16 fleet-wide). A call over the cap **parks**; since #2435 a parked call is registered in-flight (`execution:inflight:{id}`, 60s TTL) so the watchdog no longer false-fails it, its `started_at` is re-stamped at dispatch (admission kept in `queued_at`) so the park does not spend the run's budget, and it is cancellable (→ `CANCELLED`, never `FAILED`). Waiting past `BACKEND_AGENT_CALL_QUEUE_TIMEOUT_S` (3600; `0` = forever) gives an honest **503 / FAILED** row. Raise the cap on a large fleet with many concurrent schedules; `>5s` queue waits log a warning (`[InflightDispatch]`), and `CleanupReport.dispatch_inflight_skipped` counts withheld rows. The orphan error text is now `Execution not tracked by agent '<name>' (not running, not pending, not recently completed) …` — update any grep for the old `Execution completed on agent but status not reported`. v1.0.0 (#2947) the agent retains each turn's terminal under `~/.trinity/retained-results/` (6h, 50 files) and the watchdog claims it after a backend restart instead of failing the row: the orphan text gains `, no retained result`, and a recovered row logs `[Watchdog] retained`. Needs the rebuilt base image. Two new refusals in the same area: **403 `inter_agent_depth_exceeded`** (an agent-to-agent chain passed `inter_agent_max_chain_depth`, default 8; raise it with `PUT /api/settings/ops/config` if the chain is legitimate) and, on pull-pilot agents only, **422 `effect_unguarded`** (an outbound effect without an execution id, i.e. an old image without the `X-Trinity-Execution-Id` header; alert prefix `effect-unguarded-`). A sync chat whose result is `is_error` is now 502 / FAILED rather than a success carrying partial text (#3153), and a failed async run no longer replays its idempotency receipt (#3245). Also: a FAILED row is labelled `TIMEOUT` only when elapsed ≥ limit − 30s (#2752; earlier transport timeouts get `NETWORK` with the real cause); watchdog-swept rows record `duration_ms = NULL` instead of a fabricated value (#2434 — a >24.8-day value used to overflow PG `int4` and roll back the **whole** sweep batch, freezing every stale row fleet-wide while logging success; the upgrade boot self-heals it); `QUEUED` as a non-terminal status appears only for agents in `PULL_MODE_PILOT_AGENTS` (#2513). v1.0.5: a sync `/task` that hits the turn cap answers **422 with `X-Trinity-Error-Code: max_turns`** (was a 503), RETRY-001 never retries it (`stopped at its turn limit; not retrying — a retry repeats it`), an idempotent replay returns the stored 422, and neither a turn cap nor a "Prompt is too long" 503 counts as a credential failure any more (#3988 / #3993 / #3984). The default cap is 200 turns on the new image (ent#471). A refused pulled turn on a pilot now walks every subscription in place under one claim (#3487). A queued row whose wait passes `queue_stall_alert_minutes` (30) files a `queue-stall-` alert under the agent with `wait_reason` (`capacity|backlog_drain|agent_busy|worker_claim|conversation_busy`); grep `[#4257] queue head blocked`.

### Skills source sync red / operator-queue flood from `_skills-sync`

- **`refusing tag 'v0.2.0' … pinned tag must not move`** in `GET /api/skills/sources` `last_error`: on a build before #2551 this is an annotated-tag false positive — update. On a current build the tag really moved: `PUT /api/skills/sources/{id}` with a new `ref`, then `POST …/sync`. The bundled catalog pin is `trinity-skills v0.2.0` at v0.9.5 and `v0.5.0` at v1.0.0 (#3123 / #3430), for **fresh installs only** (`TRINITY_DEFAULT_SKILL_SOURCE_REF`); existing instances keep their row. v0.3.0 drops `add-backlog`, `add-project-management`, `add-canon` and `add-orchestrator` and adds `update-dashboard`; v0.4.0 / v0.5.0 add `project-status` / `update-status`. Since v1.0.0, `POST /api/skills/sources/apply` registers-or-updates a source keyed on its URL (`url` required; `name`, `ref`, `ref_type`, `enabled`, `priority`; 201 created / 200 updated|unchanged / 409 `ambiguous_source`; admin, agent keys rejected) and backs the `register_skill_source` MCP tool. **v1.0.5 (ent#529, Alembic `0107`): the seeded default source that no admin ever retargeted now follows the bundled pin forward at boot** (`skills library: default source <id> followed the bundled pin <from> -> <to>`, audit `skill_source_follow_bundled_pin`), then syncs and fleet-re-injects. To hold a pin, set `TRINITY_DEFAULT_SKILL_SOURCE_REF=<current tag>` in `.env` or retarget the source once (any admin edit of url/ref clears `follows_bundled_pin`). The pin is `v0.5.5` at v1.1.1 (#4930), so an untouched default source moves and re-injects on that upgrade.
- **"Legacy skills-library adoption refused" items piling up**: before #2777 the refusal filed one row per *sync*; now one per refused URL. A steady-state `low` item means a lingering `skills_library_url` row — add that repo as a source, then delete `skills_library_url` / `skills_library_branch` from `system_settings`. Matching is by normalised repo since #2764.
- **Assigned skill missing from the `/` popup**: the assign response now carries `delivery.status` (`injected|partial|pending_start|in_progress|not_delivered`, #2704) — `pending_start` = agent stopped; `not_delivered` / `docker_unavailable` → check `DOCKER_GID`. v1.0.0 adds `conflict` (#2914): the agent already has its own `.claude/skills/<name>/`, which a library skill never overwrites and a manual Sync does not override; rename or remove the agent's copy. `POST /api/agents/{name}/start` now returns `skills_injection` / `skills_result` (#2991), and a deprecated library skill still assigns but carries `delivery.skills[name].warnings` (ent#672).
- **Skill assignment by an agent 403s with `skill_management_not_permitted`** (v1.0.0, ent#596): the calling agent has no `skills.manage` grant, which it needs even for its own skills. See [Self-change grants](#self-change-grants-and-person-only-routes-v100-ent164--ent596--2996).

### Operator answered an ask, nothing happened / subscription tile says LIMIT but agents work

- `GET /api/agents/{name}/operator-resume` — the answer-wakes-parked-agent hook is off by default (#2312); `PUT {"enabled": true}` (costs a run per answer). v1.0.5: **on** by default for the whole fleet (ent#1108) and a delegated run's ending wakes its caller (ent#1102); `PUT {"mode": "off"}` per agent, or `wake_on_ending_default=false` in `system_settings` for the fleet. A wake that found the agent stopped is re-dispatched once on its next start (`operator-resume: re-dispatched N of M pending wake(s)`). An approval `respond` rejected with **422** and a list: send one of `offered_options` verbatim (#2376). On v1.0.0 a **403 `person_required`** means the caller is not a person (use a JWT or the person's own `user` key), and a **409 `item_diverged`** means the agent's file copy changed since it was filed.
- **An agent's ask vanished or reads `replaced` / `withdrawn`** (v1.0.0): agents can now replace one of their own pending asks (`ask_operator` with `replaces`, Alembic `0097`; 409 `replaces_ended`, 409 `already_pending` for an identical pending approval) or withdraw one (`withdraw_ask`, `POST /api/agents/{name}/operator-queue/{request_id}/withdraw`, self only; no wake-up). An expired non-gate approval reads "Expired — whether the action went ahead is unknown" (`disposition_reason='outcome_unknown'`, ent#844). Pending lists sort oldest first (#3679).
- Subscription "limit" with working agents: read `auth_failures_24h` / `token_status` on `GET /api/agents/subscription-pressure` — since #2354 an auth failure is not a rate limit; fix the token and `POST /api/subscriptions/{id}/usage/refresh`. Agents restarting after you registered a subscription on an instance without `ANTHROPIC_API_KEY` is the expected #2741 adoption wave. The reverse, where an exhausted subscription reads ~1% used and auto-switch *prefers* it, was the #2419 parse bug. After upgrading, the first sweep may file critical `_sub-headroom` items for every over-limit subscription. A reading above 100% logs the raw header at INFO.
- **A long turn killed at exactly 300s right after a subscription switch** (`stop_reason=tool_use`, billed, discarded): fixed by #2789. The SUB-003 auto-retry now gets the turn's *remaining* `execution_timeout_seconds` instead of the 300s reader-race ceiling. A clamped retry budget is logged at WARNING. A retry that used its whole allowance is no longer mislabelled `NETWORK`.
- **"Reached its usage limit" while other subscriptions had headroom** (#3470, v1.0.0): SUB-003 now walks **every** subscription, then the platform API key, re-issuing the same execution with a per-spawn credential; the assignment is kept and the container is not restarted. A refused key is skipped for 2h (auth/billing) or 5 min (429). Grep `\[#3470\]` in the backend log; `did not apply the per-spawn credential (image predates it)` means a pre-1.0 agent image (falls back to commit-and-retry).
- **Workspace mic missing, or voice input fails** (#2695/#2696): the mic only renders when the ElevenLabs key actually has `speech_to_text` permission. `/stt` now returns a classified error: 503 for permission/auth/quota (operator action needed), 429 for rate limit, 422 for unreadable audio, 502 for provider errors. `GET /api/settings/elevenlabs` (admin) carries `stt_last_failure` (status word + category, 24h), which Settings → Voice also shows.
- **Chat/task 422 naming the `model` value** (#2796): the request's `model` matched no known family (see [API Access](#api-access)). Send a blank value to use the platform default.
- A room that died at N/N and cannot be reopened: `GET /api/enterprise/room-budget-defaults`, raise via PUT (human admin token) — the existing room stays closed. `set_canvas` 409 "already has 100 canvases": `clear_canvas` / bulk-delete, or raise `CANVAS_MAX_PER_AGENT` and `compose up -d`.

### Backend not responding

```bash
./scripts/run.sh "sudo docker logs trinity-backend --tail 100"
./scripts/run.sh "sudo docker restart trinity-backend"
sleep 5
./scripts/run.sh "curl -s http://localhost:${BACKEND_PORT:-8000}/health"
```

### Backend flaps to `unhealthy` during scheduled-batch windows

Issue #1230 — with only 2 uvicorn workers, scheduled-batch windows leave them GIL-contended, so a `/health` probe can wait out the timeout and 3 aborts would flip the container to `unhealthy` even though `/health` served 200s throughout. A consumer of Docker health (autoheal, `depends_on: service_healthy`, LB drain) could then restart the backend mid-batch and orphan in-flight executions. The prod healthcheck is now relaxed — `timeout: 30s`, `retries: 5`, `start_period: 60s` — to absorb the spike while a genuine outage (all probes fail) still trips after ~5 intervals. If you see brief `unhealthy` flaps that self-recover, confirm the probe is using these values rather than the old 10s timeout.

### Whole fleet returns 401 after a config change

Issue #1159 — every agent's in-container `:8000` token is derived from `AGENT_AUTH_SECRET`. If that secret was rotated, regenerated, or (in prod) not forwarded into the backend, **all** running agents 401 at once.

```bash
./scripts/run.sh "grep -E '^AGENT_AUTH_SECRET=' ~/trinity/.env"
./scripts/run.sh "sudo docker logs trinity-backend --tail 100 2>&1 | grep -iE 'agent_auth|401|auth secret'"
```

Restore the original secret if it was changed; recreating the agent containers re-derives tokens from the current secret. See [Agent Auth Secret](#agent-auth-secret-issue-1159).

### Disk space

```bash
./scripts/run.sh "df -h /"
./scripts/run.sh "sudo docker system df"

# Reclaim images and build cache — safe, touches no container
./scripts/run.sh "sudo docker image prune -f"
./scripts/run.sh "sudo docker builder prune -f"
```

**Do not reach for `docker system prune` on a Trinity host.** It removes every *stopped* container, and a stopped agent's container is how Trinity knows the agent exists: the workspace volume survives, but the agent drops out of the roster until it is recreated. `--volumes` deletes agent workspaces outright. Run it only when every agent you want to keep is running, and never with `--volumes`.

### Out of memory

```bash
./scripts/run.sh "free -h"
./scripts/run.sh "sudo docker stats --no-stream"
```

### Redis won't start or backend can't connect

Issue #589 — Redis requires both `REDIS_PASSWORD` and `REDIS_BACKEND_PASSWORD`. Compose fails to render without them.

```bash
./scripts/run.sh "sudo docker logs trinity-redis --tail 30"
./scripts/run.sh "grep -E '^REDIS_(PASSWORD|BACKEND_PASSWORD)=' ~/trinity/.env"
```

- **Empty values:** re-run `./scripts/deploy/start.sh` on a **fresh install** to auto-generate them.
- **Empty values with an existing `redis-data` volume:** see `docs/migrations/REDIS_AUTH.md`. Re-keying populated Redis locks the backend out.
- **`WRONGPASS` in healthcheck:** the `backend` ACL user can't authenticate. Check that `REDIS_URL` in backend env matches `REDIS_BACKEND_PASSWORD` (compose builds it automatically; don't override).

### Backend can't reach Docker socket

Issue #874 / #1131 — backend runs as UID 1000 and joins the socket's group via `group_add`. If `DOCKER_GID` is wrong, Docker SDK calls fail silently. The GID must match what a *container* sees on the socket, not just the host `docker` group — on Docker Desktop / Colima / Rancher / rootless that's **GID 0**, not 999.

```bash
# What GID does a container actually see on the socket? (authoritative on every runtime)
./scripts/run.sh "sudo docker run --rm -v /var/run/docker.sock:/var/run/docker.sock alpine stat -c '%g' /var/run/docker.sock"
# Host docker group (matches the above only on a native Linux daemon)
./scripts/run.sh "getent group docker | cut -d: -f3"
# Compare with .env
./scripts/run.sh "grep DOCKER_GID ~/trinity/.env"
```

Re-run `start.sh` to auto-detect (it probes the container's socket GID), or set `DOCKER_GID=<gid>` manually and `docker compose up -d` again.

### Scheduled runs silently skipped while git sync is failing

Issue #1808 — the per-agent `freeze_schedules_if_sync_failing` flag is now actually enforced: when an agent's git sync is red and the flag is on, the scheduler pauses that agent's scheduled executions (previously the flag existed but did nothing). The hold is surfaced in the Schedules tab (#1798) and in reminder dispatch (#1807). If an agent's schedules stop firing:

```bash
# Is the freeze flag on, and is sync actually failing?
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/git/freeze-schedules-if-failing | jq
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/git/status | jq
```

Fix the sync failure (or toggle the flag off via `PUT` on the same endpoint) and schedules resume.

**Second freeze trigger and a verdict endpoint (v1.0.0, ent#706).** Red and frozen are no longer the same thing:

- **State** is `green | yellow | red | unknown`. Red: the last sync failed (even once), a work agent diverged or dirty for more than 24h, or auto-sync on with no heartbeat for 7 days. Yellow: a work agent diverged for 24h or less, or a deployment diverged at any age. A work agent is one that pushes (`source_mode=0` or `auto_sync_enabled=1`).
- **Freeze** needs the flag on **and** either the old rule (3 consecutive failed polls, ~180s) or a work agent diverged from origin for more than 24h with an observation under 15 minutes old.
- A frozen run is skipped with a `skip_reason` such as `Git sync frozen: diverged 0 behind / 7 ahead for 26h`, and one `sync-diverged-<agent>-<diverged_since>` operator-queue item is filed per episode under the agent. It does not auto-resolve on v1.0.0. v1.0.5 (#3254): `sync_failing`, `sync_diverged` and `git_bloat` are one subject-keyed row per agent that the platform **ends on recovery** (a successful sync, `diverged_since` clearing, size under threshold), re-read every 6 h.
- Ask `GET /api/agents/{name}/git/sync-state` rather than `git/status`: it returns `state`, `reason`, `recommendation`, `freeze` and `freeze_cause`. Fix by pushing, pulling, or enabling auto-sync.
- A failing **pull** never turns the agent red by itself; it shows only in the pull columns of `sync-state` and in `docker logs agent-x | grep -E 'pull( loop)?:'`. The pull never runs while an execution is running or queued (`skipped`, `execution in flight`). Writes made through the Files API, the web terminal or `docker exec` during the integrate window can be lost.
- `refused: source-mode on main` in the sync error means auto-sync is on for a deployment: turn auto-sync off. A `Git token can't push` item (`cause=push_denied`) means the token lacks Contents: write and will not recover on its own.
- Existing agents are **not** moved to a working branch, and retrofitting one is not supported yet. Do not hand-edit `source_mode`. Runbook on the server: `docs/migrations/AGENT_WORKING_BRANCH_DEFAULT_2026-09.md`.

**Sync-health timing and load (#2742, v0.9.5):** the poller now runs on **one** uvicorn worker, holding a Redis lease on `synchealth:leader`. Each failed poll increments `consecutive_failures`, so `sync_failing` now appears after **~180s** instead of ~90s. If Redis is down, every worker polls, as before. Each poll runs a credentialed `git fetch` in every git-enabled agent. On a large fleet, raise `SYNC_HEALTH_POLL_INTERVAL_SECONDS` (default 60; the agent heartbeat only writes every 900s). The agent-side status read no longer takes `.git/index.lock`, so the "silent commit failures from an orphaned 0-byte `index.lock`" class needs the rebuilt base image. Leftover locks are reaped at boot (with a log line); at runtime they are only reported, never deleted. On **PostgreSQL**, an agent whose `.git` is over 2 GiB failed every sync-state upsert with `integer out of range` until Alembic `0063` (#2800).

### Git fetch/push fails, or an ent#615 token-scrub alert after upgrade

The v0.9.5 sweep rewrites agent remotes without the token and relies on the `trinity` credential helper (see [Git remotes carry no token](#git-remotes-carry-no-token-v095-ent615--2757)). Check one agent:

```bash
./scripts/run.sh "sudo docker exec agent-myagent git -C /home/developer config --get-regexp 'remote\..*\.(url|pushurl)'"   # no '@' before the host
./scripts/run.sh "sudo docker exec agent-myagent git config --system --get-all credential.helper"                          # expect: trinity
./scripts/run.sh "sudo docker exec agent-myagent sh -c 'printf \"protocol=https\nhost=github.com\n\n\" | git credential fill >/dev/null 2>&1; echo \$?'"   # 0 = a credential resolves (NEVER drop the redirect)
./scripts/run.sh "sudo docker exec agent-myagent git -C /home/developer fetch origin"
./scripts/run.sh "sudo docker logs trinity-backend --tail 3000 2>&1 | grep 'ent#615: remote-token sweep' | tail -20"
```

Fields in the sweep report:

| Field | Meaning and action |
|---|---|
| `remotes_scrubbed` | URLs rewritten without the token. |
| `harvested` | A token was rescued from a URL into `~/.trinity/git-credential`. |
| `refused` | URLs **deliberately left alone** because no replacement credential could be placed (disk full, read-only volume). Comes with an operator-queue item `ent615-git-token-scrub-<agent>-<YYYY-MM-DD>`. Fix: give the agent its own token (agent → Git tab); the next start finishes the job. |
| `gitmodules_hits` > 0 | A token is in a **tracked, pushed** `.gitmodules`. No local fix exists; **rotating the platform token is mandatory.** |
| `root_readable=0` | The sweep could not read the workspace, so an all-zero report proves nothing. This is typical with reduced capabilities (`agent_full_capabilities` off withholds `DAC_OVERRIDE`). Alert `ent615-git-token-scrub-unreadable-<agent>-<YYYY-MM-DD>`, at most once per agent per day. Check the remotes by hand (first command above), or run the agent with full capabilities. |
| `competing_helpers` | Another credential helper is registered in the container and may answer first. |

Fetch failing with `helper_ok` false: the agent has no token in `.env` or its baked environment. Re-save the platform token in Settings; propagation writes it to every agent's `.env` with no restart. Recreating an agent on a **pre-0.9.5 base image** removes the helper; normal token propagation then covers it, or rebuild the image.

### Vector healthy but no log files written

Issue #1799 — `/data/logs` is chowned to 1000:1000 mode 775 (#1478), and Vector's `cap_drop: ALL` strips `CAP_DAC_OVERRIDE` — the capability that lets root ignore file permissions. Root-run Vector then falls through to "other" (`r-x`) and **every file-sink write fails silently**: sink errors don't fail the `:8686` healthcheck, so the container reports healthy while writing nothing. Fixed by adding `group_add: ["1000"]` to the Vector service (v0.8.5). If `/data/logs` is empty on an older deployment:

```bash
./scripts/run.sh "sudo docker logs trinity-vector --tail 50 2>&1 | grep -i 'permission denied'"
# Fix: update Trinity (v0.8.5+), or add group_add: ["1000"] to the vector service and re-up
```

### Retention prune blocked / operator-queue alarm about a mass deletion

Issue #1644/#1709 — the retention sweep refuses a prune that would delete most of a table (blast-radius guard, e.g. after a retention window was accidentally shrunk). The guard raises an informational operator-queue alarm, but responding to that alarm authorizes nothing — the only gate is `POST /api/settings/retention/acknowledge` (see API Access), which is **human-only** (agent-scoped MCP keys are rejected even with admin role), single-use, and bound to the exact `window_days` in force. Check effective windows first with `GET /api/settings/retention`; widen the window if the shrink was accidental, or acknowledge to let the prune run once.

Since v0.9.0 (#2146 / #1833 / #1834) the guard **refuses instead of raising** on a count it cannot interpret (`None`, a string, a negative error sentinel), and such a sweep appears under `blocked_sweeps` in `GET /api/settings/retention` — *blocked, not pending*: an acknowledgement cannot clear it (the count itself is broken, look at the backend logs for `REFUSED`), and before this fix the same input 500'd the whole retention panel while the sweep sat silently blocked in `cleanup_service`. A refusal alarm that fails to write is now **retried every cycle** rather than marked seen (#1834). Note that `blocked_sweeps` only covers the two ack-gated sweeps; a refusal on the other windows reaches you only through the operator-queue alarm.

### Long-running agent task killed at 60min

Default execution timeout was bumped 15min → 60min (#665). The deadline is now the **per-agent** `execution_timeout_seconds` (clamped by the schedule cap, #929) — the scheduler honors it (#913 / #922). The old **per-task `timeout_seconds` override is deprecated** (#1068): still honored-but-clamped this release, removed in a follow-up. To extend the wall, raise the agent's `execution_timeout_seconds` (Agent Detail → Settings, or `PUT /api/agents/{name}/timeout` with `{"execution_timeout_seconds": 60-7200}`; on v1.0.0 a person or an `agents.manage` holder) rather than passing a per-task override. **Workspace chat turns** honour the same per-agent timeout since v0.9.0 (#2214) — before that they were hard-capped at 300s regardless of the agent's setting.

### Fan-out turn recorded SUCCESS but the subagents' work is missing

Issue #2127 / #1870 (v0.9.0) — `claude --print` emits one `result` line per turn *segment* and deliberately stays alive between segments to await background subagents. The old early-completion treated the first `result` as the end of the turn and SIGTERMed the process group 2s later with exit 0 — so a fan-out was killed mid-wait, recorded **success**, billed, and stored "I'll wait for the notification" as the response (or surfaced as `error_during_execution` when the timing differed, #1870). Early-finalize now requires all three: a result seen **and** no waited background tasks in the ledger **and** stdout silent for `AGENT_IDLE_FINALIZE_S` (default 300s; ≤0 refused). Consequences: fan-outs now run to completion, so they spend more and can newly hit `--max-turns`; agents with an execution timeout under ~300s lose the early finalize (an honest 504 instead of a rescued success). **Requires a base-image rebuild plus a cold agent recreate** — a fleet on the old image still has the bug. Tune `AGENT_IDLE_FINALIZE_S` from the longest silence a healthy run produces (one long assistant message is a single stdout line, measured ~40s of dead air for ~10k chars); bias generous — too low silently truncates a finished deliverable and calls it success.

**v0.9.5 follow-ons:** a turn that killed background work at CLI exit stays `success` but stores `schedule_executions.turn_integrity` (`background_tasks_killed`, `_pending_at_exit`) and prefixes the response with `> ⚠️ Background work lost: N background task(s) …` (#2467/#2473) — NULL means no evidence, not healthy. The headless deny list grew from 1 to 11 tools (`ScheduleWakeup`, `Monitor`, `SendMessage`, `ListAgents`, … — tools whose result promises a later event a one-shot `claude --print` can never deliver, #2468/#2476); the log line is now `[Headless Task] Disallowed tools:`. Image-side; needs the rebuild + recreate.

### PostgreSQL backend won't connect

Only relevant when `DATABASE_URL` is set to a `postgresql://` URL (see [Database Backend](#database-backend-sqlite-default--postgresql-300)).

```bash
# Is the backend actually on Postgres?
./scripts/run.sh "sudo docker exec trinity-backend python -c \"import db.engine as e; print('sqlite:', e.is_sqlite())\""
./scripts/run.sh "sudo docker logs trinity-backend --tail 50 2>&1 | grep -iE 'postgres|alembic|database'"
```

- **`could not translate host name \"postgres\"`** — dev: the `postgres` profile isn't up (`docker compose --profile postgres up -d postgres`). Prod: there is no bundled service — point `DATABASE_URL` at a reachable operator-managed host (not `localhost`).
- **Password mismatch** — the password in `DATABASE_URL` must equal `POSTGRES_PASSWORD` (bundled service) or the managed DB's role password.
- **`{"detail":"setup_required"}` on login** — expected first-run gate on any fresh DB (there's no SQLite→PG data migration; a new Postgres DB starts empty). Complete the setup wizard.
- Rollback is non-destructive: comment out `DATABASE_URL`, `docker compose up -d` → back on SQLite.

### Credential inject rejected for `.mcp.json`

Trinity validates `.mcp.json` content before writing it (AISEC-C2 hardening). A 400 error means the content failed the MCP validator. Common causes:

- `command` not in allowlist (`npx`, `uvx`, `python`, `python3`, `node`, `bun`, `deno`, `docker`)
- Shell metacharacters (`&`, `;`, `|`, `$()`, backticks) in `command` or `args`
- HTTP/SSE server URL is not HTTPS or resolves to a private/loopback/CGNAT (`100.64.0.0/10`, ent#394) address (SSRF guard)
- Server named `trinity` (reserved — auto-injected by platform)
- Env var references to reserved names (`PATH`, `LD_PRELOAD`, `ANTHROPIC_API_KEY`, etc.)
- Content exceeds 64KB or more than 32 servers defined

The error message from the API (`detail` field) identifies the specific rule that failed.

### Agent ignores a credential you changed / subscription auth keeps breaking

Issue #1999 / #2114 — two distinct failures with the same symptom.

**Stale env at spawn.** The spawn env is rebuilt per spawn from `.env`, so a key you *removed* stops applying — but a key you left behind keeps applying. `/proc/<pid>/environ` and `docker exec` both agree with the **file** and disagree with what an execution actually receives, which is what made this expensive to diagnose. The one view that shows the divergence:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/credentials/env-drift | jq
```

**Subscription auth shadowed by an API key.** A stale `ANTHROPIC_API_KEY` (or `ANTHROPIC_AUTH_TOKEN`) on the workspace volume shadows `CLAUDE_CODE_OAUTH_TOKEN` at every spawn — Claude Code prefers the key — so subscription auth silently never engages and health checks skip-list every healthy subscription in turn. Fixed in two places (#2119): the backend sends `remove_api_key=True` on token reload for Claude-runtime agents, and the agent server force-unsets both names at boot. Non-Claude agents keep the key, where it never shadows. The reload response now reports `env_shadow` naming any offending key still in the file — clean it out of the agent's `.env` so a later recreate doesn't reintroduce it.

### Audit verify says valid but checked 0 entries

Issue #1984/#1985 and #2015/#2026 — two defects that compounded.

`POST /api/audit-log/verify` used to answer `valid: true, checked: 0` for a log where **no** entry carried a hash, which is the default on any install that never enabled hashing. `valid` is now tri-state — `true` verified, `false` tampered, **`null` unverifiable** — and `status` carries the precise verdict (`verified`, `verified_partial`, `tampered`, `unverifiable`, `empty_range`), with `skipped_unhashed` counting a late-enabled chain's permanent unhashed prefix.

Separately, the hash-chain **toggle** wrote nothing and nothing restored it at boot, so every backend restart silently switched the integrity control back off; and the chain head lived in process memory, so multiple uvicorn workers each kept their own head and `verify_chain` could report an untampered log as **tampered**. Both are now DB-backed (`system_settings` + chain head read from the DB). If you enabled hashing before v0.9.0, expect a `verified_partial` range spanning old restarts — that is history, not tampering.

### Docker data root filling up / dockerd wedged

Issue #1871 — before this, Docker's `json-file` driver ran with **no** size cap, so every container log under `/var/lib/docker/containers/` grew forever until the data root hit 100%.

```bash
./scripts/run.sh "sudo du -sh /var/lib/docker/containers/* | sort -rh | head -10"
./scripts/run.sh "sudo docker inspect trinity-backend --format '{{json .HostConfig.LogConfig}}'"
./scripts/run.sh "sudo docker inspect agent-myagent --format '{{json .HostConfig.LogConfig}}'"
```

An empty `{}` means the container predates the cap. Platform services adopt it on the next `docker compose up`; **agents adopt it on recreate, not restart** (`/rebuild-agent`). Tune with `CONTAINER_LOG_*` / `AGENT_LOG_*`. The raw Docker log is only a secondary copy — `/data/logs` is the primary aggregate and has its own `LOG_RETENTION_DAYS`.

### Agent's MCP tools 401 / Trinity MCP key drifted

Issue #1854 — an agent's own `scope='agent'` Trinity MCP key can drift from what the platform believes it holds (stale `.mcp.json` after a restore, a rotated key that never reached the container). Since v0.9.0 this **self-heals at start**: a start-time drift predicate detects the mismatch and re-delivers, unattended, on the agent's next start. `trinity-system` and ephemeral agents are exempt.

```bash
# What does the platform think, and what does the container actually hold?
curl -s -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/mcp-key | jq
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/mcp-key/verify | jq
# Deliberate rotation (recreates the container; returns metadata, never plaintext)
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  http://$HOST:${BACKEND_PORT:-8000}/api/agents/myagent/mcp-key/regenerate | jq
```

`verify` is a config-truth probe: one `docker exec` returning only `sha256(bearer)` per `.mcp.json` entry, so the token never crosses the container boundary. Self-heal writes an `agent_key_self_heal` audit row. Both paths are owner/admin + human-only and rate-limited per agent **and** per actor — on a default admin-owned install an unthrottled rotate loop is a fleet-wide container-recreate storm.

### Rebuilding agents restarted ones I had deliberately stopped

Issue #2092 — `recreate_container_with_updated_config` always started the replacement, and the precondition ("caller must check the container is running") lived only at each call site. A base-image adoption wave run from outside the repo therefore restarted agents that had been stopped for days; `autonomy_enabled=0` gates cron fires and reminders but **not** human-initiated inbound chat, so a channel binding or an enabled public link becomes reachable again.

Current Trinity refuses with a `ValueError` unless you pass `require_running=False`, and `preserve_run_state=True` leaves the replacement stopped. This repo's `/rebuild-agent` skill passes both. If you drive a rebuild by hand, do the same — and always compare run state before and after.

**Follow-on (#2186, fixed in v0.9.0):** the #2092 guard defaulted `require_running=True` and `start_agent_internal` — the one caller whose *job* is to start a stopped container — inherited it, so on dev builds between #2092 and #2186 `POST /api/agents/{name}/start` returned an opaque **500 for any stopped agent with config or image drift**, and cold-start base-image adoption (#1809, which fires *only* for stopped containers) was unreachable: every stopped agent failed to start after any `build-base-image.sh` run. On such a build, `/rebuild-agent` (which passes `require_running=False` itself) is the workaround; on v0.9.0 a start of a stopped agent recreates and reports `{recreated: true, recreate_reason: "config_drift" | "image_drift"}`.

### Update broke things — rollback

```bash
source .env
HOST=${SSH_HOST:-localhost}
TRINITY=${TRINITY_PATH:-~/trinity}

# Roll back to previous commit
./scripts/run.sh "cd $TRINITY && git log --oneline -10"
./scripts/run.sh "cd $TRINITY && git checkout <prev-commit>"

# Rebuild and restart
./scripts/run.sh "cd $TRINITY && sudo docker compose -f ${COMPOSE_FILE:-docker-compose.prod.yml} build --no-cache backend frontend mcp-server scheduler"
./scripts/run.sh "cd $TRINITY && sudo docker compose -f ${COMPOSE_FILE:-docker-compose.prod.yml} up -d"
```

If the update ran a **schema migration** you also need the pre-update database: `/update` takes one (`~/backups/trinity-<ts>.db`), and since v0.9.0 the backend itself writes `/data/backups/pre-migration-<ts>.db` at boot whenever a migration is pending (#2216). Restore with backend **and scheduler** stopped and stale `-wal/-shm/-journal` sidecars removed first — see [Backup Database](#backup-database); `/rollback <commit> <backup>` does the whole sequence.

v1.0.5: upstream's `scripts/deploy/update.sh --rollback` does this with a schema-position check and **refuses a code-only rollback after a migration** (restore the database first, then `--rollback --db-restored`). Two floors on v1.0.5: a hosted install on the bundled PostgreSQL cannot roll below v1.0.0 (no postgres service there), and a Caddy-fronted host rolled below ent#873 must re-render Caddy from the old checkout (`--caddy-only`), or it keeps pointing at the `:8082` PROXY listener. v1.1.x: on the bundled PostgreSQL the printed restore command ends with one `pg_restore` error line about `transaction_timeout` and exit 1 (#5078) — the restore is complete, continue with `--rollback --db-restored`. A rollback recreates no agent: one restarted on the new release keeps the new image until its next stop/start.

### Nightly database backup failed / "backups are stale" alarm

Issue #2216 (v0.9.0) — the daily 03:30 UTC job writes durable status to `system_settings` and raises an operator-queue item under the platform sentinel `_db-backup` on the ok→failed edge (`failed` | `skipped_no_space`), then re-alarms **weekly** while the newest success is older than 3 days (v1.0.5: two subjects `db_backup_failure` / `db_backup_stale`, one pending row each, ended by the platform on the next successful run). Free-space preflight *skips loudly* and never prunes-to-make-room, so `skipped_no_space` means the disk is genuinely tight (see [Disk space](#disk-space)).

```bash
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/settings/retention | jq .backup
./scripts/run.sh "sudo docker logs trinity-backend --tail 2000 2>&1 | grep '\[DBBackup\]' | tail -20"
./scripts/run.sh "sudo docker exec trinity-backend ls -lh /data/backups/"
```

- `enabled: false` — `DB_BACKUP_ENABLED=false` in the server `.env` (or the var not forwarded — both compose files forward it since v0.9.0).
- PostgreSQL `failed` with a `pg_dump` version error — the baked client is v17 and dumps servers ≤ 17; a newer managed server needs a newer image or your provider's tooling.
- The job is day-keyed and idempotent (today's artifact exists → skip with INFO), and correctness never depends on the Redis `db_backup:running` lease — a Redis outage cannot corrupt an artifact.

### Log archival dead — `/data/logs` growing, `/data/archives` empty

Issue #2205 (v0.9.0) — on the **dev compose**, `trinity-archives` is a named volume Docker creates root-owned, and the UID-1000 backend could never write it: `archive_storage.__init__`'s `mkdir(exist_ok=True)` succeeded on someone else's directory, so only the first *write* failed, with `[Errno 13] Permission denied` written into the very log files archival exists to prune (measured on a real instance: 8.5 GB of logs, one 4.6 GB file, failing for months). Same silent class as #1478 and #1871.

```bash
./scripts/run.sh "sudo docker exec trinity-backend ls -ld /data /data/archives /data/logs"     # want 1000:1000 (trinity) on all three
./scripts/run.sh "sudo docker exec trinity-backend sh -c 'touch /data/archives/.perm-probe && rm /data/archives/.perm-probe && echo writable'"
./scripts/run.sh "sudo du -sh /var/lib/docker/volumes/trinity_trinity-logs/_data 2>/dev/null"
```

Fix: update to v0.9.0 — the new `trinity-archives-init` one-shot chowns the volume on **every** `up` (repairs existing installs), and an unwritable dir now raises an operator-queue alarm under `_log-archive`. On an older build: `sudo docker run --rm -v trinity_trinity-archives:/data/archives alpine sh -c 'chown 1000:1000 /data/archives && chmod 775 /data/archives'`. Prod is unaffected (the directory lives inside the `start.sh`-chowned bind mount). Expect the first archival pass afterwards to reclaim the backlog.

### Operator-queue items from `_db-backup` / `_log-archive`

Those are not agents. Platform maintenance jobs file their alarms directly (bypassing the #1632 agent-ingestion caps by construction) under uncreatable sentinel names — `_db-backup` (#2216), `_log-archive` (#2205), `_sub-headroom` (subscription headroom alarms, ent#434), `_skills-sync` (legacy skills-library adoption refusals, #2777), `_retention-guard` (prune refusals, #1644) — plus the reserved id prefixes `db-backup-`, `log-archive-`, `alert-budget-`, `sub-headroom-`, `skills-legacy-adoption-`, `role-drift-`, `retention-guard-`, `skills-reconcile-`, `skills-fleet-reinject-`, `portal-inbox-collision-`, `ent615-git-token-scrub-` and, on v1.0.0, `sync-diverged-`, `effect-unguarded-` and `gate-` (platform-raised skill-gate asks) — so an agent can neither pre-create nor silence them. Also reserved at both ends but not listed above: `queue-flood-`, `poison-`, `cb-dormant-`, `sync-failing-`, `git-bloat-`, `skill-not-found-`, `system-seed-`, `base-image-stale-` (v1.0.5 rc4, #4483: also `base-image-stale-fleet-`, the one fleet-wide stale-image row on `trinity-system`), `workspace-problem-`, `gitignore-untracked-`; v1.0.5 adds `queue-stall-` (#4267) and `mention-`; v1.1.0 adds `managed-hooks-skipped-` (one fleet row) and `schedule-restricted-`; v1.1.1 adds `settle-unknown-` and `visitor-shell-default-` (both must-act); v1.0.5 also lets an enterprise emitter reserve its prefix at runtime (ent#1111). On dev the ent#615 scrub rows are one per agent, updated in place, no longer one per day. New item types in v0.9.5: `workspace_problem_report` (a client's thumbs-down with a report, ent#498) and `portal-inbox-collision-<dir>`. The ent#615 git token-scrub alerts (`ent615-git-token-scrub-[unreadable-]<agent>-<date>`) are **not** sentinel items: they are filed under the affected agent's own name. See [Git fetch/push fails](#git-fetchpush-fails-or-an-ent615-token-scrub-alert-after-upgrade). Responding to one authorizes nothing; it is a pointer to the runbook entries above.

**Platform alerts are conditions on v1.0.0 (#3246 / #2372).** There is one pending row per `(agent, subject)`: a repeated reading bumps `last_seen_at` and `context.seen_count` instead of filing another row, so the floods described elsewhere in this file collapse to one item. The platform ends an alert itself when the condition clears (`cancelled`, `disposed_by=platform`, reason `condition_cleared`); otherwise it expires `OPERATOR_PLATFORM_ALERT_LIFETIME_DAYS` (14) after its last reading. Answering one still authorizes nothing, but it now **ends** the item (`status='acknowledged'`) and the same reading files nothing for `OPERATOR_PLATFORM_ALERT_SNOOZE_DAYS` (7) unless its priority rises or a material field changes. Only four emitter families are on this seam so far (`sub-headroom`, `skills-legacy-adoption`, `base-image-stale`, `cb-dormant`). The queue flood alert is now one per over-cap episode, and platform rows no longer count toward an agent's depth cap (#3130). **v1.0.5 (#3254): every in-repo emitter is on the seam** (26 kinds) and Alembic `0111` re-sweeps the backlog at boot. Three lifetime classes: 14 days from the last reading (default), a fixed 30 days (`net`), and **never** for the must-act kinds `poison`, `portal_inbox_collision`, `gitignore_untracked`, `workspace_problem_report`, which the platform refuses to end at runtime (#4053). The snooze is per episode (material keys) and a worse reading breaks it (#4048); `sync_failing` has no episode marker, so a new failure run inside the 7 days files nothing while the sync dot still turns red.

**Agents raise asks natively now (ent#611).** `ask_operator` / `get_my_ask` (`POST` / `GET /api/agents/{name}/operator-queue[/{request_id}]`, self-acting only) replace the `~/.trinity/operator-queue.json` file, which is deprecated and kept for two releases; the backend logs the deprecation on first ingest per agent. An over-limit native ask is a 422; an over-limit file entry is held and listed under a `platform.ingestion` block written back into the agent's file (limits: `OPERATOR_QUEUE_MAX_OPTIONS` and siblings). A pending item older than `operator_queue_aging_hours` (24) is marked as aging. Related: platform alert emitters that an *agent* can influence (e.g. the unknown-slash-command alert) are now depth-budgeted per (agent, type) by `OPERATOR_ALERT_MAX_PENDING_PER_TYPE` (#1677, default 5) — at the cap you get one cooldown-gated `alert-budget-<agent>-<type>` episode item instead of a flood.

---

## Environment Variables Reference

### This agent's `.env`

| Variable | Default | Purpose |
|----------|---------|---------|
| `SSH_HOST` | *(empty)* | Server IP/hostname; empty = local |
| `SSH_USER` | `ubuntu` | SSH username |
| `SSH_KEY` | `~/.ssh/id_rsa` | Path to private key |
| `SSH_PASSWORD` | *(empty)* | Password auth fallback |
| `SSH_PORT` | `22` | SSH port |
| `TRINITY_PATH` | `~/trinity` | Trinity install dir on server |
| `COMPOSE_FILE` | `docker-compose.prod.yml` | Docker Compose file to use |
| `FRONTEND_PORT` | `80` | Frontend web UI port |
| `BACKEND_PORT` | `8000` | Backend API port |
| `MCP_PORT` | `8080` | MCP server port |
| `SCHEDULER_PORT` | `8001` | Scheduler health port |
| `ADMIN_PASSWORD` | — | Trinity admin login |
| `MCP_API_KEY` | — | MCP authentication key |
| `TUNNEL_FRONTEND` | `13000` | Local tunnel port for frontend |
| `TUNNEL_BACKEND` | `18000` | Local tunnel port for backend |
| `TUNNEL_MCP` | `18080` | Local tunnel port for MCP |

### Trinity server's `~/trinity/.env`

`start.sh` auto-generates all `*_KEY` / `*_SECRET` / `REDIS_*PASSWORD` secrets on first run; only `ADMIN_PASSWORD` is operator-chosen.

| Variable | Required | Purpose |
|----------|----------|---------|
| `ADMIN_PASSWORD` | **Yes** | Admin login (12+ chars; no sensible default — operator must set). Blank is legal ONLY with `ADMIN_PASSWORD_SOURCE=browser` (marketplace images) |
| `ADMIN_USERNAME` | Optional (default `admin`) | Admin username. **Forwarded by prod compose since v0.9.5 (#2385)** — before that it was inert there and the backend provisioned `admin` regardless. This agent's `POST /token` must use the same value |
| `ADMIN_PASSWORD_SOURCE` | Marketplace images and AWS installs only (ent#580, #3004) | `browser` = no admin until the first visitor claims `/setup`; written by the 1-Click image's first `start.sh --hosted` and by the Vultr first-boot script. `instance-id` (v1.0.0) = `/setup` also demands the EC2 instance ID; written by `start.sh --provision --cloud aws` when no password is supplied. Forwarded by the hosted compose only. **Leave unset** on every hand-run install — see [Browser admin claim](#browser-admin-claim-on-marketplace-images-ent580--2715) |
| `SECRET_KEY` | **Yes** (auto-gen) | JWT signing — generated by `start.sh` if blank |
| `CREDENTIAL_ENCRYPTION_KEY` | **Yes** (auto-gen) | Encrypt stored tokens; loss = unrecoverable credentials. Since v0.9.5 also wraps the six platform credential rows in `system_settings` (ent#435) and the backend **refuses to boot** without it when such rows exist |
| `TRINITY_IMAGE_TAG` | Hosted installs (#2280, default `latest`) | Which published GHCR image set `start.sh --hosted` / `docker-compose.hosted.yml` pulls (platform images + agent base). **Pin it** — `latest` moves on every release, so unpinned the next `start.sh --hosted` is an unscheduled upgrade. Pre-release tags never move `latest`. Ignored by source builds |
| `TRINITY_INSTALL_SOURCE` | Set by provisioning only (#2380, default empty) | Install provenance: `do-marketplace` \| `vultr-marketplace` \| `do-script` \| `script`, plus `aws-marketplace` \| `aws-script` on v1.0.0 (the hardening card shows for the marketplace sources, `do-script` and `aws-script`). Read **once at first boot** into `system_settings` (write-once; the API refuses to change it; an unrecognised value records nothing so a corrected marker still lands next boot). Gates the first-run "Secure this instance" hardening card on marketplace/`do-script` installs only — never on TLS state. Bare passthrough in all compose files. Surfaced on `/api/version` and `/api/settings/feature-flags` |
| `FRONTEND_PORT` | Optional (default 80) | Host port for the frontend. **Honoured by prod/hosted since v0.9.5** (#2390; was hard-coded `80:8080`). `--provision` sets 8081 so Caddy owns 80/443 |
| `PRIVATE_NETWORK_CIDRS` | Optional (#2692, default empty) | Space-separated CIDRs allowed to reach Trinity over **plain HTTP** on a `start.sh --provision` host, e.g. Tailscale `"100.64.0.0/10 fd7a:115c:a1e0::/48"`. Matched on the connection's source address; `0.0.0.0/0` and `::/0` are refused, and tokens that are not CIDRs are skipped with a warning. Read **only by `start.sh`** when it renders the Caddyfile, never by a container, so apply a change with `sudo ./scripts/deploy/start.sh --provision --cloud digitalocean --caddy-only`. Empty means every HTTP request redirects to HTTPS. See [Provisioned hosts](#provisioned-hosts-firewall-metadata-service-and-private-network-access-2707--2522--2692) |
| `COMPOSE_PROFILES` | Optional | Compose reads it from `.env`; `start.sh --hosted` writes `tunnel` here when `TUNNEL_TOKEN` is set. `cloudflared` starts under no other condition |
| `INTERNAL_API_SECRET` | **Yes** (auto-gen) | Scheduler→backend auth. **Set it explicitly in prod — do not rely on the `SECRET_KEY` fallback.** #848 widened its blast radius: with `MCP_INLINE_AUTH_ENABLED` on, a holder can assert any verified email over `/api/internal/mcp-auth/*`. That grants nothing beyond what internal-secret compromise already grants (god-mode over `/api/internal/*`), but it should be rotated and scoped on its own terms rather than inheriting `SECRET_KEY`'s lifecycle. v1.0.5 (#4060): it also signs MCP session ids so keyed MCP clients survive an mcp-server restart — rotating it costs every connected MCP client one reconnect; it also gates the mcp-server's external-access verdict (unset ⇒ 503 `external_mcp_access_unverified` for off-box callers, ent#1101) |
| `REDIS_PASSWORD` | **Yes** (auto-gen) | Redis admin (`default` ACL user) — #589 |
| `REDIS_BACKEND_PASSWORD` | **Yes** (auto-gen) | Redis runtime user — embedded in `REDIS_URL` at compose render |
| `AGENT_AUTH_SECRET` | **Yes** (auto-gen) | Master from which the backend derives each agent's in-container `:8000` token (#1159). Keep stable — rotating it 401s the whole fleet until every agent is recreated. Prod compose forwards it explicitly. See [Agent Auth Secret](#agent-auth-secret-issue-1159) |
| `DOCKER_GID` | All runtimes (auto-detect) | GID the backend joins to reach `/var/run/docker.sock` (#874/#1131). `start.sh` probes the GID a container sees on the socket — host `docker` group on native Linux (999/991/990), **0 on Docker Desktop/Colima/Rancher/rootless**. Compose falls back to 999 if unset |
| `TRINITY_DATA_PATH` | Recommended (prod) | Host bind-mount for `/data` (holds `trinity.db`, archives, shares) |
| `HOST_TEMPLATES_PATH` | Optional | Read-only mount for `/agent-configs/templates` (default `${PWD}/config/agent-templates`) |
| `ANTHROPIC_API_KEY` | For agents | Claude API key (or set in Settings UI) |
| `GEMINI_API_KEY` | For avatars/voice | Gemini API key |
| `GOOGLE_API_KEY` | For Gemini-powered agents | Fallback for `GEMINI_API_KEY`; injected into agent containers |
| `GITHUB_PAT` | For GitHub templates | Access private agent template repos |
| `PUBLIC_CHAT_URL` | For public links | External URL for public chat. v1.0.5 (ent#1255): set `FRONTEND_URL` too — agent-share invite emails take their link from `FRONTEND_URL` only and carry none when it is empty (the public chat host 403s `/workspace`) |
| `AGENT_SSH_BIND_ADDRESS` | **v1.0.5** (ent#1168, unset → `127.0.0.1`) | Host interface each agent's SSH port (2222–2262) is published on. IP literal only (else loopback + one ERROR); `0.0.0.0` restores the pre-1.0.5 all-interfaces binding. Read by the backend at agent create/recreate — existing agents keep their binding until recreated. `--provision` writes `127.0.0.1`. All three compose files. Runbook `docs/migrations/AGENT_SSH_BIND_2026-11.md` |
| `TUNNEL_TOKEN` | For Cloudflare Tunnel | Cloudflare tunnel token. The `cloudflared` service is `--profile tunnel` gated in every stack: only `start.sh --hosted` activates the profile automatically; prod/dev need `--profile tunnel` or `COMPOSE_PROFILES=tunnel` |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASSWORD` | For SMTP email | When `EMAIL_PROVIDER=smtp` (#771) |
| `SENDGRID_API_KEY` | For SendGrid email | When `EMAIL_PROVIDER=sendgrid` (#771) |
| `SLACK_SOCKET_CONNECTION_COUNT` | Optional | Concurrent Slack Socket Mode connections (default 2, range 1–10) |
| `LOG_RETENTION_DAYS` | Optional | Days to keep Vector logs (default **5** since v0.8.5 — community retention floor #1065; was 90). The floor is applied by *seeding* fresh installs, not clamping (#1645) — existing configured values are preserved, and any admin may widen windows. Check effective windows: `GET /api/settings/retention`. Since v0.9.5 (#2432) **every** boot seeds a `system_settings` row for each retention key that lacks one, at the value in force — so upgraded installs stop inheriting future code-default changes and the two new windows `subscription_headroom_retention_days` / `subscription_failure_event_retention_days` (30 / 30; the latter replaces a hard-coded 24h sweep of `subscription_rate_limit_events`) appear alongside the rest |
| `LOG_ARCHIVE_ENABLED` | Optional | Compress to `/data/archives` instead of delete (default true) |
| `LOG_CLEANUP_HOUR` | Optional | UTC hour for daily cleanup job (default 3) |
| `DB_BACKUP_ENABLED` / `DB_BACKUP_HOUR` / `DB_BACKUP_MINUTE` / `DB_BACKUP_PG_DUMP_TIMEOUT_SECONDS` | Optional (#2216, defaults `true` / `3` / `30` / `1800`) | Automatic nightly database backup, **both backends**, default ON — artifacts under `/data/backups` (same-disk scope). `false` disables both the nightly job and the boot-time pre-migration copy. Time is UTC (03:30 sits before the 04:15/04:30 destructive maintenance jobs); malformed/out-of-range values fall back with a WARNING. Forwarded by both compose files (an unforwarded var is inert, #1486 class). Retention is deliberately NOT an env var — it is the ops setting `backup_retention_days` (default 14, min-keep 3), see [Backup Database](#backup-database) |
| `SYNC_HEALTH_POLL_INTERVAL_SECONDS` | Optional (#2742, default 60) | Seconds between fleet git sync-health polls. Each poll runs a credentialed `git fetch` inside every git-enabled agent, so raise it on a large fleet. The agent heartbeat only writes `sync-state.json` every 900s. Changing `.env` needs `docker compose up -d` so the backend container is recreated with the new environment. Garbage or non-positive values fall back to 60. Forwarded by all three compose files. The poller is leader-leased (`synchealth:leader`), and the alert fires on the 3rd consecutive failure (`ALERT_THRESHOLD`), about 180s at the default |
| `CANARY_ENABLED` | Staging/dev | Run 5-min invariant watcher loop (default 0; on v1.0.0 only `1` enables it — `true` silently ran nothing. v1.0.5 (#1988) accepts `1/true/yes/on` and logs a WARNING on any other value). **Now forwarded by `docker-compose.prod.yml` (#1876)** — before that the knob was inert in prod, so the watcher was un-enableable on the very instance it exists to watch. One cycle per fleet, not one per uvicorn worker (#1881) |
| `CANARY_SLACK_WEBHOOK_URL` | Optional | Slack webhook for canary green→red transitions |
| `OTEL_COLLECTOR_ENDPOINT` (+ `OTEL_ENABLED`, `OTEL_*_EXPORTER`) | Optional | OpenTelemetry collector endpoint as the platform reads it; the backend derives each agent's `OTEL_EXPORTER_OTLP_ENDPOINT` from it (this file used to name only the derived variable, which no compose file forwards) |
| `DATABASE_URL` | Optional (#300) | DB selector. Dev and prod: unset/empty → SQLite at `/data/trinity.db`; `postgresql://…` → PostgreSQL. Prod ships no bundled DB — point at a managed Postgres. **Hosted on v1.0.0 (#3159): no line → the bundled PostgreSQL; `DATABASE_URL=` (empty) → SQLite.** `start.sh --hosted` writes the right one; never delete the line by hand. See [Database Backend](#database-backend-sqlite-default--postgresql-300). **v1.0.5 (#4175):** the hosted semantics apply to every compose file, and an empty value is **refused** unless `TRINITY_ALLOW_SQLITE=1` is also set (always refused from v1.1.1); a v1.0.0 hosted install that stayed on SQLite must copy its data (`python -m db.sqlite_to_postgres`) and then *delete* the `DATABASE_URL=` line |
| `TRINITY_ALLOW_SQLITE` / `TRINITY_POSTGRES_VOLUME` | **v1.0.5** (#4175, defaults unset) | **`TRINITY_ALLOW_SQLITE` is retired in v1.1.1 (#5236): read by nothing, removed from every compose file; delete it from `.env`.** On v1.0.5–v1.1.0: `TRINITY_ALLOW_SQLITE=1` beside `DATABASE_URL=` keeps a SQLite install booting "for this release only" (backend + scheduler, all three compose files; it does **not** lift the refusal of an empty PostgreSQL beside a populated `trinity.db`). `TRINITY_POSTGRES_VOLUME=<name>` makes the bundled `trinity-postgres` adopt an existing volume with no copy (prod/hosted). `TRINITY_REQUIRE_POSTGRES=1` is baked into the images, not an operator knob |
| `DB_POOL_SIZE` / `DB_MAX_OVERFLOW` | PostgreSQL only | Pool size (10) / burst overflow (20). Ignored on SQLite |
| `POSTGRES_DB` / `POSTGRES_USER` / `POSTGRES_PASSWORD` | dev `postgres` profile · hosted (v1.0.0) | Bundled `trinity-postgres` creds. Dev: `POSTGRES_PASSWORD` required when the profile is enabled; must match the password in `DATABASE_URL`. Hosted (#3159): DB and user are fixed at `trinity`, and `POSTGRES_PASSWORD` is **required for the compose file to render**, even on an install that stays on SQLite; `start.sh --hosted` generates it (`openssl rand -hex 24`). It is the only password that opens an existing `trinity_postgres-data` volume — back it up with `.env`. **v1.0.5 (#4175):** required to render **every** compose file (dev included; dev keeps `POSTGRES_DB`/`POSTGRES_USER` overridable, prod/hosted fix both at `trinity`); `start.sh` writes it even on a run that goes on to refuse, and errors `the PostgreSQL volume already exists but POSTGRES_PASSWORD is missing` on hosted when the volume exists without it |
| `VOIP_ENABLED` | Optional (VOIP-001 / #1056) | Outbound phone calls via Twilio Media Streams over Gemini Live. Default OFF; per-agent `voip_bindings` still required to place calls. `VOIP_MAX_CALL_DURATION`/`VOIP_DEFAULT_DAILY_CALL_CAP`/`VOIP_CALL_RATE_LIMIT`/`VOIP_CALL_RATE_WINDOW`/`VOIP_*_TTL_SECONDS` are spend/abuse controls |
| `VOICE_ENABLED` / `VOICE_MODEL` | Optional (VOICE-001) | Voice chat over Gemini Live (default ON). Leave `VOICE_MODEL` commented — an empty value shadows the default and breaks voice (#1076). Default `models/gemini-3.1-flash-live-preview` at v1.0.0, `models/gemini-3.8-live` at v1.0.5 (#4453) — an explicit 3.1 override stops working when that preview retires |
| `WORKSPACE_ENABLED` | **Retired in v0.9.5** (#2836) | Read by nothing and removed from every compose file and `.env.example`; delete it from `.env`. ent#438 merged the surface it gated into the Workspace (client portal, #2084), which is OSS core, always on, and has no enable flag; its knobs are the `PORTAL_*` vars |
| `GEMINI_TEXT_MODEL` / `GEMINI_TRANSCRIPTION_MODEL` | Optional (#1130) | Override built-in Gemini defaults. Leave commented unless overriding (#1076) |
| `PUBLIC_ACCESS_REQUESTS_ENABLED` | Optional (default false) | Default-deny public self-signup on `POST /api/access/request`; whitelist stays authoritative unless `true` |
| `DISPATCH_ASYNC` | Optional (#1083) | Fire-and-forget dispatch for autonomous turns (default false; safe to flip — non-202 falls back to sync) |
| `DISPATCH_TIMEOUT` / `PRE_CHECK_TIMEOUT` | Optional (#1022) | Scheduler→backend dispatch (30s) / pre-check (70s) deadlines |
| `BACKEND_AGENT_CALL_LIMIT` / `BACKEND_AGENT_CALL_QUEUE_TIMEOUT_S` | Optional (#904/#2433, defaults 8 / 3600) | Outbound agent HTTP calls one uvicorn worker holds at once (prod runs 2 workers by default, `BACKEND_WORKERS` since v1.1.0 → fleet bound 2×) and how long a call may park in the queue before an honest 503 / FAILED row (`0` = forever — a deadlocked agent-to-agent chain then never surfaces). **Forwarded by prod since v0.9.5** (#2433 found operators unable to raise it). Parked calls are watchdog-visible and re-anchored at dispatch since #2435. Raise on a large fleet with many concurrent schedules; per-agent `max_parallel_tasks` still caps each agent. Backend restart to apply |
| `SUBSCRIPTION_SWEEP_CONCURRENCY` | Optional (ent#434, default 4) | Concurrent probes in the background subscription-headroom sweep (bounded so N subscriptions × a 15s probe timeout stay inside the leader lease). Cadence is a code constant |
| `MCP_CHAT_TIMEOUT_MS` / `MCP_RECOVERY_TIMEOUT_MS` | Optional (#914/#2661, defaults 25000 / 5000) | mcp-server ceilings for the synchronous backend fetch in `chat_with_agent` sync mode (sequential and parallel) and for the executions lookup that runs after an abort. On abort the tool returns a structured `queued_timeout` receipt with the `execution_id` to poll instead of a bare `fetch failed`. Keep the first **below** the MCP gateway's own 30–60s ceiling (the receipt window is `MCP_CHAT_TIMEOUT_MS + 10s`); the second must fail fast. mcp-server restart to apply |
| `CANVAS_MAX_PER_AGENT` | Optional (ent#438/#553, default 100) | Canvases an agent may hold before `set_canvas` is refused with a 409 that names this number (INSERT-time, never evicts). Read at backend import → `compose up -d` to apply; forwarded by all three compose files |
| `WORKSPACE_VOICE_MAX_DURATION` | Optional (ent#534, default 1800) | Seconds one Workspace voice call may run (ends with a spoken + written notice). Separate from the Agent Detail overlay's `VOICE_MAX_DURATION` (300) by design |
| `BACKEND_URL` | For OAuth | Backend's public origin used to build OAuth redirect URIs (default `http://localhost:8000`) |
| `EXTRA_CORS_ORIGINS` | Optional | Comma-separated extra allowed CORS origins |
| `TELEMETRY_CONTAINER_STATS_TTL` / `TELEMETRY_DOCKER_POOL_SIZE` | Optional (#1096) | `/api/telemetry/containers` cache freshness in s (10) / max concurrent Docker stat fetches (16) |
| `AGENT_TMP_SIZE` | Optional (#1231) | Size of each agent container's `/tmp` RAM-backed tmpfs (e.g. `512m`, `2g`; default `512m`). `noexec,nosuid` always applied; counts against the agent memory cgroup. Picked up on recreate, not restart |
| `MCP_AGENT_CHAT_PULL_ENABLED` | Optional (#946, default false) | Pull-pilot experiment — routes sequential agent→agent `chat_with_agent` through the durable async `/task` path instead of sync `/chat`. Read by BOTH mcp-server (the gate) and backend (observability) from this one key |
| `OPERATOR_INTAKE_ENABLED` / `OPERATOR_INTAKE_URL` | Optional (default true / `intake.abilityai.dev`) | First-run **opt-in**: on the operator's explicit consent, their email + company are submitted ONCE to a hosted Ability.ai intake endpoint (fire-and-forget; a blocked POST never breaks setup). Honors `DO_NOT_TRACK`; set false for air-gapped/privacy-strict installs. Non-2xx delivery now logged at WARNING (#1678) |
| `DO_NOT_TRACK` | Optional (default 0) | Cross-tool convention (consoledonottrack.com): ANY value other than 0/empty/false disables both the operator-intake POST and fleet telemetry sharing — the one-var air-gap/privacy switch. v1.0.5 (#4499): it also turns off both help-widget channels and `ask_trinity` (below), so the instance makes no request to any vendor-operated host; forwarded to backend, frontend and mcp-server — recreate all three after changing it |
| `BUG_REPORTING_ENABLED` / `ASK_TRINITY_ENABLED` | **v1.0.5** (#4499, defaults `true` / `true`) | Run-time switches for the help widget's Bug/Feature/Feedback report and for its Ask tab **plus** the `ask_trinity` MCP tool (not registered when off). Off under `DO_NOT_TRACK`. Work on published images, unlike the build-time `VITE_BUG_REPORTING_ENABLED`. A switched-off channel's host leaves the served CSP. All three compose files, to backend, frontend and mcp-server |
| `TELEMETRY_SHARING_ENABLED` (+ `TELEMETRY_SHARING_URL`, `TELEMETRY_SHARING_INTERVAL_HOURS`, `TELEMETRY_SHARING_BACKFILL_DEFAULT_DAYS`) | Optional (#1723) | **Opt-in** fleet telemetry sharing: anonymized aggregate counts egress ONLY after explicit admin consent in Settings (default off) AND this flag. `false` (or `DO_NOT_TRACK`) is the hard kill switch — the consent toggle then 409s. Consent state: `GET/PUT /api/settings/telemetry-sharing`. Defaults: hosted intake URL / 24h heartbeat / 30-day backfill window |
| `AGENT_DATA_EXPORT_MAX_BYTES` / `AGENT_DATA_INLINE_MAX_BYTES` | Optional (#1169) | Caps for agent runtime-data export/import (default 5 GB / 10 MB). Export 413s on overflow. **Read by the backend but forwarded by no compose file** (verified at v1.0.0 and dev) — inert in `.env` without a compose edit, same class as `PORTAL_RATING_*`; `VOICE_MAX_DURATION` (300) is in the same state |
| `ELEVENLABS_API_KEY` / `ELEVENLABS_MODEL_ID` / `TTS_MAX_CHARS` | Optional (#24/#25) | Outbound voice replies across channels (Telegram, etc.). Empty key = feature off (adapters deliver text). `ELEVENLABS_MODEL_ID` defaults `eleven_multilingual_v2` — leave non-empty (#1076); `TTS_MAX_CHARS` (1500) delivers longer replies as text to cap synth cost. Since #1549 the key can also be set at runtime via `PUT /api/settings/elevenlabs` (no restart), with per-agent voice config and per-channel allow flags |
| `REPORT_RATE_LIMIT` | Optional (#918) | Max structured reports an agent may create per 60s window (default 30). Backs the `report` MCP tool / `agent_reports` table |
| `WEBHOOK_RATE_LIMIT` / `WEBHOOK_IP_RATE_LIMIT` / `WEBHOOK_MAX_BODY_BYTES` | Optional (#1023/#1424) | Public webhook-trigger hardening: triggers per token/60s (10), pre-auth requests per IP/60s (60, unknown-token flood guard), request-body cap in bytes (16384 → 413). Windows fixed in code. Guards `POST /api/webhooks/{token}` |
| `REDELIVERY_GOVERNOR_ENABLED` (+ `REDELIVERY_FLEET_LIMIT`/`_WINDOW_SECONDS`, `REDELIVERY_AGENT_LIMIT`/`_WINDOW_SECONDS`, `CORRELATED_FAILURE_THRESHOLD`/`_WINDOW_SECONDS`, `CORRELATED_PAUSE_TTL_SECONDS`, `REDELIVERY_PAUSE_RETRY_AFTER_SECONDS`) | Optional (#1085) | Backend re-delivery rate caps + shared-cause (AUTH/BILLING) fleet pause on the #1083 fire-and-forget callback path. Default **OFF**; fail-open (a Redis blip degrades to allow, never block/drop); Redis-only state, no schema change. Flipping back to false is the whole rollback |
| `CREDENTIAL_ENCRYPTION_KEY_SECONDARY` | Optional (#267) | Decrypt-only fallback used ONLY during credential-key rotation — set to the PREVIOUS key while `CREDENTIAL_ENCRYPTION_KEY` holds the new one, run `rotate-credential-key.py --apply`, then remove. Empty in normal operation. See [Credential Key Rotation](#credential-key-rotation-issue-267) |
| `VITE_BUG_REPORTING_ENABLED` / `VITE_BUG_INTAKE_URL` | Optional (#1116/#1489) | Frontend **build-time** (baked into the world-readable client bundle — rebuild the frontend image to apply; never put a secret in a `VITE_*` var). In-app bug/feedback widget on/off (default true) and its intake endpoint (default `intake.abilityai.dev`). Repointing the URL also needs a CSP `connect-src` change (nginx + vite config) |
| `DISPATCH_BREAKER_ENABLED` | Optional (#526/#1487, default false) | GLOBAL gate for the per-agent dispatch circuit breaker that fast-fails NEW executions (503) when an agent is auth-dead instead of poisoning the backlog. Two-tier: this flag AND the per-agent toggle (`PUT /api/agents/{name}/circuit-breaker`) must BOTH be on — with this off, the per-agent toggle no-ops |
| `REMINDER_MESSAGE_MAX_CHARS` / `REMINDER_MIN_DELAY_SECONDS` / `REMINDER_MAX_DELAY_SECONDS` / `MAX_PENDING_REMINDERS_PER_AGENT` / `MAX_REMINDERS_PER_AGENT_PER_DAY` / `REMINDER_RATE_LIMIT` | Optional (#1296) | Agent self-reminder caps: message 4000 chars, fire window 60s–30d, 25 pending + 100/day per agent, 30 `set_reminder` calls/agent/60s. All have working code defaults |
| `OPERATOR_QUEUE_*` (14 ingestion caps, plus four ask limits on v1.0.0 (#3243): `_MAX_OPTIONS` 5 (floor 2), `_OPTION_MAX_CHARS` 60 (floor 16), `_ASK_TITLE_MAX_CHARS` 120 (floor 40), `_PROPOSAL_MAX_BYTES` 8192 — a native ask over them is a 422, a file entry is held. The 14: `_MAX_PENDING_PER_AGENT`, `_CREATE_RATE_LIMIT`/`_WINDOW`, `_FLEET_CREATE_RATE_LIMIT`, `_MAX_SCAN_PER_CYCLE`, `_MAX_FILE_BYTES`, `_TITLE_MAX`, `_QUESTION_MAX`, `_CONTEXT_MAX_BYTES`, `_OPTIONS_MAX_BYTES`, `_ID_MAX`, `_EXECUTION_ID_MAX`, `_EMAIL_MAX` (320, ent#364 addressee email clamp), `_FLOOD_ALERT_COOLDOWN_SECONDS`) | Optional (#1632) | Ingestion caps bounding a compromised/runaway agent flooding `~/.trinity/operator-queue.json` — depth (25 pending/agent), rate (60/agent + 300/fleet per 60s), file-size (2 MB skip), field-size truncation, one flood alert per agent per 5 min. Generous by design: cap abuse, not use |
| `OPERATOR_ALERT_MAX_PENDING_PER_TYPE` | Optional (#1677, default 5) | Per-(agent, alert-type) pending-depth budget for **platform** operator-queue emitters an agent can influence (the #1632 caps only bound the agent-authored *file* seam; direct-DB platform creates were exempt — e.g. an unknown slash-command alert minted one `priority:high` row per distinct command at dispatch throughput). At the cap: one cooldown-gated `alert-budget-<agent>-<type>` episode item; every failure arm fail-closed (suppresses the alert only — the FAILED execution row remains the primary surface) |
| `PULL_MODE_PILOT_AGENTS` / `MAX_REDELIVERY` | Optional (#1081, default empty / 3) | Pull/work-stealing pilot (dark by default): comma-separated agent names opted into the agent-side pull worker pool. Backend-only process-env — needs a backend restart AND the agent recreated to engage. `MAX_REDELIVERY` = re-deliveries of an expired pull lease before the row is poison-parked to the operator queue. v1.0.5 (#4267): a backend/container disagreement (403 on `/api/internal/next-task`) is counted and logged instead of reading as "queue empty", and feeds the `queue-stall-` alert; the pull worker also reads `PULL_DELIVERY_IN_LOOP_SECONDS` (90) / `PULL_RESEND_TICK_SECONDS` (60) from the **container** env (no compose forwards them) |
| `TRINITY_DEFAULT_SYSTEM_MANIFEST` | Optional (#1764, default empty) | First-run starter-fleet seed: on a genuinely fresh install, Trinity auto-deploys the bundled `config/manifests/default-system.yaml` once after setup. Set to a path (bind-mounted into the backend) for a custom manifest, or `disabled` to skip seeding **v1.1.0 (#4822):** empty or `disabled` = a Company Brain (`cornelius`) and a Chief of Staff (`corbin`), no example fleet; `bundled` = the starter fleet; a path = that manifest. Runs once after first-time setup, so existing installs are unaffected |
| `TRINITY_MANIFESTS_DIR` | Optional (#1911, default empty) | Directory the bundled-manifest catalog reads (`GET /api/systems/manifests` — the cards on Library → Install a system). Empty = the image's own `config/manifests`. An unreadable path yields an **empty catalog, not an error**, so the directory must be bind-mounted as well — setting this alone silently lists nothing |
| `CONTAINER_LOG_MAX_SIZE` / `CONTAINER_LOG_MAX_FILE` | Optional (#1871, default `10m` / `3`) | json-file log cap for the **platform services**, via the shared `x-logging` compose anchor. Adopted on the next `docker compose up`. Sizes accept `<int>k\|m\|g` (max 1g); counts 1–10. Invalid/out-of-range logs a warning and falls back — a typo can never leave a container uncapped |
| `AGENT_LOG_MAX_SIZE` / `AGENT_LOG_MAX_FILE` | Optional (#1871, default `10m` / `3`) | Same cap for **agent** containers. Read by the backend at import time, because agents are SDK-created and compose's `logging:` can never reach them. Existing agents adopt a change on **recreate**, not restart |
| `AGENT_IDLE_FINALIZE_S` | Optional (#2127, blank = agent-side default 300) | How long a headless turn's stdout must be **silent** before the executor may finalize early once a `result` line has been seen and no waited background subagents remain — the third leg of the fix for fan-out turns being killed mid-wait and recorded as success. Set from the longest silence a HEALTHY run produces (~40s measured for a ~10k-char reply, so 300 is ~7×); too LOW silently truncates a finished deliverable, too high only delays lingering-child recovery — bias generous. `<= 0` is refused → default. Baked at create/recreate: existing agents pick up a change on **recreate**, not restart. Only worth lowering for agents with an execution timeout under ~5 min |
| `A2A_OUTBOUND_ENABLED` | Optional (#736, default false) | Lets an agent task an **external** A2A agent (Google ADK, LangChain, Bedrock, a remote Trinity) — the platform's first backend-executed, credentialed, agent-triggerable outbound fetcher. Also requires ≥1 endpoint registered via `PUT /api/settings/a2a-endpoints`; agents choose a target by **name** and can never supply a URL. A `system_settings` row wins over this var at runtime (no restart) |
| `AAUTH_ENABLED` / `AAUTH_PROTOTYPE_ENABLED` / `AAUTH_ISSUER` / `AAUTH_PERSON_SERVER` / `AAUTH_RESOURCE_ALLOWLIST` | Optional (ent#623 / #862, v1.0.0; defaults unset / `false` / empty / empty / empty) | Signed AAuth agent identity between instances, **off by default**. Each key resolves `system_settings` row → env → default, and Settings → AAuth (`PUT /api/settings/aauth`, admin JWT) edits the row, so the switch is live without a restart. Live only when enabled **and** `AAUTH_ISSUER` is a valid `https://<host>`. The prototype flag gates the person-token and resource-call routes; an empty or malformed allowlist makes no resource callable. Forwarded by all three compose files |
| `MCP_A2A_TIMEOUT_MS` | Optional (#736, default 40000) | mcp-server-only ceiling for outbound-A2A fetches. Must stay **below** the MCP client's 30–60s gateway abort: if the gateway gives up first, the agent sees `fetch failed` while the credentialed call completes anyway, with no `task_id` to poll |
| `MCP_INLINE_AUTH_ENABLED` | Optional (#848, default false) | Keyless MCP sign-in: a request with **no** `Authorization` header opens an anonymous session that may `request_login` / `verify_login` with a 6-digit email code, then use connector playbooks of agents shared with that address. A posture change on a network-exposed port — see [MCP Inline Email Auth](#mcp-inline-email-auth-issue-848). Requires `INTERNAL_API_SECRET`. Read by BOTH mcp-server (session gate) and backend (404s `/api/internal/mcp-auth/*` when off) |
| `MCP_INLINE_AUTH_TIMEOUT_MS` | Optional (#848, default 15000) | mcp-server-only ceiling for the backend relay fetches on the inline-auth path, so a hung backend returns a structured error instead of an open socket |
| `ASK_TRINITY_ENDPOINT` | Optional (#1981, default empty) | Endpoint backing the `ask_trinity` MCP docs-Q&A tool. Empty = the public Cloud Function. Point at an internal mirror, or at an unreachable URL to effectively disable it — it degrades to a structured error rather than crashing the call. v1.0.5: switch it off with `ASK_TRINITY_ENABLED=false` instead (#4499) |
| `TEMPLATE_REGISTRY_ENABLED` / `TEMPLATE_REGISTRY_URL` | Optional (#2033, **default true** / vendor URL) | The GitHub half of the agent-template catalog is fetched at runtime from a vendor-published `registry.yaml`. It only **adds** entries; every failure mode degrades to the bundled list. `false` is the HARD kill switch — no admin toggle or `system_settings` row can re-enable it, and it is the air-gap answer. **Not** coupled to `DO_NOT_TRACK` (a registry fetch is a package-index read, like npm), but it *is* outbound egress on a default install. URL is HTTPS-only, SSRF-validated, redirects refused |
| `TRINITY_DEFAULT_SKILL_SOURCE` / `_REF` | Optional (#1901, default community repo @ `v0.2.0` at v0.9.5 (#2551), `v0.5.0` at v1.0.0 (#3123 / #3430), `v0.5.5` at v1.1.1 (#4930)) | Bundled community skills source, seeded on **fresh installs only** (a bump reaches new installs and nothing else — on v1.0.0; **v1.0.5, ent#529, an untouched seeded source follows `_REF` forward at boot**, so setting `_REF` to the current tag is how you hold an existing install). Pinned to a tag, never a branch head — the catalog takes public PRs and skills carry executables. Set the URL to `""` to disable the seed. Compose passes these **bare** (not `${VAR:-}`) precisely so an explicit empty value still means "disabled" |
| `SKILLS_RECONCILE_MAX_REMOVALS` / `SKILLS_FLEET_INJECT_CONCURRENCY` | Optional (#1883, default 10 / 5) | Skills-library lifecycle automation: blast-radius cap (a start-path reconcile refuses above this many removals per agent) and parallelism of a fleet re-inject sweep. The auto-sync / auto-re-inject **toggles** live in Settings (`system_settings`), not here; the loop runs on one Redis-leader worker |
| `PORTAL_CHAT_BURST_LIMIT` / `PORTAL_CHAT_HOURLY_LIMIT` / `PORTAL_UPLOAD_BURST_LIMIT` / `PORTAL_UPLOAD_HOURLY_LIMIT` / `PORTAL_TITLE_MODEL` / `PORTAL_TITLE_TIMEOUT_SECONDS` | Optional (#2084, defaults 20 / 300 / 20 / 100 / `claude-haiku-4-5-20251001` / 15) | Workspace (client portal) rate limits and thread-title model. The limits are **enforced at these defaults whether or not the vars are set** — these only tune them |
| `PORTAL_FILE_BURST_LIMIT` / `PORTAL_FILE_HOURLY_LIMIT` / `PORTAL_FILE_DELETE_BURST_LIMIT` | Optional (#2582, v0.9.5, defaults 20 / 100 / 60) | Workspace file **downloads** per client email per 60s / 3600s, and deletes per 60s. Deliberately tighter than uploads: reading a file back out of an agent inbox is the only path exposing `extract_from_agent` (a synchronous docker-py tar read on the shared 4-worker executor, ~3× file size in RAM) to a rostered client, and the hourly tier is the one that binds. (`PORTAL_RATING_BURST_LIMIT` / `_HOURLY_LIMIT` exist in code — 60 / 300 — but are forwarded by no compose file, so they are inert in `.env`) |
| `TRINITY_PREINSTALL_PLUGINS` / `TRINITY_PLATFORM_PLUGINS` | Optional (ent#411/#2284, defaults 1 / 1) | Base-image build arg that bakes the `abilityai/abilities` marketplace + `trinity@abilityai` plugin into the image (never fatal; `[base-image] withheld trinity@abilityai: …` names the failed step), and the agent-side runtime opt-out. Older workspace volumes receive the plugin from the boot reconciler (`plugins_reinstall`, now runs even for agents declaring no plugins); state in `~/.trinity/plugins-state.json`, compatibility INFO check I-006 |
| `OPERATOR_PLATFORM_ALERT_LIFETIME_DAYS` / `OPERATOR_PLATFORM_ALERT_SNOOZE_DAYS` | Optional (#3246, v1.0.0, defaults 14 / 7) | A platform alert expires this many days after its **last** reading; after a person ends one, the same reading files nothing for the snooze window unless its priority rises or a material field changes. A bad value falls back to the default with a WARNING. Forwarded by all three compose files |
| `INTER_AGENT_MAX_CHAIN_DEPTH` | Optional (#2806, v1.0.0, unset → 8, bounds 1–32) | Agent-to-agent hops one call chain may take; a hop past it gets 403 `inter_agent_depth_exceeded`. A **fallback**, not an override: a value saved with `PUT /api/settings/ops/config` (`inter_agent_max_chain_depth`) wins. Leave it unset unless you mean to pin it — a set variable is reported as the value's source and makes the Settings row read-only (ent#671). Forwarded by all three compose files |
| `CALLER_WAKE_MAX_PER_HOUR` | **v1.0.5** (#4357, unset → 120, bounds 0–10000, 0 = unlimited) | Wakes one callee may send the agent that delegated to it, per hour; past it the wake is skipped and audited, with one alert per window. Same fallback and read-only semantics as `INTER_AGENT_MAX_CHAIN_DEPTH`; ops key `caller_wake_max_per_hour`. Forwarded empty by all three compose files |
| `METRICS_RETENTION_DAYS` / `METRICS_DAILY_POINT_CAP` | Optional (ent#478, v1.0.0, unset → 365 / 100000) | Bootstrap values for recorded metric points: how long they are kept (0 = forever) and how many one agent may record per UTC day (0 = unlimited). Same fallback and read-only semantics as the row above; the ops keys are `metrics_retention_days` / `metrics_daily_point_cap`. Unlike the other windows, `metrics_retention_days` is not floor-seeded at boot when the env var is set |
| `METRICS_RATE_LIMIT` / `METRICS_READ_RATE_LIMIT` / `OBJECTIVES_READ_RATE_LIMIT` | Optional (ent#478 / #479 / #666, defaults 60 / 240 / 60 per agent per 60s) | `record_metrics` calls, `GET /metrics` reads (tiles, dashboard binds, `get_metrics`), and objective reads (each fans out into the agent container; the Workspace role card shares the budget). Read at backend import → `compose up -d` to apply |
| `MCP_REPORT_BACK_ENABLED` | Optional (#3232, v1.0.0, default true) | Delegation report-back: a `chat_with_agent(parallel=true, async=true)` made from a Slack, Telegram or Workspace turn has the delegated run post its outcome back into that conversation. `false` / `0` / `no` / `off` is the kill switch; any other value, empty included, leaves it on. mcp-server only — recreate it to apply |
| `TELEGRAM_GROUP_CONTEXT_MAX_MESSAGES` / `TELEGRAM_GROUP_CONTEXT_MAX_AGE_HOURS` | Optional (ent#600, v1.0.0, empty → 40 / 24) | How much of a group's recent conversation a tagged Telegram turn carries. Empty, non-integer or non-positive values fall back. Per-group on/off lives in the Telegram panel. Group sessions are now keyed per chat, not per sender |
| `NEVERMINED_MAX_INFLIGHT` / `NEVERMINED_FACILITATOR_WAIT_SECONDS` | Optional (v1.0.0, defaults 8 / 5.0) | Fleet-wide ceiling on concurrent x402 verify/settle calls to the Nevermined facilitator, and how long a call waits for a slot before answering "busy, retry". A priced agent's public URL needs no credential to make the backend dial out, so this is the bound that holds across IPs. v1.0.5 adds `NEVERMINED_DELEGATION_MAX_INFLIGHT` (4, its own semaphore for card-funding delegation verify/revoke calls, ent#966; all three compose files) |
| `READINESS_CHECK_TIMEOUT` | Optional (ent#689, v1.0.0, default 5) | Scheduler-only HTTP deadline for the readiness verdict on a calibrating companion's cron brief. Fails open. A held brief is a **skipped** execution with a reason, not a failure: check the agent's readiness stamp. Forwarded by all three compose files, absent from `.env.example` |
| `TRINITY_INSTANCE_NAME` | Optional (#1997, default empty) | Label naming THIS instance in outbound canary alerts, so instances sharing one Slack webhook stay tellable apart (`[eu2] 🚨 S-01 …`). Unset is the norm: the resolver falls back to the first DNS label of `FRONTEND_URL`, then the first 8 chars of the installation id. Truncated to 32 hostname-shaped chars |
| `MCP_BIND_ADDRESS` / `MCP_EXTERNAL_ACCESS` | **v1.0.5** (ent#1101; `.env.example` ships `127.0.0.1` / unset) | Interface the mcp-server's raw `:8080` is published on (all three compose files; empty = every interface; an upgraded `.env` without the key keeps every interface; read at container creation). `MCP_EXTERNAL_ACCESS=true` is only an env opt-in beneath the admin switch (`PUT /api/settings/mcp-external-access`), which wins both ways; default off. Agents on the Docker network are never affected |
| `TRUSTED_PROXIES` / `TRINITY_PROXY_PREFIX` / `FRONTEND_BIND_ADDRESS` / `CADDY_PROXY_PORT` | **v1.0.5** (ent#873; prod + hosted only; defaults empty / `172.30.0` / empty / `18082`) | Your own reverse proxies on other hosts (IPs/CIDRs; wildcards, default routes, loopback and the platform networks are refused at backend start); the ingress `/24` for the bundled nginx + cloudflared (refused on overlap); the interface the plain web port binds to (`--provision` sets `127.0.0.1`); and the loopback PROXY-protocol v2 listener a same-host Caddy uses. `TRINITY_BUNDLED_PROXY_TRUST=1` is hard-coded in the compose files |
| `ALLOW_PDF_UPLOADS` | **v1.0.5** (#3283, default `false`) | Allow PDF attachments in web chat and channels; original bytes only (parsing is the agent's job). Read at import → recreate the backend. All three compose files |
| `DIRECT_VOICE_ENABLED` / `GEMINI_STT_MODEL` / `GEMINI_TTS_MODELS` | **v1.0.5** (ent#1046; defaults on-when-a-speech-key-exists / `gemini-3.5-transcribe` / `gemini-3.8-flash-lite-tts,gemini-3.8-flash-tts`) | Workspace Direct calls. The env is read only as an opt-**out** (`false|0|no`); the Settings row (`GET/PUT /api/settings/direct-voice`) wins. All three compose files |
| `TRINITY_MEMORY_EMBEDDING_MODEL` / `FASTEMBED_CACHE_PATH` | **v1.0.5** (ent#1022, image-internal) | Set by the backend image for itself (model baked under `/opt/trinity/models`, `HF_HUB_OFFLINE=1`); forwarded by no compose file. Leave unset unless you build your own backend image. The switch is the Settings → General `trinity_memory_enabled` row, default off |
| `BACKEND_WORKERS` | **v1.1.0** (prod + hosted, default 2) | uvicorn worker count for the backend. No bounds are enforced: keep workers × (`DB_POOL_SIZE` + `DB_MAX_OVERFLOW`) plus the scheduler under PostgreSQL `max_connections`, and raise `BACKEND_AGENT_CALL_LIMIT` reasoning accordingly (it is per worker). Dev runs one worker with `--reload` |
| `TRINITY_CLIENT_HEADER_BUFFER_SIZE` | **v1.1.0** (#4961; prod + hosted, default `32k`) | Request-header buffer of the frontend nginx: `8k`, `16k`, `32k` or `64k`. Any other value stops the frontend at start (`render-nginx: TRINITY_CLIENT_HEADER_BUFFER_SIZE must be 8k, 16k, 32k or 64k; refusing to start`). Raise it for `400 Request Header Or Cookie Too Large` behind a sign-in proxy |
| `EVENT_LOOP_PROBE_ENABLED` / `EVENT_LOOP_STALL_THRESHOLD_MS` / `LOOP_TICK_WARN_MS` | **v1.1.0** (#4677, defaults `true` / `150` / `250`) | Event-loop probe: logs `[LoopHealth] event loop blocked N ms pid=P at <file:line>` and `[LoopHealth] <loop> tick took N ms` so a stalled worker names what blocked it. `0/false/no/off` disables. All three compose files |
| `OPENROUTER_API_KEY` / `OPENCODE_DEFAULT_PROVIDER_BASE_URL` | **v1.1.0** (#4663, defaults empty) | Provider fallbacks for OpenCode agents (an OpenRouter key; the root URL of the default provider such as Ollama). The Settings values (`/api/settings/api-keys/openrouter`, `/api/settings/opencode-provider/base-url`) win. The backend injects them into OpenCode containers at create/recreate. All three compose files |
| `GEMINI_IMAGE_MODEL` | **v1.1.0** (#4718, default `gemini-nano-banana-2.1`) | Image-generation model; the previous default was retired by the provider. All three compose files |
| `TRINITY_TAILNET_SWITCH` | **v1.1.0** (#4869, default unset) | `1` on a Linux `start.sh --provision` host installs the private-access tailnet switch (`trinity-tailnet-switch.path` / `.service`). Read **only by `start.sh`**, never by a container; an interactive `--provision` asks once and writes `1` or `0`; unattended stays off. Any value but `1` removes it at the next `start.sh --hosted` |
| `EMAIL_CONSOLE_LOG_BODY` | **v1.0.6** (#4739, default unset; **dev compose only**) | With `EMAIL_PROVIDER=console`, prints the mail body (and so the sign-in code) to the backend log. Development machines only: prod and hosted do not forward it, and there an emailed code is never in the log |
| `VERIFICATION_EMAIL_MAX_PER_MINUTE` | **v1.1.1** (#5064, default 60) | Instance-wide ceiling on sign-in code emails per minute, across every sign-in path. Past it the caller sees nothing different but no mail goes out (`[email] verification email not sent: the instance-wide limit …`). A bad value falls back to 60 with a WARNING. All three compose files |
| `SCRIPT_RUNNER_POOL_SIZE` | **v1.1.1** (#5252, empty → 8, bounds 1–64) | How many script playbooks run at once across the fleet; the `script_runner_pool_size` settings row wins. Read at backend start. All three compose files |
---

## Scripts Reference

| Script | Purpose |
|--------|---------|
| `scripts/run.sh "cmd"` | Run command locally or via SSH |
| `scripts/status.sh` | Quick health check |
| `scripts/restart.sh` | Restart all Trinity services |
| `scripts/update.sh` | Pull latest, rebuild, restart. Detects a **hosted** install (`COMPOSE_FILE=docker-compose.hosted.yml`) and delegates to `start.sh --hosted` instead of building, after checking out the git tag that matches a pinned `TRINITY_IMAGE_TAG` (shallow tag clones included; `git pull` only when the checkout is on a branch); pre-checks `CREDENTIAL_ENCRYPTION_KEY` (ent#435 boot refusal); runs the one-shot agent restart-policy sweep (#2541) after the platform is up; waits for the ent#615 git token-scrub reports and flags agents that need attention plus the platform-token rotation; reports the database backend in service, a hosted install whose `.env` lost its `DATABASE_URL` line (#3159), and sign-in emails cleared by ent#720. **v1.0.5:** upstream ships `scripts/deploy/update.sh` (#3007: preflight, both-backend backup, port-drift abort, published-URL verify, schema-aware `--rollback`); prefer it when the server checkout has it, and run the #4175 SQLite→PostgreSQL copy by hand first — neither script can do it for you. Crossing v1.0.6 it stops once and needs `--accept-port-change`; `trinity update` (the `trinity-cli` package) wraps the same script |
| `scripts/backup.sh` | Manual on-demand DB backup to `~/backups/` on the host — SQLite via `sqlite3 .backup` (never a raw `cp`), bundled-PG via `pg_dump -Fc`. The platform also backs itself up nightly (#2216) |
| `scripts/tunnel.sh` | SSH tunnels for local browser access |

---

*Trinity Ops Agent — manage your sovereign AI infrastructure*
