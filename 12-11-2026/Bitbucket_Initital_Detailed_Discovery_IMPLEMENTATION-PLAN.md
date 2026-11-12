# Implementation Plan: Initial Detailed Discovery — bitbucket_to_ghec

## Document Metadata
- **Project**: PACE SCM Migration Tooling (GitLift)
- **Phase**: Initial Detailed Discovery
- **Source Platform**: Bitbucket Cloud (REST API v2.0) & Bitbucket Data Center / Server (REST API v1.0)
- **Target Platform**: GitHub Enterprise Cloud with Enterprise Managed Users (GHEC EMU)
- **Target Repository**: `pace-scm-migration-scripts/bitbucket_to_ghec/`
- **Reference Implementation**: `pace-scm-migration-scripts/gitlab_to_github/`
- **Execution Engine**: Temporal Workflow Engine / PACE Script Executor Worker Pods

---

## 1. Overview & Architecture Summary

### 1.1 Objective & Scope

The **Initial Detailed Discovery** phase exhaustively extracts all metadata and structural information from Bitbucket (Cloud or Data Center) needed by all downstream migration phases. It goes significantly deeper than the fast discovery phase and produces a versioned, structured EFS+DB snapshot for every repository.

**In Scope:**
- Authenticated connectivity to Bitbucket source (Cloud App Password/Token or DC PAT) and GHEC target.
- Workspace/Project hierarchy enumeration and project-level metadata.
- Full repository metadata deep-dive (all fields per repo).
- Branch and tag enumeration (via hybrid bare-clone + REST).
- Contributor & permission mapping (repo-level and project-level, users and groups).
- Webhook inventory per repository.
- Branch restrictions/protection rules.
- Pipeline/CI configuration presence detection.
- Commit activity summary (total commits, last commit date, contributors).
- LFS usage detection.
- Deploy key / SSH access key enumeration.
- Pull request (open/closed/merged counts) and PR comment counts.
- Issue and wiki presence detection (Cloud only; graceful skip on removal).
- Structured EFS JSON output + DB persistence.
- Workflow JSON for Temporal registration.

**Out of Scope:** Git history migration, LFS content transfer, PR/issue content migration, CI/CD pipeline migration, any phase beyond discovery.

### 1.2 Workflow Execution Model

```
GitLift Control Plane (API Pod)
  → POST /workflow/run with BITBUCKET_TO_GHEC_DETAILED_DISCOVERY workflow name
  → Renders {{PLACEHOLDER}} into Python repr() literals (Temporal template renderer)
  → Dispatches to Temporal task queue: "cutover"

Temporal Worker Pod
  → Executes scripts sequentially in chain (all 23 steps)
  → Each script: reads inputs via {{steps.discovery_bitbucket_init.*}} placeholders
  → stdout = exactly ONE print(json.dumps(output))  ← Temporal captures this
  → stderr = all logs/warnings/errors                ← visible in GitLift UI
  → EFS: /mnt/efs/migrations/{job_id}/discovery/{safe_id}/d{version}/
```

### 1.3 Relationship to Fast Discovery

- `discovery_bitbucket_init.py` is **the same script** referenced by both fast and detailed workflow JSONs. It lives in `scripts/initial_fast_discovery/` and is registered for both workflows.
- The fast discovery chain writes `{safe_id}_get_project_details.json` with `discovery_phase="fast"`. The detailed discovery chain writes per-entity JSON files and the finalize script upserts `discovery_phase="detailed"` — it **refuses to overwrite** a row still at `discovery_phase="fast"` and allocates a new audit version instead (collision-safe, identical to `discovery_gitlab_finalize.py` behavior).

---

## 2. Proposed Folder Structure

Mirrors `gitlab_to_github` exactly. Deviations are explicitly noted.

```
pace-scm-migration-scripts/
└── bitbucket_to_ghec/
    ├── README.md
    ├── scripts/
    │   ├── initial_fast_discovery/           ← shared with fast discovery
    │   │   ├── discovery_bitbucket_init.py          # SHARED: used by both fast & detailed workflows
    │   │   ├── discovery_bitbucket_git_sizer.py     # fast-only
    │   │   └── discovery_bitbucket_fast_summary.py  # fast-only
    │   └── initial_detailed_discovery/
    │       ├── discovery_bitbucket_organization.py  # seq  2
    │       ├── discovery_bitbucket_repository.py    # seq  3
    │       ├── discovery_bitbucket_members.py       # seq  4
    │       ├── discovery_bitbucket_collaborators.py # seq  5
    │       ├── discovery_bitbucket_branches.py      # seq  6
    │       ├── discovery_bitbucket_commits.py       # seq  7
    │       ├── discovery_bitbucket_commit_comments.py # seq 8  (depends on commits)
    │       ├── discovery_bitbucket_tags.py          # seq  9
    │       ├── discovery_bitbucket_protected_branches.py # seq 10
    │       ├── discovery_bitbucket_hybrid_clone.py  # seq 11  (bare clone to EFS)
    │       ├── discovery_bitbucket_pull_requests.py # seq 12  (BB equivalent of merge_requests)
    │       ├── discovery_bitbucket_issues.py        # seq 13  (Cloud only; graceful skip on DC/404)
    │       ├── discovery_bitbucket_milestones.py    # seq 14  (versions/milestones)
    │       ├── discovery_bitbucket_releases.py      # seq 15  (BB has no native releases; emits empty)
    │       ├── discovery_bitbucket_labels.py        # seq 16  (issue labels; Cloud only)
    │       ├── discovery_bitbucket_webhooks.py      # seq 17
    │       ├── discovery_bitbucket_deploy_keys.py   # seq 18
    │       ├── discovery_bitbucket_pipelines.py     # seq 19  (Cloud only; DC emits empty)
    │       ├── discovery_bitbucket_wikis.py         # seq 20  (Cloud only; graceful skip on removal)
    │       ├── discovery_bitbucket_hybrid_file_details.py # seq 21 (depends on hybrid_clone)
    │       ├── discovery_bitbucket_hybrid_lfs.py    # seq 22 (depends on hybrid_clone)
    │       └── discovery_bitbucket_finalize.py      # seq 23
    └── workflow/
        ├── bitbucket_to_ghec_fast_discovery.json        # references discovery_bitbucket_init
        └── bitbucket_to_ghec_detailed_discovery.json    # references discovery_bitbucket_init (SHARED)
```

**Deviations from gitlab_to_github (justified):**

| gitlab_to_github script | bitbucket_to_ghec equivalent | Reason for deviation |
|---|---|---|
| `discovery_gitlab_merge_requests.py` | `discovery_bitbucket_pull_requests.py` | Bitbucket terminology is "Pull Requests" not "Merge Requests" |
| `discovery_gitlab_project_boards.py` | _(removed)_ | Bitbucket has no project boards concept |
| `discovery_gitlab_snippets.py` | _(removed)_ | Bitbucket snippets are workspace-level, not repo-scoped in discovery |
| `discovery_gitlab_uploads.py` | _(removed)_ | Bitbucket has no uploads API |
| `discovery_gitlab_environments.py` | `discovery_bitbucket_pipelines.py` | BB Pipelines covers CI config presence + deployment environments |
| `discovery_gitlab_deployments.py` | _(folded into pipelines)_ | Bitbucket deployment environments are sub-resources of pipelines |
| `discovery_gitlab_ci_variables.py` | _(folded into pipelines)_ | BB Pipeline variables are sub-resources of pipelines |
| _(new)_ | `discovery_bitbucket_webhooks.py` | Webhook inventory — not separate in GitLab (embedded in repo) |
| _(new)_ | `discovery_bitbucket_deploy_keys.py` | Deploy keys — not separate in GitLab (embedded in project) |
| `discovery_gitlab_hybrid_submodules.py` | _(folded into file_details)_ | Submodule detection done in `hybrid_file_details` to reduce steps |

---

## 3. Configuration Specification

### 3.1 Workflow Input Parameters (via `{{PLACEHOLDER}}` in Temporal)

These are injected by GitLift and templated into the init script:

```
MIGRATION_JOB_ID     string   UUID of this migration job
EXECUTION_ID         string   Temporal execution ID
SOURCE_URL           string   Bitbucket base URL (e.g. https://bitbucket.org or https://bitbucket.myco.com)
SOURCE_REPO_PATH     string   Bitbucket repo path: "{workspace}/{slug}" (Cloud) or "{project_key}/{slug}" (DC)
SOURCE_REPO_ID       string   Bitbucket repo UUID (Cloud) or repo numeric ID (DC)
EFS_MOUNT_PATH       string   EFS mount point, default /mnt/efs
WORKFLOW_VERSION     string   Requested audit version (advisory; actual version is collision-safe resolved)
```

