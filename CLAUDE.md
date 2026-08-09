# CLAUDE.md — JCS Client Materials

Guidance for Claude Code and other AI assistants working in this repository.

---

## What This Is

Client-facing handouts and financial-education materials for JCS Agency
(Jeremiah Stephen, ChFC). These are **presentation and print deliverables**, not an
application. There is no build system, no dependencies to install, no tests, and no
deployment pipeline.

The audience is prospective and existing clients, in a meeting or with a printed page in
hand. Accuracy, compliance, and print fidelity matter more than anything technical here.

---

## Contents

| File | What it is |
|---|---|
| `Risks.html` | "Six Risks That Break Retirement Plans" — light-theme, **portrait** print handout. Six numbered risk cards, each with its own accent color, plus a checkbox column, an intro, instructions, a QR code, and a footer with contact info and source disclaimer. |
| `Tools.html` | "The Three Tax-Free Tools" — dark-theme, **landscape** print graphic. |
| `framework.docx` | JCS Retirement Framework (Word). |
| `heloc-hecm.docx` | HELOC vs. HECM comparison (Word). |
| `README.md` | One-line repository description. |

Files have been renamed toward short, lowercase, purpose-named forms
(`jcssixrisks.html` → `Risks.html`, `HELOCvsHECMCompare.docx` → `heloc-hecm.docx`). Follow
that convention for anything new. The `.docx` files are binary — Git cannot meaningfully
diff them, so describe `.docx` changes explicitly in the commit message.

---

## How the HTML Handouts Are Built

Each handout is a **single self-contained HTML file**: one `<style>` block, semantic
`div`-based structure, no shared stylesheet and no JavaScript framework. The two files are
independent — they share conventions but no code, so a change to one does not affect the
other.

### Theming

Both files open with a `:root` block of CSS custom properties, and the two use deliberately
opposite palettes:

- `Risks.html` — light: `--bg: #FAFAF8`, `--text: #1A1A18`, accent `--crimson: #8B0000`,
  plus a per-risk color triplet (`--r1-col` / `--r1-bg` / `--r1-bdr` … through `--r6-*`).
- `Tools.html` — dark: `--bg: #0F0F0F`, `--text: #E8E6E0`, accents `--teal: #17B8A0` and
  `--green: #4CAF6E`, each with matching `-bg` and `-bdr` variants.

The `<color>` / `<color>-bg` / `<color>-bdr` triplet pattern is the convention: a solid
accent, a ~7–10% alpha fill, and a ~20–25% alpha border. Follow it when adding an accent,
and change colors by editing the `:root` tokens rather than individual rules.

### Print is the primary target

These are handouts. Both files carry `@media print` and `@page` rules, and **the print
layout is the one that must be right**:

- `Risks.html` — `@page { margin: 12mm; size: portrait }`, with
  `break-inside: avoid; page-break-inside: avoid` on `.risk-card` so a card never splits
  across pages.
- `Tools.html` — `@page { margin: 8mm; size: landscape }`.

Screen-only controls (`.print-btn`) are hidden in print. **Always verify a change through
the browser's print preview, not just on screen** — a change that reflows a card across a
page break is a real defect even if the page looks fine in a viewport.

### External dependencies

Loaded from CDNs, so the pages need a network connection to render as designed:

- Google Fonts — Montserrat (400–800) and Inter (400–600)
- Tabler Icons webfont — pinned to `@latest`
- `qrcodejs@1.0.0` (`Risks.html` only), generating a QR to `https://jcsagency.com`

The `@latest` pin on Tabler Icons means icon rendering can shift without any commit here.
If a handout is going to print in volume, consider vendoring the assets first.

---

## Compliance — Treat as Load-Bearing

This is financial-education material produced by a ChFC. The disclaimers are not
boilerplate; do not remove, shorten, or relocate them out of the printed area.

- **`Risks.html` footer:** "For discussion purposes only. Not financial, tax, or legal
  advice." followed by the source attribution — SSA Actuarial Tables 2022, CDC, AALTCI,
  Genworth Cost of Care Survey 2024, and HUD/FHA HECM program data.
- **`Tools.html` footer:** the agency brand line — "JCS Agency · Jeremiah Stephen, ChFC ·
  360-695-4408 · 4800 NW Camas Meadows Dr. #210, Camas WA 98607 · For discussion purposes
  only · Not financial, tax, or legal advice".

Rules to follow:

1. **Every statistic must carry a cited source.** If you add or change a figure, add or
   update its citation in the footer. Never introduce an uncited number.
2. **Do not invent, update, or extrapolate figures.** If a statistic looks stale, flag it
   for the owner — do not refresh it from memory.
3. **Keep the "not advice" language verbatim** unless the owner directs otherwise.
4. **No State Farm branding.** These are independent materials for the agent; State Farm
   logos, trademarks, and branded design elements must not appear.
5. Contact details, the address, and the ChFC designation are factual claims about a real
   licensed person — change them only when the owner asks.

---

## Working in This Repository

```bash
# No install step. Open a file directly, or serve locally:
python3 -m http.server 8000
```

Verification is manual, and print preview is part of it:

1. Open the changed file in a browser.
2. Check the on-screen layout.
3. **Open print preview** and confirm pagination, orientation, margins, and that no card
   breaks across pages.
4. For color changes, confirm the result is still legible when printed in grayscale.

Conventions to preserve:

- Keep each handout a single self-contained file. Do not add a build step, a framework, or
  a shared stylesheet — these are handed to a designer or printed as-is.
- Match the compact formatting already in the file (minified-ish CSS, one rule per line in
  places). Do not reformat wholesale; it makes real changes unreviewable in the diff.
- Reuse the existing `:root` tokens instead of hardcoding hex values in rules.
- Content changes are the owner's call. Layout, typography, print behavior, and markup are
  where changes here normally belong; rewriting the financial content is not.
