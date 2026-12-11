# AI-PM MCP Tool API Reference

> **Complete, always-current tool list:** [`mcp-tools.generated.md`](./mcp-tools.generated.md) — generated from the backend `TOOL_DEFINITIONS` (`pnpm docs:mcp`), including titles, read-only/destructive annotations, input and output schemas. This file is the curated guide; when they disagree, the generated file wins.
>
> **Since v2.13.0:** every issue object returned by the tools has `url` — the absolute web link of the issue in its own workspace (`<web>/w/<workspace>/p/<KEY>/i/<ID>`). Link issues with it as-is; never build issue URLs yourself.
>
> **Since v2.16.0:** `list_issues` and `get_issues_batch` return `due_date`, `scheduled_start` and `parent`; `list_issues` filters `dueBefore` / `dueAfter` / `overdue` / `hasDueDate`; `update_issues` edits up to 50 issues per call; daily-report alerts list their tasks; a rate-limited tool error carries `retryAfterSeconds` (seconds to wait).
>
> **Since v2.10.0:** list tools (`list_*`, `search_*`, `get_issues_batch`) return `structuredContent` and page with an opaque `cursor` → pass back `nextCursor` (same other arguments) until it is absent; `list_issues` still accepts `offset`. Every result stays under 150,000 characters (`truncated: true` + `note` when a page was cut). `search_issues` with a blank `query` is an error.


Detailed technical reference for `ai-pm-mcp` tools and parameter schemas. Load this file when detailed parameter types or edge cases are needed.

---

## 1. High-Efficiency Project Reporting & Discovery

### `get_daily_report`
Consolidated daily project report reading directly from pre-computed backend snapshots (1-5KB response, replaces 25+ calls). Automatically refreshes snapshot on demand if stale/dirty.
- **Parameters**:
  - `projectKey` *(required, string)*: Target project key prefix (e.g. `'AIPM'`)
  - `sections` *(optional, array of strings)*: Subset of sections to return. Options: `["totals", "by_priority", "by_assignee", "today", "velocity", "stale_tasks", "alerts", "my_board", "by_tag"]` (default: all sections).
    - `totals`: `{ total_issues, done, in_review, todo, in_progress, backlog, rejected, archived }`
    - `by_tag`: Feature progress breakdown returning `{ [tag]: { total, by_status: { Done, Todo, In Progress, Code Review, Backlog, Rejected }, done_pct } }`.
    - `alerts`: `OVERDUE` / `STALE_WIP` / `REVIEW_BOTTLENECK`, each with `count` and `issues: [{ identifier, title, status, due_date, days_overdue, hours_since_update }]` (max 100).

### `get_issues_batch`
Bulk issue reader (AIPM-71) fetching up to 200 issues in a single request. Returns issue status, assignees, tags, and participants in 1 round-trip. Eliminates iterative N+1 loops and avoids HTTP 429 rate limits.
- **Parameters**:
  - `identifiers` *(required, array of strings)*: Array of issue identifiers (e.g. `["AIPM-69", "AIPM-70"]`, max 200)
  - `fields` *(optional, array of strings)*: Only `description` changes the result (left out unless listed or `fields` is omitted). Other names must be returned fields; an unknown name is a 400 listing the allowed ones.
- **Returns**: `{ count: number, issues: Array<{ id, identifier, number, title, description?, priority, status, assignee, project_key, tags, participants, url, is_archived, version, due_date, due_at, scheduled_start, scheduled_end, parent: { identifier, title }, created_at, updated_at }> }` (null fields omitted)

### `list_project_tags`
Lists all tags associated with a project along with the total issue count for each tag (AIPM-73). Used for feature discovery and progress overview without scanning all issues.
- **Parameters**:
  - `projectKey` *(required, string)*: Target project key prefix (e.g. `'AIPM'`)
- **Returns**: Array of `{ id: string, name: string, color: string, issue_count: number }`

