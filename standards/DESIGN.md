# Shared Design System — "Family" Look & Feel

> **Portability: fully portable.** Nothing here depends on any company infrastructure —
> hand this file to anyone building any web app and it works as-is.
>
> **This is the canonical copy** (AI Standards repo). Snapshots may exist in
> individual app repos; when they disagree, this file wins.
> Sample is the reference implementation throughout.

A portable spec for the look and feel of the app family, so **any application can adopt
the exact same theme and read as one product family.** Everything here is
framework-agnostic (plain CSS custom properties + a tiny theme script); the React/JS
snippets are reference implementations you can translate to any stack.

Copy the token blocks and component patterns verbatim, keep the names, and your app will
match pixel-for-pixel. Nothing here depends on any particular backend or data.

---

## 1. Design principles

- **Flat, minimal, corporate.** Solid fills, hairline borders, soft shadows. No
  gradients in the UI (the logo is flat too).
- **One accent color per app**, used sparingly for anything interactive or "brand";
  everything else is a cool-biased neutral. Sample uses teal; **your app may choose
  its own accent** (see §2a) — but exactly one, and the neutrals and semantic colors
  (amber/red/green, reserved for meaning, never decoration) stay identical across the
  family. Two registers exist — **muted** (§2, the default) and **vivid** (§2b); an app
  picks one whole.
- **Token-driven theming.** Every color is a CSS variable, so one attribute flip
  re-themes the whole app — light and dark are equally first-class.
- **System fonts**, a tight type scale, and uppercase letter-spaced labels for a clean,
  professional voice.

---

## 2. Color tokens (the core of the system)

Drop these two blocks into your global stylesheet unchanged. Style **everything** through
`var(--token)` — never hardcode a hex in a component — so the theme flip works everywhere.

```css
:root {
  /* surfaces & structure (cool-biased neutrals, not pure grey) */
  --bg: #eef1f5;            /* app background behind cards */
  --surface: #ffffff;      /* cards, top bar, sidebar, inputs */
  --surface-2: #f6f8fa;    /* subtle panels, secondary buttons, code */
  --surface-3: #eceff3;    /* hover fills */
  --border: #dcdfe4;
  --border-strong: #c6cad1;
  --text: #1f2733;
  --text-muted: #5c6672;
  --text-faint: #8a92a0;

  /* teal accent family (brand + interactive) */
  --accent: #2b6070;       /* == the logo teal */
  --logo-fill: #2b6070;    /* the logo colour: == light --accent; defined once in :root, NO dark override (§5) */
  --accent-weak: #e6f0f2;  /* selected/active fills */
  --accent-border: #a9cdd6;
  --accent-text: #234e5c;  /* accent-colored text on light bg */

  /* primary button */
  --btn-bg: #2b6070;
  --btn-bg-hover: #234f5c;
  --btn-text: #ffffff;

  /* semantic (meaning only — keep across themes) */
  --info-bg: #eef5f6;   --info-border: #cfe2e6;   --info-text: #2f5865;
  --warn-bg: #fff8ee;   --warn-border: #e8d5a8;   --warn-text: #8a6d1f;
  --unavail-bg: #fff7e6; --unavail-border: #ffd591; --unavail-text: #874d00;
  --danger-bg: #fff5f5; --danger-border: #e0a0a0; --danger-text: #a33333;
  --success-bg: #eef7f1; --success-border: #b9dcc8; --success-text: #1f7a4d;

  /* elevation & shape */
  --shadow: 0 1px 3px rgba(16, 24, 40, 0.06), 0 1px 2px rgba(16, 24, 40, 0.04);
  --shadow-lg: 0 8px 24px rgba(16, 24, 40, 0.12);
  --radius: 12px;          /* cards */
  --radius-sm: 8px;        /* inputs, buttons, banners */

  /* shell dimensions */
  --sidebar-w: 240px;
  --topbar-h: 60px;
}

:root[data-theme="dark"] {
  --bg: #0f141b;
  --surface: #161d27;
  --surface-2: #1b2430;
  --surface-3: #232e3c;
  --border: #2a3240;
  --border-strong: #3a4453;
  --text: #e6edf3;
  --text-muted: #9aa4b2;
  --text-faint: #6e7885;
  --accent: #5aa9bd;       /* lifted teal for contrast on dark */
  --accent-weak: #14313a;
  --accent-border: #2c5866;
  --accent-text: #8fcdda;

  --btn-bg: #2f7488;
  --btn-bg-hover: #388197;
  --btn-text: #ffffff;

  --info-bg: #13272d;   --info-border: #244a55;   --info-text: #a9d3dd;
  --warn-bg: #262112;   --warn-border: #574722;   --warn-text: #e6c877;
  --unavail-bg: #2a2310; --unavail-border: #5c4c20; --unavail-text: #f0c674;
  --danger-bg: #2a1717; --danger-border: #6a3535; --danger-text: #f0a0a0;
  --success-bg: #122a1f; --success-border: #245a3c; --success-text: #5ec88f;

  --shadow: 0 1px 3px rgba(0, 0, 0, 0.4);
  --shadow-lg: 0 8px 24px rgba(0, 0, 0, 0.5);
}
```

**Rules that keep the family consistent**
- Layout tokens (`--radius*`, `--sidebar-w`, `--topbar-h`) are theme-independent — define
  them once in `:root` only.
- Dark must redefine **every color token** it changes; anything not redefined inherits the
  light value (correct only for the layout tokens above).
- `--accent` is the *only* brand hue in an app. Don't introduce a second accent —
  that's what would break the "family" feel.

### 2a. Choosing your own accent color

The teal values above are Sample'. A new app may keep them or pick its own hue —
what makes the family is the **token structure, neutrals, semantics, and how sparingly
the accent is used**, not the hue itself. If you swap it, re-derive the whole accent
group in **both** themes and touch nothing else:

| Token | Light theme | Dark theme |
|---|---|---|
| `--accent` | your hue, dark enough for 4.5:1 contrast on white | the same hue, lifted ~2 steps lighter for contrast on `#161d27` |
| `--accent-weak` | very pale tint of the hue (selected/active fills) | very dark tint |
| `--accent-border` | mid tint | mid shade |
| `--accent-text` | slightly darker than `--accent` (readable text) | slightly lighter than dark `--accent` |
| `--btn-bg` / `--btn-bg-hover` | == `--accent` / ~10% darker | a mid version / ~8% lighter |

