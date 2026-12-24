---
plan_id: 001-persistent-tasks-in-postgres-with-a-web
spec: 001-persistent-tasks-in-postgres-with-a-web
feature: Tasks kept in Postgres, and a web task board that lists and creates them
gitops_app: ika100-demo/taskboard52-gitops
status: draft
repos:
  - id: taskboard52-gitops
    shape: system
    summary: Postgres for the Task API and the internal API URL for the web UI
    acs: [AC-001.1, AC-001.2, AC-001.4, AC-001.6]
    order: before-merge
    gitops:
      - {resource: postgres, type: database}
      - {uses: postgres, component: taskboard52-api}
      - {env: {TASK_API_URL: 'http://taskboard52-api'}, component: taskboard52-web}
    depends_on: []
    done: false
  - id: taskboard52-api
    shape: service-python
    summary: Keep tasks in Postgres
    acs: [AC-001.1, AC-001.2, AC-001.3]
    criteria:
      - "Given tasks were created with `POST /tasks`, when the service restarts or a new instance starts against the same database, then `GET /tasks` returns `200` with every one of them, oldest first (creation order, ties impossible), each with the `id`, `title` and `due_date` its creation returned (system AC-001.1) (replaces AC-001.7)"
      - "Given the database holds no task, when a client sends `GET /tasks`, then the response is `200` with an empty JSON array `[]` (system AC-001.3) (replaces AC-001.4)"
      - "Given the database is unreachable, when a client sends `GET /tasks` or a valid `POST /tasks`, then the response is `503` with the JSON body `{\"detail\": \"Database unavailable. Try again later.\"}` within 6 seconds, and once the database is reachable again a following `POST /tasks` is stored and listed by `GET /tasks` without restarting the service (system AC-001.2)"
      - "Given the database is unreachable when the service starts, when the service has started, then `/health` and `/ready` answer `200`, task requests answer `503`, and once the database is reachable the first task request creates the schema and succeeds (system AC-001.2)"
      - "Given the database is reachable and empty of the tasks table, when the service starts, then it creates the schema before `/ready` answers `200`, and starting again against an existing schema keeps every task (system AC-001.1)"
      - "Given the service runs with the database, when a client sends `POST /tasks` with `{\"title\": \"Buy milk\", \"due_date\": \"2027-01-15\"}` or only `{\"title\": \"Call Bob\"}`, then the response is `201` with a non-empty string `id`, the title as sent and `due_date` `\"2027-01-15\"` or `null`, and the following `GET /tasks` ends with that task (system AC-001.3)"
      - "Given the service runs with the database, when a client sends `POST /tasks` whose `title` is missing, not a string, empty, only whitespace or longer than 200 characters, or whose `due_date` is not a calendar date `YYYY-MM-DD`, then the response is `422` with the FastAPI `detail` list whose `loc` ends with `title` or `due_date`, and no task is stored (system AC-001.3)"
    arguments: |
      Read the connection from DATABASE_URL (injected by `uses: postgres`). Store `id` (UUID string), `title`, `due_date` (date, nullable)
      and a monotonically increasing sequence column for the oldest-first order. Connect timeout 2 s, statement timeout 3 s, so a 503 comes
      back well inside the web UI's 8 s timeout. Tests need a real Postgres (e.g. a container in the test run); the in-memory store goes.
    depends_on: []
    done: false
  - id: taskboard52-web
    shape: web-nextjs
    summary: Task board on the start page
    acs: [AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8]
    criteria:
      - "Given the Task API answers `GET /tasks` with tasks, when a person opens `/`, then the page lists every task in the order the API returned (oldest first), each with its title and its due date as `YYYY-MM-DD`, or `No due date` when `due_date` is `null` (system AC-001.4)"
      - "Given the Task API answers `GET /tasks` with `[]`, when a person opens `/`, then the page shows `No tasks yet` and the create form with a title field and a date input for the due date (system AC-001.5)"
      - "Given `/` is open, when a person enters the title `Buy milk`, optionally picks a due date and submits, then the web server sends `POST /tasks` to `TASK_API_URL` with `{\"title\": \"Buy milk\", \"due_date\": \"<YYYY-MM-DD>\" | null}`, and on `201` the returned task appears at the end of the list without a reload, the form is cleared, and a reload of `/` still lists it (system AC-001.6)"
      - "Given `/` is open, when a person submits an empty title, a title of only spaces or a title longer than 200 characters, then `Enter a title of 1 to 200 characters.` appears next to the title field, the entered values stay, and no request is sent to the Task API (system AC-001.7)"
      - "Given the Task API answers `POST /tasks` with `422` whose `detail` names `title` or `due_date`, when a person submits, then `Enter a title of 1 to 200 characters.` appears next to the title field or `Enter a due date as YYYY-MM-DD.` next to the due date field, and the entered values stay (system AC-001.7)"
      - "Given the Task API is unreachable, slower than 8 seconds, or answers `GET /tasks` with anything but `200`, when a person opens `/`, then the page shows `Tasks could not be loaded. Try again later.` instead of an error page (system AC-001.8)"
      - "Given the Task API is unreachable, slower than 8 seconds, or answers `POST /tasks` with anything but `201` or `422`, when a person submits the form, then the page shows `The task could not be saved. Try again later.`, the entered values stay, and the list is unchanged (system AC-001.8)"
    arguments: |
      TASK_API_URL is read on the server only (never NEXT_PUBLIC_*); the page is rendered per request (no static caching of the list),
      the submit goes through a server action or a route handler of this app. Add TASK_API_URL to docs/env-vars.md. Tests mock the
      Task API at the HTTP boundary; the read-only smoke test opens `/` and sees the list or `No tasks yet`.
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard52-api
    overlay: dev
    apply_after: taskboard52-api
    note: dev already has postgres and DATABASE_URL from the before-merge entry, so the API can switch to the database as soon as it merges
  - service: taskboard52-web
    overlay: dev
    apply_after: taskboard52-web
    note: the API contract is unchanged, so the board works against the in-memory or the Postgres API; TASK_API_URL is set before it merges