### `list_issues`
Returns a compact, token-efficient issue list (~200 bytes per issue, omitting descriptions and histories) with multi-criteria filtering and pagination.
- **Each item**: `{ identifier, title, priority, status, assignee, project_key, url, is_archived, version, due_date, scheduled_start, parent: { identifier, title }, created_at, updated_at, tags? }` — `url` is the issue's absolute web link.
- **Parameters**:
  - `projectKey` *(required, string)*: Target project key prefix (e.g. `'AIPM'`)
  - `query` *(optional, string)*: Keyword or phrase to search across issue titles and descriptions
  - `status` *(optional, string)*: Filter by status name (e.g. `'In Progress'`, `'Todo'`)
  - `priority` *(optional, string)*: `'LOW'` | `'MEDIUM'` | `'HIGH'` | `'URGENT'`
  - `assignee` *(optional, string)*: Filter by user name or email
  - `tags` *(optional, array of strings)*: Filter by tag names or tag UUIDs (e.g. `["bug", "ui"]`)
  - `tagMode` *(optional, enum)*: `'AND'` | `'OR'` (default: `'OR'`)
  - `includeTags` *(optional, boolean, default: false)*: When true, attaches `tags: [{ id, name, color }]` directly to each issue item without extra queries
  - `limit` *(optional, number)*: Max issues to return (default: 20, max: 100)
  - `offset` *(optional, number)*: Pagination offset (default: 0)
  - `includeArchived` *(optional, boolean)*: Include soft-deleted/archived issues (default: false)
  - `dueBefore` / `dueAfter` *(optional, YYYY-MM-DD)*: due date before / after the day (exclusive)
  - `overdue` *(optional, boolean)*: due before today (Asia/Ho_Chi_Minh) and not Done / Canceled / Rejected
  - `hasDueDate` *(optional, boolean)*: only issues with (`true`) or without (`false`) a due date
- **Example**: all unfinished overdue tasks of a project, with parent and version, in one call: `list_issues({ projectKey: "XBS2", overdue: true, limit: 100 })`.

### `search_issues`
Searches issues across title and description by keyword or phrase (e.g. `'tinh luyện'`, `'character sheet'`). Returns matching issues with status, priority, and assignee.
- **Parameters**:
  - `query` *(required, string)*: Search keyword or phrase
  - `projectKey` *(optional, string)*: Optional project key prefix (e.g. `'PW'`, `'CPN'`)
  - `tags` *(optional, array of strings)*: Filter by tag names or tag UUIDs
  - `tagMode` *(optional, enum)*: `'AND'` | `'OR'` (default: `'OR'`)
  - `limit` *(optional, number)*: Max matching issues to return (default: 20, max: 50)
  - `includeArchived` *(optional, boolean)*: Include archived issues (default: false)

### `get_project_summary`
Returns high-level project status breakdown, active blockers, milestones, priority breakdown, assignee breakdown, and 24h activity.
- **Parameters**:
  - `projectKey` *(required, string)*: e.g. `'AIPM'`

### `list_projects`
Lists all active projects in the workspace with keys (`projectKey`), names, and issue counters.
- **Parameters**: None

### `search_users`
Searches workspace users by name or email fragment to resolve user IDs.
- **Parameters**:
  - `q` *(required, string)*: Search string (e.g. `'Duong'`)
  - `projectKey` *(optional, string)*: Scope to project members

---

## 2. Issue Lifecycle & Task Management

### `create_issue`
Creates a new task/bug in a project.
- **Parameters**:
  - `projectKey` *(required, string)*: Target project key prefix (e.g. `'AIPM'`)
  - `title` *(required, string)*: Short title
  - `description` *(optional, string)*: Full markdown specification
  - `priority` *(optional, enum)*: `'LOW'` | `'MEDIUM'` | `'HIGH'` | `'URGENT'` (default: `'MEDIUM'`)
  - `status` *(optional, string)*: Workflow status name (e.g. `'Todo'`, `'In Progress'`)
  - `assignee` *(optional, string)*: Assignee name or email. If omitted, defaults to token owner!
  - `tags` *(optional, array of strings)*: Tag names (e.g. `["bug", "frontend"]`). Auto-creates missing tags with semantic colors (red for bug, blue for UI, purple for backend).
  - `cycleId` *(optional, string)*: Sprint cycle UUID
  - `milestoneId` *(optional, string)*: Milestone UUID
  - `parentId` *(optional, string)*: Parent issue UUID or identifier (e.g. `'AIPM-10'`)
  - `sectionId` *(optional, string)*: List-view section UUID (from `list_sections` / `create_section`)
  - `dueDate` *(optional, string)*: ISO date string
  - `participants` *(optional, array of strings or objects)*: List of participants to attach. Can be user names, emails, UUIDs, or `{ user?: string, userId?: string, role?: string }` (`'ASSIGNEE'` | `'REVIEWER'` | `'NEXT_REVIEWER'` | `'OBSERVER'`, default: `'OBSERVER'`). Assignee is automatically registered with role `'ASSIGNEE'`. Only a project LEAD or workspace OWNER/ADMIN may add, change or remove `'REVIEWER'` / `'NEXT_REVIEWER'` (403 otherwise).
  - `participantIds` *(optional, array of UUID strings)*: List of user UUIDs to attach directly as participants (default role: `'OBSERVER'`).

