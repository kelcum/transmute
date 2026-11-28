---
name: Transmute
description: In-browser file converter and PDF toolkit, filed as a colour-coded cabinet.
colors:
  signal-cobalt: "#2457f5"
  signal-cobalt-press: "#1a46d6"
  on-signal: "#ffffff"
  steel-ground: "#eceef1"
  folder-sheet: "#ffffff"
  sheet-recess: "#f4f5f7"
  tab-pressboard: "#e1e4e9"
  rule: "#d5d9df"
  rule-strong: "#a9b0bb"
  ink: "#15171c"
  slate: "#555b66"
  danger: "#c0281b"
  ok: "#1d7f47"
  cat-image-violet: "#6b3fd4"
  cat-video-red: "#cf3a2b"
  cat-audio-orange: "#bf560b"
  cat-document-navy: "#1f49c7"
  cat-spreadsheet-green: "#1d7f47"
  cat-data-yellow: "#e2ae00"
  cat-archive-graphite: "#4a5060"
  cat-none: "#6b7280"
  dark-ground: "#111317"
  dark-sheet: "#1a1d23"
  dark-sheet-recess: "#20242b"
  dark-tab: "#15181d"
  dark-rule: "#2d323b"
  dark-rule-strong: "#4b5361"
  dark-ink: "#e9ecf1"
  dark-slate: "#9ba3b0"
  dark-signal: "#2f5cf0"
  dark-signal-press: "#244ad6"
  dark-danger: "#ff8579"
  dark-ok: "#63cf8e"
typography:
  display:
    fontFamily: "Archivo, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(2.2rem, 5vw, 3.6rem)"
    fontWeight: 800
    lineHeight: 0.98
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Archivo, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(1.35rem, 2.4vw, 1.7rem)"
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: "-0.025em"
  title:
    fontFamily: "Archivo, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 700
    lineHeight: 1.3
  body:
    fontFamily: "Archivo, ui-sans-serif, system-ui, sans-serif"
    fontSize: "15.5px"
    fontWeight: 400
    lineHeight: 1.55
    fontFeature: "tnum"
  ui:
    fontFamily: "Archivo, ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.93rem"
    fontWeight: 600
    lineHeight: 1.2
  label-tape:
    fontFamily: "Archivo, ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.72rem"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.09em"
rounded:
  tape: "2px"
  r: "3px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "28px"
  gutter: "clamp(12px, 3vw, 32px)"
  sheet: "clamp(22px, 4vw, 44px)"
  wrap: "1040px"
components:
  button-primary:
    backgroundColor: "{colors.signal-cobalt}"
    textColor: "{colors.on-signal}"
    typography: "{typography.ui}"
    rounded: "{rounded.r}"
    padding: "9px 16px"
  button-primary-hover:
    backgroundColor: "{colors.signal-cobalt-press}"
  button-primary-big:
    backgroundColor: "{colors.signal-cobalt}"
    textColor: "{colors.on-signal}"
    rounded: "{rounded.r}"
    padding: "14px 28px"
  button-ghost:
    backgroundColor: "{colors.folder-sheet}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.r}"
    padding: "9px 16px"
  button-ghost-hover:
    backgroundColor: "{colors.sheet-recess}"
  index-tab:
    backgroundColor: "{colors.tab-pressboard}"
    textColor: "{colors.slate}"
    rounded: "{rounded.r}"
    padding: "9px 16px"
  index-tab-active:
    backgroundColor: "{colors.folder-sheet}"
    textColor: "{colors.ink}"
    padding: "12px 16px 9px"
  label-tape:
    backgroundColor: "{colors.cat-none}"
    textColor: "{colors.on-signal}"
    typography: "{typography.label-tape}"
    rounded: "{rounded.tape}"
    padding: "4px 8px 3px"
    height: "24px"
  label-tape-data:
    backgroundColor: "{colors.cat-data-yellow}"
    textColor: "{colors.ink}"
  folder-sheet:
    backgroundColor: "{colors.folder-sheet}"
    rounded: "{rounded.r}"
    padding: "{spacing.sheet}"
  card:
    backgroundColor: "{colors.folder-sheet}"
    rounded: "{rounded.r}"
  tool-row:
    textColor: "{colors.ink}"
    typography: "{typography.title}"
    padding: "14px 4px"
  tool-icon:
    backgroundColor: "{colors.cat-document-navy}"
    textColor: "{colors.on-signal}"
    rounded: "{rounded.tape}"
    size: "34px"
  tray:
    backgroundColor: "{colors.sheet-recess}"
    rounded: "{rounded.r}"
    padding: "32px 20px"
  input-select:
    backgroundColor: "{colors.folder-sheet}"
    textColor: "{colors.ink}"
    rounded: "{rounded.r}"
    padding: "7px 10px"
  input-text:
    backgroundColor: "{colors.folder-sheet}"
    textColor: "{colors.ink}"
    rounded: "{rounded.r}"
    padding: "9px 12px"
  segmented:
    backgroundColor: "{colors.sheet-recess}"
    textColor: "{colors.slate}"
    rounded: "{rounded.r}"
    padding: "3px"
