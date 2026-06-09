# CLAUDE.md — jcs-client-materials

## Purpose

Static repository of client-facing handouts and financial education materials for JCS Agency. No build process, no runtime dependencies, no tests. Files are opened directly in a browser or printed.

## Repository Structure

```
jcs-client-materials/
├── Risks.html        # "Six Risks That Break Retirement Plans" — light-theme handout
├── Tools.html        # "The Three Tax-Free Tools" — dark-theme interactive graphic
├── framework.docx    # JCS Retirement Framework document
├── heloc-hecm.docx   # HELOC vs HECM comparison document
└── README.md
```

## File Naming Convention

Short, lowercase, hyphen-separated. No version numbers in filenames — use git for version history.

- HTML handouts: `<topic>.html` (e.g., `risks.html`, `tools.html`)
- Word documents: `<topic>.docx` (e.g., `framework.docx`, `heloc-hecm.docx`)

## HTML Handout Conventions

All HTML files are self-contained single-page documents. Follow these patterns when creating or editing them:

### Fonts (always loaded from Google Fonts CDN)
- **Montserrat** — headings, labels, buttons, agency name (weights: 400, 500, 600, 700, 800)
- **Inter** — body text, descriptions (weights: 400, 500, 600)

```html
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

### Icons
Tabler Icons webfont (loaded from CDN). Use `<i class="ti ti-<name>"></i>`.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@latest/tabler-icons.min.css">
```

### CSS Architecture
- All colors and spacing tokens defined as CSS custom properties on `:root`
- Compact/minified CSS style — no unnecessary whitespace in property declarations
- Reset applied via `*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}`
- `html` sets font-family, background, and `-webkit-font-smoothing:antialiased`
- `body` sets `max-width` and `margin:0 auto` for centered layout

### Themes
- **Light theme** (`Risks.html`): `--bg: #FAFAF8`, primary brand color `--crimson: #8B0000`, body `max-width: 640px`
- **Dark theme** (`Tools.html`): `--bg: #0F0F0F`, primary accent `--teal: #17B8A0`, body `max-width: 900px`

New handouts should pick one of these themes or introduce a new one following the same CSS variable pattern.

### Color Token Pattern
Each thematic section or risk/tool gets its own set of three CSS variables:
```css
--r1-col:  #1B5FA8;       /* primary text/icon color */
--r1-bg:   rgba(27,95,168,0.07);  /* card background tint */
--r1-bdr:  rgba(27,95,168,0.2);   /* card border */
```

### Optional CDN Libraries
- QR code generation: `https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js` (used in Risks.html)

## Content Guidelines

- **Audience**: Financial planning clients — language should be clear, non-technical, and professional
- **Brand**: JCS Agency — use crimson (`#8B0000` / `#C0392B`) as the primary brand color in light-theme documents
- **Print support**: Handouts intended for printing should include a print button and `@media print` CSS overrides

## Workflow

This repo has no CI/CD. Development workflow:

1. Edit files locally and open in browser to verify appearance
2. For HTML: test both screen layout and print layout (`Ctrl+P` / `Cmd+P`)
3. Commit with a descriptive message
4. Push to the feature branch

## What This Repo Is Not

- No JavaScript framework, bundler, or package manager
- No automated tests
- No server-side code
- Do not add `node_modules/`, `package.json`, or build artifacts
