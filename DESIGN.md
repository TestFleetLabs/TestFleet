---
name: TestFleet website and docs
description: The front page of its own documentation; sober, precise, trustworthy, on Astro Starlight at testfleet.io.
colors:
  indigo-accent: "#7b72f7"
  indigo-accent-low: "#1e1b45"
  indigo-accent-high: "#d4d0ff"
  indigo-button: "#5b50e8"
  indigo-button-hover: "#6c62f2"
  indigo-accent-light: "#4a3fd8"
  indigo-accent-low-light: "#e7e5fd"
  indigo-accent-high-light: "#2a2185"
  indigo-button-hover-light: "#3d33c2"
  ink-dark: "#ffffff"
  gray-1-dark: "#e8eaee"
  gray-2-dark: "#c3c7cf"
  gray-3-dark: "#8d939f"
  gray-4-dark: "#4f5562"
  gray-5-dark: "#30343c"
  gray-6-dark: "#1d2026"
  page-dark: "#131519"
  surface-dark: "#181a1f"
  code-dark: "#101216"
  border-dark: "rgb(255 255 255 / 0.1)"
  border-strong-dark: "rgb(255 255 255 / 0.16)"
  ink-light: "#14161a"
  gray-1-light: "#22252b"
  gray-2-light: "#3b3f48"
  gray-3-light: "#5b616d"
  gray-4-light: "#8d939f"
  gray-5-light: "#d3d6dc"
  gray-6-light: "#eceef1"
  gray-7-light: "#f6f7f9"
  page-light: "#ffffff"
  surface-light: "#f7f8fa"
  code-light: "#f1f3f5"
  border-light: "rgb(20 22 26 / 0.12)"
  border-strong-light: "rgb(20 22 26 / 0.2)"
  status-passed: "#34c79f"
  status-failed: "#f0566f"
  status-error: "#f2a24a"
  status-active: "#6ea0ff"
  status-neutral: "#8d939f"
  status-passed-light: "#0d8a6c"
  status-failed-light: "#cc2a48"
  status-error-light: "#a85a07"
  status-active-light: "#2a5fd0"
  status-neutral-light: "#5b616d"
  button-text: "#ffffff"
typography:
  display:
    fontFamily: "Public Sans, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(2rem, 1.35rem + 2.2vw, 3rem)"
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: "-0.022em"
  headline:
    fontFamily: "Public Sans, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(1.5rem, 1.2rem + 1.1vw, 2rem)"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.015em"
  title:
    fontFamily: "Public Sans, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "1rem"
    fontWeight: 600
  lead:
    fontFamily: "Public Sans, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.6
  body:
    fontFamily: "Public Sans, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.65
  body-sm:
    fontFamily: "Public Sans, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Public Sans, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 600
  mono:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: "0.78rem"
    fontWeight: 400
    lineHeight: 1.7
rounded:
  xs: "3px"
  sm: "4px"
  md: "6px"
spacing:
  xs: "0.5rem"
  sm: "0.75rem"
  panel-inset: "1.1rem"
  md: "2rem"
  lg: "4rem"
  section: "clamp(3rem, 2rem + 4vw, 5rem)"
components:
  button-primary:
    backgroundColor: "{colors.indigo-button}"
    textColor: "{colors.button-text}"
    rounded: "{rounded.md}"
  button-primary-hover:
    backgroundColor: "{colors.indigo-button-hover}"
    textColor: "{colors.button-text}"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.ink-dark}"
    rounded: "{rounded.md}"
  button-secondary-hover:
    backgroundColor: "{colors.gray-6-dark}"
    textColor: "{colors.ink-dark}"
  status-badge:
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "0.05rem 0.5rem"
  panel:
    backgroundColor: "{colors.surface-dark}"
    rounded: "{rounded.md}"
    padding: "0.9rem 1.1rem"
  log-block:
    backgroundColor: "{colors.code-dark}"
    textColor: "{colors.gray-2-dark}"
    typography: "{typography.mono}"
    padding: "0.85rem 1.1rem"
  trigger-tag:
    textColor: "{colors.gray-1-dark}"
    rounded: "{rounded.sm}"
    padding: "0.15rem 0.6rem"
---

