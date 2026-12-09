---
name: project-plan
description: Run a bigger project the AI Standards way — one planning/architect session, a plan folder, and a live colour-coded plan page (an Artifact) kept open on the right that shows every requirement, its rating, its design and its build stage (next = teal, building = purple filled to how much is done, built = green), a flow view, a roadmap and a forecast against a target date; then build sessions run in parallel from written briefs while the plan session reviews, merges and keeps the page current. Use when the user says "this is a project", "new project" or "plan this", starts or plans a larger multi-requirement project, asks for a "project plan", a requirements/enhancements tracker, a plan page, or wants work split across child sessions.
---

# Project plan — the planning session, the live plan page, the build sessions

A way of running a large project with Claude Code, used across AI Standards projects. One Claude
session is the **designer / architect**: it collects requirements, designs, orders the work, starts build
sessions, reviews their hand-overs, merges, and keeps a **live plan page** current. It does not build
itself. The page is the user's single view of the whole project.

Ways of talking that go with it: every reply to the user is a **handoff card** (below), tables for plans
on the page, one question at a time, a recommendation with every choice. Never make the user re-read:
put detail on the page, not in chat.

**Reply format.** Every reply is a card, nothing else:
`🟢|🟡|🔴|🔵 <project> · <task>` (🟢 done · 🟡 needs the user · 🔴 blocked · 🔵 working), then at most
5 `•` bullets: Achieved / Need from you / Next. Detail goes on the tracker page; give more in chat only
when asked, in the same short style.

**No option cards.** Never use buttons, option cards, multiple-choice cards or `AskUserQuestion`, and
never start "new task" cards. When you need an answer, ask one plain-text question as the last line of
the card (with your recommendation) and let the user reply in the message box.

**The planner is the user's only contact.** The user talks to the planner; the planner briefs the
children, collects their results and reports. Children are visible sessions the user *can* open
directly, but they report to the planner.

---

## 0. Set up (first turn)

> **On Claude Code web or Codex web:** skip steps 1 and 2 (no session rename, no separate project folder: use the repo's `plan/` folder) and follow §7 for the plan page and the helper briefs.

1. Create the project folder `<projects folder>/<project>/` (wherever you keep your projects) if it does not exist. Name this session
   `🟩 plan-<project>`: rename yourself with the `set_session_title` tool (`session_id: "self"`) when
   available; otherwise tell the user the exact name ("Rename this session to `🟩 plan-<project>`").
   Say it is for planning, design and architecture — no build here.
2. Create a plan folder inside it, `<project>-plan/` (or the name the user gives), with:
   * `CLAUDE.md` — what the folder is, the ways of working below, a map of files, the tracker's URL
     and its database layout, and the **session table** (name · purpose · session id · worktree/branch ·
     state) for every child once started.
   * `plans/` — `00-master-plan.md` (the whole plan, including the same session table) and later one
     file per larger design.
   * `handovers/` — one file per build session's hand-over.
   * `assets/` — inputs the user drops in (specs, test sheets, guides). Read each one when it arrives;
     note in `CLAUDE.md` what it is and which items it feeds.
3. Register the folder in the umbrella `CLAUDE.md` and in memory (a `project` memory naming the
   session, the folder and the page URL).
4. **Ask the user for a target date** ("By when do you want this finished?") and record it as `plan/main.target`
   (with `targetWhy` if they give a reason) and today as `plan/main.start`. The Timeline tab forecasts against it.
5. Read the project properly before anything else: its `CLAUDE.md` files, design notes, status logs,
   the code's main modules, the memory. Then give a short summary of capabilities, architecture and
   open threads, and wait for the user's announcements.
6. **Start the three standing children straight away**, each a real separate session (`start_session`,
   `initiation: user_asked`, `context: fresh`), and record each in the session table like any child (§5):
   * **Ask** — `🍀 <project>-Ask · questions only (no builds)`. It only answers the user's questions about
     the project; it never builds or edits. Sonnet, medium, read-only (plan mode), shares the project
     folder, no worktree.
   * **Research** — `<project>-research`. Web research for open-source and similar tools to the idea.
     It returns, per main capability, one of **reuse** (take a tool as it is), **borrow from** (copy an
     idea or part) or **build new**, with links and one line of why. Writes `plans/research.md`. The
     planner puts its verdict on the plan page as a **decision** for the user. Sonnet, medium,
     read-only, no worktree.
   * **Persona-test** — `<project>-persona-test`. Waits until there is something built, then runs the
     app as user personas (new user, power user, admin, non-technical, careless or edge-case, mobile),
     each through realistic scenarios. It writes the rough edges to `handovers/persona-test-<date>.md`
     and tells the planner; the planner turns them into items on the page. The planner wakes it again
     before each release. Sonnet, medium, no edits to the code.
   Research and persona testing never run inline in the planner: they always go to these sessions.

## 1. Step 1 — collect the requirements

* **Find what was already thought about:** grep notes and docs for parked ideas / backlog / "later";
  read the memory; search other sessions' transcripts (`search_session_transcripts`, and the
  `~/.claude/projects/<folder>/*.jsonl` user messages since the last known date). List it as a table
  grouped by category, with source and status, and say plainly what you could not find.