### `create_issues`
Creates multiple issues in a batch (up to 50 issues) in a single round-trip to avoid 429 rate limits.
- **Parameters**:
  - `projectKey` *(required, string)*: Target project key prefix (e.g. `'AIPM'`)
  - `issues` *(required, array)*: List of issue creation objects (title, description, priority, status, assignee, participants, tags, cycleId, etc.)
  - `atomic` *(optional, boolean, default: true)*: If true, all issues are created in a single atomic transaction; if false, issues are created individually returning created items and per-item error details.

### `list_sections` / `create_section`
List-view sections group issues visually (phases, batches). They carry no progress: use an epic + subtasks for that.
- `list_sections(projectKey)` → `id`, `name`, `position` in display order.
- `create_section(projectKey, name)` → appended at the end.
- Place issues with `sectionId` on `create_issue` / `create_issues` items; move one with `update_issue(identifier, sectionId)` (`null` = no section).

### `set_issue_participants`
Updates or replaces the participants list on an existing issue.
- **Parameters**:
  - `identifier` *(required, string)*: Issue identifier (e.g. `'AIPM-46'`)
  - `participants` *(optional, array of strings or objects)*: List of user names, emails, UUIDs, or `{ user?, userId?, role? }` (`'ASSIGNEE'` | `'REVIEWER'` | `'NEXT_REVIEWER'` | `'OBSERVER'`). Assignee is automatically retained as `'ASSIGNEE'`. Only a project LEAD or workspace OWNER/ADMIN may add, change or remove `'REVIEWER'` / `'NEXT_REVIEWER'` (403 otherwise).
  - `participantIds` *(optional, array of UUIDs)*: User UUIDs to attach with default role `'OBSERVER'`.

### `list_project_statuses`
Lists all workflow statuses available in a project without needing to guess status names.
- **Parameters**:
  - `projectKey` *(required, string)*: Target project key prefix (e.g. `'AIPM'`)
- **Returns**: Array of workflow statuses with `id`, `name`, `category` (`BACKLOG`, `TODO`, `IN_PROGRESS`, `IN_REVIEW`, `DONE`, `CANCELED`, `REJECTED`), `position`, `is_default`.

### `get_issue_context`
Fetches technical context for a specific issue (description, comments, sub-tasks, attachments). The payload includes `url` (absolute web link of the issue).
- **Parameters**:
  - `identifier` *(required, string)*: e.g. `'AIPM-46'`
  - `maxTokens` *(optional, number)*: Context budget (default: 4000)

### `claim_issue`
Atomically claims an issue using Optimistic Concurrency Control (OCC).
- **Parameters**:
  - `identifier` *(required, string)*: e.g. `'AIPM-46'`
  - `expectedVersion` *(required, number)*: Current version fetched from `get_issue_context`
  - `agentId` *(required, string)*: Agent UUID

### `update_issue_status`
Transitions task status and optionally records execution cost.
- **Parameters**:
  - `identifier` *(required, string)*: e.g. `'AIPM-46'`
  - `status` *(optional, string)*: status name, e.g. `'In Progress'`, `'Code Review'`, `'Done'`. The exact name (case-insensitive) always wins; then a normalized name (`CODE_REVIEW`); then category keywords (`IN_REVIEW`, `IN_PROGRESS`) only when they match exactly one status. A name that matches several statuses or none returns 400 listing the valid statuses.
  - `statusId` *(optional, string)*: status UUID from `list_project_statuses`; used instead of `status`. One of the two is required.
  - `expectedVersion` *(optional, number)*: OCC check
  - `cost` *(optional, number)*: Execution cost in USD (e.g. `0.0002`) to persist upon task completion