# Design System: TestFleet website and docs

Scope: the website and documentation in `docs/` (Astro with Starlight, testfleet.io). The Phoenix application's UI in `lib/` and `assets/` is a separate system and is not described here; the only shared element is the run-status colours, which mirror the app's run statuses.

All tokens live in `docs/src/styles/theme.css`, loaded as Starlight's `customCss`. Starlight's dark theme is `:root` (the default, keys ending `-dark` or unsuffixed); the light theme is `:root[data-theme="light"]` (keys ending `-light`). Starlight's own variable names (`--sl-color-accent`, `--sl-color-white`, `--sl-color-gray-1..7`, `--sl-color-black`) carry the palette; TestFleet's additions use the `--tf-` prefix.

## Overview

**Creative North Star: "The Documentation Front Page"**

The landing page reads as the front page of its own documentation, in the register of the Docker and Kubernetes docs sites: sober, precise, trustworthy. It shares the docs' chrome, font, colours and buttons, and differs only in composition: a two-column hero with a rendered run, then alternating text-and-visual sections separated by hairlines. Nothing on it would look out of place inside a guide page.

Density is calm and editorial rather than marketing-loud. Hierarchy comes from size and weight inside one text colour family, never from colour or decoration. The product proves itself through faithful renderings of what it actually shows and accepts: a run with its log, the status vocabulary, the pipeline, real Dockerfiles and CI snippets. The world explicitly refuses the generated devtool landing: gradient headline, pill eyebrow, glowing terminal window, grid of icon cards.

**Key Characteristics:**
- Neutral, slightly cool greys with the logo's indigo as the only accent, always solid.
- One workhorse sans (Public Sans, self-hosted variable font) everywhere; monospace only for code, logs and data.
- Weight tops out at 600.
- Hairline borders, 6px radii, flat surfaces; one soft drop shadow, on the hero run panel only.
- Status colours carry meaning only, and match the app's run statuses.
- Light and dark themes are both first-class.

## Colors

A cool neutral grey ramp per theme, one indigo accent, and five status hues that never double as decoration.

### Primary
- **Logo Indigo** (`indigo-accent`, light `indigo-accent-light`): links, focus rings, the feature-list icons, the pipeline step numbers, hover state of feature titles, and the text selection tint (32% mix). It is brighter in dark mode and deeper in light mode to hold contrast.
- **Button Indigo** (`indigo-button`, light reuses `indigo-accent-light`): the solid fill of the primary button only, with white text. Hover lightens in dark (`indigo-button-hover`) and darkens in light (`indigo-button-hover-light`).
- **Indigo Low / High** (`indigo-accent-low`, `indigo-accent-high` and light counterparts): Starlight's accent tints for its own chrome (active sidebar item, asides, badges).

### Status (mirrors the app's run statuses)
- **Passed Green** (`status-passed`): `passed`, passing log lines, the passed count.
- **Failed Red** (`status-failed`): `failed` and `timeout`.
- **Error Amber** (`status-error`): `error`, and the `[MASKED]` highlight in a log line.
- **Active Blue** (`status-active`): `preparing` and `running`.
- **Neutral Grey** (`status-neutral`): `queued` and `cancelled`.

