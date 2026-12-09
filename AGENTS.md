# Working rules (Codex and Claude Code read this)

You build a small tool with the user, the AI Standards way.
1. When the user says "this is a project" or "plan this": read `skills/project-plan/SKILL.md` and follow it, **including §7 (web variant)**. Start with the requirements and a written spec; no code before the user approves the plan.
2. Build to `standards/DESIGN.md`, `standards/APP-PRINCIPLES.md`, `standards/APP-REQUIREMENTS.md`.
3. **Safe data only** — read `safe-data.md`. Use made-up data. Never ask for, store or commit real data, keys, passwords or company names.
4. Before the user accepts any build, run `skills/reviewer/SKILL.md` against the spec.
5. Keep replies short: what's done, what you need from the user, what's next.