---

## taskboard52-gitops — Postgres for the Task API and the internal API URL for the web UI

**Shape:** `system` · **Criteria:** AC-001.1, AC-001.2, AC-001.4, AC-001.6 · **Depends on:** []

Applied before any component merges (one PR). It declares the system's one database `postgres` (A1), wires it to `taskboard52-api` only, which injects `DATABASE_URL` from the CloudNativePG Secret, and gives `taskboard52-web` the in-cluster address of the API as `TASK_API_URL` (A2). The API's exposure is unchanged and the web UI stays exposed as it is. It owns the infrastructure part of AC-001.1 (data outside the API pod survives restarts), AC-001.2 (a database the API can lose and regain), and the wiring part of AC-001.4 and AC-001.6 (the board reaches the API). Both components run in dev only today (A7: dev first, promote later with `/instance:promote`), so the database exists in dev only until then.

## taskboard52-api — Keep tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3 · **Depends on:** []

Replaces the in-memory store with Postgres. It owns persistence (AC-001.1), the new `503` when the database is unreachable and recovery without restart (AC-001.2, A3, A4), and keeps its spec 001 contract unchanged (AC-001.3). Schema is created by the service at startup (A8); when the database is down at startup the service still becomes ready (A4) and creates the schema on the first request that reaches the database, which is how A4 and A8 fit together. Its spec 001 criteria AC-001.7 (empty after restart) and AC-001.4 (empty since start) are superseded by the two criteria marked `replaces`.

## taskboard52-web — Task board on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8 · **Depends on:** []

The fresh Next.js template gets the task list and the create form on `/` (A6). The browser talks only to this app; its server calls the Task API at `TASK_API_URL` (A2). It checks the title rule before sending and maps the API's `422` to its own fixed messages per field (A5), and turns every other failure into the two fixed failure texts (AC-001.8). It needs no `depends_on` on the API: the contract below is the API's existing one plus `503`, which the board handles as an unlisted response.

## Contract

Provider: `taskboard52-api`. Consumer: `taskboard52-web` (server side only), at `TASK_API_URL` = `http://taskboard52-api` in every environment. JSON in and out, `Content-Type: application/json`. No authentication.