---

# Design System: Transmute

## Overview

**Creative North Star: "The Colour-Coded Filing Cabinet"**

Transmute is one white folder sheet lying on a steel-grey cabinet. Index tabs on its top edge name the four tools; the active tab is joined to the sheet with no seam. Inside, every file and every format is filed under a label-maker tape in its category colour, so a MOV row reads as a red VIDEO tape and the ledger of conversions reads as rows of coloured tape. Colour is the wayfinding cue, standing in for icons and words; everything that is not a category or an action stays in a strict grey scale.

Density is that of an office tool: 1px rules dividing lists, tight 3px corners, a single family (Archivo) carrying both the heavy 800 display and the quiet 400 to 600 interface, with tabular figures everywhere because counts and sizes are the proof. Depth is almost absent: one soft offset shadow under the folder sheet and nothing else lifts. Dark mode is the same cabinet in charcoal, never a different world.

The system rejects the gradient-headline, glowing-button, three-icon-card template the page carried before.

**Key Characteristics:**
- One folder sheet per view, with index tabs joined to its top edge.
- Label-maker tapes in flat category colours: tracked uppercase, 2px corners, no bevel or shadow.
- The mark: an ink square with a cobalt circle rising off its top-right corner.
- Cobalt only for primary action, focus, selection and the mark.
- Lists divided by 1px rules instead of boxed cards.
- Archivo 800 display, tabular numerals throughout.

## Colors

A cool neutral cabinet with one cobalt action colour and seven flat pressboard category colours.

### Primary
- **Transmute Cobalt** (signal-cobalt): primary buttons, focus outline, text selection, caret, range and checkbox accents, progress fill, selected thumbnail ring, hovered tool-row titles, and the circle of the mark. Pressed and hovered primary buttons darken to Cobalt Press. Dark mode uses its own pair (dark-signal, dark-signal-press).

### Category (pressboard tapes)
- **Image Violet** (cat-image-violet), **Video Red** (cat-video-red), **Audio Orange** (cat-audio-orange), **Document Navy** (cat-document-navy), **Spreadsheet Green** (cat-spreadsheet-green), **Data Yellow** (cat-data-yellow), **Archive Graphite** (cat-archive-graphite), and **Unfiled Grey** (cat-none) as the fallback. Assigned through a `data-cat` attribute that sets one `--cat` variable; tapes, ledger squares and outline chips all read from it. Identical in light and dark.

### Neutral
- **Steel Ground** (steel-ground / dark-ground): the cabinet behind the sheet, page background.
- **Folder Sheet** (folder-sheet / dark-sheet): the working surface, cards, inputs, active tab.
- **Sheet Recess** (sheet-recess / dark-sheet-recess): drop tray, settings band, thumbnail cards, hover fills, segmented track.
- **Tab Pressboard** (tab-pressboard / dark-tab): inactive index tabs.
- **Rule** and **Rule Strong**: 1px dividers and borders; strong rules for inputs, dashed tray outlines, scrollbars.
- **Ink** and **Slate**: primary and secondary text.
- **Danger** and **OK**: status text, error borders, completed progress fill only.