**The hue is free; the register is not.** In the default **muted register**, accents
are **muted, desaturated, mid-dark** — the tonal register of the reference teal
`#2b6070`. (Want more presence? Adopt the whole **vivid register** in §2b instead —
don't brighten a single muted accent.) No neon,
fluorescent, or highly saturated brights: they fail the 4.5:1 contrast test above,
and they shout over the quiet neutrals the family is built on. The two-part test for
any candidate: (1) it passes 4.5:1 on white, and (2) it would look at home on a
corporate dashboard. **Prefer the curated set below**: every hue is harmonized with
the family teal — its own analogous cool family plus its warm complements — and all
share one saturation/lightness register, so any mix of apps sits well side by side
on a portal. Two apps sharing a hue is fine; the glyph and wordmark differentiate.

| Hue | Light `--accent` | Dark `--accent` (≈) |
|---|---|---|
| Teal (the reference — Sample) | `#2b6070` | `#5aa9bd` |
| Sea green | `#35685c` | `#62b3a1` |
| Petrol blue | `#2f5e7e` | `#5fa3c9` |
| Denim blue | `#3f6c9c` | `#82aede` |
| Slate indigo | `#3b5a86` | `#7397cf` |
| Navy | `#2c3e64` | `#8098d1` |
| Lavender (muted violet) | `#5e5a8c` | `#9f9bd1` |
| Bright lavender (more presence) | `#6656b8` | `#a99cf0` |
| Steel blue-grey | `#4a5a6e` | `#8aa0b8` |
| Rust (warm complement) | `#8a5636` | `#cf9468` |
| Olive (warm complement) | `#6e6a2e` | `#b5b069` |
| Mocha (warm complement) | `#755546` | `#bb9a8a` |
| Copper brown (warm complement) | `#7d5a3c` | `#c3a07e` |

**An accent may never impersonate a semantic color.** The semantic group (success
green, warn amber, danger red) is reserved for meaning, so no accent that reads as
one of them: no reds, no success-greens (forest green was removed for this), no
warn-ambers (ochre likewise). Test a candidate against all three semantic hues in
both themes before adopting it. Two recorded judgment calls: **sea green** stays —
it reads teal-family, not success-green (forest green was a true green and failed);
**rust** stays — alarming is hue + saturation, not warmth, and rust is a muted
brown-orange far from danger red (terracotta crossed that line and was removed).
The olive region is deliberately a single entry: one step yellow-ward impersonates
warn, one step green-ward impersonates success.

Two caveats on the quietest hues: **steel blue-grey** and **mocha** are so
desaturated they can stop reading as *interactive* — buttons can look disabled and
selected fills look like hover greys. Fine for text-heavy tools; for a button-heavy
UI, prefer a hue with more presence.

Bright lavender's dark-theme button is `#6656b8`'s own family, not the lifted
accent: `--btn-bg` `#6a5abd`, `--btn-bg-hover` `#7161c4` (the lifted `#a99cf0` is too
light for white button text).

(Dark values are starting points — fine-tune for contrast on `#161d27` per the
table above.)

Keep the hexagon logo fill (§5) equal to your **light** `--accent` so mark and UI agree.
Neutrals (`--bg`, `--surface*`, `--border*`, `--text*`) and the semantic group
(`info/warn/unavail/danger/success`) are family-wide constants within a register —
never restyle those.

**Arriving with an existing brand?** You don't throw it away — you distill it. Keep
your app's **name**, your wordmark text, and your brand's **primary hue as the
accent** (re-derived through the table above). Replace your logo with the family
hexagon carrying **your own glyph** (§5). Prior brand assets can live on in a
`branding/` folder for slides and docs — they just don't appear in the UI.

### 2b. The vivid register (second option)

Some apps need more presence than the muted register gives — it can read subdued,
especially in dark mode. The family therefore has **two registers; each app picks
exactly one, whole.** Choosing vivid swaps every color token at once — accent,
neutrals, status, and charts — so it never sits half-muted, half-vivid. **Only
colors change.** Fonts, radius, shadows, spacing, shell sizes (`--sidebar-w`,
`--topbar-h`), and the hexagon/glyph rules (§5) are the same in both registers.

Reference implementation: the sample app (`client/src/index.css` @
`6eadeeb`; the original palette is documented in its `docs/ORIGINAL_TEMPO_COLOURS.md`).
Values below are copied from that stylesheet. Tailwind names are Tailwind CSS
palette colors — define them as variables in apps that don't use Tailwind.

```css
:root {                                    /* vivid — light */
  --bg: oklch(0.975 0.008 245);
  --surface: #ffffff;
  --surface-2: oklch(0.95 0.02 245);
  --surface-3: oklch(0.95 0.012 250);
  --border: oklch(0.89 0.016 250);
  --border-strong: oklch(0.87 0.02 250);
  --text: oklch(0.2 0.025 255);
  --text-muted: oklch(0.44 0.025 255);
  --text-faint: slate-500;
  --wordmark: #07132D;

  --accent: oklch(0.49 0.2 260);           /* cobalt */
  --accent-weak: blue-50;
  --accent-border: blue-200;
  --accent-text: blue-700;
  --btn-bg: blue-700;
  --btn-bg-hover: blue-800;
  --btn-text: #ffffff;

  --info-bg: blue-50;      --info-border: blue-200;      --info-text: blue-800;
  --warn-bg: amber-50;     --warn-border: amber-200;     --warn-text: amber-800;
  --unavail-bg: amber-50;  --unavail-border: amber-300;  --unavail-text: amber-900;
  --danger-bg: red-50;     --danger-border: red-200;     --danger-text: red-700;
  --success-bg: emerald-50; --success-border: emerald-200; --success-text: emerald-700;

  --chart-2: oklch(0.56 0.19 295);         /* violet     ≈ #8054d6 */
  --chart-3: oklch(0.58 0.15 210);         /* teal       ≈ #0090ab */
  --chart-4: oklch(0.67 0.16 145);         /* green      ≈ #4aae52 */
  --chart-5: oklch(0.64 0.2 35);           /* orange-red ≈ #ec4f27 */
}

:root[data-theme="dark"] {                 /* vivid — dark */
  --bg: oklch(0.17 0.025 255);
  --surface: oklch(0.21 0.025 255);
  --surface-2: oklch(0.27 0.025 255);
  --surface-3: oklch(0.27 0.02 255);
  --border: oklch(1 0 0 / 12%);
  --border-strong: oklch(1 0 0 / 18%);
  --text: oklch(0.95 0.01 250);
  --text-muted: oklch(0.72 0.02 250);
  --text-faint: slate-400;
  --wordmark: oklch(0.95 0.01 250);

  --accent: oklch(0.7 0.15 250);           /* ≈ #4ba3f7 */
  --accent-weak: oklch(0.3 0.05 255);
  --accent-border: blue-400;
  --accent-text: oklch(0.94 0.01 250);
  --btn-bg: oklch(0.7 0.15 250);
  --btn-bg-hover: blue-300;
  --btn-text: oklch(0.16 0.03 255);        /* dark text on the light-blue button */

  --info-bg: oklch(0.3 0.05 255); --info-border: blue-400; --info-text: blue-200;
  --warn-bg: #262112;      --warn-border: #574722;       --warn-text: amber-300;
  --unavail-bg: #2a2310;   --unavail-border: #5c4c20;    --unavail-text: amber-300;
  --danger-bg: #2a1717;    --danger-border: #6a3535;     --danger-text: red-300;
  --success-bg: #13272d;   --success-border: #244a55;    --success-text: emerald-300;

  /* --chart-2..5: identical to light — see note 1 */
}
```

**Logo:** the hexagon fill is the vivid cobalt **`#155EEF`** (also `theme-color`),
single flat color, same 40px/44px sizes and own-glyph rule as §5. Define
`--logo-fill: #155EEF;` in `:root` (no dark override), as in §5.

**Charts:** series 1 is `--accent`, then `--chart-2` … `--chart-5` in order.

Three things to know when using vivid:
1. **Chart colors are not lifted for dark mode** — the same five hues in both themes.
   Readable, but heavier on the dark background than the muted register's charts.
2. **Chart series 4 (green) and 5 (orange-red) sit near the success and danger
   hues.** Don't place them right next to status pills, or a series reads as a status.
3. **Info uses the same blue as the accent**, so an info banner looks like brand
   color. Keep info banners rare and always labelled.

Within a register, everything is fixed: a vivid app may not mix in muted tokens,
re-pick its own neutrals, or change status colors — the same "constants" rule as §2a.

---

## 3. Dark mode — how the toggle works

Pure CSS re-theme: a `data-theme` attribute on `<html>` selects the token set. Three parts:

**a) Persist + apply (JS).** Store the choice and stamp the attribute. Default is **light**
(dark is opt-in).