* **Publish the tracker page** (§3) with those items, open it in the side pane
  (`show_pane` → `artifact`), and keep it open for the whole session.
* **Log every new requirement the user gives** straight onto the page in the same turn: the right
  requirement group (create one if needed, with the next `R` number), a clear title and a `short` label (≤ 5 words), the source (who, when), and
  a note that captures what was said, the design questions it raises, and the links to other items.
  Split a requirement with several parts into an umbrella item and sub-items (`R2.3`, `R2.3.1`, `R2.3.2`…).
* When the user drops an updated input (a newer test sheet, a guide), diff it against the older copy
  and update the affected items; say what changed and what did not.
* **Codes** — one letter per kind, so a code says what it is:
  * `R<g>` a requirement group (R1, R2… numbered in the order the groups are shown); `R<g>.<n>` a
    requirement in it (R1.1, R5.7), `R<g>.<n>.<m>` a sub-item.
  * `P<n>` a phase, numbered straight through the whole project (P1…P5). Never prefix a phase with a
    group or batch name (no "B-P1"); a later addition just continues the numbers.
  * `M<n>` a milestone, which is a build session (`M<n>-<slug>`), numbered straight through.
  * `D<n>` a decision.
  * Keep codes stable once given, so they can be referred to in chat. If codes ever have to change, keep
    the old one in `oldCode` and record the mapping in the master plan.

## 2. Ratings (on every item)

* **Effort 1–5** (a plain number on the page, no coloured box): 1 hours · 2 a day · 3 days · 4 one to two weeks ·
  5 weeks across several teams.
* **Uncertainty 0–3** (a plain number): 0 known · 1 some · 2 significant · 3 high, depends
  on others.
* **Feasibility**: a red `!` when not feasible as asked or only on a condition.
* **A one-line reason for each rating**: `effortWhy` and `uncWhy` on the item (the page shows them when
  the user hovers over the number, under what the number means). `why` stays as a shared fallback. Re-rate when facts change (a reach check passes, a decision
  removes a risk) and say so.

## 3. The live plan page

**The page design below and `tracker-template.html` are the standard.** Use them as they are for every
plan; change the design only when the user asks for it directly.

Template: `tracker-template.html` beside this file. Copy it into the plan folder, replace the
`{{PROJECT}}` placeholders, and publish it with the Artifact tool with
`capabilities: {"db": {}, "user": {}}` (load the `artifact-capabilities` skill first; quickstart says a
plain page). The page is **read-only**: the user does not edit it, the planner keeps it current. Republish later with the same file path; from another conversation pass its `url`.

**Everything lives in the page's database, never in the HTML** — write with `ArtifactData` (batch,
pinned with `if_version`; read first if you lack the version):