### 3.2 Authentication — Token Model

Authentication is **never hardcoded**. Tokens are retrieved exclusively via:

```python
token = asyncio.run(get_token(job_id=job_id, side="source"))
# Returns TokenCredential (str subclass with .username) for BASIC auth_type
# Returns plain str for TOKEN / APP_TOKEN auth_type
```

**Bitbucket Cloud:**
- `auth_type=BASIC`: `HTTPBasicAuth(token.username or "x-token-auth", str(token))`
- `auth_type=TOKEN` / `APP_TOKEN`: `headers["Authorization"] = f"Bearer {str(token)}"`

**Bitbucket Data Center:**
- `auth_type=BASIC`: `HTTPBasicAuth(token.username, str(token))`
- `auth_type=TOKEN` (PAT): `headers["Authorization"] = f"Bearer {str(token)}"`

### 3.3 Cloud vs. Data Center Detection

The init script detects the platform type from `SOURCE_URL`:

```python
def _detect_platform(source_url: str) -> str:
    """Returns 'cloud' or 'datacenter'."""
    url = source_url.strip().rstrip("/").lower()
    if "bitbucket.org" in url:
        return "cloud"
    return "datacenter"
```

The detected value is emitted as `platform_type` in init's output JSON and consumed by all downstream scripts to branch API logic (Cloud uses `/2.0/`, DC uses `/rest/api/1.0/`).

### 3.4 API Base URL Construction

```python
# Cloud
api_base = "https://api.bitbucket.org/2.0"

# Data Center / Server
api_base = f"{source_url.rstrip('/')}/rest/api/1.0"
```

The init script emits `source_api_url` containing the fully-constructed API base, used by all downstream scripts via `{{steps.discovery_bitbucket_init.source_api_url}}`.

### 3.5 Clone URL Construction

```python
# Cloud (HTTPS only — SSH deprecated on old bitbucket.org; use HTTPS)
clone_url = f"https://x-token-auth:{str(token)}@bitbucket.org/{workspace}/{slug}.git"
# For BASIC: https://{username}:{password}@bitbucket.org/{workspace}/{slug}.git

# Data Center
clone_url = f"https://x-token-auth:{str(token)}@{dc_host}/scm/{project_key}/{slug}.git"
# For BASIC: https://{username}:{password}@{dc_host}/scm/{project_key}/{slug}.git
```

Always mask the token in logs: show only first 4 + last 4 chars.

---

## 4. API Endpoint Catalog

### 4.1 Bitbucket-to-GitLab Concept Mapping

| Bitbucket Cloud | Bitbucket DC | gitlab_to_github equivalent |
|---|---|---|
| Workspace | Instance / Project root | Group |
| Project (project_key) | Project (project_key) | Subgroup |
| Repository slug | Repository slug | Project path |
| App Password / OAuth token | PAT / HTTP access token | Personal Access Token |
| Pull Request | Pull Request | Merge Request |
| Branch restriction | Branch permission | Protected branch |
| Bitbucket Pipelines | External CI (Jenkins/Bamboo) | CI/CD variables |
| Issue | Issue (Jira-linked or native) | Issue |
| Snippet | Snippet | Snippet |
| Deploy key | SSH access key | Deploy key |
| Webhook | Webhook | Webhook |
| Default reviewer | Default reviewer | Approval rule |

### 4.2 Complete API Endpoint Catalog

#### Connectivity Test / Health

| Entity | Cloud Endpoint | DC Endpoint | Method | Auth | Key Fields |
|---|---|---|---|---|---|
| Auth verify | `GET /2.0/user` | `GET /rest/api/1.0/users/{username}` | GET | As configured | `username`, `account_id` |

#### Repository Details

| Entity | Cloud Endpoint | DC Endpoint | Method | Pagination | Key Fields |
|---|---|---|---|---|---|
| Repo details | `GET /2.0/repositories/{workspace}/{slug}` | `GET /rest/api/1.0/projects/{key}/repos/{slug}` | GET | None (single) | `uuid`, `slug`, `name`, `full_name`, `description`, `is_private`, `scm`, `size`, `language`, `mainbranch`, `created_on`, `updated_on`, `fork_policy`, `parent`, `has_issues`, `has_wiki`, `links` |

> **DC Note**: DC API does not return `size` in bytes. Set `size=null` and annotate with warning. Use `git count-objects -v` or bare-clone `du` for size approximation.

#### Workspace / Project (Organization-level)

| Entity | Cloud Endpoint | DC Endpoint | Method | Pagination |
|---|---|---|---|---|
| Workspace details | `GET /2.0/workspaces/{workspace}` | `GET /rest/api/1.0/projects/{key}` | GET | None |
| Projects list | `GET /2.0/workspaces/{workspace}/projects?pagelen=50` | `GET /rest/api/1.0/projects?limit=50` | GET | Cloud: `next` URL; DC: `nextPageStart` |

#### Branches

| Entity | Cloud Endpoint | DC Endpoint | Method | Pagination |
|---|---|---|---|---|
| List branches | `GET /2.0/repositories/{ws}/{slug}/refs/branches?pagelen=100` | `GET /rest/api/1.0/projects/{key}/repos/{slug}/branches?limit=100` | GET | Cloud: `next` URL; DC: `nextPageStart`/`isLastPage` |

**Cloud response fields per branch:** `name`, `target.hash` (commit SHA), `target.date`, `target.author`, `default` (bool — check against `mainbranch.name`)

**DC response fields per branch:** `id` (ref name), `displayId` (branch name), `latestCommit` (SHA), `isDefault`

#### Tags

| Entity | Cloud Endpoint | DC Endpoint | Method | Pagination |
|---|---|---|---|---|
| List tags | `GET /2.0/repositories/{ws}/{slug}/refs/tags?pagelen=100` | `GET /rest/api/1.0/projects/{key}/repos/{slug}/tags?limit=100` | GET | Same as branches |

#### Members / Permissions

| Entity | Cloud Endpoint | DC Endpoint | Method | Notes |
|---|---|---|---|---|
| Repo members (users) | `GET /2.0/repositories/{ws}/{slug}/permissions-config/users` | `GET /rest/api/1.0/projects/{key}/repos/{slug}/permissions/users` | GET | Cloud: paginated |
| Repo members (groups) | `GET /2.0/repositories/{ws}/{slug}/permissions-config/groups` | `GET /rest/api/1.0/projects/{key}/repos/{slug}/permissions/groups` | GET | Cloud: paginated |
| Project members | `GET /2.0/workspaces/{ws}/projects/{key}/permissions-config/users` | `GET /rest/api/1.0/projects/{key}/permissions/users` | GET | Paginated |

#### Commits

| Entity | Cloud Endpoint | DC Endpoint | Method | Notes |
|---|---|---|---|---|
| List commits | `GET /2.0/repositories/{ws}/{slug}/commits?pagelen=100` | `GET /rest/api/1.0/projects/{key}/repos/{slug}/commits?limit=100` | GET | Paginated; cap at 2000 for comments |

**Cloud commit fields:** `hash`, `message`, `date`, `author.user.display_name`, `author.user.account_id`, `author.raw`
**DC commit fields:** `id` (SHA), `message`, `authorTimestamp`, `author.name`, `author.emailAddress`

#### Commit Comments

| Entity | Cloud Endpoint | DC Endpoint | Method | Notes |
|---|---|---|---|---|
| Per-commit comments | `GET /2.0/repositories/{ws}/{slug}/commit/{node}/comments?pagelen=100` | `GET /rest/api/1.0/projects/{key}/repos/{slug}/commits/{commitId}/comments?limit=100` | GET | **Must iterate per-commit SHA from commits JSON** |

> **Critical**: There is no bulk commit-comments endpoint on Bitbucket Cloud or DC. The script reads commit SHAs from `{safe_id}_discovery_hybrid_commits.json` (written by `discovery_bitbucket_commits.py`) and iterates, capped at `MAX_COMMITS_FOR_COMMENTS = 2000`.

#### Pull Requests

| Entity | Cloud Endpoint | DC Endpoint | Method | Notes |
|---|---|---|---|---|
| Open PRs | `GET /2.0/repositories/{ws}/{slug}/pullrequests?state=OPEN&pagelen=50` | `GET /rest/api/1.0/projects/{key}/repos/{slug}/pull-requests?state=OPEN&limit=50` | GET | Paginated |
| Merged PRs | `GET /2.0/repositories/{ws}/{slug}/pullrequests?state=MERGED&pagelen=50` | Same with `state=MERGED` | GET | Paginated |
| Declined PRs | `GET /2.0/repositories/{ws}/{slug}/pullrequests?state=DECLINED&pagelen=50` | Same with `state=DECLINED` | GET | Paginated |