```js
// key kept identical across all family apps on purpose — see note below
const KEY = "app-theme";
function applyTheme(theme) {            // theme = "light" | "dark"
  document.documentElement.setAttribute("data-theme", theme);
  try { localStorage.setItem(KEY, theme); } catch {}
}
function initialTheme() {
  try { const s = localStorage.getItem(KEY); if (s === "light" || s === "dark") return s; } catch {}
  return "light";
}
```

**b) No-flash pre-paint script.** Put this in `<head>` of `index.html`, **before** any CSS
or app JS, so a returning dark-mode user never flashes light:

```html
<script>
  (function () {
    try {
      var t = localStorage.getItem("app-theme");
      document.documentElement.setAttribute("data-theme", t === "dark" ? "dark" : "light");
    } catch (e) {
      document.documentElement.setAttribute("data-theme", "light");
    }
  })();
</script>
```

> **Family bonus:** if all your apps are served from the **same origin** (e.g. one host,
> different path prefixes) they **share `localStorage`**. Use the **same key
> (`app-theme`) in every app** and a user's dark-mode choice automatically carries across
> the whole family. (This app uses `app-theme` — build every new app on the same key to
> get this for free.)

**c) The switch control.** Labelled "Dark mode" + an on/off pill (accent when on):

```html
<button class="theme-toggle" role="switch" aria-checked="false" aria-label="Dark mode">
  <span class="theme-toggle-label">Dark mode</span>
  <span class="switch"><span class="switch-knob"></span></span>  <!-- add class "switch-on" when dark -->
</button>
```
```css
.theme-toggle { display:flex; align-items:center; gap:10px; padding:6px 12px;
  background:var(--surface-2); border:1px solid var(--border); border-radius:999px;
  cursor:pointer; color:var(--text-muted); font-size:13px; font-weight:600; }
.theme-toggle:hover { border-color:var(--border-strong); }
.switch { width:36px; height:20px; border-radius:999px; background:var(--border-strong);
  position:relative; flex-shrink:0; transition:background .15s ease; }
.switch-knob { position:absolute; top:2px; left:2px; width:16px; height:16px;
  border-radius:50%; background:#fff; box-shadow:0 1px 2px rgba(0,0,0,.25);
  transition:left .15s ease; }
.switch-on { background:var(--accent); }
.switch-on .switch-knob { left:18px; }
```

**Charts and any `<canvas>`/SVG must re-theme too** — see §7. The whole app going dark
except the charts is the most common miss.

---

## 4. Typography

**Font stacks** (no web-font download — fast, native, consistent):

```css
/* body / UI */
font-family: system-ui, -apple-system, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
/* code / SQL / data */
font-family: ui-monospace, "SF Mono", "Cascadia Code", Consolas, monospace;
```

**Type scale** (the whole app uses only these roles):

| Role | Size | Weight | Treatment |
|------|------|--------|-----------|
| Wordmark (brand) | 14px | 600 | UPPERCASE, `letter-spacing: 0.1em` |
| Section heading (h2) | 20px | 600 | `color: var(--text)` |
| Body | 14–16px | 400 | inputs 16px; most text 13–14px |
| Eyebrow / label | 12px | 700 | UPPERCASE, `letter-spacing: 0.03em`, `color: var(--text-muted)` |
| Caption / hint | 11–13px | 400 | `color: var(--text-muted)` or `--text-faint` |

The **uppercase letter-spaced treatment** (wordmark + eyebrow labels) is a signature of the
family — reuse it for brand text and small section labels.

---

## 5. Logo

A flat, single-teal **hexagon** container with an **ascending bar chart in negative
space**, paired with the uppercase letter-spaced wordmark. Flat, one color, **constant in
both themes** (a logo shouldn't recolor with the UI). The hexagon fill equals the app's
light `--accent` (Sample: teal `#2b6070`).

```html
<svg width="40" height="40" viewBox="0 0 32 32" role="img" aria-label="App logo">
  <path d="M14.44 3.4 Q16 2.5 17.56 3.4 L26.14 8.35 Q27.7 9.25 27.7 11.05 L27.7 20.95 Q27.7 22.75 26.14 23.65 L17.56 28.6 Q16 29.5 14.44 28.6 L5.86 23.65 Q4.3 22.75 4.3 20.95 L4.3 11.05 Q4.3 9.25 5.86 8.35 Z" fill="#2b6070" />
  <rect x="10"   y="16" width="3" height="5.5"  rx="1" fill="#ffffff" />
  <rect x="14.5" y="13" width="3" height="8.5"  rx="1" fill="#ffffff" />
  <rect x="19"   y="10" width="3" height="11.5" rx="1" fill="#ffffff" />
</svg>
```

**Per-app variation, same family — the rules:**

- The **hexagon container is mandatory and identical** for every app: same proportions
  and the same **softly rounded six corners** (the path above; never sharp corners, never
  a different radius), same flat single-color fill, and the **same displayed size — exact,
  not approximate: 40px in the top bar, 44px on portal cards** (several apps shipped
  smaller marks and immediately read as a different family; the sample portfolio and
  Sample set the reference look). Constant in both themes.
- The hexagon fill is your app's **light `--accent`** (Sample: teal `#2b6070`;
  if you chose a different accent in §2a, fill the hexagon with it). **Define it once as
  `--logo-fill` in `:root`, with no dark-mode override**, and fill the hexagon from it
  (`style="fill: var(--logo-fill)"`) so the colour lives in one place. Nothing else about
  the logo changes. `--logo-fill` is for the logo and the Guide's mark only, never for text.
- **the Guide's mark** (the Ask Guide button, the shared guide embedded in every family app) takes
  the host app's `--logo-fill` in both themes, never the lifted dark accent, so it is
  exactly the logo's colour. Every app that embeds the Guide defines `--logo-fill`.
- The **inner glyph is yours alone** — a flat white (`#ffffff`) negative-space motif
  that says what your app is (bars for analytics, a check for a task tool, a node
  graph…). **Do not reuse another app's glyph**: the circuit-brain belongs to Expert
  Brains and must not appear in any other app, just as your glyph shouldn't appear in
  theirs.
- Pair the mark with your app's name in the same wordmark styling (uppercase,
  `letter-spacing: 0.1em`, 600).

Same hexagon + same fill-follows-accent rule + same wordmark styling = recognizably one
family; the glyph (and your accent, if you changed it) is what keeps each app distinct.

> Icons throughout the UI (sidebar, toggle) are **inline SVG**, not emoji — some locked-down
> browsers ship no color-emoji font and render emoji as empty boxes. Use `stroke: currentColor`
> line icons so they inherit theme text color.

---

## 6. Layout shell & components

**Shell:** a fixed top bar, a left sidebar, and a scrollable main column. **Tabs are always vertical and in the left sidebar; horizontal tabs are not used anywhere in the family (§6b hard rule).**

```
┌───────────────────────────────────────────────┐
│ TopBar  [logo + WORDMARK] ............. [◑ Dark mode] │  height: var(--topbar-h) 60px
├──────────────┬────────────────────────────────┤
│ Sidebar      │ Main                            │
│ width 240px  │  .main-inner max-width 1000px,  │
│ nav items    │  centered, padding 32px 40px    │
└──────────────┴────────────────────────────────┘
```
- Top bar & sidebar: `background: var(--surface)`, separated by `1px solid var(--border)`.
- Sidebar nav item: transparent → `--surface-3` on hover; **active** item uses
  `background: var(--accent-weak); border-color: var(--accent-border); color: var(--accent)`.
