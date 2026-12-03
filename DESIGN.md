# Design System — Felipe Laurindo Portfolio & Studio

## Visual World & Surface Mode
- **Surface Mode:** Persuade (50/50 Remote Software Engineering & Independent Product Studio)
- **World:** Architectural Glazing-Bar Ledger (`seed:a5e954a3bd6811be`) — continuous `1px` structural mullions dividing dark petrol-slate panes (or warm mineral limestone panes in light mode), with backlit sage-emerald, warm copper-amber, and oxidised cobalt product bays.

## Color Tokens (`assets/portfolio.css`)
- **Dark Mode (Default):**
  - Canvas: `#091418` (`--bg-canvas`)
  - Primary Pane: `#0E1D23` (`--bg-pane`), Alt Pane: `#11232A` (`--bg-pane-alt`), Elevated: `#152B34`
  - Mullion Borders: `#233B44` (`--mullion`), `#375A67` (`--mullion-strong`)
  - Ink: `#EFF5F2` (`--ink-primary`), `#B5C9C2` (`--ink-secondary`), `#84A097` (`--ink-muted`)
  - Accents: Sage `#8CC094` (fill `#83A988` / ink `#081512`), Amber `#E69D5C`, Cobalt `#72B6E6`
- **Light Mode (`body.light-theme`):**
  - Canvas: `#F2EFE6`, Primary Pane: `#FAF8F2`, Alt Pane: `#F4F0E6`
  - Mullion Borders: `#C7C0B0`, `#878070`
  - Ink: `#112024`, `#2E4348`, `#4E6469`
  - Accents: Sage `#1D5B39` (fill `#1B4F33`), Amber `#944910`, Cobalt `#185380`

## Self-Hosted Typography (`assets/fonts/`)
- **Display:** `Bricolage Grotesque` (600–800)
- **Body:** `Hanken Grotesk` (400–700)
- **Tabular / Technical Metrics:** `JetBrains Mono` (400–600, `tabular-nums`)

## Motion & Interaction Discipline
- **Curves:** `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)` and `--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1)`
- **Press Feedback:** `transform: scale(0.97)` on `:active` across all interactive controls
- **Language Switch:** Blur-masked transition (`filter: blur(2px)`, `opacity: 0.82`) for zero-reload `EN / PT` toggle
- **Pointer Gating:** Hover states gated behind `@media (hover: hover) and (pointer: fine)` and reduced-motion fallbacks under `@media (prefers-reduced-motion: reduce)`