**Cloud PR fields:** `id`, `title`, `state`, `author.display_name`, `source.branch.name`, `destination.branch.name`, `created_on`, `updated_on`, `comment_count`, `reviewers`
**DC PR fields:** `id`, `title`, `state`, `author.user.slug`, `fromRef.displayId`, `toRef.displayId`, `createdDate`, `updatedDate`, `reviewers`

#### Issues (Cloud only)

| Entity | Cloud Endpoint | DC Endpoint | Notes |
|---|---|---|---|
| List issues | `GET /2.0/repositories/{ws}/{slug}/issues?pagelen=50` | _(N/A — DC has no native issues)_ | Graceful skip on 404 (feature removed 2026-08-20) or `has_issues=false` |

> **Warning**: Bitbucket Cloud's native Issues API was removed on **2026-08-20**. The script must catch 404/410 and emit `{"issues": [], "total_issues": 0, "issues_removed": true}` without raising.

#### Milestones / Versions

| Entity | Cloud Endpoint | DC Endpoint | Notes |
|---|---|---|---|
| List milestones | `GET /2.0/repositories/{ws}/{slug}/milestones?pagelen=50` | _(N/A)_ | Cloud only; graceful skip on 404 |

#### Labels

| Entity | Cloud Endpoint | DC Endpoint | Notes |
|---|---|---|---|
| Repo labels | _(Bitbucket has no repo labels)_ | _(N/A)_ | Emit `{"labels": [], "total_labels": 0}` |

#### Webhooks

| Entity | Cloud Endpoint | DC Endpoint | Notes |
|---|---|---|---|
| List webhooks | `GET /2.0/repositories/{ws}/{slug}/hooks?pagelen=50` | `GET /rest/webhook/1.0/projects/{key}/repos/{slug}/configurations` | Cloud: paginated; **DC uses separate REST plugin endpoint** (`/rest/webhook/1.0/`, NOT `/rest/api/1.0/`) |

#### Branch Restrictions / Protected Branches

| Entity | Cloud Endpoint | DC Endpoint | Notes |
|---|---|---|---|
| Branch restrictions | `GET /2.0/repositories/{ws}/{slug}/branch-restrictions?pagelen=50` | `GET /rest/branch-permissions/2.0/projects/{key}/repos/{slug}/restrictions` | **DC uses separate REST namespace** (`/rest/branch-permissions/2.0/`, NOT `/rest/api/1.0/`) |

**Cloud restriction types:** `push`, `force`, `delete`, `restrict_merges`, `require_approvals_to_merge`, `require_passing_builds_to_merge`, `require_no_changes_requested`, `require_default_reviewer_approvals_to_merge`, `require_tasks_to_be_completed`

**DC restriction types:** `read-only`, `no-deletes`, `fast-forward-only`, `pull-request-only`

#### Deploy Keys

| Entity | Cloud Endpoint | DC Endpoint | Notes |
|---|---|---|---|
| Deploy keys | `GET /2.0/repositories/{ws}/{slug}/deploy-keys` | `GET /rest/keys/1.0/projects/{key}/repos/{slug}/ssh` | DC uses `/rest/keys/1.0/` namespace |

#### Pipelines (CI Config Presence)

| Entity | Cloud Endpoint | DC Endpoint | Notes |
|---|---|---|---|
| Pipelines enabled | `GET /2.0/repositories/{ws}/{slug}/pipelines_config` | _(N/A — DC has no Bitbucket Pipelines)_ | Cloud only |
| Pipeline variables | `GET /2.0/repositories/{ws}/{slug}/pipelines_config/variables?pagelen=50` | _(N/A)_ | Cloud only |
| Deployment environments | `GET /2.0/repositories/{ws}/{slug}/environments?pagelen=50` | _(N/A)_ | Cloud only |
| `bitbucket-pipelines.yml` | _(use bare clone or file API)_ | _(N/A)_ | Check existence via `GET /2.0/repositories/{ws}/{slug}/src/HEAD/bitbucket-pipelines.yml` |

#### Wikis (Cloud only)

| Entity | Cloud Endpoint | DC Endpoint | Notes |
|---|---|---|---|
| Wiki detect | `GET /2.0/repositories/{ws}/{slug}/wiki` (deprecated) | _(N/A)_ | Probe HEAD of wiki git repo clone; graceful skip on 404 |

### 4.3 Pagination Logic

**Bitbucket Cloud (cursor-based `next`):**
```python
url = initial_endpoint_url
while url:
    resp = session.get(url)
    data = resp.json()
    items.extend(data.get("values", []))
    url = data.get("next")  # opaque next URL; follow until None
```

**Bitbucket Data Center (offset-based):**
```python
start = 0
limit = 100
while True:
    resp = session.get(endpoint, params={"start": start, "limit": limit})
    data = resp.json()
    items.extend(data.get("values", []))
    if data.get("isLastPage", True):
        break
    start = data.get("nextPageStart", start + limit)
```

### 4.4 Rate Limiting

- **Cloud**: 1,000 requests/hr per user. Respect `X-RateLimit-Remaining` and `Retry-After` headers.
- **DC**: No hard rate limit; respect 429 responses with exponential backoff.
- **Strategy**: On HTTP 429, read `Retry-After` header (seconds), sleep, then retry. Max retries: 5. Backoff: `min(2^attempt * base_sleep_s + jitter, max_sleep_s)` with `base_sleep_s=1`, `max_sleep_s=60`, `jitter=random(0, 1)`.

---

## 5. Script-by-Script Specification

### 5.1 `discovery_bitbucket_init.py`

**Location:** `scripts/initial_fast_discovery/discovery_bitbucket_init.py` _(shared between fast and detailed workflows)_
**Sequence:** 1 of 23 (first step in both workflows)

**Purpose:** Collects and validates all workflow inputs, detects Cloud vs. DC platform, constructs EFS versioned path, resolves next audit version collision-safely from DB, and emits all downstream values.

**Output keys (stdout JSON — ALL keys always present on both SUCCESS and FAILURE):**
```
migration_job_id, execution_id, source_api_url, source_repo_path, source_repo_id,
platform_type, workspace_or_project, repo_slug, versioned_discovery_dir,
next_audit_version, is_delta_run, efs_base, status, timestamp, error_message
```

**Key functions:**
```python
def _detect_platform(source_url: str) -> str:
    """Returns 'cloud' or 'datacenter' based on URL."""

def build_api_url(source_url: str, platform_type: str) -> str:
    """Returns fully constructed API base URL."""

def _resolve_next_audit_version(migration_job_id, source_repo_id, db) -> int:
    """Collision-safe audit version resolution via MAX(version)+1 from DB."""

def _get_version_dir_prefix(migration_job_id, source_repo_id, version, db) -> str:
    """Returns 'fd' or 'd' prefix depending on audit row's discovery_phase."""

def main() -> None:
    """Entry point."""
```

**EFS path pattern for detailed discovery:**
```
/mnt/efs/migrations/{migration_job_id}/discovery/{safe_id}/d{version}/
```
where `safe_id = re.sub(r'[^0-9A-Za-z._-]', '_', str(source_repo_id))` and `d` prefix distinguishes detailed from fast (`fd` prefix).

**Bitbucket-specific nuances:**
- Parse `SOURCE_REPO_PATH` as `{workspace_or_project_key}/{slug}` — split on first `/`.
- Cloud workspace slug is the first segment; DC project key is the first segment.
- Emit `workspace_or_project` and `repo_slug` as separate keys for all downstream scripts.

---

### 5.2 `discovery_bitbucket_organization.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 2 of 23

**Purpose:** Fetches workspace metadata (Cloud) or project metadata (DC). Writes `{safe_id}_get_organization_details.json` to EFS. Calls `store_discovery_data` for DB persistence.

**Key functions:**
```python
def fetch_workspace_cloud(api_base, workspace, token) -> dict:
    """GET /2.0/workspaces/{workspace}"""

def fetch_project_dc(api_base, project_key, token) -> dict:
    """GET /rest/api/1.0/projects/{key}"""

def transform_organization(raw, platform_type) -> dict:
    """Normalize Cloud/DC payload to unified org schema."""

def main() -> None:
    """Calls fetch, transform, store_discovery_data, writes EFS JSON."""
```

**Output keys:**
```
items, output_file, count, migration_job_id, execution_id,
status, timestamp, error_message, warnings
```

**store_discovery_data activity_name:** `"get_organization_details"`

**Output schema fields:**
```
id, name, key/slug, description, type (cloud_workspace/dc_project),
is_private, created_on, updated_on, avatar_url, links, raw
```