### `update_issues`
Edit up to 50 issues in ONE call (one API request, so no 429 loops) — e.g. reschedule a project: `list_issues`/`get_issues_batch` to read, then `update_issues`.
- **Parameters**: `items` *(required)*: `[{ identifier, expectedVersion?, title?, description?, priority?, status? | statusId?, parentId?, dueDate?, scheduledStart?, scheduledEnd? }]` (`null` clears a date or the parent; other fields are rejected); `atomic` *(optional, default false)*: check every identifier/version first, and undo earlier writes if a later one fails.
- **Returns**: `{ ok, atomic, applied, results: [{ identifier, status: "ok" | "conflict" | "error" | "skipped" | "rolled_back" | "rollback_failed", issue?: { version, due_date, scheduled_start, ... }, error? }] }`

### `assign_issue`
Assigns an issue to a user by name or email.
> 🛡️ **Safe Resolution Note**: Prioritizes exact email/name match. If an ambiguous name is queried that matches multiple team members (e.g. `"Tùng"` matching `"Tùng"` and `"Tùng Anh"`), the system returns HTTP `409 AMBIGUOUS_USER_MATCH` with candidates list rather than guessing incorrectly.
- **Parameters**:
  - `identifier` *(required, string)*: e.g. `'AIPM-46'`
  - `assignee` *(string)*: User name, email, or UUID (or `assigneeId`)

### `add_issue_comment`
Posts progress or verification notes on an issue.
- **Parameters**:
  - `identifier` *(required, string)*: e.g. `'AIPM-46'`
  - `body` *(required, string)*: Markdown comment body

### `report_blocker`
Flags a blocker on a task.
- **Parameters**:
  - `identifier` *(required, string)*: e.g. `'AIPM-46'`
  - `reason` *(required, string)*: Cause of blocker
  - `blockerType` *(optional, string)*: `'TECHNICAL'` | `'DEPENDENCY'` | `'DOMAIN'`

### Attaching files — use HTTP multipart, not the MCP base64 tools

There is no stdio MCP and no `filePath` argument: the MCP server is remote (`https://api.aipm.io.vn/api/v1/mcp`), so a path on your machine means nothing to it and bytes can only reach it through a Base64 string you reproduce in the tool call. For anything bigger than a few KB that fails (a 39 KB JPEG = 52,140 base64 chars) and loops on `415 UNSUPPORTED_FILE_TYPE`. Upload from your own shell instead — see SKILL.md Rule 9.

```bash
curl -sS -X POST "https://api.aipm.io.vn/api/v1/issues/AIPM-68/attachments" \
  -H "Authorization: Bearer $AIPM_TOKEN" \
  -F "file=@/absolute/path/screenshot.png"

curl -sS -X POST "https://api.aipm.io.vn/api/v1/projects/AIPM/wiki-attachments?slug=specs/architecture" \
  -H "Authorization: Bearer $AIPM_TOKEN" \
  -F "file=@/absolute/path/diagram.png"
```

`$AIPM_TOKEN` is the `ag_live_...` token already in your MCP config. `201` returns the same attachment object as the MCP tools (`id`, `url`, `signed_url`, …). The endpoint accepts `multipart/form-data` with a `file` field **or** JSON `{ filename, base64Data }` — the MCP tools always use the JSON branch.

### `upload_issue_attachment`
Uploads a file attachment to an issue using Base64 encoded file data. **Only for tiny text payloads (a few KB)** — images/documents must go through the multipart upload above. Allowed (detected from file content, not the extension): images jpg/png/gif/webp ≤ 10 MB; pdf, docx, xlsx, pptx, zip ≤ 20 MB; csv/txt (UTF-8, `.csv`/`.txt` extension). Anything else (svg, html, exe…) → `isError` 415 `UNSUPPORTED_FILE_TYPE`; too large → 413 `FILE_TOO_LARGE`; workspace quota full → 413 `STORAGE_QUOTA_EXCEEDED`. `contentType` is ignored (kept for compatibility).
- **Parameters**:
  - `identifier` *(required, string)*: Issue identifier (e.g. `'AIPM-68'`)
  - `filename` *(required, string)*: Attachment filename (e.g. `'screenshot.png'`)
  - `base64Data` *(required, string)*: Base64-encoded file data (with or without data URL prefix)
  - `contentType` *(optional, string)*: MIME type (e.g. `'image/png'`, `'image/jpeg'`)
