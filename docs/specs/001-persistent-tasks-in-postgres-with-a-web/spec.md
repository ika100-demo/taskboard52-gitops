---
spec_id: 001-persistent-tasks-in-postgres-with-a-web
title: Persistent tasks in Postgres with a web task board
status: done
priority: P1
shape: system
---

# 001 — Persistent tasks in Postgres with a web task board

## Problem

The Task API of taskboard52 keeps tasks in the service's memory, so every restart or redeploy of the API loses all tasks, and only clients that speak HTTP/JSON can record or see them. The web UI exists but shows no tasks. This feature keeps tasks in a Postgres database, so they survive restarts, and lets people see and create tasks in the web UI, so the system is usable without an API client.

## Stories

As a client of the Task API, I want the tasks I created to still be there after the API restarts or is redeployed, so that I can rely on the task list.
**Repos:** taskboard52-api, taskboard52-gitops

As a person using the task board, I want to see all tasks on the web UI's start page, so that I know what has to be done without an API client.
**Repos:** taskboard52-web, taskboard52-gitops

As a person using the task board, I want to create a task with a title and an optional due date in the web UI, so that I can record work without an API client.
**Repos:** taskboard52-web, taskboard52-api

## Acceptance criteria

- **AC-001.1** Given tasks were created with `POST /tasks` on the Task API, when the Task API restarts or is redeployed, then `GET /tasks` still returns every one of them, oldest first, with the same `id`, `title` and `due_date` their creation returned.
- **AC-001.2** Given the database is unreachable, when a client sends `GET /tasks` or `POST /tasks` to the Task API, then the response is `503` with a JSON body holding a `detail` message, no task is created, and once the database is reachable again the next request succeeds without restarting the API.
- **AC-001.3** Given the Task API runs with the database, when a client creates and lists tasks, then requests, responses and validation errors keep the contract of the Task API's spec 001 (create `201`, list `200` oldest first, `422` naming `title` or `due_date`). (guard)
- **AC-001.4** Given tasks exist, when a person opens the web UI's start page `/`, then the page lists every task, oldest first, each showing its title and its due date as `YYYY-MM-DD`, or `No due date` when it has none.
- **AC-001.5** Given no task exists, when a person opens the web UI's start page, then the page shows `No tasks yet` and the form to create a task.
- **AC-001.6** Given the start page is open, when a person enters the title `Buy milk`, optionally picks a due date, and submits the form, then the new task appears at the end of the list without a manual reload, the form is cleared, and `GET /tasks` on the Task API returns the task with the same title and due date.
- **AC-001.7** Given the start page is open, when a person submits the form with an empty title, a title of only spaces, or a title longer than 200 characters, then the form shows a message next to the title field (`Enter a title of 1 to 200 characters.`), keeps the entered values, and no task is created.
- **AC-001.8** Given the Task API is unreachable or answers with an error other than `422`, when a person opens the start page or submits the form, then the page shows `Tasks could not be loaded. Try again later.` or `The task could not be saved. Try again later.` respectively instead of failing, and the form keeps the entered values.

## Non-goals

- Changing, completing or deleting tasks, in the API or in the web UI.
- Users, login, or per-user task lists; anyone who reaches the web UI or the API can see and create tasks, as with the API today.
- Filtering, search, sorting options or pagination of the list.
- Live updates of the list when another person creates a task (a reload shows them).
- Moving tasks from the current in-memory store into the database (they are lost on every restart today anyway).
- Database backups and restore.

## Assumptions

- **A1** One Postgres database for the system, declared in this repo, used only by the Task API; the web UI never talks to the database, only to the Task API (other option: the web UI reads the database directly; affects AC-001.1, AC-001.6).
- **A2** The web UI reaches the Task API through the system's internal wiring, so the API is not called from the browser and its exposure does not change (other option: the browser calls the API's public URL; affects AC-001.4, AC-001.6, AC-001.8).
- **A3** The Task API's contract stays as it is; the only addition is `503` with a `detail` message when the database is unreachable (other option: `500`; affects AC-001.2, AC-001.3).
- **A4** The Task API's readiness check stays ready while the database is down, so the API keeps answering `503` instead of disappearing (other option: report not ready; affects AC-001.2).
- **A5** The web UI checks the title rule (1 to 200 characters, not only spaces) before sending and also shows the API's `422` on `title` or `due_date` with the same message style; the due date is picked with a date input, so its value is always `YYYY-MM-DD` or empty (other option: rely on the API's check only; affects AC-001.7).
- **A6** The task list and the create form are on the start page `/`, in English, with the wording in AC-001.5, AC-001.7 and AC-001.8 (other option: a separate `/tasks` page; affects AC-001.4 to AC-001.8).
- **A7** The feature runs in dev first, like every new component, and is promoted with `/instance:promote`; no environment is excluded (other option: limit to dev; affects all).
- **A8** Database schema changes are applied by the Task API itself when it starts, before it reports ready (other option: a separate migration job; affects AC-001.1).

## Notes for the architect

- The Task API's spec 001 has AC-001.7 ("after a restart `GET /tasks` returns `[]`") and AC-001.4 ("no task created since the service started"); its component spec for this feature must supersede them, because AC-001.1 here replaces that behaviour.

## Open questions

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-24 created
- 2026-12-24 priority P1 proposed: P1: normal bug or feature
- 2026-12-24 approved
- 2026-12-24 building
- 2026-12-24 done
