---
name: update
description: Update Trinity to latest version - backup DB, git pull, rebuild containers, restart, verify health. Options: --wait to wait for running executions, --force to skip the check.
disable-model-invocation: true
allowed-tools: Bash, Read, Write
automation: gated
---

# Update Trinity

Pull latest code, rebuild containers, restart services, and verify health. Logs everything to `deploys/YYYY-MM-DD-HHMMSS.md`.

## Instructions

### 1. Verify Context

```bash
ls -la .env scripts/run.sh 2>/dev/null
```

### 2. Load Configuration

```bash
source .env
TRINITY=${TRINITY_PATH:-~/trinity}
COMPOSE=${COMPOSE_FILE:-docker-compose.prod.yml}
BRANCH=${TRINITY_BRANCH:-main}
echo "Target branch: $BRANCH"
case "$COMPOSE" in *hosted*) echo "MODE: hosted (prebuilt GHCR images, #2280)";; *) echo "MODE: source build";; esac
```

**Hosted installs** (`COMPOSE_FILE=docker-compose.hosted.yml`, v0.9.5) do not build: the upgrade is `start.sh --hosted`, which pulls the four platform images **and** the agent base image (retagged `trinity-agent-base:latest`) and brings the stack up. Never `docker compose pull` alone — it leaves every agent on the old runtime. The release is selected by `TRINITY_IMAGE_TAG` in the server `.env`; check it is pinned before proceeding (`latest` moves on every release, so an unpinned tag makes this an unscheduled major upgrade):

```bash
./scripts/run.sh "grep -E '^TRINITY_IMAGE_TAG=' ${TRINITY_PATH:-~/trinity}/.env | tail -1 || echo 'TRINITY_IMAGE_TAG UNSET (= latest)'"
./scripts/run.sh "cd ${TRINITY_PATH:-~/trinity} && git describe --tags --always && (git symbolic-ref -q --short HEAD || echo 'detached HEAD (tag clone)')"
```

A hosted upgrade is three moves, in this order: set the new `TRINITY_IMAGE_TAG` in the server `.env` (the last line wins), **check out the matching git tag**, run `start.sh --hosted`. The checkout matters because the compose file and the bind-mounted `config/` have to match the images, and a marketplace or one-command install is a `--depth 1 --branch <tag>` clone with a detached HEAD, on which `git pull` is not an upgrade. Ask the user which release tag they want and set it before continuing; `scripts/update.sh` then does the checkout and the start.

### 2a. Hosted database selector (v1.0.0, #3159)

Only when the target release bundles PostgreSQL in `docker-compose.hosted.yml`. Record what the instance runs **before** the upgrade, so the result can be compared afterwards:

```bash
./scripts/run.sh "sudo docker exec trinity-backend python3 -c 'import db.engine as e; print(\"is_sqlite:\", e.is_sqlite())'"
./scripts/run.sh "grep -nE '^[[:space:]]*(export[[:space:]]+)?(DATABASE_URL|POSTGRES_PASSWORD)=' ${TRINITY_PATH:-~/trinity}/.env | sed -E 's/=.+/=<set>/'"
```

An install on SQLite stays on SQLite: `start.sh --hosted` writes an empty `DATABASE_URL=` and generates `POSTGRES_PASSWORD`, and an idle `trinity-postgres` starts beside it. Nothing is migrated. Do not run a bare `docker compose -f docker-compose.hosted.yml …` before `start.sh` has run once (the file will not render without the password), and never delete the `DATABASE_URL` line (absent selects the empty bundled PostgreSQL). After the upgrade `is_sqlite` must read the same as before. Moving to PostgreSQL is a separate, deliberate step: `/migrate-to-postgres`.

**External PostgreSQL:** Alembic `0064` runs `CREATE EXTENSION IF NOT EXISTS pg_trgm` and fails the boot if the role cannot. On a managed server create the extension as an admin first.

### 2a-bis. SQLite is refused past v1.0.0 (v1.0.5, #4175) — stop here if the target has it

