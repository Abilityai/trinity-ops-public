---
name: diagnose
description: Comprehensive error analysis across all Trinity services - errors, restarts, resources, and database health.
disable-model-invocation: true
allowed-tools: Bash, Read
---

# Diagnose Instance

Run a comprehensive health and error analysis.

## Instructions

### 1. Verify Context

```bash
ls -la .env scripts/run.sh 2>/dev/null
```

### 2. Service Health

```bash
source .env
./scripts/run.sh "curl -s http://localhost:${BACKEND_PORT:-8000}/health"
./scripts/run.sh "sudo docker inspect trinity-scheduler --format='{{.State.Health.Status}}' 2>/dev/null || echo 'not found'"
# v1.1.0 (#4809): readiness — database, Redis, Docker, and when each background loop last completed (404 on older releases)
./scripts/run.sh "curl -s http://localhost:${BACKEND_PORT:-8000}/health/ready | jq -c '{status, checks, loops}' 2>/dev/null || true"
# Vector: asked inside the container (its :8686 is not published on the host since v1.0.6)
./scripts/run.sh "sudo docker exec trinity-vector wget -q -O - http://127.0.0.1:8686/health 2>/dev/null || echo 'vector: no answer'"
```

On v1.1.0 with PostgreSQL, `/health` answering 503 with `migrations: {current, head}` means the database is not at the Alembic head the image ships — read the backend log for the migration that did not complete. `"schema": "unverified"` on a 200 means the database could not be asked at that moment, not that the schema is wrong.

### 3. Recent Backend Errors

```bash
source .env
./scripts/run.sh "sudo docker logs trinity-backend --tail 500 2>&1 | grep -iE 'error|exception|failed|traceback' | tail -20"
```

### 4. Recent Scheduler Errors

```bash
source .env
./scripts/run.sh "sudo docker logs trinity-scheduler --tail 200 2>&1 | grep -iE 'error|exception|failed' | tail -10"
```

### 5. Container Restart / Exit Status

```bash
source .env
./scripts/run.sh "sudo docker ps -a --format '{{.Names}}\t{{.Status}}' | grep -E 'Restarting|Exited' | grep -E 'trinity|agent'"
```

### 5b. Agent Restart Policy, Guardrails, Wedges, Parked Calls (v0.9.5)

