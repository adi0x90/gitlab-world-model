# GitLab Interactivity Guide (Local Running Target)

This guide is for the currently running local GitLab target used by this workspace.
Verified on **2026-03-02**.

## 1) Runtime Snapshot (Use This First)

- GitLab image: `gitlab/gitlab-ce:16.8.0-ce.0`
- Container name: `gitlab-cve-2024-0456-prepatch`
- Web URL: `http://localhost:8941`
- SSH port mapping: `localhost:2241 -> container:22`
- Compose file: a local `docker-compose.yml` pinning the image above (any directory works; `~/targets/gitlab-cve-2024-0456-prepatch` used below)
- This is **CE**, not EE:
  - `GET /api/v4/version` reports `"enterprise": false`
  - `GET /api/v4/workspaces` returns `404` in this environment

Quick health checks:

```bash
docker ps --filter name=gitlab-cve-2024-0456-prepatch --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
curl -s -o /tmp/signin_probe.out -w '%{http_code}\n' http://localhost:8941/users/sign_in
```

Expected `/users/sign_in` status: `200` or `302`.

---

## 2) Web UI Access

Open:
- Sign-in: `http://localhost:8941/users/sign_in`
- Home: `http://localhost:8941`

Default root credentials from compose config:
- Username: `root`
- Email: `root@example.com`
- Password: `RootPass@123!`

If login fails after restart, wait until GitLab is fully up (can take several minutes).

---

## 3) API Access Model

### 3.1 REST API

- Base: `http://localhost:8941/api/v4`
- Auth header: `PRIVATE-TOKEN: <PAT>`

Example:

```bash
ROOT_PAT="$(cat /tmp/gitlab_root_token.txt)"
curl -sS --fail -H "PRIVATE-TOKEN: ${ROOT_PAT}" \
  http://localhost:8941/api/v4/version | jq
```

### 3.2 GraphQL API

- Endpoint: `http://localhost:8941/api/graphql`
- Auth header: `Authorization: Bearer <PAT>`

Example:

```bash
ROOT_PAT="$(cat /tmp/gitlab_root_token.txt)"
curl -sS --fail -X POST \
  -H "Authorization: Bearer ${ROOT_PAT}" \
  -H 'Content-Type: application/json' \
  http://localhost:8941/api/graphql \
  --data '{"query":"query{currentUser{username id}}"}' | jq
```

### 3.3 API Structure You’ll Use Most

- Users: `/api/v4/users`, `/api/v4/users/:id`
- Projects: `/api/v4/projects`, `/api/v4/projects/:id`
- Repositories:
  - branches: `/api/v4/projects/:id/repository/branches`
  - files: `/api/v4/projects/:id/repository/files/:file_path`
- Merge requests: `/api/v4/projects/:id/merge_requests/:iid`

Common pattern:
1. Create/read resource with REST.
2. Capture IDs from JSON (`jq -r '.id'`, `jq -r '.iid'`).
3. Use those IDs in follow-up API calls.

---

## 4) Token Management (PAT)

### 4.1 Fast bootstrap (recommended)

Mint a root PAT directly in the container:

```bash
docker exec gitlab-cve-2024-0456-prepatch gitlab-rails runner '
  u = User.find_by(username: "root")
  t = u.personal_access_tokens.new(
    name: "bootstrap-#{Time.now.to_i}",
    scopes: ["api"],
    expires_at: Date.today + 30
  )
  t.ensure_token
  t.save!
  puts t.token
' | tee /tmp/gitlab_root_token.txt && chmod 600 /tmp/gitlab_root_token.txt
```

### 4.2 Create test users quickly

Via the admin API using the minted root PAT:

```bash
curl -sS -X POST -H "PRIVATE-TOKEN: $(cat /tmp/gitlab_root_token.txt)" \
  "http://localhost:8941/api/v4/users" \
  --data-urlencode "email=user@example.com" \
  --data-urlencode "username=user" \
  --data-urlencode "name=User" \
  --data-urlencode "password=Password123!" \
  --data-urlencode "skip_confirmation=true"
```