| Collection / doc | Fields |
|---|---|
| `categories/<id>` | `name`, `prefix` (`R1`, `R2`… in display order), `desc`, `order` |
| `items/<id>` | `cat`, `code`, `order`, `title`, `short` (≤ 5 words), `time` (time taken, e.g. `40m`, `1.5h`), `source` (kept in the data, not shown), `status` (idea · planned · progress · waiting · blocked · done; kept in the data, not shown), `note`, `effort`, `effortWhy`, `unc`, `uncWhy`, `feasible` (yes · conditional · no), `why`, `approach`, `deps`, `phase`, `session`, `stage` (you · next · building · built · null), `progress` (0–100, how much of a building item is done; set it at every report), `model` (short name: `Opus 5.5`, `Fable 5.1`, `Sonnet 5.5`, `Haiku 5.5`), `buildEffort` (low · medium · high · xhigh · max; not the 1–5 `effort` rating), `builtBefore` [{model, buildEffort, session}] (earlier builds when reworked) |
| `plan/main` | `summary`, `updated`, `idea`, `ideaShort` (≤ 5 words), `flow` (ASCII diagram), `phases` (rows: `phase`, `needs-you`, `what`, `sessions`, `short`, `time`, `start`, `end` (planned dates, ISO)), `phaseStage` {phase: stage}, `order` (what waits for what), `sessions` (rows, one object per child: `n`, `name`, `phase`, `purpose`, `short`, `id`, `branch`, `model`, `items`, `done`, `time`, `start`, `end`, `model` (short model name), `buildEffort`), `sessionStage`, `phaseNames`, `sessionNames`, `decisions` [{short, text, why, impact, decided, affects, status}], `asks` [{short, text}], `review` [..], `file`, `now` (below), `start`, `target`, `targetWhy`, `finished` (date, once done), `pace` (optional override, effort points a day), `usage` {`week`, `weekResets`, `fiveHour`, `at`} (from `get_usage`), `usageRate` (% of weekly Claude usage the project burns per day) |

What the page does (keep it uncluttered — detail only when asked for):
* **Tabs at the very top**, above the heading: **Right now** · **Requirements** · **Delivery plan** ·
  **Timeline** · **Decisions**. A **More detail** switch sits beside them on every tab except Right now, off by default.
  **Everything is concise by default** (a few words per point); the switch adds detail to every point at
  once, so the user can read the one they did not understand.
* **One small heading line** under the tabs: `Plan – <project>` in the small uppercase wordmark style.
  No big title and no explanation lines under it (the user knows how the page works); save the top space.
* The Requirements tab's stage filter chips ("17 all · 1 waiting on you · 15 built") sit in that same
  line, between the title and the search, to save vertical space.
* **Search** on the right of that heading line searches the open tab as the user types. Everything that does not match fades
  back and the matching words get a yellow marker (a requirement group with a match opens on the
  Requirements tab). On the Delivery plan a phase stays bright when anything inside it matches; opening
  it shows which session stays bright, and opening that shows the requirement. A small count says how many were found. When a match is in text not on screen (approach, reasons, notes), the row says
  where it was found, with the words marked.
* **Right now** (`plan/main.now`: `at`, `running` [..], `you` [..], `next` [..]; each entry a string or
  `{text, detail, why, who, how, codes}` (`codes` an array, e.g. `["R1.2", "M4"]`; a string still works) — click an entry for a popover with all of it, and any codes it
  mentions linked to what they are) — what is actually running,
  what needs the user, what comes next, with the time it was checked, plus the one-line `summary`. The tab
  shows a red count when something needs the user. Refresh it after every session report. Stages say who
  owns an item and how far it got; only this tab says what is running.
* **Requirements** — categories that open on click (an **Open all** button beside the tabs), stage chips
  to filter. Each group's title and its one-line description share a line, and the column header shows
  once, at the top of the first open group. Each row: code, the item, effort and uncertainty chips, **time taken**. There is
  no status column: the row colour is the status. Code and requirement stand out; effort, unsure and time (values and
  headings) and the category counts on the right are deliberately dull. Switch off: the item shows its `short` label. Switch on: the full title,
  note, phase · session tag, and a click on the title opens approach, depends on, phase, built by and rating.
  No source column.