- **Returns**: Formatted attachment object with `id`, `filename`, `file_size`, `content_type`, `url` (`/api/v1/attachments/view/:id`, the stable reference — requires auth), plus `signed_url`/`signed_url_expires_at` (short-lived public link for browsers) and `storage` (workspace usage, `warning: true` at ≥ 80%).

### `list_issue_attachments`
Lists all attachments for an issue.
- **Parameters**:
  - `identifier` *(required, string)*: Issue identifier (e.g. `'AIPM-68'`)
- **Returns**: Array of attachment objects.

### `delete_issue_attachment`
Deletes an attachment from an issue.
- **Parameters**:
  - `identifier` *(required, string)*: Issue identifier (e.g. `'AIPM-68'`)
  - `attachmentId` *(required, string)*: UUID of attachment to delete

### Review & approval flow (v2.11.0)
Projects with an approval policy (`any` = one REVIEWER, `all` = every REVIEWER, `two_step` = every REVIEWER then every NEXT_REVIEWER; default `none`) only reach Done through an approved review round — `update_issue_status`/`update_issue` to a Done status returns `409 APPROVAL_REQUIRED`. Reviewers are the issue's `REVIEWER` / `NEXT_REVIEWER` participants (assigned by a project LEAD only); the assignee and whoever submitted the round never review it. Agents act as their token owner and need a `write` scope + `AUTONOMOUS` autonomy for the write tools below. Errors come back as `isError` with the API code in `error` and a `hint`.

### `request_review`
Submits an issue for review: opens a new round (history is kept) with a PENDING approval per REVIEWER and moves the issue to the project's review (`IN_REVIEW`) status.
- **Parameters**:
  - `identifier` *(required, string)*: e.g. `'AIPM-46'`
- **Returns**: `{ success, round: { round, policy, status, activeStep, approvals[] }, issue: { identifier, status_id, version } }`
- **Errors**: `409 APPROVAL_DISABLED` (policy `none` — use `update_issue_status`), `409 REVIEW_ALREADY_OPEN`, `400 NO_REVIEWERS` / `NO_NEXT_REVIEWER` (add reviewers other than the assignee and yourself first).

### `get_issue_approvals`
Read-only approval state: `{ identifier, policy, currentRound, currentStatus, rounds[] }`; each round (newest first) has `status` (`PENDING` | `APPROVED` | `CHANGES_REQUESTED` | `REJECTED`), `activeStep` and `approvals[]` with `approver`, `step`, `decision`, `note`, `decidedAt`, `onBehalf`. Use it to read a reviewer's change requests.
- **Parameters**:
  - `identifier` *(required, string)*: e.g. `'AIPM-46'`

### `approve_issue`
Records APPROVED on **your own** pending approval in the open round. When the round completes, the issue moves to Done automatically (and step 2 opens for `two_step`).
- **Parameters**:
  - `identifier` *(required, string)*: e.g. `'AIPM-46'`
  - `note` *(optional, string, ≤ 4000 chars)*: Comment for the assignee
- **Returns**: `{ success, outcome, approval, round, onBehalf, issue }` — `outcome` is the round status after your decision (`PENDING` while other reviewers are still due).
- **Errors**: `409 NO_PENDING_APPROVAL` (you are not a pending reviewer — NEXT_REVIEWERs get theirs after step 1), `409 ALREADY_DECIDED`, `409 ROUND_CLOSED`, `409 NO_REVIEW_ROUND` (never submitted), `409 APPROVAL_DISABLED`, `403 SELF_APPROVAL` (assignee / round requester), `403` role or token scope/autonomy.

### `request_changes`
Records CHANGES_REQUESTED on your pending approval: closes the round and moves the issue back to In Progress. The assignee fixes it and calls `request_review` again (new round).
- **Parameters**:
  - `identifier` *(required, string)*: e.g. `'AIPM-46'`
  - `note` *(required, string, ≤ 4000 chars)*: What must change