### Neutral
- **Ink** (`ink-dark` / `ink-light`, Starlight's `--sl-color-white`): headings, strong labels, counts, the secondary button's text.
- **Gray 1** (`gray-1-*`): emphasised secondary content (framework names, run meta values, trigger tags).
- **Gray 2** (`gray-2-*`): body copy in landing sections, the tagline, log text.
- **Gray 3** (`gray-3-*`): secondary text: the second sentence of the hero headline, the facts row, group labels, meta labels.
- **Gray 4** (`gray-4-*`): faint marks: log line numbers, list separators, secondary button hover border.
- **Gray 5 / 6 / 7** (`gray-5-*`, `gray-6-*`, `gray-7-light`): Starlight chrome fills; Gray 6 is the secondary button hover fill.
- **Page** (`page-dark` / `page-light`, Starlight's `--sl-color-black`): the page background.
- **Surface** (`surface-*`): panels set on the page (run, statuses, pipeline, call to action).
- **Code** (`code-*`): the log block inside a panel, one step deeper than the surface.
- **Hairline** (`border-*`) and **Strong Hairline** (`border-strong-*`): translucent borders. Strong outlines a panel or secondary button; regular divides inside a panel and between page sections.

### Named Rules
**The One Indigo Rule.** Indigo is the only accent, always a solid colour, never a gradient, never a glow. If a second hue appears, it is a status colour carrying a status.

**The Status Means Status Rule.** Status colours appear only where a run status, a test outcome or a masked secret is shown, and they match the app. `failed` (red) and `error` (amber) never share a colour.

**The Badge Recipe Rule.** A status badge is its tone as text, a 10-12% tone fill and a 40-45% tone border (`color-mix` in srgb), never a solid fill.

## Typography

**Display and Body Font:** Public Sans (variable, 100-900, self-hosted woff2 in `docs/src/assets/fonts/`, latin and latin-ext subsets, `font-display: swap`), falling back to `ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif`.
**Mono Font:** Starlight's default monospace stack, used only for code blocks, inline code, logs and image references.

**Character:** A plain, public-service grotesque that reads as documentation rather than advertising; tight negative tracking on headings is the only display gesture.

### Hierarchy
- **Display** (600, `clamp(2rem, 1.35rem + 2.2vw, 3rem)`, 1.12, -0.022em, max 18ch, balanced): the hero headline only. It is two sentences; the second is set in Gray 3.
- **Headline** (600, `clamp(1.5rem, 1.2rem + 1.1vw, 2rem)`, 1.2, -0.015em, max 30ch, balanced): landing section headings. The call to action steps down to `clamp(1.4rem, 1.15rem + 0.9vw, 1.75rem)`.
- **Title** (600, 1rem): feature titles, panel titles, pipeline step names.
- **Lead** (400, 1.125rem, 1.6, max 34rem): the hero tagline.
- **Body** (400, 1rem, 1.65, max 36rem): landing section copy in Gray 2. Docs pages keep Starlight's reading typography.
- **Body small** (400, 0.875rem, 1.6): feature descriptions, panel contents, the facts row, the frameworks line.
- **Label** (600, 0.8125rem): status badges. Meta labels use the same size at 400 in Gray 3. Sentence case throughout; no uppercase tracking.
- **Mono** (0.78rem, 1.7): log lines inside a panel, with tabular line numbers.

### Named Rules
**The 600 Ceiling Rule.** No weight above 600 anywhere. Emphasis is 600 for headings and strong labels, 500 for links in copy, buttons and names.

**The One Family Rule.** One sans site-wide. Monospace is for code and data only, never for headings, labels or decoration.

**The Second Sentence Rule.** Secondary emphasis inside a heading is a step down the grey ramp (Gray 3), never an accent colour or gradient.

## Layout

The docs keep Starlight's reading layout. The landing page uses Starlight's `splash` template with a replaced hero.

- **Hero:** one column on small screens; from 60rem, two columns (`1fr` copy, `1.05fr` run panel) with a 4rem gap, vertically centred, top padding `clamp(2.5rem, 1.5rem + 5vmin, 4.5rem)`. Copy order: headline, tagline, primary and secondary buttons (0.75rem gap, 2rem above), then a facts row below a hairline: a two-column grid with no separators below 75rem, one line separated by middle dots from 75rem (so no separator ever dangles at a line end).
- **Sections:** each landing section is a hairline-topped band with `clamp(3rem, 2rem + 4vw, 5rem)` block padding. From 60rem the text and visual sit side by side (`1fr` text, `1.15fr` visual, 4rem gap, top-aligned); `flip` swaps the sides so sections alternate. Below 60rem they stack, text first.
- **Feature list:** a two-column list from 50rem (3rem column gap), each item hairline-topped; descriptions indent 1.75rem to align under the title text past the icon.
- **Panels:** inner inset of 0.9rem by 1.1rem, rows divided by hairlines.
- **Grid hygiene:** every grid column is `minmax(0, …)` so logs and code scroll horizontally instead of widening the page. Wide docs tables scroll too.

Breakpoints observed: 50rem (two-column lists, frameworks line on one row) and 60rem (two-column hero and sections).

## Elevation & Depth

Flat by default. Depth comes from tonal steps (page, then surface, then code) and hairline borders. A single soft drop shadow (`0 12px 32px -20px rgb(0 0 0 / 0.45)`) lifts the hero run panel off the page; no other element casts a shadow.

### Named Rules
**The Tonal Step Rule.** To set something apart, move one step along page, surface, code and add a hairline. Do not reach for a shadow, glow or blur.

## Shapes

Small, consistent radii: 6px for panels, code frames and buttons; 4px for status badges and trigger tags; 3px for inline highlights such as `[MASKED]`. Borders are 1px hairlines in translucent ink. No pills, no circles, no clipped or angled silhouettes. Panels have no window chrome (no traffic-light dots or title bars).

## Components

### Buttons
Starlight's `LinkButton`, restyled: rectangular and quiet.
- **Shape:** gently rounded rectangle (6px), weight 500.
- **Primary:** solid Button Indigo fill and border, white text; a trailing right-arrow icon from Starlight's set when it leads somewhere (Quick start).
- **Secondary:** transparent fill, Strong Hairline border, Ink text; hover fills Gray 6 and darkens the border to Gray 4.
- **Transitions:** background, border and colour over 120ms ease.
- **Focus:** a 2px indigo outline with 2px offset, site-wide.

### Status Badges
- **Style:** tone text, 10-12% tone fill, 40-45% tone border, 4px radius, Label type.
- **Grouping:** on the landing page statuses are grouped by who acts (on its way, about your application, about the infrastructure), each group under a plain Gray 3 sentence-case label.

### Panels (run, statuses, pipeline, call to action)
- **Corner Style:** 6px.
- **Background:** Surface; logs inside use Code.
- **Border:** Strong Hairline outside, regular Hairline between rows.
- **Shadow Strategy:** none, except the hero run panel (see Elevation & Depth).
- **Internal Padding:** 0.9rem by 1.1rem per row; the call to action uses `clamp(1.5rem, 1rem + 2vw, 2.5rem)`.

### Feature List
A hairline-divided list of linked items, not a card grid. Each item: a 1.15rem outline heroicon (the same set as the app, inlined SVG) in indigo beside a 600 title, then a Body-small description in Gray 2. Hover and focus turn the title indigo and underline it.

### Run Panel (signature)
A faithful rendering of a run as the app's run page shows it: a header with run number, project path and status badge; a meta row (image, trigger, duration) with Gray 3 labels; a log block with tabular line numbers in Gray 4, passing lines in Passed Green, skipped and muted lines in Gray 3, a 600 Ink summary line, and masked secrets highlighted in Error Amber; a footer of counts and artifacts. It shows real-looking data, never decoration.

### Code Blocks
Starlight's Expressive Code with its default themes, plain titled frames (`frame="code"` on shell snippets, never the terminal window with dots), and `wrap hangingIndent=2` on landing snippets so nothing hides behind horizontal scroll and continuations read as continuations. Comments go on their own line, not at the end of a long one. Real files and commands only (Dockerfile, environment, CI workflow, install commands).

## Do's and Don'ts

### Do:
- **Do** use the logo indigo as the only accent, solid, for links, focus, primary buttons and small markers.
- **Do** build hierarchy from size and weight within the grey ramp, with 600 as the heaviest weight.
- **Do** set panels on Surface with a Strong Hairline border and a 6px radius; divide rows with regular hairlines.
- **Do** colour statuses exactly as the app does, and keep `failed` (red) and `error` (amber) distinct.
- **Do** show the product through faithful renderings of runs, logs, statuses and real config files.
- **Do** check every new colour or component in both the dark and the light theme.
- **Do** keep monospace for code, logs and image references.

### Don't:
- **Don't** use gradients, gradient text, glows or neon on any surface.
- **Don't** use pill shapes or eyebrow labels above headings.
- **Don't** draw terminal window chrome (title bars, traffic-light dots) around logs or code.
- **Don't** lay features out as a grid of icon cards; use the hairline-divided feature list.
- **Don't** use a weight above 600 or a second display typeface.
- **Don't** use status colours as decoration or as a second accent.
- **Don't** add shadows beyond the single hero run panel shadow.