---

### 5.3 `discovery_bitbucket_repository.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 3 of 23

**Purpose:** Fetches full repository metadata from Bitbucket and merges with any existing `_get_project_details.json` written by fast discovery. Writes `{safe_id}_get_project_details.json` to EFS.

**Key functions:**
```python
def fetch_repo_cloud(api_base, workspace, slug, token) -> dict:
    """GET /2.0/repositories/{workspace}/{slug}"""

def fetch_repo_dc(api_base, project_key, slug, token) -> dict:
    """GET /rest/api/1.0/projects/{key}/repos/{slug}"""

def probe_wiki_cloud(api_base, workspace, slug, token) -> bool:
    """Probe wiki existence; returns False on 404/403/410."""

def probe_pipelines_yml_cloud(api_base, workspace, slug, token) -> bool:
    """GET /2.0/repositories/{ws}/{slug}/src/HEAD/bitbucket-pipelines.yml → 200 means exists."""

def transform_repo(raw, platform_type, wiki_exists, pipelines_yml_exists) -> dict:
    """Normalize to canonical repo schema."""

def main() -> None:
    """Merge with existing project_details.json if present, store, write EFS."""
```

**store_discovery_data activity_name:** `"get_project_details"`

**DC size handling:** If DC API returns no `size` field, set `"size": null` and add `"size_unavailable": true` warning to output.

**Complete output schema (all fields):**
```
id, uuid, name, slug, full_name, description, is_private, visibility,
scm, language, size, size_unavailable (bool), default_branch, fork_policy,
is_fork, fork_parent_slug, has_issues, has_wiki, has_pipelines,
pipelines_yml_exists, created_on, updated_on, pushed_at, html_url,
clone_url_https, ssh_url, mainbranch, project_key, workspace_slug,
platform_type, archived (bool), wiki_exists (bool), discovery_phase ("detailed")
```

---

### 5.4 `discovery_bitbucket_members.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 4 of 23

**Purpose:** Enumerates both user-level and group-level permissions for the repository and project. Writes `{safe_id}_get_project_members.json`.

**Cloud endpoints:**
- Repo user permissions: `GET /2.0/repositories/{ws}/{slug}/permissions-config/users?pagelen=50`
- Repo group permissions: `GET /2.0/repositories/{ws}/{slug}/permissions-config/groups?pagelen=50`
- Project user permissions: `GET /2.0/workspaces/{ws}/projects/{key}/permissions-config/users?pagelen=50`
- Project group permissions: `GET /2.0/workspaces/{ws}/projects/{key}/permissions-config/groups?pagelen=50`

**DC endpoints:**
- Repo user permissions: `GET /rest/api/1.0/projects/{key}/repos/{slug}/permissions/users?limit=50`
- Repo group permissions: `GET /rest/api/1.0/projects/{key}/repos/{slug}/permissions/groups?limit=50`
- Project user permissions: `GET /rest/api/1.0/projects/{key}/permissions/users?limit=50`
- Project group permissions: `GET /rest/api/1.0/projects/{key}/permissions/groups?limit=50`

**Permission level normalization:**
```
Cloud: "read" → "READ", "write" → "WRITE", "admin" → "ADMIN"
DC: "REPO_READ" → "READ", "REPO_WRITE" → "WRITE", "REPO_ADMIN" → "ADMIN"
```

**store_discovery_data activity_name:** `"get_project_members"`

**Output schema per member entry:**
```
type (user/group), name, display_name, account_id/slug, permission,
scope (repo/project), email
```

**Error handling:** 403 on project-level permissions → emit warning, return repo-level only. Never halt workflow.

---

### 5.5 `discovery_bitbucket_collaborators.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 5 of 23

**Purpose:** Enumerates workspace-level collaborators (members who have contributed commits). Derives contributor list from commit author emails. Writes `{safe_id}_get_collaborators.json`.