### Named Rules
**The Filed-Under Rule.** Category colour belongs only to category: tapes, the ledger square beside a category name, outline "to" chips. It never decorates layout, headings or buttons.

**The One Signal Rule.** Cobalt is the only accent for action and state. Status uses Danger and OK as text colour, never as fills on large surfaces.

**The Flat Pressboard Rule.** Category colours are flat fills. No gradients on any colour, anywhere.

## Typography

**Display Font:** Archivo (variable, self-hosted woff2, weights 100 to 900) with ui-sans-serif and system-ui fallbacks
**Body Font:** Archivo
**Label Font:** Archivo, uppercase and tracked

**Character:** One grotesque in two registers: a compressed-feeling 800 with tight negative tracking for headlines, and a plain 400 to 600 for the working interface. Tabular numerals are on for the whole body.

### Hierarchy
- **Display** (800, clamp 2.2 to 3.6rem, line-height 0.98, -0.035em, balanced wrap): one per view, the hero headline. Tool sub-views use a smaller clamp of 1.9 to 2.8rem.
- **Headline** (800, clamp 1.35 to 1.7rem, 1.1, -0.025em): section heads inside the sheet.
- **Title** (700, 1 to 1.1rem): ledger category names, tool card titles, tool panel heads.
- **Body** (400, 15.5px, 1.55): running text; lede at 1.06rem in Slate, capped at 62ch.
- **UI** (600, 0.86 to 0.93rem): buttons, tabs, nav links, file names.
- **Label Tape** (700, 0.72rem, 0.09em, uppercase): text on tapes and the small FROM/TO and fieldset legends (0.08em).

### Named Rules
**The Two-Register Rule.** Weight 800 is reserved for display and section headlines and the wordmark; everything else lives between 400 and 700.

**The Tabular Rule.** Numbers line up: tabular figures stay on globally.

## Layout

A centred 1040px wrap holds the header, the tab strip, the folder sheet and the footer, with a fluid gutter of clamp(12px, 3vw, 32px). The sheet pads clamp(22px, 4vw, 44px) and drops to 20px 16px 24px under 760px. Index tabs are inset 14px further than the gutter so they sit on the sheet's top edge, and scroll horizontally on narrow screens rather than wrap.

Content inside the sheet is left-aligned. Lists are rows divided by 1px top rules (promos, PDF tool list, format ledger, notes, result rows) rather than separate cards. Spacing steps in 4px multiples around 8, 12, 14 and 16px inside components; sections separate by clamp(40px, 6vh, 64px). Grids use auto-fill with minimum track widths (thumbnails 150px, settings 200px). At 760px the queue row reflows to two lines, the ledger and notes stack to one column, tabs tighten to 8px 9px at 0.82rem, and sticky tool action bars hug the sheet edges.

## Elevation & Depth

Flat by default. Depth comes from the folder metaphor: a lighter sheet on a darker ground, a recessed tray, the active tab merging into the sheet.

### Shadow Vocabulary
- **Folder lift** (`0 1px 0 rgb(21 23 28 / 0.04), 0 18px 40px -28px rgb(21 23 28 / 0.45)`; dark: `0 1px 0 rgb(0 0 0 / 0.4), 0 18px 40px -26px rgb(0 0 0 / 0.9)`): only under the folder sheet.
- **Floating control** (`0 1px 3px rgb(0 0 0 / 0.18)`): small icon buttons over thumbnails.
- **Paper page** (`0 2px 12px rgb(0 0 0 / 0.25)`): rendered PDF pages in the viewer.
- **Dialog** (`0 24px 64px -20px rgb(0 0 0 / 0.5)`): the signature dialog.

### Named Rules
**The One Folder Rule.** Only the folder sheet casts a layout shadow. Cards, tabs and rows inside it are flat and separated by rules.