- **Errors**: same as `approve_issue`; an empty `note` is refused before calling the API.

### `reject_issue`
Records REJECTED on your pending approval: closes the round and moves the issue to the project's Rejected status. Prefer `request_changes` when the work can be fixed.
- **Parameters**:
  - `identifier` *(required, string)*: e.g. `'AIPM-46'`
  - `note` *(required, string, ≤ 4000 chars)*: Why it is rejected
- **Errors**: same as `request_changes`.

---

## 3. Sprint Cycles & Focus Scheduling

### `create_cycle`
Creates a sprint cycle for a project.
- **Parameters**:
  - `projectKey` *(required, string)*: Target project key prefix (e.g. `'AIPM'`)
  - `name` *(required, string)*: Cycle name (e.g. `'Sprint 14'`)
  - `startsAt` *(required, string)*: ISO start date string (e.g. `'2026-09-01'`)
  - `endsAt` *(required, string)*: ISO end date string (e.g. `'2026-09-14'`)

### `add_issue_to_cycle`
Attaches a single issue to a sprint cycle.
- **Parameters**:
  - `cycleId` *(required, string)*: Target cycle UUID
  - `identifier` *(required, string)*: Issue identifier (e.g. `'AIPM-46'`)

### `add_issues_to_cycle`
Batch-attaches multiple issues to a cycle in a single call (up to 50 issues).
- **Parameters**:
  - `cycleId` *(required, string)*: Target cycle UUID
  - `identifiers` *(required, array of strings)*: Array of issue identifiers (e.g. `["AIPM-46", "AIPM-47"]`)
  - `atomic` *(optional, boolean, default: false)*: If true, any failure rolls back all additions.

### `schedule_focus_time`
Schedules dedicated focus/work time for an issue on the calendar.
- **Parameters**:
  - `identifier` *(required, string)*: Issue identifier (e.g. `'AIPM-46'`)
  - `startsAt` *(required, string)*: ISO start date-time string (e.g. `'2026-09-10T09:00:00Z'`)
  - `durationHours` *(optional, number, default: 2)*: Duration in hours.

### `get_schedule`
Retrieves scheduled focus time and calendar events for a project.
- **Parameters**:
  - `projectKey` *(optional, string)*: Filter schedule by project key prefix (e.g. `'AIPM'`)

---

## 4. Wiki Documentation & Specification Linking

### `create_or_update_wiki_page`
Creates a new project wiki documentation page or updates an existing page if the slug matches.
- **Parameters**:
  - `projectKey` *(required, string)*: Target project key prefix (e.g. `'AIPM'`, `'PW'`)
  - `slug` *(required, string)*: Unique URL-safe slug path for the page (e.g. `'architecture/overview'`, `'specs/quest-system'`)
  - `title` *(required, string)*: Page title (e.g. `'Quest System Specifications'`)
  - `content` *(required, string)*: Full page content in Markdown, Mermaid diagram, Drawio, or HTML
  - `format` *(optional, enum)*: Content format: `'MARKDOWN'` | `'MERMAID'` | `'DRAWIO'` | `'HTML'` (default: `'MARKDOWN'`)
- **Returns**: `{ success: true, wiki_page: { id, project_id, slug, title, content, format, version, ... } }`

### `get_wiki_page`
Retrieves a project wiki documentation page by project key and slug.
- **Parameters**:
  - `projectKey` *(required, string)*: Target project key prefix (e.g. `'AIPM'`, `'PW'`)
  - `slug` *(required, string)*: Wiki page slug (e.g. `'architecture/overview'`)
- **Returns**: Full wiki page object with `id`, `slug`, `title`, `content`, `format`, `version`, `created_at`, `updated_at`. Returns error `"WIKI_PAGE_NOT_FOUND"` if non-existent.

### `search_wiki_pages`
Searches wiki documentation pages within a project by keyword or title fragment.
- **Parameters**:
  - `projectKey` *(required, string)*: Target project key prefix (e.g. `'AIPM'`, `'PW'`)
  - `query` *(optional, string)*: Keyword or phrase to search across wiki titles and content
