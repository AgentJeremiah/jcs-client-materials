# jcs-client-materials — Claude Code Guide

Client-facing retirement education handouts for JCS Agency (Jeremiah Stephen, ChFC). Self-contained
HTML pages meant to be shown on screen and printed to PDF, plus two Word documents.

---

## What This Repository Is

Four deliverables, flat in the repo root. No build system, no package manager, no tests, no
deployment pipeline — the HTML files are opened directly in a browser and the DOCX files are opened
in Word. Nothing here is served from a web host today.

| File | What it is |
|---|---|
| `Risks.html` | *Six Risks That Can Break Any Retirement Plan* — light-theme handout. Six risk cards (Longevity, Market Volatility, Inflation, Healthcare & Long-Term Care, Tax, Legacy), an interactive self-assessment checklist with a scored message, a QR code, and a "Next step" CTA footer |
| `Tools.html` | *The Three Tax-Free Tools* — dark-theme graphic explaining how HECM, life insurance, and retirement accounts work as one coordinated system |
| `framework.docx` | JCS retirement framework document |
| `heloc-hecm.docx` | HELOC vs. HECM comparison |
| `README.md` | One-line description |

Filenames were deliberately shortened from longer originals (`jcssixrisks.html`,
`JCSRetireFramework.docx`, …) — see `git log`. Keep names short and stable; they get linked and
shared.

---

## Conventions

### Single-file pages
Each HTML file is completely self-contained: `<style>` in the head, markup, and a small `<script>`
at the bottom. There is no shared stylesheet or shared JS module, and the two pages deliberately do
**not** look alike — `Risks.html` is a light warm-paper theme, `Tools.html` is dark. Do not try to
unify them into a design system unless asked.

### Styling
Every color, including per-section accents, is a CSS custom property on `:root`, and the
declarations are written compactly (minimal whitespace, several properties per line). Match that
style when editing. Layout is a single centered column (`max-width:640px` on `Risks.html`) with
`@media (max-width:640px)` collapsing grids to one column.

Type: Montserrat for headings, Inter for body, both from Google Fonts. Tabler Icons webfont
(`<i class="ti ti-...">`) supplies the icons.

### Print is a first-class output
Both pages carry a `.print-btn` that calls `window.print()` and a `@media print` block that hides
the button, sets `@page` margins and orientation (`Risks.html` portrait, `Tools.html` landscape),
and applies `break-inside: avoid` to cards so nothing splits across a page. **Any layout change
must be checked in print preview as well as on screen** — these are handed to clients on paper as
often as on a display.

### JavaScript
Vanilla, minimal, and inline. `Risks.html` has exactly two functions — `toggle()` and
`updateScore()` — driving the self-assessment, plus a `QRCode` call wrapped in try/catch that
degrades to a text placeholder when the CDN library is unavailable. Keep new behavior in that
spirit: no framework, no build, graceful failure when a CDN is blocked.

### External dependencies
Loaded from CDNs at runtime, nothing vendored: Google Fonts, `@tabler/icons-webfont` (jsDelivr),
`qrcodejs` (jsDelivr, `Risks.html` only). There is nothing to install.

### Contact details
Both pages carry `Jeremiah Stephen, ChFC · 360-695-4408` and the tagline
`JCS Agency · Withstand & Recover From Life™`. The QR code in `Risks.html` currently points at
`https://jcsagency.com` and is marked in a comment as a placeholder to be replaced with the real
site or scheduling link — confirm the destination with the owner before changing it.

---

## Working On This Repo

There is no build, lint, or test command. To verify a change:

1. Open the file in a browser (`file://` works — all paths are absolute CDN URLs or inline).
2. Check the layout at phone width and at desktop width.
3. Open print preview and confirm the page breaks still land between cards, not through them.
4. For `Risks.html`, click through the checklist and confirm the score bar and message update.

DOCX files are binary — edit them in Word, don't hand-patch them, and don't try to diff them.

---

## Constraints That Matter

**This is client-facing financial education material, and the content is the product.** Wording
about retirement risks, tax treatment, HECM, and life insurance is a compliance surface, not copy
to freely improve. Fix typos and layout freely; route substantive changes to claims, figures,
guarantees, or product descriptions to the owner rather than rewriting them.

**State Farm branding must not appear on these materials.** They are independent educational
assets carrying the agent's name and contact information only — no carrier logos, trademarks, or
branded colors.

**No client data belongs in this repo.** The self-assessment in `Risks.html` is entirely local to
the page and stores nothing; keep it that way. Never commit real client names, figures, or case
details, and never paste them into an AI session.

---

## Related Repositories

- `AgentJeremiah/StratForge` — governance and portfolio OS for this agency's projects; its
  `Projects/CX-001/` lane covers client communication material and `Projects/FPS-002/` covers the
  retirement-planning case engine these handouts support.
- `AgentJeremiah/insurance-lead-forms` — the event booth lead-capture PWA.