Mint a user PAT with `POST /api/v4/users/{id}/personal_access_tokens` (`scopes[]=api`).

### 4.3 Security hygiene

Treat PATs as secrets:

```bash
chmod 600 /tmp/gitlab_root_token.txt
```

Do not paste PATs into docs, commits, or logs.

---

## 5) Docker/Container Interaction (Deep Inspection)

### 5.1 Start/stop target

```bash
cd ~/targets/gitlab-cve-2024-0456-prepatch   # wherever your docker-compose.yml lives
docker compose up -d
docker compose down
```

### 5.2 Logs and service health

```bash
docker logs -f gitlab-cve-2024-0456-prepatch
docker exec gitlab-cve-2024-0456-prepatch gitlab-ctl status
docker exec gitlab-cve-2024-0456-prepatch gitlab-rake gitlab:env:info
```

### 5.3 Open shell inside container

```bash
docker exec -it gitlab-cve-2024-0456-prepatch bash
```

Useful inside container:

```bash
gitlab-ctl status
gitlab-ctl tail puma
gitlab-ctl tail sidekiq
gitlab-ctl tail nginx
cat /etc/gitlab/gitlab.rb
```

### 5.4 Rails-level introspection (very useful for LLM debugging)

```bash
docker exec gitlab-cve-2024-0456-prepatch gitlab-rails runner 'puts "users=#{User.count} projects=#{Project.count} mrs=#{MergeRequest.count}"'
```

Mint PAT from inside container (admin/root context):

```bash
docker exec gitlab-cve-2024-0456-prepatch gitlab-rails runner '
  u = User.find_by_username("root")
  token = u.personal_access_tokens.new(name: "debug-token", scopes: ["api"], expires_at: Date.today + 30)
  token.ensure_token
  token.save!
  puts token.token
'
```

---

## 6) High-Leverage Command Patterns

### 6.1 Capture response body + HTTP status in one call

```bash
RESP="$(curl -sS -w '\n%{http_code}' -H "PRIVATE-TOKEN: ${ROOT_PAT}" http://localhost:8941/api/v4/projects)"
BODY="$(echo "$RESP" | sed '$d')"
CODE="$(echo "$RESP" | tail -n1)"
echo "status=$CODE"
echo "$BODY" | jq
```

### 6.2 URL-encode project path form (`namespace/project`)

```bash
ENCODED_PATH='owner-user%2Fmr-assignee-target'
curl -sS --fail -H "PRIVATE-TOKEN: ${ROOT_PAT}" \
  "http://localhost:8941/api/v4/projects/${ENCODED_PATH}" | jq
```

### 6.3 Readiness wait loop (reliable for automation)

```bash
for _ in $(seq 1 120); do
  code="$(curl -s -o /tmp/gitlab_ready.out -w '%{http_code}' http://localhost:8941/users/sign_in || true)"
  if [ "$code" = "200" ] || [ "$code" = "302" ]; then
    break
  fi
  sleep 3
done
```

---

## 7) Known Environment Constraints

- This target is CE (`enterprise=false`).
- Workspaces APIs are not present here (`/api/v4/workspaces` -> `404`).
- Some world-model artifacts include workspace scenarios, but execution is blocked by target capability.

---

## 8) Best Practices for Future LLM Sessions

1. Start every session by checking container health + `/users/sign_in`.
2. Use script defaults unless you explicitly need overrides:
   - `BASE_URL=http://localhost:8941`
   - `CONTAINER_NAME=gitlab-cve-2024-0456-prepatch`
3. Prefer REST for setup (users/projects/branches/MRs), GraphQL for targeted mutation/read checks.
4. Always persist structured evidence to `/tmp/*.json` for reproducibility.
5. When behavior is surprising, confirm both:
   - API-level evidence (`curl` + `jq`)
   - server-side evidence (`gitlab-rails runner`, `gitlab-ctl tail ...`)
6. Never assume EE-only endpoints exist on this container.

---

## 9) Helper Scripts

Root-token bootstrap, test-user creation, and per-CVE lab runner scripts live in the workspace's private `docs/` tree and are not part of this published corpus. Section 4 above covers the equivalent commands.

