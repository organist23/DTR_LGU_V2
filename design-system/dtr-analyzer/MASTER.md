# Design system: DTR Analyzer

Extracted on 2026-12-01 from the shipped `src/app.css` and `src/dtr-form.css`. It records the current look and is not a redesign. The shipped screens are the baseline. Existing CSS is not restyled to match this file. New UI code uses these tokens.

## Two surfaces

| Surface | Source of truth | Rule |
|---|---|---|
| App screens (sidebar, controls, dialogs, holidays, archived view) | this file | Use the tokens below. No new hex values in components |
| DTR form (`.dtr-form`, CS Form 48), on screen, print, and PDF | `sample_data/Appendix-24-Daily-Time-Record-DTR (1).docx` and `sample_data/actual_raw_hand_writtern_dtr.jpg` | Match the paper form. Black on white. Its fixed values (below) are part of the form, not tokens to replace |

## App tokens (`src/app.css` `:root`)

| Token | Value | Use |
|---|---|---|
| `--bg` | `#f4f5f7` | page background, hover, weekend cells |
| `--panel` | `#ffffff` | top bar, sidebar, dialogs, buttons |
| `--text` | `#1d2330` | body text |
| `--muted` | `#6b7280` | secondary text |
| `--border` | `#d9dce1` | borders and dividers |
| `--accent` | `#1f5fbf` | primary button, focus ring, selected holiday |
| `--accent-soft` | `#e6eefb` | selected employee, holiday cell |
| `--danger` | `#b42318` | error text, destructive buttons |
| `--ok` | `#1a7f37` | success text |

- Font: `'Segoe UI', Arial, sans-serif`, 14px. Headings 16px (top bar, dialogs), 13px uppercase (office names), 11 to 12px for small labels.
- Spacing steps in use: 4, 6, 8, 12, 16, 20px.
- Radius: 6px for controls and calendar days, 8px for dialogs and panels.
- Focus: `2px solid var(--accent)`, offset 1px, on `:focus-visible`.
- Modal backdrop: `rgba(0, 0, 0, 0.3)`.

## Components (reuse before adding)

- Buttons: default, `.primary`, `.danger`, `.link` (icon-sized text button). Disabled at 60% opacity.
- Inputs and selects: 5px 8px padding, 6px radius, `--border`.
- Status text: `.muted`, `.err`, `.ok`.
- Dialog: `.backdrop` + `.dialog` (460px wide), `.field` rows, `.actions` row aligned right.
- Layout: `.topbar`, `.sidebar` (300px), `.preview`, `.controls` (width 8.27in, same as the page).
- Calendar grid: `.calendar` with `.day`, `.weekend`, `.has-holiday`.

## DTR form fixed values (`src/dtr-form.css`)

- Page: A4 portrait, 8.27in × 11.69in, padding 0.5in × 0.7in. Form 5.6in × 10.69in. One form per page.
- Font: Arial, 10pt body, 15pt title, 13pt name, 8 to 9pt captions. Black `#000` text and 1px black rules.
- Adjusted cell: `#fff1b8` tint on screen only, none on paper.
- Late arrival (US-15): `#d00` text on screen, print, and PDF.

## Screen widths

- Desktop window 1280 × 860 (the size `electron/main.js` opens). No phone or tablet layout.
