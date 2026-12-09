# App-Building Principles — how we build, wherever it runs

> **Portability: fully portable.** No company infrastructure appears in this file.
> Hand it to anyone building an app anywhere — these are the engineering habits,
> distilled from a family of AI/analytics apps that went from POC to production.
> Sibling file [DESIGN.md](DESIGN.md) covers the look and feel; this covers everything else.

---

## 1. Configuration & secrets

- **Config is environment variables only.** No config files with real values in git,
  no defaults for required values in code.
- **Fail loudly at startup** if a required variable is missing. A clear "AI_API_KEY is
  not set" at boot beats a confusing 401 three layers downstream.
- Every repo ships a **documented `.env.example`** (variable names + meaning, no real
  values) and **gitignores `.env`**, along with `data/`, `outputs/`, certs, and
  credential files. The real `.env` lives only where the app runs and never travels
  through git.
- **Treat any credential that ever touched tracked source as compromised** — rotate it,
  don't rationalize it. That includes default values in compose files and deploy
  docs — a `docker-compose.yml` with a placeholder secret that works is a real
  secret the moment someone deploys it unchanged.
- **Credentials entered through the UI at runtime** (an admin typing a third-party
  PAT or service password into a settings page) are allowed only if: admin-only;
  encrypted at rest with a **dedicated** env key (`*_ENCRYPTION_KEY`) — never
  derived from the session/JWT secret, never with a hardcoded fallback (fail loudly
  if unset); never returned to the browser after entry; set/rotate/remove recorded
  in the audit trail (the action, never the value); and rotatable without data loss
  (document the re-entry path).
- **No real employee names, rosters, or personal data as seed/demo data in git** —
  fictional names only; real data enters post-deploy through the admin area.
- Dev-only stand-ins (stub LLM, fake directory, dev auth) must be **refused when the
  app runs in production mode** — enforce it in code, not convention.

## 2. Deterministic first, LLM second

The most reliable AI feature is the one that didn't need the model:

- **Rules before inference.** Map what you can from structured fields (types, labels,
  shapes); only send the leftovers to the LLM. Record which method handled each item so
  you can audit the split.
- **Retrieval before generation.** Where a lookup or BM25 search answers the question,
  make zero LLM calls. One project cut ~60k prompt tokens per request to ~0 this way,
  with the same output contract.
- **Deterministic post-processing.** Chart choice, merge logic, display decisions —
  derive them from the actual data shape in plain code, not from another model call.
- **Structured outputs, not string parsing.** Ask the model for JSON with an explicit
  schema (`response_format`) rather than scraping markdown.
- **Validate everything the model produces before executing it.** Generated SQL passes
  an allowlist validator (SELECT-only, destructive keywords blocked) no matter who —
  or what — wrote it. Make the validator provenance-agnostic so pasted human input goes
  through the identical gate.

## 3. Grounded answers or no answer

For anything retrieval-augmented:

- Answer **only from the indexed sources**, with `[n]` citations back to them.
- **Refuse rather than invent.** "I don't have that — ask an expert" is a feature.
- Let human experts **teach**: an expert's correction outranks the source corpus on the
  next question, with no retraining — knowledge updates are instant and auditable.
- **Measure retrieval, don't guess.** Keep a per-domain eval set (question → canonical
  source) and re-run it after *every* ranking change. A "harmless" ranking tweak once
  regressed a corpus from 92% to 81% first-hit — the eval caught it, eyeballing wouldn't.

## 4. Learning loops with guardrails

If the app learns from user behavior:

- Log corrections **durably and append-only** (a file/table, not in-process state) —
  the point is patterns across restarts.
- **Threshold before applying.** One user's one-off pivot must not become everyone's
  default (this happened; it poisoned results for all users). Distinguish explicit
  preference phrasing ("always", "from now on") from incidental pivots, and scale the
  bar with the observed user population.
- **Count people, not events.** One person repeating a correction three times is one
  opinion.
- Refuse **contradictions and substitution chains** (X→Y while Y→Z); audit-log every
  skip with its reason.
- Write learned changes to a **machine-owned file, separate from hand-curated
  knowledge**, so a bad learning can be undone by deleting one file — and assert the
  write target in code so a refactor can't silently redirect it.

## 5. Guard rails on every expensive or dangerous edge

- **Query timeouts and row caps** on database execution, applied at the single shared
  execution point so every code path inherits them.
- **Retries with backoff are the client's job** when the upstream does none — retry
  transient statuses only (408/429/5xx), never other 4xx.
- **Cache raw API responses** so development doesn't hammer the source system; cache
  LLM outputs by input hash; always provide a `--refresh` escape hatch.
- One **automatic repair retry** for machine-generated failures (feed the error back to
  the generator once), but never for resource-limit failures — a timeout is not a wrong
  query. Mark auto-retried outcomes so first-try failures stay visible.
- Best-effort telemetry: logging must **never break the user-facing response** — catch,
  print, continue.

## 6. The experience is observable

- Log **per-user engagement** (input, outcome, failure stage, row counts, durations)
  with enough linkage (event ids, conversation ids, artifact files) to replay a user's
  whole journey afterwards.
- Capture explicit feedback in-product (👍/👎 + reason tags + free text) and link it to
  the exact artifact that caused it. Fixed reason-tag vocabularies beat free text alone
  for analysis.
- **Fail helpfully**: a failed request returns ranked suggestions or a next step, not a
  bare error. A failure that can be described can often be retried with the error in
  context — make the feedback box appear on failure, not just success.
- Real testers find what you can't: results below the fold go unseen, stacked charts
  mislead, unlabeled dates get misread. Ship the observability early so their pain is
  in the logs.