- **Returns**: `{ count: number, wiki_pages: Array<{ id, slug, title, snippet, format, updated_at }> }`

### `link_issue_to_wiki`
Links a tracking issue to a wiki document/specification to establish traceability.
- **Parameters**:
  - `identifier` *(required, string)*: Issue identifier (e.g. `'AIPM-46'`, `'PW-207'`)
  - `wikiSlug` *(required, string)*: Slug of the target wiki page to link to (e.g. `'specs/quest-system'`)
  - `relationType` *(optional, enum)*: Relationship type: `'SPECIFIES'` | `'IMPLEMENTS'` | `'DOCUMENTS'` | `'RELATED'` (default: `'SPECIFIES'`)
- **Returns**: `{ success: true, message: "Linked issue AIPM-46 to wiki page 'specs/quest-system'" }`

### `upload_wiki_attachment`
Uploads a file attachment to a project wiki page using Base64 encoded file data. **Only for tiny text payloads (a few KB)** — use `curl -F "file=@path" .../projects/:key/wiki-attachments?slug=...` for images/documents (see "Attaching files" above). Allowed (detected from file content, not the extension): images jpg/png/gif/webp ≤ 10 MB; pdf, docx, xlsx, pptx, zip ≤ 20 MB; csv/txt (UTF-8, `.csv`/`.txt` extension). Anything else (svg, html, exe…) → `isError` 415 `UNSUPPORTED_FILE_TYPE`; too large → 413 `FILE_TOO_LARGE`; workspace quota full → 413 `STORAGE_QUOTA_EXCEEDED`. `contentType` is ignored (kept for compatibility).
- **Parameters**:
  - `projectKey` *(required, string)*: Target project key prefix (e.g. `'AIPM'`)
  - `slug` *(required, string)*: Wiki page slug (e.g. `'specs/architecture'`)
  - `filename` *(required, string)*: Attachment filename (e.g. `'diagram.png'`)
  - `base64Data` *(required, string)*: Base64-encoded file data (with or without data URL prefix)
  - `contentType` *(optional, string)*: MIME type (e.g. `'image/png'`, `'image/jpeg'`)
- **Returns**: Formatted attachment object with `id`, `filename`, `file_size`, `content_type`, `url` (`/api/v1/attachments/view/:id`, the stable reference — requires auth), plus `signed_url`/`signed_url_expires_at` (short-lived public link for browsers) and `storage` (workspace usage, `warning: true` at ≥ 80%).

### `list_wiki_attachments`
Lists all attachments uploaded to a project wiki page.
- **Parameters**:
  - `projectKey` *(required, string)*: Target project key prefix (e.g. `'AIPM'`)
  - `slug` *(required, string)*: Wiki page slug (e.g. `'specs/architecture'`)
- **Returns**: Array of wiki attachment objects.

### `delete_wiki_attachment`
Deletes an attachment from a project wiki page.
- **Parameters**:
  - `projectKey` *(required, string)*: Target project key prefix (e.g. `'AIPM'`)
  - `slug` *(required, string)*: Wiki page slug (e.g. `'specs/architecture'`)
  - `attachmentId` *(required, string)*: UUID of attachment to delete
- **Returns**: `{ success: true, message: "Attachment deleted" }`




## Proposals for `REQUIRE_APPROVAL` agents (APPR-06)

An agent token with autonomy `REQUIRE_APPROVAL` does not write directly. A write that the token's scopes and the owner's role would allow returns **`202 Accepted`** `{ proposed: true, actionId, status: "PROPOSED", summary, message }` and nothing is changed yet. MCP write tools return this as a normal (non-error) result: *"Đang chờ chủ token duyệt (actionId …)"*.

- **Do not retry** a proposed write — the owner approves or rejects it in AI-PM (Agents → Đề xuất, or the Inbox). On approval the exact stored request is executed once (re-checked against the owner's current permissions and the token's current scopes); on rejection nothing happens.
- A proposal expires after 7 days. At most 50 pending proposals per agent; beyond that writes return `429 PROPOSAL_LIMIT`.
- `SUGGEST_ONLY` tokens stay read-only (403); scope- or role-denied writes are still 403 (not proposed).
- Version conflicts at approval time end the proposal as FAILED — re-read the issue and propose again.