- Responsive: under ~720px collapse the sidebar to an icon rail (hide labels + wordmark),
  never let the body scroll sideways.

**Component patterns** (all colors via tokens):

```css
/* Card */
.card { background:var(--surface); border:1px solid var(--border);
  border-radius:var(--radius); padding:24px; box-shadow:var(--shadow); }

/* Primary button */
.btn { padding:12px 22px; border:none; border-radius:var(--radius-sm);
  background:var(--btn-bg); color:var(--btn-text); font-weight:600; cursor:pointer; }
.btn:hover { background:var(--btn-bg-hover); }

/* Secondary button */
.btn-secondary { background:var(--surface-2); color:var(--text);
  border:1px solid var(--border-strong); border-radius:6px; }
.btn-secondary:hover { border-color:var(--accent-border); }

/* Input / textarea */
input, textarea { background:var(--surface); color:var(--text);
  border:1px solid var(--border); border-radius:var(--radius-sm); padding:12px; }
input:focus { outline:none; border-color:var(--accent); }

/* Info banner (swap info-* for warn-*/danger-* by intent) */
.banner { padding:10px 14px; border-radius:var(--radius-sm);
  background:var(--info-bg); border:1px solid var(--info-border); color:var(--info-text); }

/* Pill chip, selectable */
.chip { padding:6px 12px; border-radius:999px; background:var(--surface);
  border:1px solid var(--border-strong); color:var(--text-muted); cursor:pointer; }
.chip-selected { background:var(--accent-weak); border-color:var(--accent); color:var(--accent); }

/* Table */
th, td { border-bottom:1px solid var(--border); padding:10px; text-align:left; }
th { color:var(--text-muted); font-size:13px; }
```

Spacing rhythm: **24px** between stacked blocks, **12px** gaps inside a row/group, **8px**
for tight groupings. Radii: **12px** cards, **8px** inputs/buttons/banners, **999px** pills.

---

## 6a. The portal pattern — one endpoint, many components

Family apps share a front-door UX: users land on **one URL** and see a **grid of cards**,
one per component of the app (in Sample these are brains; in yours they might be
tools, modules, workspaces…). Users click a card to enter that component; the top bar
then shows a breadcrumb back to the portal (`APP NAME / Component name`).

**Landing page anatomy** (top to bottom):

1. An **intro card**: the app name as `h1` plus one or two plain-English sentences saying
   what the components are and how to choose. No hero images, no marketing tone.
2. The **component grid**.
3. (If the viewer is an admin) an **admin card** with secondary-button links —
   admin never mixes into the component cards themselves. This card is a *second*
   entry point; the primary one is the sidebar's Admin group (§6b).

**Component card anatomy** — each card is `.card`-styled (surface, hairline border,
12px radius, soft shadow, 22px padding) and contains, in order:

```
[logo 44px]  Component name (17px, 600)
             One-line tagline (13px, 600, accent-colored)
Two–four lines of description (13.5px, muted) — flex:1 so footers align
[Primary "Open" button]                      [role/status pill, right]
```

- The card **logo is the app's hexagon mark** (§5) at 44px — the same mark for every
  card; the card *text* differentiates components. (If your components have genuinely
  distinct identities you may vary the inner glyph per card, but keep hexagon + fill.)
- The footer pill communicates the user's relationship to the component (Sample:
  `EXPERT` / `LEARNER` / `NO ACCESS`); adapt the words, keep the pill (`.tag`) treatment.
- A component the user cannot open keeps its card visible at `opacity: .78` with a
  warn-pill and a hint ("Ask an administrator…") — locked things are *visible*, not
  hidden, so people know what exists and how to get in.

**Grid rules** (as many columns as fit — changed 5 Nov 2026, see below):

```css
.main-portal .main-inner { max-width: 1440px; }   /* portal page only; other pages 1000px */
.portal-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(100%, 280px), 1fr)); gap: 18px; }
.portal-card { display: flex; flex-direction: column; gap: 10px; min-width: 0; }
.portal-card p.desc { margin: 0; display: -webkit-box; -webkit-box-orient: vertical;
                      -webkit-line-clamp: 3; line-clamp: 3; overflow: hidden; }   /* full text in title="" */
.portal-card .card-foot { margin-top: auto; padding-top: 8px; }                  /* buttons line up */
```

1 column on phones, 3 on a typical laptop, 4 on a wide monitor, with no width breakpoints. Cards in a row
stretch to equal height, and the footer's `margin-top: auto` pins the buttons to the bottom edge. Keep
descriptions to about 3 lines; a longer one is clamped with an ellipsis and its full text goes in `title`.

**Why not fixed breakpoints** (Sample, 5 Nov 2026): the old rule was `repeat(2, …)`, then 4 columns
from `min-width: 1560px`. Colleagues saw two huge cards per row, and the author saw four neat ones. Pixel
resolution was not the cause. The cause was the browser's **CSS width**:
- a Windows laptop at 125–150% display scaling is about 1280–1536 CSS px wide;
- so is a 1440 Mac, or a browser that is not full screen;
- every one of them fell below 1560 and got two stretched columns.

A grid that fits columns to the room it has looks the same everywhere.

---

## 6b. The admin area — how admins get there

The admin area (required by APP-REQUIREMENTS.md §3) must be **findable from wherever
an admin happens to be**. A portal card alone isn't enough: users spend their time
inside a component, and an admin there sees no route to the admin pages — the area
looks missing even when it works.

> **Hard rule, everywhere in the family: tabs are vertical and live in the left sidebar.**
> No horizontal tabs, no tab strip across a page, no row of buttons acting as tabs — in the
> admin area or anywhere else in any app. A page's views are sidebar items or vertical
> sub-items (rule 4); two views that belong together may be stacked cards on one page.
>
> **One exception:** the floating Ask Guide panel embedded in every app keeps its own three
> tabs (Ask Guide / Message / For you). The rule applies to an app's own pages, the Guide's service
> pages included, but not to that panel.

**Rules:**

1. **An "Admin" group in the left sidebar, on every page** — the portal and every page
   inside a component or workspace. It sits **below the app's own navigation**, under a
   group heading reading exactly `Admin`. The heading is **coloured**: bold, upper-case,
   in `--accent-text`, with a thin rule above it, so it is seen (a family app is the
   reference). The page eyebrow on admin pages (§6c) is in `--accent` too.
2. **Admins only.** Non-admins never see the admin entry — no disabled or greyed-out
   items. Hiding the link is a convenience, not security: every admin route still checks
   the role on the server (APP-REQUIREMENTS.md §1). An app-specific item for people who
   work in the group without being admins (e.g. `Approvals` for approvers, with a count
   badge for work waiting) may sit at the top of the group; the admin entry below it is
   still admins only.
3. **One entry, `Admin area`, with a line icon, a title and the description "Access,
   usage, audit, data, settings".** Opening it (or any admin page) shows the area's pages as
   **vertical tabs** under it (rule 4). Do not list each admin section as a separate
   top-level sidebar item.
3a. **Other admin pages are their own sidebar items in the `Admin` group.** The group
   holds the `Admin area` entry (at most five tabs, rule 4) **plus any number of
   independent admin pages**, each a top-level item of the group with its own icon,
   title and route (e.g. `Approvals`, `Workspaces`, `Board`, `Chat`). Use one when
   the page is an admin-related job of its own that fits none of the five tabs. Do not
   make a sixth tab and do not hide such a page inside Settings. They sit below the
   `Admin area` entry (an item for non-admin approvers, rule 2, sits above it), follow
   the same admins-only rule, and no horizontal tabs inside them either.
