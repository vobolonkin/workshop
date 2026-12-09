# Standard App Requirements — what every AI Standards app ships

> **Portability: mostly portable.** The four capabilities are required of every app
> in the family, whatever it does: an access-control layer the admins control, usage
> logging, an admin area in the UI. The named identity provider (Keycloak) and
> people are ours. Reference implementation: **Sample** (ACL + audit + admin
> area + knowledge upload, all live in production).
>
> These are **requirements, not suggestions** — an app is not hand-over-ready for
> deployment until all four exist. They are also cheap if
> built from day one and painful to retrofit, so scaffold them before the first
> feature. They apply to every app, **with or without an LLM**.
> _Last verified: 2026-09-23._

---

## 1. Access control — two layers, and the app owns the second

**Layer 1 — authentication (who you are)** is the platform's job. On Launchpad, users
log in through **Keycloak** (AD-federated OIDC); your app receives verified identity
claims (`preferred_username`, and a groups claim if mapped). The app never sees
passwords and never talks to the directory — there is no network path to AD from the
cluster, by design.

**Layer 2 — authorization (what you may do)** is **your app's job**, and it must be
runtime-controllable by admins, not hardcoded:

- The app keeps its **own user/role table** (in its own database), keyed by the
  authenticated username. Minimum roles: **`admin`** and **`user`**; add app-specific
  roles (expert, viewer, …) as needed.
- **Partitioned data needs scoped roles.** If the app's data is split per team /
  workspace / project, roles exist at that scope too (e.g. owner / editor / viewer
  per workspace), managed from the same admin area, keyed by the same usernames,
  written to the same audit trail. "Everyone logged in can edit everything" is not
  an acceptable default beyond a single-team prototype.
- **Admins manage access from inside the UI** (the admin area, §3): grant and revoke
  roles, see who has what. No role change should ever require a redeploy or a config
  edit on the host.
- **Default admins: the app's AI champion and the platform lead (Prateek).** Seed
  them via config/bootstrap (e.g. an `ADMIN_USERS` env read on first start), after
  which the table in the database is the truth.
- A signed-in user with no role yet gets a deliberate experience — either a minimal
  default (`user`) or the **no-access screen with a one-click Request access**
  ([DESIGN.md](DESIGN.md) §6d). Pick one and state it; never a blank page or a raw 403.
  An app that withholds access **must** use the §6d screen: the request is recorded when
  the person clicks (not merely because they visited), shows in the admin Access page's
  "Access requests" table with a Grant button (DESIGN §6c), and the screen never promises
  that access will follow.
- **Every grant, revoke, and privileged action writes an audit record** — who did
  what to whom, when ([APP-PRINCIPLES.md](APP-PRINCIPLES.md) §10).
- Dev-mode auth (fake identity for the local playground) must be **refused in
  production mode**, enforced in code ([APP-PRINCIPLES.md](APP-PRINCIPLES.md) §1).

Why two layers: Keycloak proves identity for the whole platform, but each tool
decides for itself who may use it and who runs it — so a champion and the platform
lead can manage their tool's audience without tickets to anyone.

## 2. Usage logging — the tool records how it is used

Every app records its own usage, durably, inside its own storage (its database or an
append-only log it owns — not stdout, which rotates away with the pod):

**What to record, per event:**

| Event | Fields (minimum) |
|---|---|
| Login / session start | username, timestamp |
| Every query / prompt / tool run | username, timestamp, the input as entered, outcome (success / failure + stage), duration |
| Feedback given | username, timestamp, 👍/👎 + reason, the artifact it refers to |
| Privileged/admin actions | username, timestamp, action, target (the audit log from §1) |

For a **non-LLM tool** (CRUD, planning, reporting), "query/prompt" translates to:
every **mutation** (create / update / delete / import / export / lock) with entity
type + id, plus **significant reads** (a report generated, a major page opened) —
same username / timestamp / outcome / duration fields.

**Rules:**

- **Durable and append-only** — the point is patterns across restarts and months,
  so persist on the database/PVC, never in process memory.