**Strategy:** Cross-references commit author emails (from later commits script's output if available, or makes a lightweight commit list call limited to 500 commits) against member list.

**store_discovery_data activity_name:** `"get_collaborators"`

**Output schema per collaborator:**
```
name, email, account_id/username, commit_count, last_commit_date
```

---

### 5.6 `discovery_bitbucket_branches.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 6 of 23

**Purpose:** Enumerates all branches with names, latest commit SHAs, default branch flag, and author info. Writes `{safe_id}_get_branches.json`.

**Cloud:** `GET /2.0/repositories/{ws}/{slug}/refs/branches?pagelen=100&sort=-target.date`
**DC:** `GET /rest/api/1.0/projects/{key}/repos/{slug}/branches?limit=100&orderBy=MODIFICATION`

**Cloud branch field extraction:**
```python
{
    "name": b["name"],
    "sha": b["target"]["hash"],
    "is_default": b["name"] == default_branch,
    "commit_date": b["target"].get("date"),
    "author": b["target"].get("author", {}).get("raw"),
}
```

**DC branch field extraction:**
```python
{
    "name": b["displayId"],
    "sha": b["latestCommit"],
    "is_default": b.get("isDefault", False),
    "commit_date": None,  # DC branch list doesn't return commit date
    "author": None,
}
```

**store_discovery_data activity_name:** `"get_branches"`

**Output JSON root key:** `"branches"` (for `_ACTIVITY_COUNT_MAP`)

---

### 5.7 `discovery_bitbucket_commits.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 7 of 23

**Purpose:** Enumerates commits across the default branch (paginated, capped at 5000). Writes `{safe_id}_discovery_hybrid_commits.json`. This file is consumed by both `discovery_bitbucket_commit_comments.py` and the finalize script's `compute_advanced_analytics`.

**Cloud:** `GET /2.0/repositories/{ws}/{slug}/commits?pagelen=100`
**DC:** `GET /rest/api/1.0/projects/{key}/repos/{slug}/commits?limit=100`

**Cap:** 5000 commits max (emit `truncated: true` warning beyond cap).

**store_discovery_data activity_name:** `"discovery_hybrid_commits"`

**Output JSON root key:** `"commits"` (for `_ACTIVITY_COUNT_MAP`)

**Output schema per commit:**
```
sha, message, author_name, author_email, authored_date, committer_name,
committer_email, committed_date, parents (list of SHAs)
```

---

### 5.8 `discovery_bitbucket_commit_comments.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 8 of 23 _(MUST run after `discovery_bitbucket_commits.py`)_

**Purpose:** Collects comments attached to individual commits. Reads commit SHAs from `{safe_id}_discovery_hybrid_commits.json` on EFS, iterates per SHA, capped at `MAX_COMMITS_FOR_COMMENTS = 2000`. Writes `{safe_id}_get_commit_comments.json`.

**Cloud (per commit):** `GET /2.0/repositories/{ws}/{slug}/commit/{node}/comments?pagelen=100`
**DC (per commit):** `GET /rest/api/1.0/projects/{key}/repos/{slug}/commits/{commitId}/comments?limit=100`

**Key function:**
```python
def _load_commit_shas(versioned_discovery_dir, source_repo_id, warnings) -> list[str]:
    """Reads _discovery_hybrid_commits.json; returns list of SHA strings."""
    # If file missing, appends warning and returns [] — does NOT raise.
```

**store_discovery_data activity_name:** `"get_commit_comments"`

**Output JSON root key:** `"commit_comments"` (for `_ACTIVITY_COUNT_MAP`)

**Output schema per comment:**
```
id, commit_sha, content_raw, author_name, author_account_id, created_on, updated_on
```

---

### 5.9 `discovery_bitbucket_tags.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 9 of 23

**Purpose:** Enumerates all tags with names, commit SHAs, and tag message. Writes `{safe_id}_discovery_hybrid_tags.json`.

**Cloud:** `GET /2.0/repositories/{ws}/{slug}/refs/tags?pagelen=100`
**DC:** `GET /rest/api/1.0/projects/{key}/repos/{slug}/tags?limit=100`

**store_discovery_data activity_name:** `"discovery_hybrid_tags"`

**Output JSON root key:** `"tags"` (for `_ACTIVITY_COUNT_MAP`)

**Output schema per tag:**
```
name, sha, message, tagger_name, tagger_email, tagged_date, is_annotated
```

---

### 5.10 `discovery_bitbucket_protected_branches.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 10 of 23

**Purpose:** Fetches branch restriction rules (Cloud) or branch permissions (DC). Writes `{safe_id}_get_protected_branches.json`.

**Cloud:** `GET /2.0/repositories/{ws}/{slug}/branch-restrictions?pagelen=50`
**DC:** `GET /rest/branch-permissions/2.0/projects/{key}/repos/{slug}/restrictions`
_(DC namespace is `/rest/branch-permissions/2.0/`, **NOT** `/rest/api/1.0/`)_

**Cloud restriction normalization:**
```python
{
    "pattern": r.get("pattern"),
    "kind": r.get("kind"),           # push, force, delete, restrict_merges, etc.
    "users": [u.get("nickname") for u in r.get("users", [])],
    "groups": [g.get("slug") for g in r.get("groups", [])],
    "value": r.get("value"),         # e.g. required approvals count
}
```

**DC restriction normalization:**
```python
{
    "pattern": r.get("matcher", {}).get("displayId"),
    "kind": r.get("type"),            # read-only, no-deletes, fast-forward-only, pull-request-only
    "users": [u.get("slug") for u in r.get("users", [])],
    "groups": [g.get("name") for g in r.get("groups", [])],
    "value": None,
}
```

**store_discovery_data activity_name:** `"get_protected_branches"`

**Output JSON root key:** `"protected_branches"` (for `_ACTIVITY_COUNT_MAP`)

---

### 5.11 `discovery_bitbucket_hybrid_clone.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 11 of 23

**Purpose:** Performs a blobless bare clone of the Bitbucket repository onto EFS. This is the prerequisite for `discovery_bitbucket_hybrid_file_details.py` and `discovery_bitbucket_hybrid_lfs.py`. Falls back to full bare clone if remote rejects `--filter=blob:none`.

**Clone command:**
```bash
git clone --bare --filter=blob:none \
    https://x-token-auth:{token}@bitbucket.org/{workspace}/{slug}.git \
    /mnt/efs/migrations/{job_id}/discovery/{safe_id}/d{version}/{safe_id}.git
```

**Key functions:**
```python
def _build_clone_url(source_url, platform_type, workspace_or_project, repo_slug, token) -> str:
    """Constructs HTTPS clone URL with embedded token; never logged raw."""

def _mask_token(token: str) -> str:
    """Returns first4 + *** + last4 for log safety."""

def _clone_size_kb(path: str) -> int:
    """Walk EFS clone directory; sum file sizes."""

def _run_clone(clone_url, clone_dest, is_delta_run) -> dict:
    """
    If not delta: git clone --bare --filter=blob:none ...
    If delta: git fetch --all --prune in existing clone.
    Falls back to full clone on filter rejection.
    """

def main() -> None:
    """Clones, captures ref snapshot, writes output JSON (no store_discovery_data — clone is infra, not data)."""
```

**Output keys:**
```
migration_job_id, execution_id, status, timestamp,
clone_path, clone_size_kb, output_file, error_message, warnings,
branch_count, tag_count, is_delta_run, no_changes
```

**Clone path emitted as:** `clone_path` → used by hybrid_file_details and hybrid_lfs via `{{steps.discovery_bitbucket_hybrid_clone.clone_path}}`

**EFS bare clone path:** `/mnt/efs/migrations/{job_id}/discovery/{safe_id}/d{version}/{safe_id}.git`

**Post-clone purge:** The bare clone directory is **NOT** deleted after detailed discovery (kept for downstream migration phase). The finalize script does not purge it. _(Unlike fast discovery which purges immediately after git-sizer.)_

---

### 5.12 `discovery_bitbucket_pull_requests.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 12 of 23

**Purpose:** Fetches all pull requests (open, merged, declined) with counts and metadata. Writes `{safe_id}_get_merge_request.json` (uses `merge_request` naming to align with `_ACTIVITY_COUNT_MAP` from finalize).

**Cloud:**
```
GET /2.0/repositories/{ws}/{slug}/pullrequests?state=OPEN&pagelen=50
GET /2.0/repositories/{ws}/{slug}/pullrequests?state=MERGED&pagelen=50
GET /2.0/repositories/{ws}/{slug}/pullrequests?state=DECLINED&pagelen=50
```

**DC:**
```
GET /rest/api/1.0/projects/{key}/repos/{slug}/pull-requests?state=OPEN&limit=50
GET /rest/api/1.0/projects/{key}/repos/{slug}/pull-requests?state=MERGED&limit=50
GET /rest/api/1.0/projects/{key}/repos/{slug}/pull-requests?state=DECLINED&limit=50
```

**store_discovery_data activity_name:** `"get_merge_request"` _(intentional: matches finalize `_ACTIVITY_COUNT_MAP`)_

**Output JSON root key:** `"merge_requests"` (for `_ACTIVITY_COUNT_MAP`)

**Output schema per PR:**
```
id, title, state, author_name, author_account_id,
source_branch, destination_branch, created_on, updated_on,
comment_count, reviewers (list of names), is_merged, merge_commit_sha
```

**Finalize extras computed from this file:**
```
total_mr_comments = sum of comment_count
open_count, merged_count, declined_count
avg_mr_comments
```

---

### 5.13 `discovery_bitbucket_issues.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 13 of 23

**Purpose:** Fetches issues for Cloud repositories with `has_issues=true`. Gracefully skips if issues are disabled, endpoint returns 404/410 (removed 2026-08-20), or if running against DC. Writes `{safe_id}_get_issues.json`.

**Cloud (if has_issues=true):**
```
GET /2.0/repositories/{ws}/{slug}/issues?pagelen=50
```

**Graceful skip conditions:**
- `platform_type == "datacenter"` → emit empty immediately
- `has_issues == false` from repository JSON → emit empty immediately
- HTTP 404 or 410 → emit `{"issues": [], "total_issues": 0, "issues_removed": true}` with warning

**store_discovery_data activity_name:** `"get_issues"`

**Output JSON root key:** `"issues"` (for `_ACTIVITY_COUNT_MAP`)

**Output schema per issue:**
```
id, title, state (open/resolved/closed), priority, kind,
assignee_name, reporter_name, created_on, updated_on, comment_count
```

---

### 5.14 `discovery_bitbucket_milestones.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 14 of 23

**Purpose:** Fetches milestones (versions) for Cloud repositories. Bitbucket DC has no native milestones. Writes `{safe_id}_get_milestones.json`.

**Cloud:** `GET /2.0/repositories/{ws}/{slug}/milestones?pagelen=50`

**Graceful skip on DC or 404.**

**store_discovery_data activity_name:** `"get_milestones"`

**Output JSON root key:** `"milestones"` (for `_ACTIVITY_COUNT_MAP`)

---

### 5.15 `discovery_bitbucket_releases.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 15 of 23

**Purpose:** Bitbucket has no native "Releases" concept (unlike GitHub). This script emits an empty payload to satisfy the `_ACTIVITY_COUNT_MAP` entry and maintain structural parity with `discovery_gitlab_releases.py`. Writes `{safe_id}_get_releases.json`.

**Output:** Always `{"releases": [], "total_releases": 0, "not_applicable": true, "platform": "bitbucket"}`

**store_discovery_data activity_name:** `"get_releases"`

**Output JSON root key:** `"releases"` (for `_ACTIVITY_COUNT_MAP`)

---

### 5.16 `discovery_bitbucket_labels.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 16 of 23

**Purpose:** Bitbucket has no repository-scoped labels. Emits empty payload to satisfy `_ACTIVITY_COUNT_MAP`. Writes `{safe_id}_get_labels.json`.

**Output:** Always `{"labels": [], "total_labels": 0, "not_applicable": true, "platform": "bitbucket"}`

**store_discovery_data activity_name:** `"get_labels"`

**Output JSON root key:** `"labels"` (for `_ACTIVITY_COUNT_MAP`)

---

### 5.17 `discovery_bitbucket_webhooks.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 17 of 23

**Purpose:** Enumerates all configured webhooks at the repository level. Writes `{safe_id}_get_webhooks.json`.

**Cloud:** `GET /2.0/repositories/{ws}/{slug}/hooks?pagelen=50`

**DC:** `GET /rest/webhook/1.0/projects/{key}/repos/{slug}/configurations`
_(This is `/rest/webhook/1.0/`, a **separate REST plugin namespace** from `/rest/api/1.0/`)_

**Cloud webhook field extraction:**
```python
{
    "id": w.get("uid"),
    "url": w.get("url"),
    "description": w.get("description"),
    "active": w.get("active"),
    "created_at": w.get("created_at"),
    "events": w.get("events", []),
    "secret_set": bool(w.get("secret")),
}
```

**DC webhook field extraction:**
```python
{
    "id": w.get("id"),
    "url": w.get("url"),
    "title": w.get("title"),
    "active": w.get("active"),
    "events": [e.get("eventKey") for e in w.get("events", [])],
    "secret_set": bool(w.get("secretToken")),
}
```

**store_discovery_data activity_name:** `"get_webhooks"`

**Output JSON root key:** `"webhooks"`

**Error handling:** 403 (no admin permission) → emit warning, return empty list. Never halt.

---

### 5.18 `discovery_bitbucket_deploy_keys.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 18 of 23

**Purpose:** Enumerates SSH deploy/access keys configured at the repository level. Writes `{safe_id}_get_deploy_keys.json`.

**Cloud:** `GET /2.0/repositories/{ws}/{slug}/deploy-keys`

**DC:** `GET /rest/keys/1.0/projects/{key}/repos/{slug}/ssh`
_(Namespace: `/rest/keys/1.0/`)_

**Output schema per key:**
```
id, label, key_fingerprint, permission (read/read-write), created_on, last_used
```

**store_discovery_data activity_name:** `"get_deploy_keys"`

**Output JSON root key:** `"deploy_keys"`

**Error handling:** 403 → emit warning, empty list. Never halt.

---

### 5.19 `discovery_bitbucket_pipelines.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 19 of 23

**Purpose (Cloud):** Detects whether Bitbucket Pipelines are enabled, enumerates pipeline variables, counts deployment environments, and checks for `bitbucket-pipelines.yml` presence. For DC, emits a structured empty payload. Writes `{safe_id}_get_environments.json`.

**Cloud endpoints:**
```
GET /2.0/repositories/{ws}/{slug}/pipelines_config
GET /2.0/repositories/{ws}/{slug}/pipelines_config/variables?pagelen=50
GET /2.0/repositories/{ws}/{slug}/environments?pagelen=50
```

**DC:** Immediately emit `{"pipelines_enabled": false, "platform": "datacenter", "not_applicable": true, ...}`

**store_discovery_data activity_name:** `"get_environments"` _(matches finalize `_ACTIVITY_COUNT_MAP`)_

**Output JSON root key:** `"environments"` (for `_ACTIVITY_COUNT_MAP`)

**Output schema:**
```
pipelines_enabled (bool), pipelines_yml_exists (bool),
variables (list of {key, secured}), environments (list of {name, type}),
total_variables, total_environments
```

---

### 5.20 `discovery_bitbucket_wikis.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 20 of 23

**Purpose:** Probes wiki git repository existence for Cloud repos. Attempts shallow clone of wiki git repo. For DC, emits empty. Writes `{safe_id}_get_wikis.json`.

**Cloud wiki git URL:** `https://bitbucket.org/{workspace}/{slug}.git/wiki` (deprecated feature)

**Strategy:** Use `git ls-remote` to probe without full clone:
```bash
git ls-remote https://x-token-auth:{token}@bitbucket.org/{workspace}/{slug}/wiki
```
If exit code 0, wiki exists. Count refs for page estimate.

**Graceful skip:** 404/128 exit → `{"wikis": [], "total_wikis": 0, "wiki_exists": false}`

**store_discovery_data activity_name:** `"get_wikis"`

**Output JSON root key:** `"wikis"` (for `_ACTIVITY_COUNT_MAP`)

**Output schema:**
```
wiki_exists (bool), wiki_pages_count (estimated), wiki_commits_count,
wiki_size_bytes, wiki_last_modified_at, has_wiki_git (bool), wiki_titles (list)
```

---

### 5.21 `discovery_bitbucket_hybrid_file_details.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 21 of 23 _(depends on `discovery_bitbucket_hybrid_clone.py` writing `clone_path`)_

**Purpose:** Using the bare clone on EFS, runs `git ls-tree -r -l HEAD` to enumerate all files on the default branch with sizes. Also runs `git ls-tree -r --name-only --full-tree` across all refs to detect submodules (`.gitmodules`). Writes `{safe_id}_discovery_hybrid_branches_file_details.json`.

**Key operations:**
```bash
# File listing with sizes (default branch)
git -C {clone_path} ls-tree -r -l HEAD

# Submodule detection (across all branches)
git -C {clone_path} for-each-ref --format='%(refname)' refs/heads/ |
  xargs -I{} git -C {clone_path} ls-tree -r --name-only {} | grep '.gitmodules' | sort -u

# Large file detection (all branches)
git -C {clone_path} rev-list --all --objects | \
  git -C {clone_path} cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | \
  grep '^blob' | awk '$3 >= 52428800'  # 50MB
```

**store_discovery_data activity_name:** `"discovery_hybrid_branches_file_details"`

**Output JSON root key:** `"files"` (for `_ACTIVITY_COUNT_MAP`)

**Output schema:**
```
files: list of {file_name, path, size, mode, sha, extension}
submodules: list of {path, url, branch} (from .gitmodules)
large_files_all_branches: list of {sha, path, size} for files >= 50MB
total_file_size, size_distribution (7 buckets)
```

---

### 5.22 `discovery_bitbucket_hybrid_lfs.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 22 of 23 _(depends on `discovery_bitbucket_hybrid_clone.py` writing `clone_path`)_

**Purpose:** Detects Git LFS usage in the bare clone by checking for LFS pointer files and `.lfsconfig`. Writes `{safe_id}_discovery_hybrid_lfs.json`.

**Key operations:**
```bash
# Check for LFS pointer files (LFS pointer format: "version https://git-lfs...")
git -C {clone_path} grep -r "version https://git-lfs.github.com" HEAD --name-only

# Enumerate all LFS objects
git -C {clone_path} lfs ls-files --all --long 2>/dev/null || echo ""
```

**Fallback:** If `git lfs` not installed, check for `refs/lfs/` refs or `info/lfs/` directory in bare clone.

**store_discovery_data activity_name:** `"discovery_hybrid_lfs"`

**Output JSON root key:** `"lfs_files"` (for `_ACTIVITY_COUNT_MAP`)

**Output schema:**
```
lfs_enabled (bool), lfs_files: list of {oid, size, path},
total_lfs_files, total_lfs_size (bytes), lfs_config_present (bool)
```

---

### 5.23 `discovery_bitbucket_finalize.py`

**Location:** `scripts/initial_detailed_discovery/`
**Sequence:** 23 of 23

**Purpose:** Aggregates all total_* counts from per-repo EFS activity JSON files, upserts `migration_repo_audit.source_data` with `discovery_phase="detailed"` and `completed=True`, upserts `migration_documents` DISCOVERY record, upserts `discovery_documents` status to `"DISCOVERY_COMPLETED"`.

**Key functions:**
```python
def _read_json_safe(path: str) -> dict: ...
def compute_advanced_analytics(repo_dir: str, safe_id: str, summary: dict) -> None: ...
def aggregate_repo_summary(repo_dir: str, safe_id: str) -> dict: ...
def upsert_repo_audit(migration_job_id, source_repo_id, summary, next_audit_version) -> None: ...
def upsert_discovery_document(migration_job_id, output_dir) -> dict: ...
def upsert_discovery_document_status(migration_job_id, source_repo_id, status) -> None: ...
def main() -> None: ...
```

### `_ACTIVITY_COUNT_MAP` for Bitbucket

```python
_ACTIVITY_COUNT_MAP = [
    # (EFS filename suffix,                              JSON root key,                  DB metric key)
    ("_get_labels.json",                                "labels",                       "total_labels"),
    ("_get_project_members.json",                       "members",                      "total_members"),
    ("_get_collaborators.json",                         "collaborators",                "total_collaborators"),
    ("_get_merge_request.json",                         "merge_requests",               "total_merge_requests"),
    ("_get_issues.json",                                "issues",                       "total_issues"),
    ("_get_milestones.json",                            "milestones",                   "total_milestones"),
    ("_get_releases.json",                              "releases",                     "total_releases"),
    ("_get_environments.json",                          "environments",                 "total_environments"),
    ("_get_protected_branches.json",                    "protected_branches",           "total_protected_branches"),
    ("_discovery_hybrid_tags.json",                     "tags",                         "total_tags"),
    ("_discovery_hybrid_commits.json",                  "commits",                      "total_commits"),
    ("_get_branches.json",                              "branches",                     "total_branches"),
    ("_discovery_hybrid_branches_file_details.json",    "files",                        "total_files"),
    ("_discovery_hybrid_lfs.json",                      "lfs_files",                    "total_lfs"),
    ("_get_wikis.json",                                 "wikis",                        "total_wikis"),
    ("_get_webhooks.json",                              "webhooks",                     "total_webhooks"),
    ("_get_deploy_keys.json",                           "deploy_keys",                  "total_deploy_keys"),
    ("_get_commit_comments.json",                       "commit_comments",              "total_commit_comments"),
    # Bitbucket-specific: no boards, snippets, uploads, ci_variables (folded into environments)
]
```

**Additional finalize logic (Bitbucket-specific):**

```python
# PR comment totals (from _get_merge_request.json)
prs = data.get("merge_requests", [])
total_pr_comments = sum(pr.get("comment_count", 0) for pr in prs)
summary["total_pr_comments"] = total_pr_comments
summary["total_mr_comments"] = total_pr_comments  # alias for UI compatibility
summary["open_pr_count"] = sum(1 for pr in prs if pr.get("state") == "OPEN")
summary["merged_pr_count"] = sum(1 for pr in prs if pr.get("state") == "MERGED")
summary["declined_pr_count"] = sum(1 for pr in prs if pr.get("state") == "DECLINED")

# LFS summary
lfs_data = _read_json_safe(lfs_path)
summary["lfs_enabled"] = lfs_data.get("lfs_enabled", len(lfs_data.get("lfs_files", [])) > 0)
summary["total_lfs_size"] = lfs_data.get("total_lfs_size", 0)

# Bitbucket-specific: no pipeline_enabled in GitLab, add here
env_data = _read_json_safe(env_path)
summary["pipelines_enabled"] = env_data.get("pipelines_enabled", False)
summary["pipelines_yml_exists"] = env_data.get("pipelines_yml_exists", False)
summary["total_variables"] = env_data.get("total_variables", 0)

# Platform type passthrough
summary.setdefault("platform_type", "unknown")
summary.setdefault("has_issues", False)
summary.setdefault("has_wiki", False)
summary.setdefault("issues_removed", False)  # True if Cloud removed issues API
```

**Output keys (stdout):**
```
migration_job_id, execution_id, source_repo_id, discovery_output_dir,
document_record, aggregated_totals, status, timestamp, error_message
```

**Collision safety:** Identical to `discovery_gitlab_finalize.py` — refuses to overwrite a row still at `discovery_phase="fast"`, allocates new audit version instead.

---

## 6. Workflow JSON

**File:** `workflow/bitbucket_to_ghec_detailed_discovery.json`

```json
{
  "workflow_name": "BITBUCKET_TO_GHEC_DETAILED_DISCOVERY",
  "task_queue": "cutover",
  "scripts": [
    {
      "name": "discovery_bitbucket_init",
      "values": {
        "SOURCE_URL": "",
        "EXECUTION_ID": "",
        "EFS_MOUNT_PATH": "",
        "SOURCE_REPO_ID": "",
        "MIGRATION_JOB_ID": "",
        "SOURCE_REPO_PATH": "",
        "WORKFLOW_VERSION": ""
      },
      "disabled": false,
      "activity_options": {}
    },
    { "name": "discovery_bitbucket_organization",    "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_repository",      "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_members",         "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_collaborators",   "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_branches",        "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_commits",         "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_commit_comments", "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_tags",            "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_protected_branches", "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_hybrid_clone",    "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_pull_requests",   "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_issues",          "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_milestones",      "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_releases",        "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_labels",          "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_webhooks",        "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_deploy_keys",     "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_pipelines",       "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_wikis",           "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_hybrid_file_details", "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_hybrid_lfs",      "values": {}, "disabled": false, "activity_options": {} },
    { "name": "discovery_bitbucket_finalize",        "values": {}, "disabled": false, "activity_options": {} }
  ],
  "exported_at": "2026-11-12T00:00:00.000Z"
}
```

---

## 7. EFS Output File Naming Convention

All EFS files for a repository live under:
```
/mnt/efs/migrations/{migration_job_id}/discovery/{safe_id}/d{version}/
```
where `safe_id = re.sub(r'[^0-9A-Za-z._-]', '_', str(source_repo_id))`.

| Script | EFS Filename |
|---|---|
| organization | `{safe_id}_get_organization_details.json` |
| repository | `{safe_id}_get_project_details.json` |
| members | `{safe_id}_get_project_members.json` |
| collaborators | `{safe_id}_get_collaborators.json` |
| branches | `{safe_id}_get_branches.json` |
| commits | `{safe_id}_discovery_hybrid_commits.json` |
| commit_comments | `{safe_id}_get_commit_comments.json` |
| tags | `{safe_id}_discovery_hybrid_tags.json` |
| protected_branches | `{safe_id}_get_protected_branches.json` |
| hybrid_clone | `{safe_id}.git/` _(bare clone directory)_ |
| pull_requests | `{safe_id}_get_merge_request.json` |
| issues | `{safe_id}_get_issues.json` |
| milestones | `{safe_id}_get_milestones.json` |
| releases | `{safe_id}_get_releases.json` |
| labels | `{safe_id}_get_labels.json` |
| webhooks | `{safe_id}_get_webhooks.json` |
| deploy_keys | `{safe_id}_get_deploy_keys.json` |
| pipelines | `{safe_id}_get_environments.json` |
| wikis | `{safe_id}_get_wikis.json` |
| hybrid_file_details | `{safe_id}_discovery_hybrid_branches_file_details.json` |
| hybrid_lfs | `{safe_id}_discovery_hybrid_lfs.json` |

---

## 8. Placeholder Convention (Temporal Template Renderer)

Every script after `discovery_bitbucket_init.py` reads init's output via:

```python
migration_job_id = {{steps.discovery_bitbucket_init.migration_job_id}}
source_repo_id   = {{steps.discovery_bitbucket_init.source_repo_id}}
source_api_url   = {{steps.discovery_bitbucket_init.source_api_url}}
source_repo_path = {{steps.discovery_bitbucket_init.source_repo_path}}
versioned_discovery_dir = {{steps.discovery_bitbucket_init.versioned_discovery_dir}}
next_audit_version = {{steps.discovery_bitbucket_init.next_audit_version}}
platform_type    = {{steps.discovery_bitbucket_init.platform_type}}
workspace_or_project = {{steps.discovery_bitbucket_init.workspace_or_project}}
repo_slug        = {{steps.discovery_bitbucket_init.repo_slug}}
```

The `hybrid_file_details` and `hybrid_lfs` scripts additionally read:
```python
clone_path = {{steps.discovery_bitbucket_hybrid_clone.clone_path}}
```

The `commit_comments` script reads:
```python
# No extra placeholder — reads commits JSON from versioned_discovery_dir on EFS
```

---

## 9. Logging, Error Handling & Resilience

### 9.1 Label Convention

Every script uses a unique `LABEL` prefix on stderr:

```python
LABEL = "[bb_organization]"   # discovery_bitbucket_organization.py
LABEL = "[bb_repository]"     # discovery_bitbucket_repository.py
LABEL = "[bb_members]"        # discovery_bitbucket_members.py
LABEL = "[bb_collaborators]"  # discovery_bitbucket_collaborators.py
LABEL = "[bb_branches]"       # discovery_bitbucket_branches.py
LABEL = "[bb_commits]"        # discovery_bitbucket_commits.py
LABEL = "[bb_commit_comments]"# discovery_bitbucket_commit_comments.py
LABEL = "[bb_tags]"           # discovery_bitbucket_tags.py
LABEL = "[bb_prot_branches]"  # discovery_bitbucket_protected_branches.py
LABEL = "[bb_hybrid_clone]"   # discovery_bitbucket_hybrid_clone.py
LABEL = "[bb_pull_requests]"  # discovery_bitbucket_pull_requests.py
LABEL = "[bb_issues]"         # discovery_bitbucket_issues.py
LABEL = "[bb_milestones]"     # discovery_bitbucket_milestones.py
LABEL = "[bb_releases]"       # discovery_bitbucket_releases.py
LABEL = "[bb_labels]"         # discovery_bitbucket_labels.py
LABEL = "[bb_webhooks]"       # discovery_bitbucket_webhooks.py
LABEL = "[bb_deploy_keys]"    # discovery_bitbucket_deploy_keys.py
LABEL = "[bb_pipelines]"      # discovery_bitbucket_pipelines.py
LABEL = "[bb_wikis]"          # discovery_bitbucket_wikis.py
LABEL = "[bb_file_details]"   # discovery_bitbucket_hybrid_file_details.py
LABEL = "[bb_lfs]"            # discovery_bitbucket_hybrid_lfs.py
LABEL = "[bb_finalize]"       # discovery_bitbucket_finalize.py
```

### 9.2 Retry Logic

```python
import time, random

MAX_RETRIES = 5
BASE_SLEEP_S = 1.0
MAX_SLEEP_S  = 60.0

def _request_with_retry(session, method, url, **kwargs):
    for attempt in range(MAX_RETRIES):
        resp = session.request(method, url, **kwargs)
        if resp.status_code == 429:
            retry_after = int(resp.headers.get("Retry-After", 2 ** attempt))
            sleep_s = min(retry_after + random.uniform(0, 1), MAX_SLEEP_S)
            sys.stderr.write(f"{LABEL} Rate limited (429). Sleeping {sleep_s:.1f}s (attempt {attempt+1}/{MAX_RETRIES})\n")
            time.sleep(sleep_s)
            continue
        if resp.status_code >= 500:
            sleep_s = min(BASE_SLEEP_S * (2 ** attempt) + random.uniform(0, 1), MAX_SLEEP_S)
            sys.stderr.write(f"{LABEL} Server error {resp.status_code}. Sleeping {sleep_s:.1f}s\n")
            time.sleep(sleep_s)
            continue
        return resp
    raise RuntimeError(f"Max retries exceeded for {url}")
```

### 9.3 Partial Failure Philosophy

| Script | Failure behavior |
|---|---|
| `hybrid_clone` | FATAL — halt workflow. All hybrid scripts depend on it. |
| `issues`, `milestones`, `wikis`, `labels` | NON-FATAL — emit empty payload + warning. Continue. |
| `webhooks`, `deploy_keys` | NON-FATAL on 403 — emit empty + warning. Fatal on 5xx. |
| `pipelines` | NON-FATAL on DC — emit `not_applicable`. Fatal on Cloud 5xx. |
| `members`, `collaborators` | NON-FATAL on 403 — emit empty + warning. |
| `commit_comments` | NON-FATAL if commits file missing — emit empty + warning. |
| `protected_branches` | NON-FATAL on DC `/rest/branch-permissions/` 404 — emit empty. |
| `finalize` | FATAL — must succeed for discovery_phase="detailed" to be recorded. |

### 9.4 Stdout Discipline

**Rule:** Exactly ONE `print(json.dumps(output))` per script, at the end of `main()`.

**All keys must be present on BOTH success and failure paths** (Temporal activity result requirement):

```python
output = {
    "migration_job_id": migration_job_id,
    "execution_id": execution_id,
    "source_repo_id": source_repo_id,
    "items": [],           # populated on success
    "count": 0,            # populated on success
    "output_file": None,   # populated on success
    "status": "FAILURE",   # overwritten to "SUCCESS"
    "timestamp": timestamp,
    "error_message": None, # populated on exception
    "warnings": [],        # always present
}
```

### 9.5 Token Masking

```python
def _mask_token(token: str) -> str:
    if not token or len(token) < 8:
        return "***"
    return token[:4] + "*" * (len(token) - 8) + token[-4:]
```

**Never log clone URLs raw.** Always mask before writing to stderr.

---

## 10. Validation Checks

### 10.1 Init Validation
- `MIGRATION_JOB_ID` is non-empty UUID.
- `SOURCE_URL` is non-empty valid HTTP/HTTPS URL.
- `SOURCE_REPO_PATH` contains exactly one `/` separator (workspace/slug or project/slug).
- `SOURCE_REPO_ID` is non-empty.

### 10.2 Post-Discovery Validation (finalize)
- `versioned_discovery_dir` exists and is a directory.
- `{safe_id}_get_project_details.json` exists (repository script wrote it).
- `{safe_id}_get_branches.json` exists (at least one branch was discovered).
- `{safe_id}_discovery_hybrid_commits.json` exists if `total_commits > 0`.
- `{safe_id}.git/` bare clone directory exists (hybrid_clone completed).
- All `_ACTIVITY_COUNT_MAP` entries either have a file or emit `metric_key = 0`.

### 10.3 Connectivity Test Mode (dry-run)

The init script supports a `dry_run` mode (future flag; not a Temporal workflow input, but callable standalone):

```bash
python discovery_bitbucket_init.py --dry-run
# → Validates SOURCE_URL reachable, token resolves, API health check passes
# → Does not write any EFS or DB data
# → Prints connectivity report to stdout
```

### 10.4 Output Completeness Check

Before approving the discovery output for downstream migration:
1. All 22 EFS files (excluding bare clone) exist under `versioned_discovery_dir`.
2. `migration_repo_audit.source_data["discovery_phase"] == "detailed"` for the repo.
3. `migration_repo_audit.source_data["completed"] == True`.
4. `discovery_documents.status == "DISCOVERY_COMPLETED"` for the repo.
5. `migration_documents` row exists with `doc_type == "DISCOVERY"` for the job.

---

## 11. Summary: Script-to-EFS File-to-DB Key Traceability

| Seq | Script | EFS File Suffix | store_discovery_data name | JSON root key | DB metric key |
|---|---|---|---|---|---|
| 1 | init | _(no EFS write)_ | _(none)_ | — | — |
| 2 | organization | `_get_organization_details.json` | `get_organization_details` | `items` | _(not in count map)_ |
| 3 | repository | `_get_project_details.json` | `get_project_details` | `items` | _(base record)_ |
| 4 | members | `_get_project_members.json` | `get_project_members` | `members` | `total_members` |
| 5 | collaborators | `_get_collaborators.json` | `get_collaborators` | `collaborators` | `total_collaborators` |
| 6 | branches | `_get_branches.json` | `get_branches` | `branches` | `total_branches` |
| 7 | commits | `_discovery_hybrid_commits.json` | `discovery_hybrid_commits` | `commits` | `total_commits` |
| 8 | commit_comments | `_get_commit_comments.json` | `get_commit_comments` | `commit_comments` | `total_commit_comments` |
| 9 | tags | `_discovery_hybrid_tags.json` | `discovery_hybrid_tags` | `tags` | `total_tags` |
| 10 | protected_branches | `_get_protected_branches.json` | `get_protected_branches` | `protected_branches` | `total_protected_branches` |
| 11 | hybrid_clone | `{safe_id}.git/` _(dir)_ | _(none — infra step)_ | — | — |
| 12 | pull_requests | `_get_merge_request.json` | `get_merge_request` | `merge_requests` | `total_merge_requests` |
| 13 | issues | `_get_issues.json` | `get_issues` | `issues` | `total_issues` |
| 14 | milestones | `_get_milestones.json` | `get_milestones` | `milestones` | `total_milestones` |
| 15 | releases | `_get_releases.json` | `get_releases` | `releases` | `total_releases` |
| 16 | labels | `_get_labels.json` | `get_labels` | `labels` | `total_labels` |
| 17 | webhooks | `_get_webhooks.json` | `get_webhooks` | `webhooks` | `total_webhooks` |
| 18 | deploy_keys | `_get_deploy_keys.json` | `get_deploy_keys` | `deploy_keys` | `total_deploy_keys` |
| 19 | pipelines | `_get_environments.json` | `get_environments` | `environments` | `total_environments` |
| 20 | wikis | `_get_wikis.json` | `get_wikis` | `wikis` | `total_wikis` |
| 21 | hybrid_file_details | `_discovery_hybrid_branches_file_details.json` | `discovery_hybrid_branches_file_details` | `files` | `total_files` |
| 22 | hybrid_lfs | `_discovery_hybrid_lfs.json` | `discovery_hybrid_lfs` | `lfs_files` | `total_lfs` |
| 23 | finalize | _(reads all above)_ | _(none — aggregator)_ | — | — |

---

## 12. Gaps Fixed vs. Prior Draft

| Issue | Status |
|---|---|
| **DC Webhooks endpoint** was `/rest/api/1.0/...webhooks` | **Fixed** → `/rest/webhook/1.0/projects/{key}/repos/{slug}/configurations` |
| **DC Branch Permissions endpoint** inconsistency | **Fixed** → `/rest/branch-permissions/2.0/projects/{key}/repos/{slug}/restrictions` |
| **DC Deploy Keys endpoint** | **Fixed** → `/rest/keys/1.0/projects/{key}/repos/{slug}/ssh` |
| **Commit comments** required bulk endpoint | **Fixed** → iterate per-commit SHA from EFS commits file; capped at 2000 |
| **Init script shared** between fast and detailed workflows | **Explicitly clarified** in Section 2 and Section 5.1 |
| **`_ACTIVITY_COUNT_MAP`** not fully enumerated | **Fully specified** in Section 5.23 with all 19 Bitbucket-specific entries |
| **DC `size` field** unavailability | **Explicitly handled** → `size=null`, `size_unavailable=true` annotation |
| **EFS bare clone purge** policy | **Clarified** → detailed discovery does NOT purge clone (kept for migration phase) |
| **`store_discovery_data` activity names** | **Fully specified** for every script in Section 11 |
| **Bitbucket Issues API removed 2026-08-20** | **Handled** with graceful 404/410 skip + `issues_removed: true` flag |
| **Releases and Labels have no Bitbucket equivalent** | **Handled** → emit structural empty payload to maintain `_ACTIVITY_COUNT_MAP` parity |
| **Stdout key stability** on failure path | **Specified** in Section 9.4 — all keys always present |
