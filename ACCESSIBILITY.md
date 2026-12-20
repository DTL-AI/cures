# Accessibility statement

## Commitment

The CURE Survey Dataset aims to be usable by people with disabilities, in line
with WCAG 2.2 AA. Research data about education should not add a barrier to
the people who produce or read it.

## What we do

- **Contrast is computed, not guessed.** Every color role (text on paper, text
  on ink, accents, chart series) is checked against WCAG contrast ratios before
  it ships; the palette roles and their measured ratios are documented in the
  portal design notes.
- **Decorative only, never load-bearing.** Gradients and shadows on these pages are
  decoration; no information is conveyed by color, motion, or position alone, and
  `prefers-reduced-motion` is honored site-wide.
- **Semantic, keyboard-operable pages.** Every page carries a skip link and a visible
  focus ring on all interactive elements. The dataset compare view is a single
  self-contained HTML file: real `<table>` markup for every comparison and native
  `<select>`/`<button>` controls, which are keyboard-operable by default; no hover-only
  affordances.
- **Text equivalents for graphics.** SVG chart marks carry titles, and the
  dataset page restates every charted number in semantic tables (inventory and
  compare views); the raw CSVs remain the authoritative text form.
- **No consent or identity walls.** The survey collection app rejects respondent
  sign-in by default so anonymous participation stays possible for people who
  cannot or prefer not to identify themselves.

## Supported environments

- Current Chrome, Firefox, Safari and Edge on desktop and mobile.
- Any browser with JavaScript for the compare view; the repository CSVs are
  readable without JavaScript at all (plain text tables in `data/`).
- Screen readers: the compare view and portal home are built from semantic
  tables and native controls, which is our baseline for screen-reader support;
  confirmed barriers are treated as bugs (see below).

## Known limitations

- The SVG charts in the dataset portal (Charts section) are decorative summaries;
  their underlying numbers are available as tables on the same page (Block means,
  Compare) and as raw CSVs. If you need a chart in tabular form elsewhere, open an
  issue.
- The survey collection app (Google Forms / Apps Script route) inherits
  Google's accessibility posture; we cannot fix it from this repository.
- Word-label response scales (e.g. Strongly Disagree…Strongly Agree) are mapped
  ordinally for analysis; the mapping is published in each administration's
  `scale_note` so users can re-verify it.

## Reporting a barrier

Open an issue with the label `accessibility`, or email
yuhan.jiang@morgan.edu with the subject line `[cures accessibility]`.
Please include: the page URL, what you expected, what happened, and your
assistive technology (screen reader, magnification, input method). We aim to
respond within 14 days and to treat confirmed barriers as bugs, not requests.