- **Enough linkage to replay a journey**: conversation/session ids and artifact
  references, so an admin can reconstruct what a user experienced
  ([APP-PRINCIPLES.md](APP-PRINCIPLES.md) §6).
- **Logging never breaks the product** — best-effort telemetry: catch, continue,
  never fail a user request because a log write failed.
- **No secrets in the log.** Credentials, tokens, and anything the build spec marks
  sensitive stay out of logged payloads.
- **Admin-only.** Usage logs are visible in the admin area (§3) to admins and no one
  else. Be honest with users: a one-line note in the UI or docs that usage is
  recorded for improving the tool is the family standard.

This is not surveillance plumbing — it is how a champion learns what their tool is
actually asked, what fails, and what to build next; and it is the evidence that


## 3. The admin area — a required part of the UI

Every app has an **admin-only section**, reached from the **sidebar's Admin
group on every page** ([DESIGN.md](DESIGN.md) §6b — one `Admin area` entry whose pages
are vertical tabs in the sidebar, each its own route; never horizontal tabs), and from the portal's admin card (§6a — admin never
mixes into the regular component cards). A portal card alone does not meet this
requirement. Non-admins don't see either entry point. It contains, at minimum:

1. **Access management** — the §1 layer's face: list users and roles, grant/revoke,
   view the audit trail.
2. **Usage & logs** — the §2 records, browsable: filter by user and date, see
   queries and outcomes, and an **export** (CSV/JSON download) so analysis doesn't
   require database access.
3. **Knowledge & data intake** — the door for feeding the tool: **upload files** and
   **add/correct information** that the tool uses to answer (documents for a RAG
   corpus, reference data, curated guidance). This is deliberately the app's *only*
   data door once deployed — there is no shell into the cluster, so anything the tool must ingest post-deploy
   comes through here. Uploads are privileged actions: validate them, record them in
   the audit log, and keep machine-learned data separate from hand-curated uploads
   so either can be rolled back alone ([APP-PRINCIPLES.md](APP-PRINCIPLES.md) §4).
   **If the app also has a live connector to an external system** (Jira, Confluence,
   a warehouse), the connector and the manual upload must converge on **one import
   function and data shape** — the app works on day one via admin-area upload
   (CSV/JSON/bundle), and the live connector is an optional, flag-gated accelerator
   whose reachability from the cluster is confirmed first.
4. **Data export** — a full export of the app's data, and ideally an import to
   restore it. This is the app-level backup path: **the
   champion owns it, on whatever cadence they choose** — scheduled or ad hoc,
   clicked in the admin area or automated through the admin API (item 5).
   Destructive user actions get soft delete or an explicit confirmation — an admin
   should be able to recover from a mistake without a database shell.
5. **An admin API.** Everything the admin area offers — at minimum export and
   import, ideally all of it — is also exposed as **authenticated, admin-only API
   endpoints**, so backups, external ingestion, and integrations can run
   unattended without a browser. Same identity, same role checks, same audit
   trail as the UI — the API is another door to the same layer, never a bypass.

If admins can enter a **third-party credential** at runtime (a PAT for a connector,
a service password), the §1 audit and the storage rules in
[APP-PRINCIPLES.md](APP-PRINCIPLES.md) §1 apply: encrypted at rest with a dedicated
key, never returned to the browser, rotation documented.

Sample is the reference: its Admin area does exactly these three things
(grants + audit, engagement logs, knowledge-bundle upload) and proved the pattern in
production — copy its shape rather than inventing one.

## 4. Scaffold order for a new app

Day-one skeleton, before the first real feature:

1. OIDC login wired (dev-auth fallback for the local playground).
2. User/role table + seed admins (champion + platform lead) + grant/revoke UI.
3. Usage-event table + the log-everything hook on the request path.
4. Admin area shell with the three panels (§3), even if two are nearly empty.

6. Then build the tool itself — every feature lands inside an app that already
   knows who its users are and what they do.

