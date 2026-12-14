---
name: rollback
description: Rollback Trinity to a previous git commit with optional database restore.
disable-model-invocation: true
allowed-tools: Bash, Read, Write
argument-hint: [commit|HEAD~N] [backup-filename]
automation: gated
---

# Rollback Trinity

## Arguments

- `$0` — Commit hash or `HEAD~N` (default: `HEAD~1`)
- `$1` — Optional: backup file to restore — a manual copy in `~/backups/` (e.g. `trinity-20260101-120000.db`) **or** one of the platform's own artifacts inside the data volume (v0.9.0+, #2216): `/data/backups/trinity-backup-YYYYMMDD.db` (nightly) or `/data/backups/pre-migration-YYYYMMDD-HHMMSS.db` (taken at boot right before the migration you are rolling back from). Pass the `/data/backups/...` path verbatim to use one of those.

## Examples

- `/rollback` — Rollback one commit
- `/rollback HEAD~3` — Rollback 3 commits
- `/rollback abc1234` — Rollback to specific commit
- `/rollback HEAD~1 trinity-20260101.db` — Rollback code and restore database

## Instructions

### 1. Verify Context

```bash
ls -la .env scripts/run.sh 2>/dev/null
```

### 2. Load Config and Show Current State

```bash
source .env
TRINITY=${TRINITY_PATH:-~/trinity}
COMPOSE=${COMPOSE_FILE:-docker-compose.prod.yml}
echo "Current version:"
./scripts/run.sh "cd $TRINITY && git log -1 --oneline"
```

### 3. Determine Target and Validate

```bash
source .env
TRINITY=${TRINITY_PATH:-~/trinity}
TARGET="${TARGET_COMMIT:-HEAD~1}"
./scripts/run.sh "cd $TRINITY && git rev-parse --verify $TARGET 2>/dev/null" || { echo "Invalid commit: $TARGET"; exit 1; }
./scripts/run.sh "cd $TRINITY && git log -1 --oneline $TARGET"
```

### 4. Show Changes That Will Be Reverted

```bash
source .env
TRINITY=${TRINITY_PATH:-~/trinity}
./scripts/run.sh "cd $TRINITY && git log --oneline $TARGET..HEAD | head -10"
```

### 5. STOP — Confirm with User

```
The following will happen:
1. Create pre-rollback database backup
2. Reset Trinity to: {target_commit}
3. {If backup specified: Restore database from {backup_file}}
4. Rebuild containers
5. Restart services

Confirm? (say "yes" to proceed)
```

**Do not proceed without explicit user confirmation.**

### 6. Pre-Rollback Backup

Safe online copy (sqlite3 backup API, bind-mount/volume + SQLite/PG auto-detected) — never `cp` a live DB:

```bash
./scripts/backup.sh     # → ~/backups/trinity-<ts>.db (or trinity-pg-<ts>.dump)
```

Record the filename as the pre-rollback backup. List the platform's own artifacts too, so the user can pick one for step 8 if they did not name a file:

```bash
./scripts/run.sh "sudo docker exec trinity-backend ls -lh /data/backups/ 2>/dev/null || echo '(no /data/backups — pre-v0.9.0 build)'"
```

### 7. Git Reset

```bash
source .env
TRINITY=${TRINITY_PATH:-~/trinity}
./scripts/run.sh "cd $TRINITY && git fetch origin && git reset --hard $TARGET"
./scripts/run.sh "cd $TRINITY && git log -1 --oneline"
```

### 8. Restore Database (if specified)

Restore with **both DB writers stopped** — backend AND scheduler (stopping only the backend leaves a live writer holding the file) — and with stale `-wal`/`-shm`/`-journal` sidecars removed beside the target first (a leftover journal from the *old* database beside a restored `.db` is a corruption hazard; harmless if absent). This is the sequence upstream's own `restore-database.sh` follows since #2216.

```bash
source .env
TRINITY=${TRINITY_PATH:-~/trinity}
COMPOSE=${COMPOSE_FILE:-docker-compose.prod.yml}

# 8a. Stop the writers
./scripts/run.sh "cd $TRINITY && sudo docker compose -f $COMPOSE stop backend scheduler"

# 8b. Data mount: bind (prod) or named volume (dev)
DATA_MOUNT=$(./scripts/run.sh "sudo docker inspect trinity-backend --format '{{range .Mounts}}{{if eq .Destination \"/data\"}}{{if eq .Type \"bind\"}}{{.Source}}{{else}}trinity_trinity-data{{end}}{{end}}{{end}}'" | tr -d '[:space:]')
DATA_MOUNT=${DATA_MOUNT:-trinity_trinity-data}

# 8c. Source: a manual copy in ~/backups (mounted at /backup) or a platform artifact already inside /data/backups
#     {backup_file} = trinity-20260101-120000.db          → SRC=/backup/{backup_file}
#     {backup_file} = /data/backups/trinity-backup-*.db   → SRC={backup_file}
./scripts/run.sh "sudo docker run --rm -v $DATA_MOUNT:/data -v ~/backups:/backup:ro alpine sh -c 'apk add --quiet sqlite && sqlite3 {SRC} "PRAGMA quick_check;" && rm -f /data/trinity.db-wal /data/trinity.db-shm /data/trinity.db-journal && cp {SRC} /data/trinity.db && chown 1000:1000 /data/trinity.db'"
```