4. **The vertical tabs** are sub-items under `Admin area`, indented with a thin accent
   line on the left, shown **only while an admin page is open** (hidden on the icon
   rail). Each tab is **its own route** — deep-linkable, server-rendered, with
   `aria-current="page"` on the open one. **The set is fixed — the same five names in the
   same order in every app, and no others:**

   | Tab | What it covers | Required? |
   |---|---|---|
   | **Access** | users, roles, grants, access requests | always |
   | **Usage** | who used the app, when, and with what result | always |
   | **Audit log** | privileged actions: grants, revokes, imports, settings changes | always |
   | **Data** | import / export, uploads, backups, API tokens | when the app has them |
   | **Settings** | how the app is configured: integrations and bots, notification choices, reference lists, feature switches | when the app has any |

   Usage and audit log are **separate tabs**: usage answers "how is the app being
   used?", the audit log answers "who changed what?". If the data tab has a more precise
   name in your app (e.g. "Knowledge transfer"), use it — the position stays fourth.
   **The `Admin area` entry never has more than these five tabs.** An app's other
   admin-related pages are **not squeezed into it**: they are separate items in the Admin
   group (rule 3a). `Settings` is for the app's configuration, not a place to park them. A count badge may show work waiting (e.g. open access requests on Access).
5. **Tab or sub-page — decided by purpose, never by size.** A new *purpose* (a different
   question an admin asks: who has access, how is it used, who changed what) is a tab
   (rule 4). Another *view of the same purpose* is a sub-page inside that tab. Size alone
   never creates a tab. A tab whose views have outgrown one screen splits into pages listed one level further in,
   indented under that tab, again vertical (no JavaScript tabs). Each page is its own
   route holding only its own cards; the tab links to the first page, old URLs keep
   landing there, and a form posts back to the page it belongs to. Split when a page needs
   more than about a screen of scrolling; a page that is one table (Audit log) stays
   whole. Example: Access 6 pages, Usage 2, Knowledge transfer 3.
6. **The active entry** uses the standard active nav style (§6): `Admin area` shows as
   active, and the open tab carries the `on` style.
7. **The portal's admin card stays** (§6a item 3) as a second entry point.

**Paste-ready markup** (Jinja-style; translate to your stack):

```html
{% if is_admin %}
  <div class="nav-group">Admin</div>
  <a class="nav-item {{ 'active' if active == 'admin' }}" href="{{ u('/admin/access') }}">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="5" y="11" width="14" height="9" rx="2"/><path d="M8 11V8a4 4 0 018 0v3"/></svg>
    <span class="nav-text"><span class="nav-title">Admin area</span><span class="nav-desc">Access, usage, audit, data, settings</span></span>
  </a>
  {% if active == 'admin' %}
  <div class="nav-sub">
    {% for it in [('access', 'Access', '/admin/access', open_requests),
                  ('usage', 'Usage', '/admin/usage', 0),
                  ('audit', 'Audit log', '/admin/audit', 0),
                  ('data', 'Data', '/admin/data', 0),
                  ('settings', 'Settings', '/admin/settings', 0)] %}
      <a class="nav-subitem {{ 'on' if tab == it[0] }}" href="{{ u(it[2]) }}"{% if tab == it[0] %} aria-current="page"{% endif %}>
        {{ it[1] }}{% if it[3] %}<span class="nav-count">{{ it[3] }}</span>{% endif %}</a>
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
```

