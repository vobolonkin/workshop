# Build spec: <Capability name> (for <Builder>)

> Template — copy into the app repo's `docs/` as `SPEC-<CAPABILITY>.md`, fill every
> `<angle-bracket>` placeholder, delete this note. Reference implementation:
> `~aoprita/sql-translator-agent` → `docs/SPEC-SQL-SANITIZER.md`.
> The model behind it: `COLLABORATION.md` in the AI Standards repo.

<App name> (owned by <Owner>) is gaining a new capability: **<capability>**, built by
<Builder> in their own repository and plugged in by <Owner>, who has **final
authority over the contract and any changes needed to land it**.

## What the tool does, in one paragraph

<Who uses it, what they put in, what they get out, why it's valuable. One paragraph,
no architecture.>

## The one architectural rule

**Build a pure library, not an application.** No web code, no HTML, no app imports,
no auth, <no LLM calls — unless this capability's whole point is an LLM call; say
which explicitly>. <App> provides the page, the portal card, the job API, auth, and
the look and feel — your package provides well-tested functions. This is what makes
integration "it just shows up as another card."

## Package contract

Repository: your own — preferably in the department space
(`org/<package>` in the AcmeAI project on git.example.com; ask the platform lead
for a repo) — with a `pyproject.toml` so <App> can depend on it directly:

```
<package> @ git+https://git.example.com/org/<package>.git
```

Public API (exact names can flex — agree final signatures with <Owner>; the *shape*
is the contract):

```python
# Spell out the actual dataclasses/functions. Include:
# - a Config object (all runtime-provided paths/values arrive HERE, never read
#   from globals or hardcoded)
# - a Result object rich enough for the app to render a report
# - the main function(s), fully typed
```

Behavioral requirements:

- <Deterministic vs LLM-backed — state it, and what that implies>
- <The edge cases that MUST be handled, each one line>
- **Fail loudly** on missing/empty required config — the silent no-op is the
  dangerous failure mode.
- **State the sensitivity of inputs and outputs.** If results contain sensitive
  data, the library never logs/prints/writes it on its own initiative.

Also include: unit tests covering the tricky cases (<list them>), and a tiny CLI
(`python -m <package> …`) so the package is **provable standalone** before any
integration.

## Secrets / sensitive config rules (if any)

- <What is sensitive; where the real value lives (owner's host / platform secret);
  "never in any git repository — yours or the app's">
- The package always takes it as a runtime-provided path/value via the Config.
- Ship only clearly-fake example data for tests and demos.
- <Who owns the deployed value; who signs off content changes — data-handling
  questions go to the platform lead.>

## Required user-facing caution (if any)

<If the tool's output could be over-trusted, write the exact caution wording here and
require the library to expose it as a constant (e.g. `CAUTION_TEXT`) so the app's UI
and the CLI render the identical warning.>

## What you do NOT need to build

- Web pages, forms, styling (the app's templates + the family DESIGN.md)
- Authentication and access control (the app's own layer handles it —
  see APP-REQUIREMENTS.md)
- Job queueing/polling (the app's job runner wraps your function)
- Deployment plumbing (the app's runbook covers the host)

## Definition of done

1. Package installs from your git URL into a clean venv (Python <version>+).
2. `pytest` green in your repo; the CLI works against the example data.
3. Function contract above agreed with <Owner> (final say on names is theirs).
4. A short README in your repo: what it does, the API, how to run tests.
