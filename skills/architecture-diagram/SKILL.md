---
name: architecture-diagram
description: Build an architecture page in the AI Standards style (as used on the sample proposal): hand-written inline SVG with zones, coloured role boxes, labelled arrows, pills, hover/pin notes, a "Play a request" animation, live numbers and light/dark themes, a fixed Acme palette and platform reference (Hub, Lab, Legacy, Kubernetes, SSO); plus how to word it, review it, and copy it into Confluence. Use when a session is asked to draw or update an architecture, a system flow, a "how it works" or "big picture" diagram for an AI Standards app or a proposal.
---

# Architecture diagram, the AI Standards way

Files next to this one:
- `template.html`: a working starter page that already uses the fixed palette (Hub, Lab, Acme Kubernetes cluster, SSO, app, inference, Trino, data). Copy it, then replace the boxes.
- `platform.md`: **what Hub, Lab, Legacy, Launchpad, Sandbox tier, Acme-Sandbox, the Acme Kubernetes cluster, SSO, Trino, Warehouse, Iceberg, PostgreSQL and the inference service are**, their status, the teams that own them, and the **fixed colour and class for each**. Read it before drawing anything Acme.

**Take what you need.** A small tool may use only the palette and the tooltip; a proposal may use everything. The one rule that is not optional: if you draw an element that has a fixed colour in `platform.md`, use that colour and class, so every Acme tool looks the same.

## 1. Decide what the picture must say (before drawing)
- One question per diagram: "what runs where and who owns it" (overview) or "what happens to one request" (inside view). Two questions = two diagrams, linked by click-through.
- List the boxes, the zones they sit in, and the arrows with a verb each ("signs in", "asks", "SQL", "rows"). If an arrow has no verb, it is probably not needed.
- Ask the requester only about things that face other people or cannot be undone (names of teams, what is committed vs future). Everything else: decide and say so.

## 2. Layout
- **Zones** = where things run or who owns them: data centre (dashed accent), cluster or namespace (thin line), "data sources", "outside the cluster". Caps label top-left (`.zt` for sites, `.zs` for inner zones).
- Read order left to right: people → sign-in → app → services → data. Shared or external services sit outside the app's zone.
- Generous spacing ("double spacing"): at least 40 px between boxes, arrows never cross a box. Fixed `viewBox`, `width:100%`.
- Future or optional parts: dashed edge `.later`, faded node `.muted`, label "later" or "future state, not committed".
- Mobile: wide diagrams scroll sideways inside their card (`min-width` on the SVG under 700 px); never shrink text below 11 px.

## 2b. Page sizing, padding and the hidden menu (decided on the Sample page, 26 Oct)
- **Diagram pages are "wide" pages.** Opening one adds `body.wide`; leaving removes it. Any big diagram, scenario or inference page goes in the wide list (`['how','sample',...].includes(tab)`).
- **Menu hides on wide pages.** The sidebar slides out (`transform:translateX(-100%)`, fixed under the top bar), and the grid becomes one column, so the diagram gets the full width.
  - Bring it back with a **small ribbon** on the left edge just under the top bar (`.menu-ribbon`, double-chevron icon, faint until hover, hint "Show the menu (Esc hides it)"); the menu slides back **over** the page and closes with **Esc**, a click outside, or after choosing a page. No button in the top bar. The hidden menu is `inert`. Where the app has the pin (DESIGN.md §6e.3), a pinned menu stays docked.
  - When open, it floats over the page (`body.wide.menu-open aside{transform:none;box-shadow:...}`) and the ribbon hides.
- **Side padding:** normal pages: `main{max-width:1480px;margin:0 auto;padding:18px 28px 60px}`. Wide pages: `max-width:none; padding:4px 64px 40px` (64 px either side, so boxes never touch the edge or the ribbon). Phone: 16 px.
- **Fit the screen height:** the diagram never needs a vertical scroll to see it whole: `#arch{max-height:calc(100vh - 170px)}` (inner views `calc(100vh - 150px)`), width 100%, height auto. Smaller diagrams: `max-width:1250px`, centred.
- **Controls sit inside the diagram card**, top left (selectors, Play, Failover), with the legend or key pushed right (`margin-left:auto`); the SVG starts below them (about 90 px top margin). No controls floating outside the card.
- **Spacing inside the drawing:** "double spacing": at least 40 px between boxes, 60 to 80 px between zones; arrows are static paths that never cross a box; labels sit beside the line, never on it.
- **Tooltip size:** about 340 px wide; a pinned note can widen to 600 px when it holds a nested picture (`.wide`).
- Build it as two small blocks: `body.wide` (layout) and `.menu-ribbon` (the edge tab), plus one line in the tab switcher that adds or removes `wide`.

