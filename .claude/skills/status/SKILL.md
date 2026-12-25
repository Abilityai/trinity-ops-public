---
name: status
description: Show Trinity instance health - backend, scheduler, containers, version. Run from the agent root directory.
disable-model-invocation: true
allowed-tools: Bash, Read
---

# Instance Status Check

Show the current health and status of the Trinity instance.

## Instructions

### 1. Verify Context

```bash
ls -la .env scripts/run.sh 2>/dev/null
```

If either is missing, stop and tell the user to run from the ops-agent root directory (where `.env` is).

### 2. Load Configuration

```bash
source .env
HOST=${SSH_HOST:-localhost}
echo "Host: $HOST"
```

### 3. Check Backend Health

```bash
source .env
./scripts/run.sh "curl -s http://localhost:${BACKEND_PORT:-8000}/health"
```

Report: ✓ if `{"status":"healthy", …}`, ✗ if unreachable. Since v1.1.0 (#4809) a **503 `{"status":"unhealthy","migrations":{…}}`** means the database schema is behind the image (report it as "schema behind", not "down"), and `GET /health/ready` names which dependency is failing (`checks.database|redis|docker|schema`).

### 4. Check Scheduler Health

```bash
source .env
./scripts/run.sh "sudo docker inspect trinity-scheduler --format='{{.State.Health.Status}}' 2>/dev/null || echo 'not found'"
```

Report: ✓ if "healthy", ✗ otherwise.

### 4b. Check for Scheduler 403 Errors (INTERNAL_API_SECRET)

```bash
source .env
RECENT_403=$(./scripts/run.sh "sudo docker logs trinity-scheduler --since 10m 2>&1 | grep -c '403 Forbidden'" | tr -d '[:space:]')
if [ "${RECENT_403:-0}" -gt 0 ] 2>/dev/null; then
  echo "CRITICAL: $RECENT_403 scheduler 403 errors in last 10 min — INTERNAL_API_SECRET missing or mismatched"
fi
```

### 5. Container Status

```bash
source .env
./scripts/run.sh "sudo docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}' | grep -E 'trinity|agent' | head -20"
```

### 6. Current Version

```bash
source .env
TRINITY=${TRINITY_PATH:-~/trinity}
./scripts/run.sh "cd $TRINITY && git log -1 --oneline"
# #1814: version = code in service, image_version = build it runs inside; DIFFERENT ⇒ stale image (run /update's rebuild step)
# #2380: install_source = do-marketplace | vultr-marketplace | do-script | script | unknown (first-boot, immutable)
./scripts/run.sh "curl -s http://localhost:${BACKEND_PORT:-8000}/api/version | jq -c '{version, image_version, git_commit_short, edition, install_source}'"
# hosted install? (docker-compose.hosted.yml, #2280) — then TRINITY_IMAGE_TAG is the version selector and must be pinned
./scripts/run.sh "sudo docker inspect trinity-backend --format '{{index .Config.Labels \"com.docker.compose.project.config_files\"}}' 2>/dev/null; grep -E '^TRINITY_IMAGE_TAG=' ${TRINITY_PATH:-~/trinity}/.env 2>/dev/null || true"
```

### 7. Summary Output

```
## Trinity Status
**Host**: {SSH_HOST or localhost}

### Health
| Service | Status |
|---------|--------|
| Backend | ✓/✗ |
| Scheduler | ✓/✗ (INTERNAL_API_SECRET OK/MISSING) |

### Version
{commit} · API {version} (image {image_version}{, STALE IMAGE if different}) · {source build | hosted @ TRINITY_IMAGE_TAG} · install_source {…}

### Containers
{table}
```