**Matching CSS** (the family's sidebar nav — apply to all sidebar items, not only admin):

```css
.nav-group { margin: 16px 0 6px; padding: 14px 10px 0; border-top: 1px solid var(--border);
  font-size: 11.5px; font-weight: 800; text-transform: uppercase; letter-spacing: .07em;
  color: var(--accent-text); }                      /* coloured: the heading is seen */
.nav-item { display: flex; align-items: center; gap: 11px; padding: 10px;
  border: 1px solid transparent; border-radius: var(--radius-sm);
  color: var(--text-muted); text-decoration: none; }
.nav-item svg { flex: none; }
.nav-text { display: flex; flex-direction: column; gap: 1px; min-width: 0; }
.nav-title { font-size: 14px; font-weight: 600; color: var(--text); line-height: 1.3; }
.nav-desc { font-size: 11.5px; color: var(--text-muted); line-height: 1.3; }
.nav-item:hover { background: var(--surface-3); }
.nav-item.active { background: var(--accent-weak); border-color: var(--accent-border); color: var(--accent); }
.nav-item.active .nav-title { color: var(--accent); }
.nav-item.active .nav-desc { color: var(--accent-text); }

/* Vertical tabs (rule 4): a section's own pages, under its item while it is open */
.nav-sub { margin: 2px 0 6px 28px; padding-left: 10px; border-left: 2px solid var(--accent-border);
  display: flex; flex-direction: column; gap: 2px; transform-origin: top left;
  animation: nav-open .32s cubic-bezier(.3, 1.3, .5, 1); }
.nav-subitem { display: block; padding: 7px 10px; border-radius: var(--radius-sm);
  font-size: 13px; font-weight: 600; color: var(--text-muted); text-decoration: none; }
.nav-subitem:hover { background: var(--surface-3); color: var(--text); }
.nav-subitem.on { background: var(--accent-weak); color: var(--accent); }
.nav-count { display: inline-block; min-width: 18px; padding: 0 6px; margin-left: 6px;
  border-radius: 999px; text-align: center; background: var(--accent); color: var(--surface);
  font-size: 11px; font-weight: 700; line-height: 18px; }
@keyframes nav-open { from { opacity: 0; transform: scaleY(.6) translateX(-6px); } to { opacity: 1; transform: none; } }
@media (prefers-reduced-motion: reduce) { .nav-sub { animation: none; } }

/* icon rail under ~720px: icons stay, labels hide — give each item an aria-label */
@media (max-width: 720px) {
  .nav-item { justify-content: center; padding: 11px 0; }
  .nav-item .nav-text, .nav-group, .nav-sub { display: none; }
}
```

**Self-check before hand-over:** sign in as an admin, open a component or workspace
(not the portal), and confirm the coloured `Admin` heading is there and every admin tab
is reachable from the sidebar in two clicks at most. Then sign in as a non-admin and
confirm the Admin entry is absent. Search the app for any horizontal tab strip: there
must be none.

---

## 6c. Admin page anatomy

Every family app's admin pages share one layout, so an admin who knows one app knows
them all. Pages are built from **cards** stacked vertically (§6), **tables** for
anything with rows, and **explicit buttons** for every change.

**Ground rules for all admin pages**

- **Explicit actions only.** Nothing changes when a select or toggle changes. Every
  change is a button press: `Grant`, `Revoke`, `Import`, `Archive`. Destructive actions
  (revoke, archive, delete) use the ghost or danger button style, not the primary one.
- **Every change is visible.** It appears in the page's own history (who, when) and in
  the Audit log.
- **Tables, not card-per-row.** Users, events and history are table rows, not one card
  per user or per event.
- **One topic per page.** Something that isn't access (e.g. archiving workspaces)
  doesn't sit on the Access page — it goes on the page it belongs to, or its own admin
  tab (§6b rule 4).
- **No horizontal tabs, ever** (§6b hard rule); a page that grows past about a screen
  splits into vertical sidebar tabs (§6b rules 4–5).

**Access page** — cards in this order:

1. **Header card:** eyebrow `Admin`, `h1` naming the page (`Access`, or a
   plain sentence such as "Who can use which workspace"), one line saying who can do
   what, then result banners (`banner` success / warn / danger) for the last action.
2. **Grant form** (in the header card or directly below): username field, role select,
   **scope select** if the app has scopes (which workspace / component), optional note,
   and a primary `Grant` button.
3. **Current access** — a table: `User · Role · Scope (if any) · Granted by · Granted ·
   [Revoke]`. Role is a tag/pill. Scoped roles are **rows in this table** with a Scope
   column — never rows of toggle buttons. Revoke is a small ghost button per row.
4. **Administrators from configuration** — users who are admins because the app's
   config names them, each with a pill `administrator (from configuration)`. They can't
   be revoked here, and the pill says why.
5. **Access requests** *(required when the app withholds access — fed by the §6d screen)* — a table: `User ·
   First asked · Last asked · Times · [Grant]`.
6. **Revoked** — a muted table: `User · Granted by · Revoked by · Revoked`.

Optional extra cards, after these: grant to many at once (one textarea of usernames,
same role and scope); check one person's effective access.

**Usage and Audit log pages:** a header card, then a **filter row** — user, date
range, quick ranges (today / 7 days / 30 days) — above **one table** of events, newest
first. Export buttons (`CSV`, `JSON`) sit at the top right of the table card. Each
filter is reflected in the URL, so a filtered view can be shared.

**Data page:** one card per function — import, export / backup, API tokens — each with
a one-line explanation and its own primary action.

**Paste-ready markup** (Jinja-style):

```html
<section class="card">
  <span class="eyebrow">Admin</span>
  <h1>Access</h1>
  <p class="hint">Granted users can open the workspaces shown. Administrators are set in configuration.</p>
  <div class="banner banner-ok">Granted editor on Finance to jsmith.</div>
  <form class="filter-row" method="post" action="{{ u('/admin/access/grant') }}">
    <label class="field">Username<input type="text" name="username" required></label>
    <label class="field">Role<select name="role"><option>viewer</option><option>editor</option></select></label>
    <label class="field">Scope<select name="scope"><option>Finance</option><option>All</option></select></label>
    <button class="btn" type="submit">Grant</button>
  </form>
</section>

<section class="card">
  <span class="eyebrow">Current access</span>
  <div class="table-wrap"><table class="table">
    <thead><tr><th>User</th><th>Role</th><th>Scope</th><th>Granted by</th><th>Granted</th><th></th></tr></thead>
    <tbody><tr>
      <td>jsmith</td><td><span class="tag">editor</span></td><td>Finance</td>
      <td>admin.user</td><td class="mono">2026-10-16 11:20</td>
      <td><form method="post" action="{{ u('/admin/access/revoke') }}">
        <input type="hidden" name="grant_id" value="42">
        <button class="btn-ghost btn-small" type="submit">Revoke</button></form></td>
    </tr></tbody>
  </table></div>
</section>
```

**Matching CSS** (adds to the §6 component patterns):

```css
.eyebrow { display: block; font-size: 12px; font-weight: 700; text-transform: uppercase;
  letter-spacing: .03em; color: var(--text-muted); margin-bottom: 6px; }
.hint { font-size: 13px; color: var(--text-muted); }
.banner-ok { background: var(--success-bg); border-color: var(--success-border); color: var(--success-text); }
.banner-warn { background: var(--warn-bg); border-color: var(--warn-border); color: var(--warn-text); }
.banner-danger { background: var(--danger-bg); border-color: var(--danger-border); color: var(--danger-text); }

.filter-row { display: flex; gap: 12px; align-items: flex-end; flex-wrap: wrap; margin-top: 16px; }
.field { display: flex; flex-direction: column; gap: 4px; font-size: 13px; font-weight: 600; }

.table-wrap { overflow-x: auto; }
.table { width: 100%; border-collapse: collapse; font-size: 13.5px; }
.table th, .table td { border-bottom: 1px solid var(--border); padding: 10px; text-align: left; }
.table th { color: var(--text-muted); font-size: 13px; font-weight: 600; }
.table--muted td { color: var(--text-muted); }
.mono { font-family: ui-monospace, "SF Mono", "Cascadia Code", Consolas, monospace; font-size: 12.5px; }

.tag { display: inline-block; padding: 2px 8px; border-radius: 999px; font-size: 12px;
  background: var(--accent-weak); border: 1px solid var(--accent-border); color: var(--accent-text); }
.tag-muted { background: var(--surface-3); border-color: var(--border-strong); color: var(--text-muted); }

.btn-small { padding: 6px 12px; font-size: 13px; }
.btn-ghost { background: transparent; color: var(--text-muted);
  border: 1px solid var(--border-strong); border-radius: var(--radius-sm); cursor: pointer; }
.btn-ghost:hover { border-color: var(--danger-border); color: var(--danger-text); }
```

**Self-check before hand-over:** change a role. Nothing should happen until you press a
button. Then find that change in the Current access table (granted by, when) and in
the Audit log.

---

## 6d. The no-access screen — one click to ask

A signed-in person who has no role must never meet a blank page or a raw 403. They get the
app's normal shell (top bar with logo, wordmark and the Dark-mode switch) and, centered, one
card:

- A lock icon in a round `--accent-weak` badge, the heading **"You don't have access to this
  tool yet"**, and one line saying the administrators will get the request and who sees it
  first (the app's champion, by name).
- One primary button, **Request access**. One click, nothing to type. Under it, a small
  muted line: `Signed in as <username>`.
- **After the click** the button is replaced by a `--success-bg` / `--success-border` /
  `--success-text` box: **"Request sent"**, "The administrators have your request. If they
  grant access, you'll be able to open this tool." and a muted line with when it was sent.
  Clicking again does nothing new; the screen just shows the same sent state.

Rules:

1. **The request is recorded on the click**, not merely because someone visited. It writes
   one row per person (first asked, last asked, times) and an audit record.
2. **It lands in the admin Access page's "Access requests" table** (§6c item 5) with a Grant
   button. Granting follows the normal explicit-button rules.
3. **Never promise access.** An administrator may decline, so no text says "you'll be let in",
   "come back later and you'll get in" or similar. Use "if they grant access".
4. The screen shows only the person's own username and the champion's name: no list of
   admins, no other users' requests.
5. Optional, later: tell administrators when a request arrives (email or chat). Not required.

## 6e. The AI tool pattern (optional: mandatory when an app is asked to "fit the AI tool pattern")

Not required of every app. An app adopts this whole section when its owner or the standards owner
asks it to **fit the AI tool pattern** (or "the AI family"); from then on these rules are as binding
for it as the rest of this document. Reference app: the sample app ( `app/static/app.css`,
`app/static/app.js`, `app/templates/base.html`, `app/templates/_ai_mark.html`, `discover.html` +
`discover.js`). All values use the family tokens and work in light, dark and at 375 px. Decided 5 Dec 2026.

### 6e.1 The AI mark: a sign wherever the app uses AI inference

- **What:** a hexagon outline (the app logo's shape) with the logo's three bars inside. The outline is two colours
  that revolve around the rim, so it reads as "AI at work".
- **Colours:** half the rim is the logo blue `#0a7fd6` (`--ai-blue`); the other half is light turquoise `#5fdcd0`
  (`--ai-turquoise`).
  - Where the halves meet, four short steps of mixed colour (`color-mix(in oklch, …)` at 20/40/60/80 %) blend them.
  - The bars use `--ai-blue`.
- **Sharp, not glowing:** no glow, blur or illumination ().
  - Stroke 2.2 in a 32-unit box, rounded joins.
- **Motion:**
  - one revolution in 3.6 s, linear, endless;
  - 1.2 s while the model is working (class `is-thinking`);
  - still under `prefers-reduced-motion`.
  - Built with `pathLength=100` and `stroke-dasharray: 50px 50px` (the halves) or `2.05px 97.95px` (the blend steps),
    animating `stroke-dashoffset` by 100px.
- **Sizes:** `ai-mark-sm` 16 px, `ai-mark-md` 25 px, `ai-mark-lg` 36 px. The size always comes from a class, never a
  width attribute.
- **Where it goes:**
  - large in a landing title ("What are you looking for?");
  - medium in the chat card's header;
  - anywhere the app calls the model.
- **Rejected:** a glow, a teal rim, a darker amber, stronger seam blends (they turn muddy), a moving coloured border
  on boxes.

### 6e.2 Landing page, then workspace (the AI tool layout)

An AI tool page (Discover now, Ask next, Studio later) has two states.

**Landing (before the first request)**
- A centred hero on a soft wash: a radial `--accent-weak` gradient from the top over `--surface-2` → `--bg`, the full
  height of the screen.
- The title has the large AI mark, then "What are you looking for?" (22 to 30 px, weight 650), with one line of subtitle.
- A **composer** card:
  - max width 760 px, radius 18 px, `--shadow-lg`, accent border on focus;
  - inside it, the input (16 px) and the send button;
  - under a rule, the label "Choose a request to explore" and the **prompt rows**.
- One quiet line under the composer, for example the count of what the tool knows. Not a block of banners.

**Workspace (after the first request is sent)**
- The landing turns into a two-column workspace:
  - **left:** a **chat card**, its own card (radius 16, `--shadow-lg`), at the resizable width below;
  - **right:** the results.
  (page padding 14 to 16 px).
- **Chat card header:** the medium AI mark, the tool's name, and its one-line note (for example "Discover knows N
  reports"), inside the card, not floating apart.
- **Chat card body:** the person's message as a bubble on the right; the tool's replies as messages on the left.
- **Chat card foot:** the same composer, as a pill (radius 999, `--surface-2`).
- **Results:** a grid of cards (`minmax(min(340px,100%),1fr)`, gap 16). The best match spans the whole row and is
  "featured": accent border, a 135° `--accent-weak` → `--surface` gradient, and a 20 px title.
- **Phone:** one column; the chat card's thread is capped at 380 px.

**Nothing between the top bar and the workspace**
- The chat card and the results start right under the app's top bar. No page-wide title bar, toolbar or settings
  strip across the workspace.
- Every control goes into the card it belongs to:
  - **Tool or conversation controls** (title, data label, which report or thread, which model, admin switches): in
    the chat card, in its header or in a `chat-card-tools` row (under the header, or just above the composer with
    `is-foot`).
  - **Result controls** (its name, draft or version picker, download, publish): in a `view-bar` card at the top of
    the results column: sticky, radius 14, `--surface`, actions right-aligned.

**The top bar is 50 px in AI tool apps**
- `--topbar-h: 50px` (other apps keep the family default of 60 px).
- The logo stays 40 px (§5), leaving 5 px above and below. Nothing else in the bar changes.
- Everything sized from `--topbar-h` (sidebar, ribbon, hero, split frames) follows by itself.

**The chat card can be resized**
- People drag the edge between the chat card and the results.
- The shell puts a splitter (`.workspace-split`, `role="separator"`) in the 20 px gutter of every `.workspace`.
- At rest: a faint 6 × 40 px grip in `--border-strong`. On hover, focus or drag: the grip turns `--accent` and grows
  to 56 px, and a 2 px line in the 45% accent mix runs along the edge.
- Controls: col-resize cursor; arrow keys move it 16 px (64 px with Shift); double-click or Home resets it.
- Grid: `clamp(300px, var(--chat-w, 34%), calc(100% - 420px))`, so the chat keeps at least 300 px and the results
  about 400 px.
- The width is kept per browser, family-wide, in `localStorage` key `app-chat-width`.
- Hidden on phones.

**Details**
- **Send button:**
  - a 34 px circle in `--accent-weak` (the shade of a selected menu item);
  - the arrow is `--accent` (dark in light mode, light in dark mode), stroke 2.6 in a 16-unit box, 16 px, truly
    centred (flex, not grid);
- **Prompt rows:**
  - plain rounded rows (radius 10, `--accent-border` border), with ↗ at the right end;
  - hover: `--accent-weak` fill and `--accent` border;
  - the bullet is a miniature of the logo's three bars (about 8 × 10.4 px, rounded ends, `--logo-fill`, a CSS mask);
  - no moving coloured edges.

### 6e.3 Focus pages: the menu steps aside while you work

- **When:** the moment an AI tool turns into its workspace, the left menu slides away, so the work gets the room.
  - A page turns this on with `AppShell.focus(true)`, or renders with `menu_focus`.
  - The landing page keeps the menu.
- **Hide and show follow the sample portfolio's bird's-eye view** (the existing family pattern):
  - the menu slides off (`transform: translateX(-100%)`, .18 s) and the page takes the full width;
  - a small **ribbon** sits on the left edge just under the top bar (`top: topbar + 14px`, radius 0 8 8 0, a
    double-chevron icon, faint until hover);
  - the ribbon brings the menu back **over** the page (`--shadow-lg`);
  - Esc or a click outside closes it again.
  - There is no button in the top bar. Page content keeps 34 px of left padding, so it never sits under the ribbon.
- **The pin (new; not yet in the standards):**
  - **What and where:** a board pin (thumbtack) icon, 18 px, in the menu's **top-right corner** (top 6, right 8;
    28 px hit area). It is shown only on focus pages, where the menu can hide. It sits on the right because on the
    left it would cover the first item's icon.
  - **Off:** grey (`--text-faint`), tilted 40°.
  - **On:** `--accent`, upright, its body filled.
  - **Label:** no words beside it. On hover or keyboard focus a quiet hint appears: "Pin the menu" / "Unpin the
    menu", plain `--text-muted` text at 11.5 px, **no box or background**.
  - **Behaviour:**
    - pinned: the menu stays docked on every focus page, and pinning while it floats docks it at once;
    - unpinned on a focus page: it hides at once.
  - **Remembered:** per browser, family-wide (same origin), like dark mode:
    - `localStorage` key `app-menu-pin` = `on`;
    - stamped as `data-menu-pin="on"` on `<html>` in the no-flash pre-paint script, so a pinned menu never flickers.
  - **Accessibility:** `aria-pressed` on the pin; the hidden menu is `inert`; Esc returns focus to the ribbon.
- **Phone:** the icon rail hides the same way, so the workspace gets the full width.
- **Hover hint as a shell component:** `[data-tip]` shows its text below the element, at once on hover or focus.
  - Quiet text only.
  - `:where([data-tip]) { position: relative }` has zero weight, so an absolutely positioned element keeps its own
    position (this broke the pin once).

### 6e.4 The left menu inside a component (option "D")

The problem: inside a component, its pages did not read as belonging to it. "Studio" looked like one more page
beside "Home".

- **Home:** stays at the top as a normal item, with **no subtitle** ("All components" removed as unnecessary).
- **The component:** a **title**, not an item:
  - its icon in `--accent`, then the name at 17 px weight 700 (`--text`, normal case), with its one-line subtitle under
    it (11.5 px, `--text-muted`);
  - a rule above separates it from Home;
  - it turns `--accent` when its own landing page is open.
- **Its pages:** on a **shade that starts at the left and fades to nothing on the right**. This is not a line and not
  a solid panel:
  - `background: linear-gradient(90deg, color-mix(in srgb, var(--accent) 14%, transparent) 0%,
    color-mix(in srgb, var(--accent) 6%, transparent) 40%, transparent 90%)`;
  - radius `12px 0 0 12px`, inset 6 px from the left, 8 px padding top and bottom.
- **Rejected:**
  - a boxed panel around the component (A);
  - a vertical guide line (B);
  - a coloured band with Home as an icon (C).
- **Phone (icon rail):** the shade keeps, with no inset.
- **The Home page's own menu (the list of components)** is unchanged.

### 6e.5 Process rules that came with it

- **One look system:**
  - pages add no CSS;
  - a new pattern goes into the shell, generic and token-based, and is then used by every component;
  - light, dark and 375 px are checked for every change.
- **Look changes are shown in a live preview** and agreed by the app owner before they merge.
- **Check the whole pattern:** before calling a page done, check it against every 6e rule, not only the one
  being built.

## 7. Charts (ECharts) — theme-aware

Charts must follow the theme. Keep the chart **background transparent** so the themed card
shows through, and set text/axis/grid/legend/tooltip colors + a categorical palette per
theme. The **first palette color is your brand accent** (the values below are Expert
Brains' teal — substitute yours), so a single-series chart matches the accent; the rest
stay distinct hues for multi-series legibility. The palette below is the **muted
register's**; vivid apps use the §2b chart colors instead (and its three notes apply).

```js
const CHART_THEME = {
  light: {
    text: "#333333", axis: "#cccccc", split: "#eeeeee",
    tooltipBg: "#ffffff", tooltipBorder: "#cccccc",
    palette: ["#2b7488","#e0803a","#3ba272","#c65b7c","#9a60b4","#d9b13b","#5a8fd6","#5aa9a0","#a8607a"],
  },
  dark: {
    text: "#c9d1d9", axis: "#3a4453", split: "#252c37",
    tooltipBg: "#1c2530", tooltipBorder: "#3a4453",
    palette: ["#5aa9bd","#f0a56a","#5ec8a0","#f28b82","#b48be8","#f2d06b","#7aa9e8","#8bd1c4","#f18bb0"],
  },
};
// then on the built option: backgroundColor:"transparent", color:palette,
// textStyle.color:text, each axis axisLine/axisLabel/splitLine + legend.textStyle +
// tooltip bg/border/text from the active theme. Specify BOTH themes fully (don't only
// set dark) so a chart lib that MERGES options can't retain stale colors on toggle-back.
```

---

## 7a. Motion

Motion in this family is functional, not atmospheric. Transitions are short
(`.15s ease` — the same duration the toggle and hover states already use) and attached
to state changes the user caused: hover fills, toggle knobs, panel expand/collapse.
No page-load choreography, no scroll-triggered reveals, no ambient animation — in a
data tool they read as decoration and slow people down. If an element animates, it is
because something *changed*, and the animation shows what. All motion sits behind
`prefers-reduced-motion` (§7b).

## 7b. The quality floor (non-negotiable, never announced)

Every family app ships with these regardless of deadline — they are the baseline, not
polish to add later:

- **Visible keyboard focus.** Anything interactive shows a clear focus state
  (`outline: 2px solid var(--accent); outline-offset: 2px` is the default —
  `outline:none` is only acceptable when replaced by an equally visible treatment,
  like the input border-color swap in §6). Tab through every page before shipping.
- **Reduced motion respected**: wrap non-essential transitions/animations in
  `@media (prefers-reduced-motion: no-preference)`, or globally neutralize them under
  `(prefers-reduced-motion: reduce)`.
- **Contrast**: body text on its surface meets 4.5:1 in *both* themes (the token pairs
  in §2 already do — a new accent must too, per §2a).
- **Responsive to mobile** per §6: the sidebar collapses, nothing scrolls sideways.
- **The same look on every display**: what a page shows depends on the browser's CSS width, not on pixel
  resolution. Display scaling (125–150% on Windows), browser zoom and window size all change it. Size card and
  tile grids with `repeat(auto-fill, minmax(min(100%, <card>px), 1fr))`, never with fixed column counts that jump
  at a breakpoint. Give grid children `min-width: 0` and clamp long card text. Before shipping, check each page at
  **1280, 1536 and 1920** CSS px wide and at **400px** (browser dev tools, device toolbar).
- **No color-only meaning**: pair semantic colors with a word or icon (the pill labels
  in §6a do this) — never rely on the hue alone.

## 7c. Words in the UI

Copy is design material, held to the same discipline as spacing and color:

- **Name things by what people control and recognize, never by how the system is
  built.** A person manages *notifications*, not *webhook config*; they see *saved
  charts*, not *history JSONL entries*.
- **Active voice, specific verbs.** A control says exactly what happens: "Save
  changes", not "Submit". An action keeps the same name through its whole flow — the
  button that says "Publish" produces a confirmation that says "Published".
- **Errors explain and direct.** Say what went wrong and what to do next, in the
  interface's voice — never apologetic, never vague. (This is the UI-copy face of the
  fail-loudly rule in APP-PRINCIPLES §1 and the fail-helpfully rule in §6 there.)
- **Empty states are invitations to act** ("Ask your first question"), not blank
  panels or mood copy.
- **Sentence case, plain verbs, no filler.** Each element does exactly one job: a
  label labels, an example demonstrates, a hint hints — nothing quietly does double
  duty.

> These three sections were prompted by Anthropic's `frontend-design` skill
> (anthropics/claude-code), adapted to this family's needs. That skill's core —
> per-brief distinctive aesthetics, a signature element, anti-template calibration —
> is deliberately **not** adopted here: this system optimizes for family coherence,
> the opposite trade. Reach for that skill's philosophy only for true one-offs
> *outside* the family (a marketing page, an event microsite).

---

## 8. Adopting this in a new app (checklist)

1. Pick a register: **muted** (default) or **vivid** (§2b). Paste that register's two
   `:root` token blocks into your global CSS. Keep the names. Muted and want your own
   accent? Re-derive only the accent group per §2a. Vivid: use it as-is.
2. Add the pre-paint `<script>` (§3b) to `index.html`, and the theme apply/persist helper
   (§3a) — use the **shared key `app-theme`** so the dark-mode choice carries across the
   family (same-origin apps).
3. Build the shell (§6): top bar (logo + wordmark left, Dark-mode switch right), left
   sidebar, centered main. Use the `--topbar-h` / `--sidebar-w` tokens.
4. Drop in the logo (§5): the family hexagon, filled with `--logo-fill` (= your light
   `--accent`, defined once in `:root`, no dark override), with
   **your own** inner glyph — never another app's. Wordmark uppercase +
   `letter-spacing: 0.1em`.
5. If users land on a choice of components, build the portal page per §6a.
   Add the sidebar's coloured `Admin` group on every page per §6b (one `Admin area` entry with vertical tabs), and build
   the admin pages to the §6c anatomy.
6. Style components only through tokens (§6). Never hardcode a color.
7. If the app has charts, theme them per §7. Keep motion functional per §7a and write
   UI copy per §7c.
8. Verify: toggle dark and confirm **background, cards, banners, tables, inputs, AND
   charts** all flip; confirm no light flash on reload in dark mode; tab through every
   page for visible focus, and check the rest of the quality floor (§7b).

Keeping steps 1–4 structurally identical across apps — tokens, theme mechanics, shell,
hexagon — is what makes them a family; your glyph, your accent hue (if you change it),
and your content are what keep each app distinct.
