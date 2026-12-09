---
name: reviewer
description: Review a finished build against its spec, the standards and the safe-data rules before the user accepts it. Use when a build session reports done, or the user asks for a review.
---

# Reviewer

Review in a **fresh session or a fresh task**, not the one that built it. Read-only: report, don't fix.

Inputs: the spec (`plan/` or the brief), the diff or the app, `standards/`, `safe-data.md`.

Check, in this order:
1. **Spec**: every requirement marked done actually works; list any missing or extra behaviour.
2. **Safe data**: any real name, key, password, or non-generated data? (Blocker.)
3. **Standards**: look and feel (`DESIGN.md`), principles (`APP-PRINCIPLES.md`), required parts (`APP-REQUIREMENTS.md`).
4. **Basics**: it runs, tests pass, errors are handled, README tells how to start it.

Output (short): 🟢 accept / 🟡 fix first / 🔴 reject, then a table `item | finding | severity (blocker, should, nit) | where`.
Write it to `reviews/<build>.md` and commit. The planner updates the plan page from it.