Abort (and restart the services with step 9's `up -d`) if `quick_check` prints anything but `ok`.

**PostgreSQL instances** skip 8b/8c. Check the backend first: `./scripts/run.sh "sudo docker exec trinity-backend printenv DATABASE_URL"` (a hosted install on v1.0.0 runs the bundled `trinity-postgres` unless it predates #3159). With the writers stopped (8a):

```bash
# Bundled trinity-postgres. Which pg_restore can read a dump depends on the client that wrote it:
#   nightly /data/backups/trinity-backup-*.dump  → written by the backend image's v17 client;
#     the server-16 pg_restore inside trinity-postgres rejects it, so restore with the backend image
./scripts/run.sh "cd $TRINITY && sudo docker compose -f $COMPOSE run --rm --no-deps --entrypoint sh backend -c 'pg_restore --clean --if-exists --no-owner -d \"\$DATABASE_URL\" {backup_file}'"
#   ~/backups/trinity-pg-*.dump from scripts/backup.sh → written inside trinity-postgres; restore there
./scripts/run.sh "sudo docker exec -i trinity-postgres pg_restore -U trinity -d trinity --clean --if-exists --no-owner < ~/backups/{backup_file}"
```

This recipe has not been exercised on a live instance: the pre-rollback dump from step 6 is the safety net, so confirm it exists before running either line. An **external** PostgreSQL: `pg_restore` into an empty database, then point `DATABASE_URL` at it — see CLAUDE.md → Backup Database.

### 9. Rebuild and Restart

```bash
source .env
TRINITY=${TRINITY_PATH:-~/trinity}
COMPOSE=${COMPOSE_FILE:-docker-compose.prod.yml}
./scripts/run.sh "cd $TRINITY && sudo docker compose -f $COMPOSE build --no-cache backend frontend mcp-server scheduler"
./scripts/run.sh "cd $TRINITY && sudo docker compose -f $COMPOSE up -d backend frontend mcp-server scheduler"
sleep 10
```

Rolling back across a version that changed `docker/base-image/` leaves agents on the *newer* base image; that is safe (agents degrade forward-compatibly) but if you need the older runtime, rebuild the base image at the target commit and let agents adopt on a cold stop/start (see `/update` step 8b).

**Rolling back across v0.9.5's secret-settings migration (ent#435 / #2330) needs the pre-update database.** The migration *deletes* the plaintext `anthropic_api_key` / `github_pat` / `google_api_key` / `slack_*` rows after wrapping them into `<key>_encrypted`; pre-0.9.5 code reads only the plaintext rows, so on a post-migration DB it silently falls back to the env-var values (or nothing). Restore the pre-update artifact (`/data/backups/pre-migration-<ts>.db` or the `/update` backup) in step 8, or re-enter those credentials in Settings after the rollback. Rolling *forward* again is safe: the read path lazily re-encrypts any plaintext it finds.

**Rolling back across the ent#615 git token scrub is safe for existing agents.** Their remotes are already credential-less, and the `trinity` helper stays installed in their containers (`/etc/gitconfig` is not touched by a backend downgrade). Two things do change:
- The old backend writes token-bearing URLs again for *new* remote writes.
- An agent **recreated on a pre-0.9.5 base image** loses the helper. It then needs `GITHUB_PAT` in its `.env` or baked environment, which normal token propagation supplies.

If the base image is also rolled back, check `git fetch` on a couple of agents afterwards.

**Hosted installs** (`docker-compose.hosted.yml`, #2280): skip the build above. Set `TRINITY_IMAGE_TAG` in the server `.env` to the previous release tag (`v0.9.5`, `0.9.5`, or the exact `sha-<short>`), check out the matching tag in step 7 (`git fetch --tags && git checkout <tag>` rather than a reset to a branch commit) so the compose file and the bind-mounted `config/` match the images, and re-run `start.sh --hosted`, which also pulls that release's agent base image.

**Rolling a hosted install back across #3159 (bundled PostgreSQL, v1.0.0).** The older `docker-compose.hosted.yml` has no `postgres` service and reads `${DATABASE_URL:-}`. An install that stayed on SQLite (`DATABASE_URL=` empty) rolls back cleanly. An install that is **on the bundled PostgreSQL cannot roll back to a pre-#3159 tag**: the old stack would start without the database server and the backend would fail to connect. Its data stays in the `trinity_postgres-data` volume; roll forward again, or run the server by hand first. Never delete the `DATABASE_URL` line while on the newer compose file: absent means bundled PostgreSQL there.

**Rolling back across the v1.0.0 migrations.** Alembic `0085` cleared duplicate sign-in emails and `0089`/`0090` cancelled superseded operator-queue rows; neither downgrade restores them, so use the pre-update database if those matter. Capability grants (`agent_capability_grants`) are ignored by older code, which lets agent keys reshape agents again. `0097`–`0100` are additive or data-only: `0098` turned every `agent_sharing.allow_proactive = 0` into NULL ("never asked"; both mean no proactive messages to older code) and `0100` cleared a PostgreSQL admin's `email = username` — neither matters for a rollback. Rolling back **below v1.0.0** also re-opens what 1.0 closed: `user`-role accounts regain the operator UI (ent#837), peer skill grants (`agent_peer_skill_grants`) are ignored, so edges expose library skills again (ent#662), agent keys regain owner-wide reach on fleet routes (ent#872), and the Files routes drop the per-verb tiers. Tell the user before rolling back across it.

**Rolling back from v1.0.5 (`0101`–`0124`) to v1.0.0.** Prefer upstream's `scripts/deploy/update.sh --rollback` when the server checkout has it: it compares the schema position it recorded at update time and **refuses a code-only rollback after a migration**, printing the exact restore (PG: `DROP SCHEMA public CASCADE; CREATE SCHEMA public;` + `pg_restore --no-owner`, then `--rollback --db-restored`). By hand, know these floors and reversals:
- **Database (#4175):** an install whose SQLite was copied to PostgreSQL rolls back by checking out the old release, writing `DATABASE_URL=` (empty) and deleting `trinity.db.copied-to-postgres`; `trinity.db` is unchanged, and anything written since the copy stays in PostgreSQL only. A prod source build that moved onto the bundled `trinity-postgres` cannot go back to a v1.0.0 prod compose (no postgres service there) without running the server by hand.
- **Caddy (ent#873):** a provisioned host rolled below this range keeps a Caddyfile pointed at the `:8082` PROXY listener; re-render from the old checkout with `start.sh --provision --cloud <cloud> --caddy-only`.
- **Data-only migrations that do not reverse:** `0111` cancelled superseded platform-alert rows and `0112` closed duplicate loop runs as `abandoned`; `0116` turned every operator-resume `0` into NULL (older code reads NULL as off, so the fleet is quiet again); `0118` wrote `mcp_external_access='true'` (older code ignores it); `0107` may have moved the default skills source to a newer tag (older code keeps it there).
- **Wakes and terms** stop on the old code; `terms_acceptances` is ignored. The `ops_write` keys and `X-Trinity-Act-As-Agent` stop working (older code refuses the scope and ignores the header).

**Rolling back from v1.0.6 to v1.0.5.** v1.0.6 has no migration, so there is no database to restore and the enterprise pin is the same (`a26e522`). The older compose files publish the Vector and OTel ports again (`8686`, `4317`, `4318`, `8889`, `13133`): if the instance stays on v1.0.5, close them at the cloud or network firewall (a host firewall such as `ufw` does not filter ports that Docker publishes).

**Rolling back from v1.1.0 (`0125`–`0127`) to v1.0.6.** The update ran three migrations, so the database has to be restored first. Upstream's `trinity update --rollback` (`scripts/deploy/update.sh --rollback`) refuses at first and changes nothing; it prints three steps:
1. stop the writers (`docker compose <-f …> stop backend scheduler`);
2. restore the database from the copy taken before the update — `pre-update-<UTC date>-<time>.dump` in the backups directory on PostgreSQL (`/data/backups/` in the backend container), the `pre-migration-<ts>.db` copy on SQLite;
3. `trinity update --rollback --db-restored`.

Know these before starting:
- **Known issue #5078:** on the bundled PostgreSQL the printed restore command ends with one `pg_restore` error line about `transaction_timeout` and exit code 1. The restore is complete. Go on with the third step.
- **A rollback recreates no agent.** An agent that was restarted on v1.1.0 keeps the new image (Claude Code `2.1.322`) until its next stop and start.
- **Enterprise instances:** the submodule pin goes back from `0487dbc` (the commit the v1.1.0 tag carries) to `a26e522`.
- By hand (this skill's steps), take the same order: stop `backend scheduler`, restore the pre-update database, then check out `v1.0.6` and rebuild or re-pull. Afterwards the restored database should sit at `0124_execution_continues_execution_id`, the v1.0.6 head (bundled PostgreSQL: `docker exec trinity-postgres psql -U trinity -d trinity -c 'SELECT version_num FROM alembic_version'`).

### 10. Verify Health

```bash
source .env
BACKEND=$(./scripts/run.sh "curl -s -o /dev/null -w '%{http_code}' http://localhost:${BACKEND_PORT:-8000}/health" 2>/dev/null)
echo "Backend: HTTP $BACKEND"
```

### 11. Write Deploy Log

Create `deploys/rollback-YYYY-MM-DD-HHMMSS.md` with: date, previous version, target version, pre-rollback backup, DB restored, health result, SUCCESS/FAILED.

### 12. Report

```
## Rollback Complete
**Previous**: {old_commit}
**Current**: {new_commit}
**Pre-rollback Backup**: {filename}
**Database Restored**: {yes/no}
| Backend | {status} |
```
