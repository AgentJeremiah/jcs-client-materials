# jcs-client-materials — Claude Code Entry Point

**Last Updated:** 2026-08-06
**Repository:** `AgentJeremiah/jcs-client-materials`
**Default branch:** `main`
**Purpose:** JCS Agency client handouts and financial education materials

---

## ⚠️ Read This First

Everything in this repository is **client-facing financial education material** used in retirement
planning conversations. That single fact drives every rule below.

1. **Content changes are the owner's decision, not yours.** Jeremiah Stephen (ChFC, State Farm Agent)
   authors the substance. You may fix structure, layout, print behavior, accessibility, and broken
   markup. You may not rewrite a claim, soften or strengthen a figure, or add a new strategy without
   an explicit request.
2. **Do not invent numbers.** Statistics, percentages, tax figures, and product mechanics in these
   handouts are the agency's positions. If a figure looks wrong or stale, flag it — do not correct it
   from your own knowledge.
3. **This is regulated-adjacent territory.** The material discusses tax treatment, insurance products,
   home equity conversion, and retirement income. Language that reads as a guarantee, a projection, or
   individualized advice carries real compliance risk. Treat every wording change to a claim as an
   owner decision.
4. **No State Farm branding.** These are independent agency materials. Agent name and contact
   information only — no carrier logos, trademarks, or branded color schemes.
5. **No client data, ever.** These are blank templates. Never commit, paste, or generate a filled-in
   version containing a real person's name, age, balances, or situation.

The owner is non-technical. Use plain English and give one action at a time.

Governance context lives in the separate **StratForge OS** repository
(`AgentJeremiah/stratforge`): this material sits alongside the **FPS-002 (JCS Retirement OS)** and
**CX-001 (Client Experience & Communication Engine)** lanes. CX-001's model is
*draft → human review → manual send through approved channels*; nothing here integrates with a CRM,
carrier system, or client record, and nothing should.

---

## What Is Here

Five files. There is no application, no build, and no dependencies to install.

| File | What it is |
|---|---|
| `Risks.html` | **Six Risks That Can Break Any Retirement Plan** — light-theme, print-first handout. Six risk cards (Longevity, Market Volatility, Inflation, two mid-set risks, Legacy), each with a tagline, a stat, a "What it looks like in real life" panel, and a "Check what applies to you" checkbox set (18 checkboxes total) feeding a coverage score and a next-step block. Includes QR code generation. |
| `Tools.html` | **The Three Tax-Free Tools** — dark-theme presentation piece covering the HECM Line of Credit, a MEC-optimized LIRP, and Roth conversion, plus a combined long-term-care event walkthrough. |
| `framework.docx` | JCS Retirement Framework (Word). |
| `heloc-hecm.docx` | HELOC vs. HECM comparison (Word). |
| `README.md` | One-line description. |

The `.docx` files are binary. Use the `docx` skill to read or edit them — do not attempt to patch the
zip container by hand.

Note the git history is almost entirely renames: these files have been renamed to short, stable,
URL-friendly names (`jcs_six_risks_handout_1.html` → `jcssixrisks.html` → `Risks.html`). **Keep the
current filenames stable** — they are likely referenced from QR codes, printed materials, and links
already in the field. Renaming breaks things you cannot see from inside this repository.

---

## Working On the Handouts

Both HTML files are **single self-contained documents**: one file, inline `<style>`, inline `<script>`,
no shared assets, no build step.

```bash
# Preview locally
python3 -m http.server 8000
# then open http://localhost:8000/Risks.html
```

### Verification checklist

There are no tests. Check these by hand before calling a change done:

1. **Print preview.** These are handouts first, web pages second. Both files carry an `@media print`
   block; `Risks.html` sets `@page{margin:12mm;size:portrait}`, hides the print button, and uses
   `break-inside:avoid` / `page-break-inside:avoid` on every card so no risk splits across pages.
   Any layout change must be re-checked in print preview, not just on screen.
2. **Phone width.** Both are read on a phone during and after client meetings.
3. **Console clean.** `Risks.html` loads `qrcodejs` from a CDN and will log if generation fails.
4. **Checkbox scoring still works** in `Risks.html` — the score block is driven by the 18 `.risk-check`
   inputs.

### Conventions

- **CSS custom properties on `:root` are the design contract.** Each file defines its own complete
  palette; per-item accent colors follow a numbered convention (`--r1-col` / `--r1-bg` / `--r1-bdr`
  through `--r6-*` in `Risks.html`). When adding an item, extend that pattern rather than hardcoding
  a hex value inline.
- **The two files use opposite themes on purpose.** `Risks.html` is light (`--bg:#FAFAF8`) because it
  is printed and marked up by hand. `Tools.html` is dark (`--bg:#0F0F0F`) because it is presented on
  screen. Do not "unify" them.
- **Semantic class names** (`.risk-card`, `.risk-head`, `.risk-stat`, `.risk-what`, `.check-box`).
  Match the existing vocabulary.
- **Typography:** Montserrat (headings) + Inter (body), loaded from Google Fonts. Icons come from the
  Tabler icon webfont (`class="ti ti-check"`).

### Runtime dependencies

Loaded from CDNs at page load, so the handouts need a network connection to render fully:
Google Fonts, `cdn.jsdelivr.net` for `@tabler/icons-webfont` and `qrcodejs`. Adding a new external
dependency means adding a new third party to a client-facing document — get that approved.

---

## Git

```bash
git add <exact paths>          # never `git add -A` or `git add .`
git commit -m "<approved message>"
git push -u origin <branch>
```

Work on the branch you were directed to; do not commit to `main` without the owner asking. There is no
CI, no deployment pipeline, and no automated safety net in this repository — review is the only gate,
so keep diffs small and readable.