```bash
source .env
# #2541: `no` = pre-0.9.5 container (dies on reboot — sweep with /update step 8c); a climbing RestartCount is a crash loop
./scripts/run.sh "for c in \$(sudo docker ps -a --format '{{.Names}}' | grep '^agent-'); do echo \"\$c \$(sudo docker inspect -f '{{.HostConfig.RestartPolicy.Name}} restarts={{.RestartCount}}' \$c)\"; done"
# ent#345: every agent should say `GUARDRAILS: registration verified`; ERROR = stale base image, NO hooks run
./scripts/run.sh "for c in \$(sudo docker ps --format '{{.Names}}' | grep '^agent-'); do echo \"\$c: \$(sudo docker logs \$c 2>&1 | grep -m1 'GUARDRAILS:' || echo 'no GUARDRAILS line (pre-0.9.5 image)')\"; done"
# #2503: auto thread dumps / event-loop stalls in agent servers
./scripts/run.sh "for c in \$(sudo docker ps --format '{{.Names}}' | grep '^agent-'); do n=\$(sudo docker logs \$c --since 24h 2>&1 | grep -c '\[Diagnostics\] \(THREAD DUMP\|EVENT LOOP STALLED\)'); [ \"\$n\" != 0 ] && echo \"\$c: \$n diagnostics events (24h)\"; done; true"
# #904/#2433: outbound agent calls parked over BACKEND_AGENT_CALL_LIMIT (raise it on a busy fleet); watchdog recoveries
./scripts/run.sh "sudo docker logs trinity-backend --since 24h 2>&1 | grep -cE '\[InflightDispatch\]|recovered by watchdog' || true"
# ent#615: no agent remote may carry a credential (prints only agent names — never the URL)
./scripts/run.sh "for c in \$(sudo docker ps --format '{{.Names}}' | grep '^agent-'); do sudo docker exec \$c git -C /home/developer config --get-regexp 'remote\..*\.(url|pushurl)' 2>/dev/null | grep -qE 'https?://[^/]*@' && echo \"\$c: remote still carries a credential\"; done; true"
# ent#615 sweep reports with refused / gitmodules_hits / root_readable=0 worth acting on
./scripts/run.sh "sudo docker logs trinity-backend --tail 3000 2>&1 | grep 'ent#615: remote-token sweep' | grep -E \"'refused': [1-9]|'gitmodules_hits': [1-9]|'root_readable': 0\" | tail -5; true"
# #2742 / #2800: sync-health poller errors (PG `integer out of range` = pre-0063 schema)
./scripts/run.sh "sudo docker logs trinity-backend --since 24h 2>&1 | grep -iE 'sync.?health.*(error|failed)|integer out of range' | tail -5; true"
# v1.0.0 (#3113 / ent#752): the agent server's own /health reports the guardrail and
# skill-gate registration (the Skills tab reads skill_gate_hook since v1.0.0: "not enforced").
# A null means an old image.
./scripts/run.sh "for c in \$(sudo docker ps --format '{{.Names}}' | grep '^agent-'); do echo \"\$c \$(sudo docker exec \$c curl -s -m 5 localhost:8000/health 2>/dev/null | jq -c '[.guardrails_registration, .skill_gate_hook]' 2>/dev/null)\"; done"
# v1.0.0: image pins (Opus 5.5 needs Claude Code >= 2.1.280), pull loop, retained results
./scripts/run.sh "for c in \$(sudo docker ps --format '{{.Names}}' | grep '^agent-' | head -5); do echo \"\$c \$(sudo docker exec \$c claude --version 2>/dev/null | head -1) pull_loop=\$(sudo docker logs \$c 2>&1 | grep -c 'pull loop started')\"; done"
# v1.0.0: upgrade-time notices worth reading once (cleared sign-in emails, capped CPU,
# unlabelled orphan volumes, refused agent self-changes, chain-depth refusals)
./scripts/run.sh "sudo docker logs trinity-backend --since 24h 2>&1 | grep -E 'ent#720|\[#2318\]|\[#3214\]|capability_refused|inter_agent_depth_exceeded|effect_unguarded' | tail -10; true"
# v1.0.0: SUB-003 walking subscriptions (#3470 — 'image predates it' = old agent image),
# completed_at clamps (#3589)
./scripts/run.sh "sudo docker logs trinity-backend --since 24h 2>&1 | grep -E '\[#3470\]|\[#3589\]' | tail -10; true"
# v1.0.5 — harmless on v1.0.0 (no matches):
#   #4175 SQLite refusal; ent#873 proxy config refusals; ent#1001 routing-env pin failures;
#   #3886 Node-24 npx cache drops; #4257 queue stalls; ent#1108/ent#1102 wakes; ent#529 skills-source moves
./scripts/run.sh "sudo docker logs trinity-backend --since 24h 2>&1 | grep -E 'Refusing to start|TRUSTED_PROXIES entry|TRINITY_PROXY_PREFIX|\[#4257\] queue head blocked|operator-resume: re-dispatched|caller_wake|followed the bundled pin|Deactivated .* MCP key' | tail -10; true"
./scripts/run.sh "for c in \$(sudo docker ps --format '{{.Names}}' | grep '^agent-'); do sudo docker logs \$c 2>&1 | grep -qE 'could not pin the routing env|Node major changed' && echo \"\$c: \$(sudo docker logs \$c 2>&1 | grep -mE1 'could not pin the routing env|Node major changed')\"; done; true"
# v1.0.5 ent#1168: agents whose SSH port is still published on every interface (pre-1.0.5 containers, until recreated)
./scripts/run.sh "for c in \$(sudo docker ps -a --format '{{.Names}}' | grep '^agent-'); do b=\$(sudo docker inspect -f '{{range \$p, \$v := .HostConfig.PortBindings}}{{if eq \$p \"22/tcp\"}}{{range \$v}}{{.HostIp}}{{end}}{{end}}{{end}}' \$c); case \"\$b\" in ''|0.0.0.0) echo \"\$c: SSH on every interface\";; esac; done; true"
# v1.0.6 (#4739): the telemetry services publish no host ports. A "->" here = the instance is older than v1.0.6,
# or the two containers were not recreated after the upgrade (compose up -d vector otel-collector)
./scripts/run.sh "sudo docker ps --format '{{.Names}}  {{.Ports}}' | grep -E 'vector|otel'"
# v1.0.6 (#4756): links removed from the deployed-templates store at backend start ('could not remove' = it stays)
./scripts/run.sh "sudo docker logs trinity-backend --since 24h 2>&1 | grep 'deployed-templates scan' | tail -5; true"
# v1.1.0 (#4677): event-loop probe — what blocked a backend worker, and slow background cycles
./scripts/run.sh "sudo docker logs trinity-backend --since 24h 2>&1 | grep '\[LoopHealth\]' | grep -v 'probe started' | tail -10; true"
# v1.1.0 (#4961, prod/hosted): a frontend that will not start because of TRINITY_CLIENT_HEADER_BUFFER_SIZE
./scripts/run.sh "sudo docker logs trinity-frontend --tail 50 2>&1 | grep 'refusing to start' | tail -3; true"
```