Only when the target checkout or image is **newer than v1.0.0** (`git show <target>:scripts/deploy/start.sh | grep -c 'Refusing to start: SQLite'` prints 1). On that range every compose file bundles PostgreSQL, `POSTGRES_PASSWORD` must exist for *any* file to render, and the backend/scheduler images refuse SQLite; `start.sh` refuses **before pulling** when `trinity.db` holds data. If `is_sqlite` read `True` in 2a, **the copy is a separate, by-hand step before step 7** — neither this skill's script nor upstream's `update.sh` can do it (upstream's restores the old checkout on the refusal):

```bash
# 1. target checkout + image, stack stopped (hosted: TRINITY_IMAGE_TAG=<target> in .env too)
./scripts/run.sh "cd $TRINITY && git fetch --tags && git checkout -q <target> && sudo docker compose -f $COMPOSE stop backend scheduler"
./scripts/run.sh "cd $TRINITY && sudo docker compose -f $COMPOSE pull backend 2>/dev/null || sudo docker compose -f $COMPOSE build backend frontend mcp-server scheduler"  # #4547: all four, or three stay on the old release
# 2. POSTGRES_PASSWORD present (start.sh writes it even when it refuses), NO DATABASE_URL= line
./scripts/run.sh "grep -cE '^POSTGRES_PASSWORD=.+' $TRINITY/.env; grep -nE '^DATABASE_URL=' $TRINITY/.env || echo 'no DATABASE_URL line (good)'"
# 3. copy — snapshots trinity.db beside itself, never writes the source, writes trinity.db.copied-to-postgres on success
./scripts/run.sh "cd $TRINITY && sudo docker compose -f $COMPOSE run --rm backend python -m db.sqlite_to_postgres"
```

Exit 1 usage · 2 rowcount mismatch · 3 schema drift · 4 load error / NUL byte / target already holds rows — **stop on any non-zero** and read `docs/migrations/SQLITE_TO_POSTGRES.md` on the server. A v1.0.0 hosted install that stayed on SQLite has an empty `DATABASE_URL=` line from 1.0.0's `start.sh`: delete it after the copy, or `start.sh` refuses again. Keep `trinity.db` until the result is checked; writes after the copy exist only in PostgreSQL. To stay on SQLite for one release instead (**target v1.0.5–v1.1.0 only; v1.1.1 retired the switch, #5236**): `DATABASE_URL=` **and** `TRINITY_ALLOW_SQLITE=1` in the server `.env`. Ask the user before running the copy — it is the one irreversible-feeling step in this skill, even though the SQLite file is untouched.

### 2a-ter. Crossing v1.0.6, v1.1.0, v1.1.1 or v1.1.2 — read before starting

Full detail: CLAUDE.md → Update Trinity → the v1.0.6 / v1.1.0 / v1.1.1 / v1.1.2 upgrade notes.

- **From v1.0.5 or earlier to v1.0.6 or later:** upstream's `scripts/deploy/update.sh` (`trinity update`) stops once with `the target would change where services are published` and `MOVED … -> [none]` lines, because `vector` and `otel-collector` lose their host ports (#4739). It restores the checkout and changes nothing. Confirm those two are the only services listed, then re-run with `--accept-port-change`. `--check` does not report this. Tell the user that any host-side monitor on `:8686`, `:8889` or `:13133` goes dark afterwards.
- **Target v1.1.0 or later:** three migrations (`0125`–`0127`); a later rollback needs the pre-update database restored first (`/rollback`). The platform default model becomes Claude Sonnet 5.5 on an install that never saved one (#4758) — ask the user whether to save the current default in Settings first.
- **Target v1.1.1:** eight more migrations (`0128`–`0135`) and **no release candidate was cut** — take the step 5 backup without exception. `TRINITY_ALLOW_SQLITE` is retired (#5236): a SQLite install must be copied (2a-bis) and cannot stay on SQLite. People seated on an agent get it in full by default after the upgrade (#5217): ask the user, and if that reach is not wanted turn the switch off per agent first (Settings › Guardrails, or `PUT /api/agents/{n}/guardrails {"primary_reach": false}` from a signed-in session; the key is accepted only once the target is running, so do it right after step 11 otherwise).
- **Target v1.1.2:** one more migration (`0136`) and again **no release candidate** — take the step 5 backup. No `.env` or compose key changes. Before starting, list OpenCode agents whose `.env` sets a provider address (`OPENCODE_PROVIDER_<ID>_BASE_URL`, `_NPM`, `OPENCODE_OLLAMA_BASE_URL`): after the update that line is ignored and those turns are refused until the owner enters the provider under the agent's Settings → General → "Your own model provider" (#5428). On a dev-compose install (plain `start.sh`), run `docker compose up -d -V --no-deps frontend` once after the update so the frontend takes the new packages.

### 2b. Pre-check `CREDENTIAL_ENCRYPTION_KEY` (v0.9.5, ent#435)

```bash
./scripts/run.sh "grep -cE '^CREDENTIAL_ENCRYPTION_KEY=.+' ${TRINITY_PATH:-~/trinity}/.env"
```

`0` ⇒ **stop**. The 0.9.5 secret-settings migration (#2330) encrypts six credential rows in `system_settings` at first boot and the backend refuses to start without the key when such rows exist. Set it (`openssl rand -hex 32`) and only then continue. Note for the summary: after this upgrade the operator must **rotate every credential that was entered via Settings** — old backups still hold plaintext.

### 2c. Workspace-only `user` role (v1.0.0, ent#837) — only when the target is v1.0.0 or later

Platform role `user` becomes **Workspace-only**: every operator route, MCP key and `/ws/events` answers 403 `workspace_only` for it, and no migration promotes anyone. List the accounts first (admin token from `POST /token`; works on both database backends):

```bash
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/users \
  | jq -r '.[] | select(.role=="user") | [.username, .email, .last_login] | @tsv'
```

If any of them operate agents, **stop and ask the user** which to raise before continuing. Raising is `PUT /api/users/{username}/role {"role":"operator"}` from an admin **JWT session** (keys refused) or Settings → Access. Runbook on the server after the pull: `docs/migrations/WORKSPACE_ONLY_USER_ROLE_2026-10.md`.

### 3. Check Running Executions

```bash
source .env
TOKEN=$(./scripts/run.sh "curl -s -X POST http://localhost:${BACKEND_PORT:-8000}/token \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'username=admin&password=${ADMIN_PASSWORD}'" | jq -r '.access_token' 2>/dev/null)

RUNNING=$(./scripts/run.sh "curl -s -H 'Authorization: Bearer $TOKEN' \
  http://localhost:${BACKEND_PORT:-8000}/api/executions?status=running 2>/dev/null" | jq '.executions | length' 2>/dev/null || echo 0)
echo "Running executions: $RUNNING"
```

- With `--force`: log and proceed
- Without args and executions running: ask user to wait, proceed, or cancel

### 4. Initialize Deploy Log

```bash
mkdir -p deploys
DEPLOY_FILE="deploys/$(date +%Y-%m-%d-%H%M%S).md"
```

Start log with header: date, host, branch, operator (Claude Code).

### 5. Backup Database

Use the safe online-backup primitive — **never `cp` a live `trinity.db`** (a raw copy mid-write, ignoring its journal, can be torn or stale; upstream retired its own `cp`-based script for this reason, #2216). `scripts/backup.sh` auto-detects bind mount vs named volume and SQLite vs bundled PostgreSQL:

```bash
./scripts/backup.sh          # → ~/backups/trinity-<ts>.db (SQLite, sqlite3 .backup + quick_check)
                             #   or ~/backups/trinity-pg-<ts>.dump (bundled PG, pg_dump -Fc)
```

Exit code 2 = the instance runs a **managed/external PostgreSQL** — take the backup with `pg_dump -Fc` against the host (or the provider's snapshot) before continuing; do not skip.

Since v0.9.0 the backend also writes `/data/backups/pre-migration-<ts>.db` at boot whenever a schema migration is pending, and the nightly job keeps `trinity-backup-YYYYMMDD.*` there — list them with `./scripts/run.sh "sudo docker exec trinity-backend ls -lh /data/backups/"` if you ever need a second recovery point.

Log backup filename. Abort on failure.

### 6. Check Current Version

```bash
source .env
TRINITY=${TRINITY_PATH:-~/trinity}
BEFORE=$(./scripts/run.sh "cd $TRINITY && git log -1 --oneline")
BEHIND=$(./scripts/run.sh "cd $TRINITY && git fetch origin ${BRANCH:-main} && git rev-list HEAD..origin/${BRANCH:-main} --count" 2>/dev/null | tr -d '[:space:]')
echo "Current: $BEFORE"
echo "Behind: $BEHIND commits"
```

If 0 commits behind, log "Already up to date" and exit with summary.

### 7. Pull Latest

```bash
source .env
TRINITY=${TRINITY_PATH:-~/trinity}
BRANCH=${TRINITY_BRANCH:-main}
./scripts/run.sh "cd $TRINITY && git fetch origin $BRANCH && git checkout $BRANCH && git pull origin $BRANCH"
AFTER=$(./scripts/run.sh "cd $TRINITY && git log -1 --oneline")
echo "New version: $AFTER"
```

**Hosted with a pinned release tag:** steps 6 and 7 do not apply as written (there is no branch to be "behind"). Check out the tag instead; add `--depth 1` to the fetch only when `git rev-parse --is-shallow-repository` prints `true`:

```bash
GIT_TAG=v1.2.3     # TRINITY_IMAGE_TAG with a leading v
./scripts/run.sh "cd $TRINITY && git fetch origin tag $GIT_TAG && git checkout -q $GIT_TAG && git describe --tags"
```

Log full git output, files changed, new commit hash.

### 8. Rebuild Containers (source build) — or pull (hosted)

**Source build:**

```bash
source .env
TRINITY=${TRINITY_PATH:-~/trinity}
COMPOSE=${COMPOSE_FILE:-docker-compose.prod.yml}
./scripts/run.sh "cd $TRINITY && sudo docker compose -f $COMPOSE build --no-cache backend frontend mcp-server scheduler"
```

This step is load-bearing (#1814): `start.sh` never rebuilds platform images, so a bare `git pull` leaves the previous build running the new code. Step 11 verifies it took (`version` == `image_version`). Since v0.9.5 the frontend builds on `node:26-alpine` and the backend image needs `src/backend/shared_sessions` (rooms in OSS core, ent#443) — a custom Dockerfile without that `COPY` dies at import.

**Hosted:** skip the build and step 9 — one command pulls and starts everything:

```bash
./scripts/run.sh "cd ${TRINITY_PATH:-~/trinity} && sudo ./scripts/deploy/start.sh --hosted --unattended"
```

`manifest unknown` = `TRINITY_IMAGE_TAG` names an unpublished tag; `denied` = the GHCR package is private (report upstream, do not `docker login` around it). `start.sh` also refuses to bring a dev-stack database up under hosted (or vice versa) — bring the stack up with the file set it was installed with, or copy the data across with the recipe it prints (#2390).

### 8b. Agent Base Image — did the pulled range touch it?

```bash
source .env
TRINITY=${TRINITY_PATH:-~/trinity}
BEFORE_SHA=${BEFORE%% *}; AFTER_SHA=${AFTER%% *}
./scripts/run.sh "cd $TRINITY && git diff --name-only $BEFORE_SHA $AFTER_SHA -- docker/base-image/ | head -30"
```

If anything is listed, the fleet is on a stale agent runtime until the base image is rebuilt **and each agent is recreated**:

```bash
./scripts/run.sh "cd $TRINITY && ./scripts/deploy/build-base-image.sh"
```

Adoption rules (v0.9.0, #1809 / #1860 / #1816): a **cold stop → start** of an agent detects the rebuilt image and recreates the container (`recreate_reason: "image_drift"`); Operating Room → **Restart All** routes through the same lifecycle; `trinity-system` adopts on its next stop/start. A start of an already-*running* agent never image-recreates it. For a controlled wave that preserves run state (stopped agents stay stopped), use `/rebuild-agent` — do **not** run `docker restart agent-*` (a plain restart adopts nothing). Report which path you took and whether the user wants the wave now; the base-image rebuild itself is safe to run immediately.

**Crossing 0.9.0 → 0.9.5 the rebuild + wave is not optional** — arm64 native binary (#2537), guardrail hooks in `/etc/claude-code/managed-settings.json` (ent#345), pre-installed Trinity plugin (ent#411), Codex `auth.json` (#2333), wedge diagnostics (#2503), the 11-tool deny list (#2476), the sanitizer ReDoS fix (#2398), parked-call tracking (#2435), the `git-credential-trinity` helper (ent#615), the lock-free `git status` read (#2742) and the comma-separated `allowed-tools` parse (#2850) all ship in the image. Hosted installs got the new base image from `start.sh --hosted` in step 8; the wave is still needed.

**Crossing 0.9.5 → v1.0.0 it is not optional either.** Image-side: Claude Code pinned to `2.1.281` (#3013; `claude-opus-5-5` needs ≥ 2.1.280), `gemini-cli@0.62.0` (#2971; every Gemini turn failed on the unpinned image), pinned agent-server dependencies (#3106; an OTEL-enabled agent's server died at boot while the container stayed Up), the in-container pull loop and live auto-sync gate (ent#703, #3010, #3011), the `.claude/settings.json` content guard (ent#708), retained results (#2947), exec-form guardrail hooks and the skill-gate hook (ent#787, ent#752), and the agent `/health` guardrail fields (#3113). After the wave also check `docker exec agent-x curl -s localhost:8000/health | jq '.guardrails_registration, .skill_gate_hook'` (both `ok`) and `docker exec agent-x claude --version`.

**Rebuilt on an `-aws.N` / `-rc` image already?** Rebuild once more for 1.0: the `.env` seed that overwrote injected credentials on every restart (#3710), the files tier policy (ent#820 / ent#823 — until recreated, non-owners get 403 `agent_restart_required` on reads), the per-spawn SUB-003 credential (#3470), concurrent tool-id cross-wiring (#3712) and real API error text (#3340). Pins are unchanged (Claude Code `2.1.281`, `gemini-cli@0.62.0`, `@openai/codex@0.147.0`). Until an agent is recreated the Skills tab shows a gated skill as "not enforced".

**Past v1.0.0 (v1.0.5) the image moves to Node 24** (#3886) and pins the routing env (ent#1001), forces Gemini usage stats off (ent#986), raises the default turn limit to 200 (ent#471), refuses nested `claude`/`codex`/`gemini` on gated agents (ent#1002), spawns non-owner turns with auto-memory off (#4156) and protects `setup.sh` from the orphan sweep (#4002). After the wave expect one `[startup] Node major changed (20 -> 24): cleared the npx cache` per agent; tell the user to run `npm rebuild` in any project `node_modules` that holds native addons, and that any proxy or base-URL keys in an agent's `.env` are now ignored (set them on the container instead). Pins still unchanged; no new `/health` fields. The scheduler image also moves to APScheduler 3.11.3 (#3940, DST infinite loop) — a source build gets it from step 8.

**v1.1.0, v1.1.1 and v1.1.2 each bring a new image, and upstream says to stop and start every agent after any of them.** v1.1.2: the process clean-up no longer ends the agent's own server mid-turn (#5494), start steps survive that clean-up (#5418), `/app` is root-owned (#5427), Trinity's own git runs no repository hook (#5434), more owner-tier files and Codex login files kept out of the repository (#5435 / #5505 / #5506); pins unchanged. v1.1.0: Claude Code `2.1.322` (#4637), `opencode-ai@1.18.32`, no shell line from a skill or command (#4929), uploaded documents kept out of the agent's repository (#4753), the guardrail-event forwarder (#4425), and a container that ends when its agent server dies (#4811 — a crash now shows as a restarting container). v1.1.1: Claude Code `2.1.355` (#5404; the 5.6 models need ≥ 2.1.354), owner-tier rules for the files an agent runs (#5278 / #5312), conversations kept out of the repository and untracked files kept on the agent (#5442), `PYTHONPATH` without an empty entry (#5257 — a script that imported from its start folder needs a change). `gemini-cli@0.62.0`, `@openai/codex@0.147.0` and Node 24 are unchanged. After the wave: `docker inspect -f '{{index .Config.Labels "trinity.claude-code-version"}}' agent-x` prints the new pin, and `docker exec agent-x test -f /etc/claude-code/managed-settings.d/55-skill-shell.json`.

After the wave:

```bash
# every agent should log `GUARDRAILS: registration verified`; ERROR = still on the old image (and NO hooks run)
./scripts/run.sh "for c in \$(sudo docker ps --format '{{.Names}}' | grep '^agent-'); do echo \"\$c: \$(sudo docker logs \$c 2>&1 | grep -m1 'GUARDRAILS:')\"; done"
```

### 8c. Agent Restart-Policy Sweep (v0.9.5, #2541 — once)

Agents created on ≥ 0.9.5 are `unless-stopped`; pre-upgrade containers keep `RestartPolicy=no` until recreated and still die on a host reboot. `docker update` on a **stopped** container changes the policy without starting it, so this preserves run state:

```bash
./scripts/run.sh "for c in \$(sudo docker ps -a --format '{{.Names}}' | grep '^agent-'); do [ \"\$(sudo docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' \$c)\" = no ] && sudo docker update --restart unless-stopped \$c; done"
```

Runbook on the server: `docs/migrations/AGENT_RESTART_POLICY_2026-09.md`. Tell the user: from now on **never `docker compose down`** on this host (a recreated agent network sends every agent into a dockerd restart loop) — `stop.sh` / `compose stop` instead.

### 8d. Git Remote Token Scrub (v0.9.5, ent#615 — automatic, verify only)

The backend rewrites every agent's remote without the token, starting about 20s after boot. Old-image containers are covered too, because it installs the credential helper into them. Nothing to run. After step 11, check the report:

```bash
./scripts/run.sh "sudo docker logs trinity-backend --tail 3000 2>&1 | grep 'ent#615: remote-token sweep' | tail -20"
```

Flag any report with:
- `refused` > 0 — the agent needs its own token (Git tab);
- `gitmodules_hits` > 0 — rotating the platform token becomes **mandatory**;
- `root_readable=0` — the sweep could not look, so check that agent's remotes by hand.

Also flag operator-queue items `ent615-git-token-scrub-*`. See CLAUDE.md → Troubleshooting → "Git fetch/push fails…".

**Tell the user to rotate the platform GitHub token** (Settings → GitHub, then revoke the old one on GitHub). It used to sit in `.git/config`, process listings, log archives and `/data/skills-library/*/.git/config`, so old backups still hold it. Runbook: `docs/migrations/GIT_REMOTE_TOKEN_SCRUB_2026-09.md`.

Also mention for 0.9.5:
- `WORKSPACE_ENABLED` is retired; delete it from `.env`.
- Users must re-login and reconnect MCP clients.
- The first headroom sweep may file critical `_sub-headroom` items for over-limit subscriptions (#2419).

### 8e. v1.0.0 checks (only when the target is past v0.9.5)

After step 11, read the boot log once and report what it says:

```bash
# ent#720 (Alembic 0085): duplicate sign-in emails are cleared, earliest account keeps the address
./scripts/run.sh "sudo docker logs trinity-backend 2>&1 | grep 'ent#720' | tail -20"
# #3184 capped CPU limits, #3214 unlabelled orphan volumes (never auto-reclaimed), refused agent self-changes
./scripts/run.sh "sudo docker logs trinity-backend --since 30m 2>&1 | grep -E '\[#2318\]|\[#3214\]|capability_refused' | tail -10"
```

Tell the user:
- **Accounts named in an `ent#720` line lost email sign-in** until they re-bind the address.
- **Agent keys can no longer reshape agents without a grant** (ent#164 / ent#596): assigning skills (their own included), editing another agent's schedules, writing `CLAUDE.md` / `.claude/**`, creating or deleting agents. No agent holds a grant after the upgrade. Ask which agents orchestrate others and grant them, with an admin JWT: `PUT /api/agents/{name}/capability-grants/{skills.manage|schedules.manage|instructions.manage|agents.manage}` `{"granted": true}`. Repeated `capability_refused` lines name the agents that need one.
- **MCP keys can only be created or listed from a signed-in session**, and only a person can answer or cancel operator-queue items. Automation that did either with a key needs a rethink.
- **Git sync**: the container now pulls origin wherever auto-sync was on, and a work agent diverged from origin for more than 24h freezes its schedules (when the freeze flag is on). The clocks start at the first poll after the upgrade.
- Platform alerts in the operator queue collapse to one row per condition at boot, so the queue may look much shorter. That is expected.
- **Peer skill grants** (ent#662, Alembic `0099`): an agent calling another agent's *library* skill now needs a per-skill grant. Read the drift list and offer to grant the legitimate pairs (admin JWT):
  ```bash
  curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/skills/peer-grants/drift | jq
  # grant: PUT /api/agents/{caller}/peer-skills/{target}/{skill}  (no body)
  ```
- **Agent-key reach narrowed** (ent#629 / ent#872): orchestrator keys see only themselves, their edge targets and their spawn, fleet routes included. 404s or empty lists for siblings mean a missing edge.
- **Inbound A2A needs a credential** (ent#885): any caller that relied on the `-aws.N` keyless trusted-network path must get a key; the trusted list now governs outbound only.
- **Enterprise instances**: bump the submodule pin to `982735f`.
- Re-login and reconnect MCP clients.

### 8f. v1.0.5 notices (only when the target is newer than v1.0.0)

After step 11, check and tell the user (full detail: CLAUDE.md → Update Trinity → "v1.0.5 upgrade notes"):

```bash
# ent#1101: is off-box MCP access on? (backfilled ON where users existed; OFF on a fresh install). This agent's MCP key needs it.
./scripts/run.sh "TOKEN=\$(curl -s -X POST http://localhost:${BACKEND_PORT:-8000}/token -H 'Content-Type: application/x-www-form-urlencoded' -d 'username=admin&password=$ADMIN_PASSWORD' | jq -r .access_token); \
  curl -s -H \"Authorization: Bearer \$TOKEN\" http://localhost:${BACKEND_PORT:-8000}/api/settings/mcp-external-access | jq -c '{enabled, source, raw_port_bind_address}'; \
  curl -s -H \"Authorization: Bearer \$TOKEN\" http://localhost:${BACKEND_PORT:-8000}/api/terms/current | jq -c '{required, version}'"
# ent#1108 / ent#1102: wakes fired since boot (one billed turn each); ent#529: did the skills source move?
./scripts/run.sh "sudo docker logs trinity-backend --since 30m 2>&1 | grep -E 'operator-resume: re-dispatched|caller_wake|followed the bundled pin|\[#4257\]' | tail -10; true"
# ent#873: proxy ingress rendered? (prod/hosted) — the Caddy warning means the web image predates the listener
./scripts/run.sh "sudo docker network ls | grep -c trinity-proxy; sudo docker port trinity-frontend 8082/tcp 2>/dev/null || echo 'no PROXY listener'"
# ent#1168: agents still publishing SSH on every interface (created before 1.0.5) — the boot sweep names them too
./scripts/run.sh "sudo docker logs trinity-backend --since 30m 2>&1 | grep -iE 'AGENT_SSH_BIND_ADDRESS|every interface' | tail -5; \
  for c in \$(sudo docker ps -a --format '{{.Names}}' | grep '^agent-'); do b=\$(sudo docker inspect -f '{{range \$p, \$v := .HostConfig.PortBindings}}{{if eq \$p \"22/tcp\"}}{{range \$v}}{{.HostIp}}{{end}}{{end}}{{end}}' \$c); case \"\$b\" in ''|0.0.0.0) echo \"\$c: SSH on every interface — recreate\";; esac; done; true"
# #4483: fleet stale-image check — first pass 25s after boot, then every 10 min. 'could not check' is not 'current'.
./scripts/run.sh "sudo docker logs trinity-backend --since 30m 2>&1 | grep '\[fleet-image\]' | tail -5; true"
```

Tell the user:
- **Stale agents** (#4483): if the check above logs `N stale agent(s)` or a base image that is `outdated`, one alert on `trinity-system`'s queue names the running agents still on the old image, or says the base image itself is older than the platform (step 8b was skipped or failed). Nothing is restarted for them: offer `/rebuild-agent` or `POST /api/ops/fleet/restart`; the alert ends itself once every agent is current.
- **Database**: the instance now runs PostgreSQL (2a-bis). `trinity.db` and the `.copied-to-postgres` marker stay beside it; `scripts/backup.sh` now takes `pg_dump`s. **Enterprise instances**: submodule pin `a26e522` at v1.0.5 and v1.0.6.
- **Agents wake by default** on every answered or cancelled ask and on every delegated-run ending — a billed turn each, fleet-wide. Offer `PUT …/operator-resume {"mode":"off"}` per agent or `wake_on_ending_default=false` for the fleet.
- **Terms of use** are shown once to every browser sign-in; `PUT /api/terms {"required": false}` disables them. This skill's `POST /token` is not gated.
- **External MCP access**: `enabled:false` means every off-box MCP client (including `/mcp` and the tunnel) is refused until Settings → MCP Keys turns it on. `MCP_BIND_ADDRESS` is absent from an upgraded `.env`, so `:8080` still binds every interface — suggest adding `MCP_BIND_ADDRESS=127.0.0.1` and recreating the mcp-server.
- **Access**: about 34 routes are person-only and a dozen JWT-only (sharing, access-request decide, credentials import, subscription assign, channel binds); `user`-key integrations on those need a session. `ops_write` exists for start/stop/breaker/terminate automation.
- **Proxies**: if the user fronts Trinity with their own proxy on another host, `TRUSTED_PROXIES` must list it or every sign-in shares one rate-limit bucket; a same-host proxy must use the PROXY-protocol listener `127.0.0.1:18082`. Operator Caddy sites belong in `/etc/caddy/Caddyfile.d/`; an edited Caddyfile is no longer replaced.
- **Skills source** moves forward to the bundled pin on upgrade from now on (hold with `TRINITY_DEFAULT_SKILL_SOURCE_REF`).
- **Retrieval memory** is off by default; turning it on costs ~590 MB RSS per uvicorn worker.
- **Agent SSH** (ent#1168): new and recreated agents publish SSH on `127.0.0.1` (`AGENT_SSH_BIND_ADDRESS`) and run no sshd until a grant. Any agent the check above lists still publishes on every interface until recreated — offer `/rebuild-agent` or `POST /api/ops/fleet/restart`. Users who SSH into agents from another machine now need `ssh -J` through the host, or the VPN address in `AGENT_SSH_BIND_ADDRESS` + `SSH_HOST`.
- **Privacy** (#4499): `DO_NOT_TRACK=1` now also turns off the help widget's report and Ask channels and `ask_trinity`; `BUG_REPORTING_ENABLED` / `ASK_TRINITY_ENABLED` switch them one by one. Claude Code agents on the new base image send Anthropic no telemetry (ent#1093).
- **Models** (ent#1202): scheduled and wake turns now run on each agent's own stored model (seeded from its template at boot) instead of the platform default — expect a cost change on agents whose template names a model.
- **Invites**: set `FRONTEND_URL` if `PUBLIC_CHAT_URL` is set, or share-invite emails carry no link (ent#1255).
- Upstream now ships `scripts/deploy/update.sh` with `--check` / `--rollback`; use it for the next upgrade.

### 8g. v1.0.6 / v1.1.x notices (only when the target is newer than v1.0.5)

After step 11, check and tell the user (full detail: CLAUDE.md → Update Trinity):

```bash
# v1.0.6 (#4739): telemetry services publish no host port — no '->' expected
./scripts/run.sh "sudo docker ps --format '{{.Names}}  {{.Ports}}' | grep -E 'vector|otel'"
# v1.1.0 (#4809): readiness — which dependency, if any, is down
./scripts/run.sh "curl -s http://localhost:${BACKEND_PORT:-8000}/health/ready | jq -c '{status, checks}'"
# v1.1.1 (#5211): one visitor-shell alert per existing agent; (#4743) agents whose managed hooks are skipped; (#4930) skills source moved
./scripts/run.sh "sudo docker logs trinity-backend --since 30m 2>&1 | grep -E 'visitor_shell|managed_hooks|followed the bundled pin|\[#5118\]|\[LoopHealth\] event loop blocked' | tail -10; true"
```

Tell the user:
- **Stop and start every agent** (step 8b) — each of these releases changes the agent image; the #4483 alert names the agents still on the old one.
- **Default model** (v1.1.0): scheduled runs of agents with no model of their own move to Claude Sonnet 5.5 unless a platform default was saved. An agent that ran a chat turn before the update keeps that turn's model as its own (#5077) — set it by hand if it should follow the default.
- **Sign-in codes** (v1.0.6): never in the backend log on prod or hosted; with no working email provider the Login page points at Admin Login. Configure Resend or SMTP.
- **Skills** (v1.1.0): shell lines inside skills and custom commands no longer run on the new image; a skill that relied on one needs a change.
- **Seated people** (v1.1.1): they get the agent in full unless the per-agent switch was turned off (2a-ter). **Visitor shell**: existing agents kept it and each has one owner alert; new agents have it off.
- **Keys** (v1.1.1): a connector key may send only `message` and `caller_wait_ms` (422 `connector_field_not_allowed` otherwise); an agent key has the full view only on its own agent and its owner's agents it may call. Integrations that read turn text from `/ws/events` must fetch it by id.
- **Tunnel** (v1.1.1): Cloudflare path rules must be anchored — list in the v1.1.1 notes.
- **Provisioned hosts** (v1.1.0): `sudo systemctl restart trinity-docker-firewall` applies the new rules now; a container that reached another through a host-published port loses that path.
- **Skills library** (v1.1.1): an untouched default source moved to `v0.5.5` and re-injected the fleet; hold with `TRINITY_DEFAULT_SKILL_SOURCE_REF`.
- **v1.1.2**: OpenCode agents with a provider address in `.env` need the owner to set it in the agent's settings (2a-ter). File mentions expand only in the owner's or an admin's own words. Trinity's sync, pull and push run no repository git hook and upload no git-lfs files. Codex login files leave the repository index at the next start or Push — earlier commits keep them, so check those repositories and replace any login found. `allowed_tools_enforcement` stays off unless an admin turns it on. Dev-compose installs: recreate the frontend once (2a-ter).
- **Enterprise instances**: pin `0487dbc` at v1.1.0, `12f289c` at v1.1.1, `f14ae80` at v1.1.2.
- **Rollback** from here needs the database restored first (`/rollback`).

### 9. Restart Services (source build only)

```bash
source .env
TRINITY=${TRINITY_PATH:-~/trinity}
COMPOSE=${COMPOSE_FILE:-docker-compose.prod.yml}
./scripts/run.sh "cd $TRINITY && sudo docker compose -f $COMPOSE up -d backend frontend mcp-server scheduler"

# If Cloudflare tunnel is running, restart it too
TUNNEL=$(./scripts/run.sh "sudo docker ps --format '{{.Names}}' | grep trinity-cloudflared" | tr -d '[:space:]')
if [ -n "$TUNNEL" ]; then
  ./scripts/run.sh "cd $TRINITY && sudo docker compose -f $COMPOSE --profile tunnel up -d"
fi
```

### 10. Clean Up Build Cache

```bash
source .env
./scripts/run.sh "sudo docker image prune -f"
./scripts/run.sh "sudo docker builder prune -f"
```

### 11. Verify Health

```bash
sleep 10
source .env
BACKEND=$(./scripts/run.sh "curl -s -o /dev/null -w '%{http_code}' http://localhost:${BACKEND_PORT:-8000}/health" 2>/dev/null)
SCHED=$(./scripts/run.sh "sudo docker inspect trinity-scheduler --format='{{.State.Health.Status}}'" 2>/dev/null | tr -d '[:space:]')
./scripts/run.sh "sudo docker ps --format 'table {{.Names}}\t{{.Status}}' | grep -E 'trinity|agent'"
# #1814: version = code in service, image_version = build it runs inside. Different ⇒ step 8 did not take.
./scripts/run.sh "curl -s http://localhost:${BACKEND_PORT:-8000}/api/version | jq '{version, image_version, git_commit_short}'"
# #2216: the backend takes a pre-migration copy at boot when a migration was pending — confirm it landed
./scripts/run.sh "sudo docker logs trinity-backend --tail 500 2>&1 | grep '\[DBBackup\]' | tail -5"
# ent#435: the secret-settings migration logs what it encrypted (and tells you to rotate); a refusal names MissingEncryptionKeyError
./scripts/run.sh "sudo docker logs trinity-backend --tail 500 2>&1 | grep -E 'ent#435|MissingEncryptionKeyError' | tail -3"
# PostgreSQL only: exactly ONE alembic head. Two ⇒ `upgrade head` applied nothing (0043/0044 fork; 0045 merges).
# Expected head: 0100_admin_email_not_username at v1.0.0; 0124_execution_continues_execution_id at v1.0.5 and v1.0.6;
#                0127_operator_queue_raise_history at v1.1.0; 0135_slack_sign_ins at v1.1.1;
#                0136_agent_ownership_opencode_provider at v1.1.2.
# v1.1.0+ (#4809): /health answers 503 "unhealthy" with a migrations block while the schema is behind — give the boot time to migrate before calling it failed.
./scripts/run.sh "sudo docker exec trinity-backend alembic heads 2>/dev/null || echo '(sqlite — n/a)'"
# #4175 (v1.0.5): a refused SQLite boot shows as a restart-looping backend with this line
./scripts/run.sh "sudo docker logs trinity-backend --tail 200 2>&1 | grep -m1 'Refusing to start' || true"
```

### 12. Check INTERNAL_API_SECRET

```bash
source .env
SCHED_SECRET=$(./scripts/run.sh "sudo docker exec trinity-scheduler printenv INTERNAL_API_SECRET 2>/dev/null" | tr -d '[:space:]')
BACKEND_SECRET=$(./scripts/run.sh "sudo docker exec trinity-backend printenv INTERNAL_API_SECRET 2>/dev/null" | tr -d '[:space:]')

if [ -z "$SCHED_SECRET" ] || [ -z "$BACKEND_SECRET" ]; then
  echo "CRITICAL: INTERNAL_API_SECRET missing — scheduled executions will 403"
elif [ "$SCHED_SECRET" != "$BACKEND_SECRET" ]; then
  echo "CRITICAL: INTERNAL_API_SECRET mismatch between scheduler and backend"
else
  echo "INTERNAL_API_SECRET: OK"
fi
```

### 13. Write Deploy Summary

Write to `$DEPLOY_FILE`:

```markdown
## Summary
| Item | Value |
|------|-------|
| Previous Version | {before} |
| New Version | {after} |
| Branch | {branch} |
| Backup | {filename} |
| Backend | {HTTP 200 / failed} |
| Scheduler | {healthy / unhealthy} |
| Mode | {source build / hosted @ TRINITY_IMAGE_TAG} |
| Version / image | {version} / {image_version} — {match / STALE IMAGE} |
| Base image changed | {no / yes — rebuilt + adoption path, or PENDING} |
| Restart-policy sweep | {n agents moved to unless-stopped / already done} |
| Secret-settings migration | {not applicable / ran — ROTATE Settings-entered credentials / REFUSED (key missing)} |
| Database | {sqlite / postgresql — same as before the upgrade? yes / NO} |
| 1.0 notices | {not applicable / `user` accounts raised: … / ent#720 cleared n emails / capability grants needed for: … / peer-skill drift: n pairs / none} |
| Post-1.0 notices | {not applicable / SQLite copied to PostgreSQL (exit 0) / external MCP access on|off / terms required / wakes on / proxy listener yes|no} |
| INTERNAL_API_SECRET | {OK / CRITICAL} |
| Tunnel | {restarted / not present} |

## Result
{SUCCESS / FAILED}
```

### 14. Report to User

Concise summary: old → new version, health status, path to deploy log, any warnings.