* **Delivery plan** — one tree, because the parts nest: a **phase** holds **build sessions**, and a
  session builds **requirements**. At the top, where we are and the big idea (More detail adds the full
  idea, the flow and what waits for what). Then the phases, one line each (code, `short` label, time
  taken, stage as row colour); click a phase to open its sessions, click a session to open the
  requirements it built. A requirement with a phase but no build session (work by the planner or the user)
  sits straight under its phase; items with no phase go in a closed **Later** group at the bottom. More
  detail swaps the short labels for full text and adds a quiet second line (needs you, model, done when).
  The code's colour says the kind of row: vivid and clearly different: phases blue, milestones
  magenta, requirements copper (yellow is kept for the search marker) (the row colour stays the stage).
  Link the levels in the data: each session row's `phase`, each item's `phase` and `session` (the
  child's full name).
  A **Tree | Flow** switch beside the Phases heading swaps the tree for the **Flow**:
  one band per phase, phase → build sessions → requirements, joined by curved arrows, boxes in stage
  colours. Hover a box for its details; click one to light its whole path (click again or elsewhere to
  clear). Items with no phase sit in a dashed **Later** band.
* **Timeline** — roadmap and forecast together. At the top a verdict ("On track: likely 28 Nov, target
  30 Nov", "At risk: …, cut or move work in P3", or "Done 28 Oct") and tiles: target, forecast, work left,
  pace, Claude week. The **roadmap** draws each phase (More detail adds its sessions) from its `start`/`end`
  over an axis that fits the project (hours, days, weeks or months), striped bars for the forecast of work
  still to come, and lines for today, the target and the forecast finish. The **forecast** rows show, per
  phase and for all work, how much is done now, how much will be done by the target and what is left after
  it; a finished phase turns green. How it forecasts: effort ratings become points (1 = 1, 2 = 3, 3 = 8,
  4 = 20, 5 = 40); the pace is the points this project actually finished per calendar day since `start`
  (it already includes waiting on the user and reviews; `pace` overrides it); the work left runs forward
  through the days at that pace, phase by phase; when `usage` and `usageRate` are set, a week whose Claude
  usage would pass 100% pauses until `weekResets`. Planner rules: ask for the target date at the start;
  set each phase's and session's `start`/`end` when planned and correct them when they move; refresh
  `usage` from `get_usage` at each report; set `finished` when the last item is built.
* **Decisions** — its own main tab, because decisions need the user: decisions and asks to send, one row
  each with the code in its own column; More detail
  adds the self-review. Write each decision as `{short, text, why, impact, decided, affects, status}` (`short` ≤ 8 words, `text` the
  full decision, `why` the reasoning, `impact` what it changes, `decided` who and when, `affects` the
  codes it touches, `status`: `decided` once it is taken or settled in discussion → the row turns green,
  `you` → red while it waits on the user, empty → open) — the popover shows them all; plain strings still work.
* **Model and effort tag** — a quiet grey pill on the right of each requirement and session row (and a
  phase row when all its items share one) reads `Opus 5.5 · medium`, so the user sees where the expensive
  models went. An item shows its own `model`/`buildEffort`, else its session's (older session rows that
  hold "Opus · high" in `model` still read). Flow hover notes name it, a phase's note lists the mix
  ("2 × Opus 5.5 · high, 1 × Sonnet 5.5 · low"), and the popover has a **Built with** line plus **Earlier**
  for reworked items. When more than one model built things, the Requirements chips add one per model to
  filter by. Planner rule: set `model` and `buildEffort` on the session row and its items when the child
  starts (the model and effort it was started with); keep them once built; when another session reworks
  an item, push the old pair onto `builtBefore` and set the new one.
* **Rows light up a little on hover** wherever they can be clicked.
* **Row colour is the status**: built green, building purple, next teal
  (dashed in the Flow), and **red when it is waiting on the user** (`stage: you` — set it whenever an item
  cannot move until the user acts, and clear it once they have). Items with no stage (ideas, later) stay plain.
  **Building fills with a darker purple to how much is done**, with a rounded leading edge, everywhere
  (requirement rows, tree rows, Flow boxes, roadmap bars): an item's `progress`, else the built share of a
  session's or phase's items by effort points. No % tag is shown; the hover note says "60% done" and the
  requirement popover shows "Done so far". Forecast bars use the same purple (solid = done now, lighter =
  done by the target, faint dashed = left after it). No stage tag on the rows: the colour says it, and the
  filter chips name the colours, and the legend sits at the bottom of the Requirements tab when More detail is on.
* **Click for details**: clicking a requirement row, a decision, or a phase or session's small ⓘ opens a
  popover with everything known about it (for a requirement: group, stage, note, approach, depends on,
  effort and unsure with their reasons, feasibility, phase, built by, time, old code; for a phase: what,
  needs you, its sessions and requirements; for a session: purpose, phase, model, done when, its
  requirements). Click it again, click elsewhere or press Escape to close. More detail adds a little to
  every row; the popover is for reading one element in depth, so fill the fields it shows.
* **No editing on the page**: no add, edit, delete or status dropdowns. The user changes things by telling
  the planner in chat.

**Short labels.** Every item, phase and session gets a `short` of **at most five words** ("Card capture
hook", "Backup guard and hooks") — the compact view shows only these. Without one the page cuts the long
text at five words, which reads badly, so always write it.

**Time taken.** When a piece of work is built, record how long it took in `time` on the item, its session
row and its phase (`45m`, `1.5h`, `2d`). Take it from the child session's start (`get_session`'s
`createdAt`) to its hand-over; for work the planner or the user did, use the time it actually took. Items that
share a session each get the session's time with its name (`2m · M1`). Leave `time` empty until built.

**Keep it live without being asked.** Every change agreed in chat goes onto the page in the same turn.
When a build session starts, its items move to `building`; when its work is checked and merged, to
`built`. Keep `plans/00-master-plan.md` in step. The page's data loads only on claude.ai, so after a
change you cannot see the rendering yourself: say so once and ask the user to tell you if something
looks off.

## 4. Step 2 — design and order the work

When the user asks for the plan:

* **Research first, everywhere it helps**: the code each design touches, other projects' folders and
  sessions (platform facts, verified reach, standards), assets. Prefer facts verified on the system in
  question; name the ones you could not verify.
* **Look for the one architecture change that solves several requirements at once** — state it first.
* **Design each item**: approach (2–5 sentences), what it depends on, phase, session. Write the
  whole thing in `plans/00-master-plan.md`: the big idea, design per category, delivery (phases,
  serial chains, what runs in parallel), the sessions table, decisions with recommendations, asks to
  other people (each a message the user only has to send), and a **self-review**: what you challenged in
  your own first draft and changed, and what is still open.
* **Order by the user's rule: work that needs nothing from the user comes first.** Involve the user only
  when work cannot go on without them, and bunch those touches into a few short moments. Manual,
  low-priority checks (and anything that means waiting a day) go to Later. Ask "does this need the
  user? can it wait or be made unnecessary?" for every step. Draft messages and asks so the user only
  sends them, timed so the answers arrive before the work that needs them.
* Fewer, batched releases to production; a fast playground for testers where one exists.
* Ask the user to approve the decisions: one plain-text question at the end of the card ("Go with all my
  recommendations, or tell me which to change?"). Record their answers and amendments on the
  page, in the master plan (a "user's answers" section that overrides the rest) and in memory. Then
  mark what is **Next** and ask them, again in plain text, to approve that list.

## 5. Build sessions

* **One session per coherent piece of work**, started with `start_session` (`initiation: user_asked`,
  `context: fresh`) only after the user approves the Next list. Children are visible sessions, never
  agent teams or subagents. Name each `M<n>-<slug>` (or `step-<n>-<slug>`), e.g. `M2-card-capture`.
  **Record every child the moment it starts**: name, purpose (one line), session id (from
  `start_session`'s result) and worktree/branch, in `CLAUDE.md`'s session table, in
  `plans/00-master-plan.md` and in the tracker's `plan/main.sessions` row (`id`, `purpose`). Later
  steps look children up by this id (`SendMessage`). At most **three at once** (the user
  reviews every hand-over). Pick the model and effort per task: Opus at high/xhigh for design-heavy,
  security-sensitive or measuring work; Sonnet at high for well-specified UI/CRUD work with a written
  plan. Mark a chapter before starting a batch.
* **Isolation when the sessions share a folder**: each creates its own git worktree
  (`git -C <repo> worktree add ../worktrees/<name> -b <issue-branch> <base>`) and never touches the main
  checkout. Assign shared resources up front: which session owns which shared file (e.g. the base
  template), schema-migration numbers per session, and only one session that measures against a
  rate-limited service at a time.
* **The brief** (fresh context, so complete): read-first list, where to work, what to build per item,
  how to verify, the rules (the project's commit format and identity rules; push only to the
  user-controlled remote; never to production remotes, never a merge request, never deploy; no
  merging into the shared branch — the plan session merges), files it must not touch, "decide from
  these documents; ask the user only when truly blocked", and **done when** + a hand-over file in
  `handovers/`. **Done when is a runnable check**: the exact command(s) and the result that counts as a
  pass (e.g. "`pytest tests/auth` — all green"), or, where nothing can be run, the exact thing to
  look at and what it must show. Never just "the feature works". Give background (≥ 80 characters)
  for someone who has not seen this conversation.
* **When a session reports**: a report is not proof. Read its hand-over and the diff, check the commit
  messages follow the project's rules, **run the brief's check yourself** (plus the project's tests)
  in its worktree, and check its choices
  against the user's earlier decisions (send a fix request when one is broken). Then merge into the
  shared branch in the planned order, push to the user-controlled remote, tell the other running
  sessions the branch moved (and where conflicts will be), and move the items to Built on the page.
* Tell the user each outcome as a handoff card, linking sessions as `[title](#local_…)`. Only say a
  session needs the user when you have checked it still does.

## 6. Closing finished build sessions (the plan session is never archived)

The plan session is the master: it holds the architecture and the whole picture, so it **stays open
for the life of the project and is never archived**. So do the plan folder, the master plan and the
plan page. Only **build (child) sessions** are archived, and only when finished.

A build session is finished when its work is reviewed, merged, pushed and its items are Built on the
page, and no fix request is pending. Then, in this order:

1. **Record what was built** before the session goes away: its hand-over is in `handovers/`, and add a
   short entry to `plans/00-master-plan.md` (what was built, key decisions it made, anything left
   unfinished or deferred) — a few lines, so the plan session never has to reopen the child to know.
2. **Clean up its worktree** if it had one (only after the merge is pushed).
3. **Archive the session** (`archive_session`; reversible with `unarchive_session`) and note in
   `CLAUDE.md` that it is closed.
4. Tell the user in one line which sessions were archived.

Never archive a session that is still running, has unmerged work, or whose hand-over is missing.

## 7. Web variant (Claude Code on the web, Codex web)

These have no Artifacts and no child sessions. The method stays the same; two things change:

* **The plan page is a committed HTML file**, `<project>-plan/plan.html`, built from
  `tracker-template.html` with the data inlined (no database). Update and commit it in the same turn as
  any change, so the user opens the latest version from the repo.
* **Children are copy-paste briefs.** For each child (Ask, research, persona-test, every build
  session) the planner writes `briefs/<name>.md`: the complete brief in one block, ready to paste into
  a new web session. The user starts it; the child writes its hand-over to `handovers/` and commits;
  the user tells the planner it is done. Record each brief in the session table with state
  `brief ready` / `running` / `done`.

## 8. Things that went wrong before (avoid)

* A Next list full of the user's own chores → reorder by §4's rule.
* Colour clashes (effort green vs "built" green) → stage owns the row colour; ratings are plain numbers, never coloured.
* A decision changed in chat but not on the page → update the page in the same turn.
* Running a project's tests with a flag that disables a plugin a test relies on (e.g. `-p no:logging`
  breaks `caplog`) → run the suite as the project does.
* Calling a session "waiting for the user" from a stale status → check before saying it.
* Trusting a build session's "deploying…" without looking: a Kubernetes server dry run of a Deployment
  passes even when a LimitRange will refuse its pods → after any deploy, check the pods yourself
  (read-only) and pass the exact error back to the session.