## 3. Style
- **Dark mode background is pure black:** `--bg:#000000` and `--card:#000000` (page, diagram card and tooltip), `--soft:#121212` for tints; separation comes from `--line` borders and the role colours. Light mode unchanged.
- **Theme tokens** on `:root` (`--bg --card --ink --muted --line --accent --soft --hi`), dark under `prefers-color-scheme` for `:root:not([data-theme])` and again for `:root[data-theme="dark"]`; toggle saves `app-theme` in localStorage; one-line pre-paint script in `<head>`.
- **Fixed palette** (full table in `platform.md`, CSS ready in `template.html`):
  - Zones: Hub `.z-hub` (accent, dashed), Lab `.z-lab` (light accent tint), Legacy `.z-legacy` (grey, faded), Acme Kubernetes cluster `.z-k8s` (amber, dashed), Launchpad `.z-launchpad`, Sandbox tier `.z-sandbox-tier`, Acme sandbox `.z-sandbox`, corporate `.z-corp`.
  - Roles: people `.r-user` purple `#7b5cd6`, sign-in/SSO `.r-sso` green `#2f8a5b`, app `.r-app` blue `#3d6fd6`, inference `.r-ai` amber `#c7811a`, Trino `.r-query` and data `.r-data` teal `#2b8a8a`, PostgreSQL `.r-store` `#6b5b95`, other systems `.r-ext` grey, failure `.r-fail` red `#c0453a`.
  - New colours only for things the table does not cover; then add them to `platform.md` so the next tool uses them too. Add a legend if more than four colours show.
- Text: titles 15 px bold, subtitles 12.5 px muted, zone labels caps with letter spacing. Only `var(--…)`, currentColor or the role colours; never a fixed text colour.
- **Pills** (`rect.pill` + `text.pl`, monospace) for short facts: "2 calls", "read only", "≈ 300 a day".
- Small line icons (stroke currentColor) are fine; no emoji, no images.
- AI family pages: use the shell from the AI Standards (top bar, logo, nav items with icon/title/description) when the diagram sits inside an app page.

## 4. Behaviour
- **Hover note, click to pin**: one tooltip div per diagram; `TIPS[data-id]` = title + a few plain lines. Pinned note can carry a button that opens the deeper view (click-through, e.g. "Look inside Sample").
- **Play**: a step list `[edgeId, direction, caption, nodeToLight]`; a dot moves along each path (`getPointAtLength`), the node glows (`.lit`), a caption line narrates in plain words. A second list can play a failure (dim the down nodes first). A run counter lets Stop and restart cleanly.
- **Live numbers**: boxes show figures from the page's model (`textContent` set from one JS object), so the diagram never disagrees with the tables.
- **Selectors** (phase, scenario) toggle classes on nodes and edges; do not redraw.

## 5. Words
- Use the platform facts in `platform.md` (what runs where, what is future, what is out). Check its date; confirm anything older than a month with the platform team or the requester.
- Plain English, British spelling, no em dashes, short labels (one to three words), sentences go in the caption or the note.
- Exec or cross-team pages: no money values, no public-AI product names, no hostnames, IPs, cluster or environment names that must not leave the work Mac.
- Follow the audience's own style notes where they have given any.
- Name teams and platforms exactly as the team uses them (e.g. "Acme Kubernetes cluster"). Name roles and teams, not individuals.

## 6. Check before showing
- Open it in the browser pane: light and dark, phone width, hover every box, pin one, run Play to the end, no console errors.
- Every arrow has a verb, no arrow crosses a box, no text overlaps.
- Archive the previous page version before a big redraw if the page keeps versions.
- Show the requester a screenshot or the live preview; never ask them to check it themselves.

## 7. Sharing
- Live: publish as an Artifact or deploy the page (Sandbox tier needs the app owner's go; a static page in a ConfigMap behind the sign-in gateway).
- **Confluence**: the interactive SVG does not paste. Give a code block in Confluence storage format that matches the team's working pages: everything inside `<ac:layout>` → `<ac:layout-section ac:type="single">` → `<ac:layout-cell>`, headings `<h3>`, tables `<table class="wrapped"><tbody>…`, bullets as `•` lines joined by `<br/>` inside one `<p>`, no macros, no colours. Draw the flow as a table with `→` columns. Print the code in the chat as a code block; do not just send a file.

## 8. Lessons from the Sample build
- Hand-placed coordinates make redraws costly: keep box positions in one list near the top, or keep each diagram small.
- Keep each diagram's CSS scoped by its SVG id (`#arch .node`), so several diagrams live on one page.
- Agree colours and zone names first; they are the hardest to change later.
- `platform.md` names internal sites: it stays on the work Mac. Never paste it into a hosted AI tool or a public repo.