## 7. Assumptions are reviewable, never hidden

Effort estimates, capacity numbers, category mappings, date anchoring — surface every
assumption in the output itself (a log line, an Excel tab, an on-screen note). Add
**reconciliation checks** (derived totals must equal raw counts) so a silent data drop
can't survive. When data semantics are surprising ("today" = latest loaded date, not
the calendar date), **state it in the UI** rather than silently changing behavior.

## 8. Testing that runs anywhere

- **Offline-first tests**: fixtures and monkeypatched clients, so the suite runs with
  no network, no Docker, no credentials. Tests that need live services are clearly
  separated and never gate development.
- Unit-test the load-bearing math (cycle time, aggregation, merges, validators) and the
  output-generation code.
- Keep an **eval harness with a baseline** for anything ranked or generated
  (`--baseline`/`--gate` style before/after comparison), so quality changes are
  measured, not asserted.
- A verification-by-execution loop beats review-by-eyeball: where output can be *run*
  (SQL translation, generated queries), execute both sides against identical data and
  compare results.

## 9. Web app conventions

- **Prefix-aware always.** An app never hardcodes its mount path; it builds links from
  a forwarded prefix header (`X-Forwarded-Prefix`) or its build-time base, so it works
  at `/`, `/my-app/`, or behind any gateway unchanged.
- **Identity comes from the authenticated session** (OIDC login in-app is the norm —
  see the environment docs for the identity provider). A header-trust mode
  (`X-Remote-User` from a fronting gateway) may exist only as an **explicitly
  configured auth mode**, refused unless enabled; sanitize the value before it
  touches a filesystem path. Dev auth is its own explicit mode, refused in
  production (§1).
- **A forwarded username is not an identity until the gateway has proved it.** In
  header-trust mode the app believes `X-Remote-User` only on a request that also
  carries the gateway's proof: a per-request signature over username + timestamp
  (preferred — a copied header is worthless), or at least a shared secret in a second
  header, kept out of git on both sides. In production the app **refuses to start
  without the proof configured**, and a request without a valid proof has **no
  identity** (anonymous, never a guessed name): a proxy forwards a client's own
  headers unless it overwrites them, and an app port is rarely reachable only through
  the gateway. Health endpoints answer without identity (probes hit the pod directly).
- **One externally reachable door.** The API is not separately exposed; everything goes
  through the same authenticated entry point, so nothing bypasses login.
- **Bind one fixed port and fail if it's busy** — never auto-hop to a free port;
  orchestrators' health checks and ingress routing depend on the port being exactly
  where the config says.
- **Session cookies**: `SameSite=Lax` + `Secure` (+ `HttpOnly`) — cross-site
  (`SameSite=None`) is a hosted-builder default, not something an internal tool
  needs. Set request **body-size limits to real need**, not a generous default.
- **Defense in depth on the frontend**: error boundaries around anything that renders
  external data, and renderers that refuse degenerate data (an all-NULL row once
  crashed a whole page — twice-guarded now).
- Follow [DESIGN.md](DESIGN.md): tokens, dark mode, shared theme key, the hexagon logo
  rule, the portal pattern for multi-component apps.

## 10. Documentation & ways of working

- **Every repo carries a CLAUDE.md/context file that stands alone** after a memory
  reset: what this is, how it runs, current status, and — most valuable — the *traps
  that already bit someone*, each with the date and the fix. History is kept as
  history, clearly marked, never left masquerading as the present.
- **Plan before building.** For a new milestone, write the plan and run it past the
  owner first; answer questions before writing code.
- **Decisions get ADRs** (or a decisions log) with the *why*, so future you doesn't
  re-litigate them — and a dated checkpoint to revisit ones that depend on the
  ecosystem changing (e.g. "re-evaluate buy-vs-build at ~5 datasets").
- **Git is the sync point** between machines and environments; anything hand-edited on
  a server must be committed back the same day. Config drift between a repo and a live
  system is an outage waiting for a `git pull`.
- **Audit privileged actions.** Every grant, purge, import, or learned change writes an
  audit record; every alert has a runbook.

## 11. Shipping shape

- Each app is **its own containerized deployable** (own compose/chart, own internal
  port) that coexists with siblings; shared things (networks, gateways) are declared
  `external` and owned by exactly one party.
- **Mount credentials/certs as *directories* or volumes, not single files** — a
  single-file bind mount pins the inode, and `mv`-style rotation silently stops
  propagating. (Compose-era advice; on Kubernetes, secrets arrive as mounted
  volumes or env anyway.)
- **Seed data is dev-only and idempotent**: it runs once at startup, only in
  playground mode or behind an explicit `SEED=true` — **never inside read paths**
  (a deleted or renamed seeded record must not resurrect on the next page load).
  Production starts empty except the bootstrap admins.
- Persist state on the host (or a PVC) so a rebuild loses nothing; remember that
  **source bind-mount ≠ auto-reload** — restart the process after a pull.
- Keep a **fully local playground** (embedded DB, stub LLM, fake auth, seed data) so the
  app runs on a bare laptop with none of the real infrastructure — the single best tool
  for onboarding, demos, and safe iteration.
- **Compose-playground gotchas that bit someone already**: `.env` values go on clean
  lines with no inline comments (`env_file` is read literally — the comment becomes
  part of the value); Docker pre-creates a missing bind-mount source directory **as
  root**, after which the unprivileged process can't write into it — create mount
  directories before the first `up`; a container that runs from a bind-mounted
  source tree does not reload on `git pull` — restart it.