v1.0.5 access checks (admin token; every route 404s on v1.0.0): the off-box MCP switch (ent#1101 — `enabled:false` means this agent's own MCP key is refused from off-box), the terms gate (ent#1107), the queue-stall threshold (#4267), and whether the ops key's owner is still an admin (#3180 — a 403 `ops_owner_not_admin` from the key itself is the symptom):

```bash
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/settings/mcp-external-access | jq -c '{enabled, source, raw_port_bind_address}'
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/terms/current | jq -c '{required, version}'
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/settings/queue-stall-alert-minutes | jq -c .
```

v1.0.0 access checks (admin token): peer-skill calls refused since the upgrade, and `user`-role accounts that now get 403 `workspace_only` on operator routes:

```bash
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/skills/peer-grants/drift | jq
curl -s -H "Authorization: Bearer $TOKEN" http://$HOST:${BACKEND_PORT:-8000}/api/users | jq -r '.[] | select(.role=="user") | .username'
```

Flag: a pending `base-image-stale-fleet-` item on `trinity-system` or a `[fleet-image] N stale agent(s)` / `could not check` line in the backend log (v1.0.5 rc4, #4483 — `sudo docker logs trinity-backend 2>&1 | grep '\[fleet-image\]' | tail -5`; stale agents need a stop/start, `could not check` means the verdict is unknown, not clean), any agent listed with SSH on every interface (v1.0.5 — recreate it), any `guardrails_registration` or `skill_gate_hook` other than `ok` (a `null` pair means the agent is still on a pre-pin base image), any `ent#720 duplicate sign-in email` line (that account lost email sign-in), repeated `capability_refused` (an orchestrator agent needs a grant — CLAUDE.md → Self-change grants), any `no` policy, any `GUARDRAILS: ERROR`, any `did not apply the per-spawn credential` (#3470, old image), a non-empty peer-skill drift list (grant or accept the refusals — CLAUDE.md → Peer skill grants), a `user` account that operates agents (raise it to `operator`), any diagnostics events, a non-trivial parked/recovered count, any agent whose remote still carries a credential, or any sweep report with `refused` > 0, `gitmodules_hits` > 0 (**rotate the platform token**) or `root_readable` 0.

Flag (v1.0.6 / v1.1.0): a `vector` or `otel` line that still shows `->` (the telemetry ports are still published — recreate the two containers, and until then close 8686, 4317, 4318, 8889 and 13133 at the cloud or network firewall); a `deployed-templates scan: could not remove link` line; `[LoopHealth] event loop blocked` lines that repeat with the same code location (report the location upstream; the thresholds are `EVENT_LOOP_STALL_THRESHOLD_MS` / `LOOP_TICK_WARN_MS`); a `render-nginx: … refusing to start` line (fix `TRINITY_CLIENT_HEADER_BUFFER_SIZE`: `8k`, `16k`, `32k` or `64k`); `/health/ready` answering `not_ready` (`checks` holds `database`, `redis` and `docker` — `ok` when they answer — and `schema`: `at_head`, `behind` or `unknown`); on v1.1.0, running agents whose `claude --version` is below `2.1.322` (not stopped and started since the update — they run without the skills and commands change, the git-sync rules and the new default model); a managed-hooks alert in the operator queue (v1.1.0, #4743: the named agent reports that Claude Code is not applying Trinity's managed hooks, and restricted turns are refused for it).

### 6. Disk Space

```bash
source .env
./scripts/run.sh "df -h | grep -E '/$|/var' | awk '{if (\$5+0 > 80) print \"WARNING: \" \$0; else print \$0}'"
```

### 7. Docker Disk Usage

```bash
source .env
./scripts/run.sh "sudo docker system df"
```

### 8. Container Resources

```bash
source .env
./scripts/run.sh "sudo docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}' | grep -E 'trinity|agent'"
```

### 9. Database Integrity

Backend-aware, and read through the backend's own `/data` mount so it is right for the dev named volume and for a prod or hosted bind mount alike. A hosted install on v1.0.0 runs the bundled PostgreSQL unless it predates #3159.

```bash
source .env
DB_URL=$(./scripts/run.sh "sudo docker exec trinity-backend printenv DATABASE_URL 2>/dev/null" 2>/dev/null | tr -d '[:space:]' || true)
if [[ "$DB_URL" == postgresql://* ]]; then
    # One head expected; two means migrations are silently not applying
    ./scripts/run.sh "sudo docker exec trinity-backend alembic heads"
    ./scripts/run.sh "sudo docker ps --format '{{.Names}}' | grep -qx trinity-postgres && sudo docker exec trinity-postgres pg_isready -h 127.0.0.1 -U trinity -d trinity || echo 'external PostgreSQL — check it with your provider tooling'"
else
    ./scripts/run.sh "sudo docker exec trinity-backend python3 -c \"import sqlite3; c=sqlite3.connect('file:/data/trinity.db?mode=ro',uri=True); print(c.execute('PRAGMA integrity_check').fetchone()[0])\""
    # Hosted on SQLite after #3159: the selector must be an EMPTY line, never absent
    ./scripts/run.sh "grep -q 'container_name: trinity-postgres' ${TRINITY_PATH:-~/trinity}/${COMPOSE_FILE:-docker-compose.prod.yml} && (grep -qE '^DATABASE_URL=' ${TRINITY_PATH:-~/trinity}/.env && echo 'hosted selector ok' || echo 'WARNING: hosted compose bundles PostgreSQL and .env has no DATABASE_URL line — the next compose up boots an EMPTY PostgreSQL'); true"
    # v1.0.5 (#4175): a SQLite install is refused at the NEXT upgrade unless copied first (python -m db.sqlite_to_postgres)
    ./scripts/run.sh "grep -q 'Refusing to start: SQLite' ${TRINITY_PATH:-~/trinity}/scripts/deploy/start.sh 2>/dev/null && echo 'WARNING: this checkout refuses SQLite — copy the data to PostgreSQL before starting (CLAUDE.md → Update Trinity → v1.0.5 notes)'; true"
fi
```

### 9b. Silent Maintenance-Job Failures (v0.9.0+)

Two jobs whose failure mode is "healthy container, nothing happening" — the class behind #1478/#1871/#2205/#2216. Both need an admin token (see CLAUDE.md → API Access).

```bash
source .env
# Admin token minted ON the host (ADMIN_PASSWORD from this agent's .env) so the query needs no tunnel
./scripts/run.sh "TOKEN=\$(curl -s -X POST http://localhost:${BACKEND_PORT:-8000}/token -H 'Content-Type: application/x-www-form-urlencoded' -d 'username=admin&password=$ADMIN_PASSWORD' | jq -r .access_token); \
  curl -s -H \"Authorization: Bearer \$TOKEN\" http://localhost:${BACKEND_PORT:-8000}/api/settings/retention | jq -c '.backup, {blocked_sweeps, pending_acknowledgements}'"
# Nightly DB backup (#2216): status/last success/age/artifact count. enabled:false ⇒ DB_BACKUP_ENABLED=false.
./scripts/run.sh "sudo docker exec trinity-backend ls -lh /data/backups/ 2>/dev/null | tail -5"
# Log archival (#2205): the archives dir must be 1000:1000 and writable, else /data/logs grows unbounded
./scripts/run.sh "sudo docker exec trinity-backend sh -c 'ls -ld /data /data/logs /data/archives; touch /data/archives/.perm-probe && rm /data/archives/.perm-probe && echo archives-writable'"
./scripts/run.sh "sudo docker exec trinity-backend du -sh /data/logs /data/archives /data/backups 2>/dev/null"
# Platform alarms filed under sentinel names (_db-backup, _log-archive) — pending items are actionable
./scripts/run.sh "sudo docker logs trinity-backend --tail 2000 2>&1 | grep -E '\[DBBackup\]|\[ArchiveStorage\]|REFUSED' | tail -10"
```

Flag: `.backup.last_status` ≠ `ok`, newest success > 3 days old, `blocked_sweeps` non-empty, `/data/archives` not writable, or `/data/logs` far larger than `LOG_RETENTION_DAYS` should allow.

### 10. Network Check

```bash
source .env
./scripts/run.sh "sudo docker network ls | grep trinity"
```

### 11. Summary Report

```
## Diagnostic Report

### Health Status
| Service | Status |
|---------|--------|
| Backend | ✓/✗ |
| Scheduler | ✓/✗ |

### Issues Found
**Errors**: {count}
{top error types}

**Container Issues**: {any restarting/exited}

**Resource Warnings**: {disk/memory}

**Database**: {integrity result}

**Maintenance jobs**: backups {ok/failed/stale/disabled, last success}, archives {writable/NOT}, retention {blocked sweeps}

**Agent runtime (v0.9.5+)**: restart policy {n agents still `no`}, guardrails {verified / n ERROR; /health registration ok / n not ok / n old image}, wedge diagnostics {n events}, parked calls {n}, git remotes {clean / n with credential; sweep refused/gitmodules/unreadable}, sync-health {ok / errors}

**v1.0.5 (if applicable)**: database {PostgreSQL / SQLite — refused at next upgrade}, external MCP access {on / off}, terms {required / off}, wakes since boot {n}, queue stalls {n}, routing-env pin failures {n agents}, skills source {held / moved to <tag>}

**v1.0.6 / v1.1.0 (if applicable)**: telemetry ports {not published / STILL PUBLISHED}, Vector {ok / no answer}, readiness {ready / not_ready: <check>}, event-loop stalls {n lines, top location}, agents on the pre-1.1.0 image {n}, managed-hooks alert {none / agents named}

### Recommendations
{Specific next steps based on findings}
```