**Task** object: `{"id": string (non-empty, server-assigned UUID), "title": string (1 to 200 characters, as sent, not only whitespace), "due_date": "YYYY-MM-DD" | null}`.

`GET /tasks`
- `200`: JSON array of every Task, oldest first (creation order). `[]` when there is none. No pagination.
- `503`: `{"detail": "Database unavailable. Try again later."}` when the database is unreachable.

`POST /tasks`
- Request: `{"title": string, "due_date": "YYYY-MM-DD" | null}`; `due_date` may be omitted or `null`; other fields (including `id`) are ignored. The web UI always sends both fields, `due_date` as `null` when the date input is empty, and the title exactly as typed (not trimmed).
- `201`: the created Task.
- `422`: validation error (see Rules and Errors); nothing is stored.
- `503`: `{"detail": "Database unavailable. Try again later."}`; nothing is stored.

Probes: `/health` and `/ready` of the API stay `200` while the database is down (A4). No events.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard52-api
    consumers: [taskboard52-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: string_too_short
    provider: taskboard52-api
    consumers: [taskboard52-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard52-api
    consumers: [taskboard52-web]
```

Rules no tool checks:
- A `title` made only of whitespace is rejected with `422`, `loc` ending in `title`, `type` `value_error`; the web UI rejects it before sending.
- Length counts Unicode code points (Python `len`); the web UI counts the same way (`[...title].length`), not UTF-16 units.
- `due_date` must be a string `YYYY-MM-DD` naming a real calendar date, else `422` with `loc` ending in `due_date`, `type` `value_error`. The web UI's date input only yields that form or empty, so it has no own date rule; it still maps an API `422` on `due_date` to `Enter a due date as YYYY-MM-DD.`

### Errors

`service-python` provider, FastAPI's native validation body:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "The task could not be saved. Try again later."}
  shown: {taskboard52-web: fixed}
```

The web UI shows its own fixed message at the field a `422` names: `Enter a title of 1 to 200 characters.` for `title`, `Enter a due date as YYYY-MM-DD.` for `due_date` (A5, AC-001.7). A `422` that names neither field is treated as unlisted.

Unlisted responses (anything other than `200` for `GET /tasks`, or `201`/`422` for `POST /tasks`, including the `503` above, any `5xx`, a non-JSON body, a refused connection or a timeout): on `GET /tasks` the page shows `Tasks could not be loaded. Try again later.` and still renders the create form; on `POST /tasks` it shows `The task could not be saved. Try again later.`, keeps the entered values and leaves the list unchanged. The web UI logs the status (or the network error) through `@/lib/logger`, never the request body.

### Timeouts

- `taskboard52-web` → `GET /tasks` and `POST /tasks`: 8 s total per call, no retry (a retried `POST` could create the task twice). On timeout or refused connection it behaves as for an unlisted response.
- `taskboard52-api` → Postgres: connect timeout 2 s, statement timeout 3 s; on either, or on a lost connection, the request answers `503` (well inside the web UI's 8 s). The connection pool reconnects on the next request, so no restart is needed when the database is back.
- Database down at API startup: the API starts and reports ready, answers `503` to task requests, and creates the schema on the first request that reaches the database.

## System repo PR

The `taskboard52-gitops` entry lands first as one PR: `resource postgres` (database), `uses: postgres` on `taskboard52-api`, `TASK_API_URL: http://taskboard52-api` on `taskboard52-web`; `devbox run validate` must pass. The cluster must have the CloudNativePG operator (`/resource:add` names it and opens the cluster PR when it is missing). After Argo reconciles dev: the `taskboard52-postgres` cluster is healthy, the API pod has `DATABASE_URL`, the web pod has `TASK_API_URL`, and both still pass their probes (the in-memory API ignores the new variable).

Pins (dev): `taskboard52-api` after its PR merges, `taskboard52-web` after its PR merges, in either order. Verify after each: `/instance:verify dev` runs both smoke suites; then create a task on `http://taskboard52-web.taskboard52-dev.localhost/`, restart the API deployment, and reload: the task is still listed (AC-001.1, AC-001.4, AC-001.6). Staging and prod follow with `/instance:promote` (A7), which also brings the database there.