## Shapes

Square-shouldered office stationery. Surfaces, buttons, inputs, tabs and cards share a 3px corner; tapes, ledger squares and segmented options use 2px. Tabs round only their top corners. Borders are 1px solid; drop zones are 1.5px dashed Rule Strong, and the full-page drop overlay is 2px dashed cobalt. No pills, no circles.

## Components

### Buttons
Plain, confident, office-grade.
- **Shape:** 3px corners, 1px border slot.
- **Primary:** Cobalt fill, white 600 text, 9px 16px; big variant 14px 28px at 1.05rem; small 6px 12px.
- **Hover / Focus:** Cobalt Press on hover; 2px cobalt outline offset 2px on focus-visible; 1px press-down on active; 120ms ease-out colour transitions.
- **Ghost:** Folder Sheet fill with Rule border; hover moves to Sheet Recess and Rule Strong.
- **Disabled:** 45% opacity.

### Label Tape (signature)
Every format, file badge and tool label is a tape: a flat fill in its category colour, white 700 uppercase at 0.72rem with 0.09em tracking, 24px minimum height, 2px corners, no shadow or bevel. Data Yellow switches the text to Ink. In the ledger the target ("to") chips become outline tapes: transparent fill, Ink text, a 1px inset ring in the category colour.

### Index Tabs
Tab Pressboard fill, Slate 600 text, 1px Rule border with no bottom edge, top corners rounded. The active tab turns Folder Sheet, Ink, gains 3px extra top padding and covers the sheet's top rule so tab and sheet read as one piece.

### Cards / Containers
- **Folder sheet:** Folder Sheet, 1px Rule, 3px, Folder lift.
- **Card (queue, tool panel):** Folder Sheet, 1px Rule, 3px, no shadow; header bars and action bars split by 1px rules.
- **Tool row (PDF tools list):** a ruled list, not a card grid. Each row has a 1px Rule top border, 14px 4px padding, a flat 34px Document Navy icon tile (2px corners, white 18px stroke icon), a 700 title and a Slate description. On hover the title turns cobalt and is underlined. The list closes with a 1px bottom rule.
- **Thumbnail card:** Sheet Recess, 8px padding; selected state is a cobalt 1px border plus 1px ring and a cobalt check square.

### Inputs / Fields
- **Style:** Folder Sheet fill, 1px Rule Strong border, 3px, 0.92rem text; text inputs 9px 12px up to 420px wide.
- **Focus:** the global 2px cobalt outline.
- **Native controls:** range and checkbox take cobalt via accent-color.
- **Segmented control:** Sheet Recess track with 3px padding; checked option is Folder Sheet with a 1px Rule Strong ring.

### Mark
An ink square with a cobalt circle rising off its top-right corner, set beside the 800 wordmark. The square switches to Paper Ink (#e9ecf1) on dark surfaces. The circle stays cobalt.

### Drop Tray
Sheet Recess, 1.5px dashed Rule Strong, centred column with the big primary button and a Slate hint; a compact row variant once files are queued.

### Queue Row
Grid of tape badge, name with size and status line, a 3px progress bar (cobalt while working, OK when done), the output select, and actions; rows divided by 1px rules.

## Do's and Don'ts

### Do:
- **Do** file every format under a tape in its category colour, set through `data-cat`.
- **Do** keep everything that is not a category or an action in the grey scale.
- **Do** separate list items with 1px Rule top borders inside the sheet, including tool lists.
- **Do** keep tapes and icon tiles as flat fills.
- **Do** use 3px corners on surfaces and controls, 2px on tapes.
- **Do** keep the same token roles in dark mode, swapping only the neutral and status values.

### Don't:
- **Don't** use gradients, glowing buttons or gradient headline text.
- **Don't** add shadows to cards, rows or tabs inside the folder sheet.
- **Don't** use a category colour for anything that is not that category.
- **Don't** use cobalt decoratively; it marks action, focus and selection only.
- **Don't** round anything into pills or circles.
