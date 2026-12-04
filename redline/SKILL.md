---
name: redline
description: "Turn UI screenshots into an interactive, box-drawable, commentable, exportable review board for humans and AI. Use for UI audits, design QA, competitor teardowns, and bug markup: capture screenshots, drop them onto the board, draw boxes with notes, and export Markdown or JSON."
---

# Redline

A fixed workflow for UI screenshot review: **draw a box around the issue, write one plain sentence, and export a checklist an AI or engineer can execute directly.**

Humans and AI share the same board. Humans drag boxes and leave comments; AI generates an initial issue list with bounding boxes; both align on the same screenshot and export exact pixel + percentage coordinates.

## When to Use

| Scenario | Workflow |
| --- | --- |
| AI audits a UI and you want an interactive review board | Generate a data file (Section 2), then open the board (Section 3) |
| You already have screenshots for manual review | Drop images directly onto the board (Section 3) — no data file needed |
| Hand off review decisions to another AI to fix | Export Markdown (Section 4) and paste it to the implementer |
| Quick visual markup on a few screenshots | Drop images → draw boxes → comment → export, 100% local in browser |

## 1. Set Up the Board

`assets/board.html` is a single, zero-dependency HTML file. Place it in any folder alongside your screenshots:

```text
my-review/
  board.html          ← copied from this skill's assets/
  board-data.js       ← optional: preset issue list
  shot-01.png         ← screenshots
  shot-02.png
```

Keep images and data files in the same folder as `board.html`. Open via **`file:///` or a local HTTP server** (or drag images/data directly onto the open page).

## 2. Generate a Data File (for AI Audits)

A data file assigns `window.REVIEW_DATA`. See [Data Format](references/data-format.md) for the full spec. Minimal example:

```js
window.REVIEW_DATA = {
  meta: { title: "Acme App v1.0 · UI Review", lang: "en", commit: "abc1234", viewports: "Desktop 1440×900", dir: "" },
  shots: [
    { id: "01", file: "shot-01.png", w: 1440, h: 900, name: "Home · Hero", group: "Desktop",
      issues: [
        { id: "01-a", sev: "high", where: "Primary button", problem: "…", fix: "…", b: [0.42, 0.55, 0.16, 0.05] },
      ] },
  ],
};
```

Key rules:

- **Match the user's language**: Write all user-facing text (`meta.title`, `meta.viewports`, `shots[].name`, `shots[].group`, `issues[].where`, `issues[].problem`, `issues[].fix`) in the user's conversation language, and set `meta.lang` (e.g. `"en"` or `"zh"`) so `board.html` opens in the matching UI language automatically.
- `b` is a normalized box `[x, y, w, h]`, all `0–1` relative to the top-left of the image. Never write pixel values.
- `sev` must be one of `critical` / `high` / `medium` / `low`.
- If the same issue appears on another screenshot, write `{ id: "05-b", alias: "01-a", where: "…", b: [...] }`: keeps its own box without duplicating description; accepted state follows the primary issue.
- Use stable `<shot>-<letter>` IDs (e.g. `01-a`) and never reuse them — exports align on IDs.

## 3. Open the Board

Open `board.html`:

- **With data**: open `board.html?data=board-data.js` explicitly (opening with no query string does not auto-probe `board-data.js`, avoiding console 404s).
- **Images only**: drag PNG/JPG files onto the page or click **Select Images**. Shots are sorted by filename and stored in `sessionStorage` so refresh keeps them.
- **Drop a data file**: drag any `.js` (`window.REVIEW_DATA = {...}`) or `.json` file onto the boot screen, or click **Load Data .js / .json**. Also persisted in `sessionStorage`.

Board controls:

| Action | Result |
| --- | --- |
| Drag on screenshot (even inside an existing box) | Draws a new box and focuses its comment field |
| Click a box or right-pane item | Selects and scrolls to the paired item |
| Hover a box or item | Highlights both sides simultaneously |
| `Delete` | Removes the selected user-drawn box |
| `←` `→` | Previous / next screenshot |
| Toggle **Accept** | Marks a preset issue as accepted (unchecked = ignored) |
| **Extra Notes** | Overall notes for the current screenshot |
| **Fit** / `−` `100%` `+` | Zooms canvas (50%–250%) with exact coordinate mapping |
| Topbar **Dark / Light** & **中文 / EN** | Switches theme (Light default) and UI language (follows `?lang=` → saved toggle → `meta.lang` → browser language) |

All review state auto-saves to `localStorage` under `redline::<title>`. Click **Reset** to clear.

## 4. Export

Click **Export**:

- **Markdown**: human- and AI-readable, including pixel coordinates and relative percentages for every box and preset issue.
- **JSON**: structured output for downstream tooling.

Both pixel and percentage coordinates are exported so the implementer can locate elements at any resolution.

In exported Markdown, all user-drawn boxes are included (empty notes appear as `(No note)`). Preset issues that are neither accepted nor commented are omitted — unchecked means ignored.

## 5. Hand Off to the Implementer

Paste the exported Markdown to the implementing AI or engineer. It provides:

- Severity, target control, problem description, and suggested fix for each accepted issue
- Exact box coordinates (`x216 y180 · 468×216px` and relative `%`)
- Exact user comments verbatim

When comments are brief or the UI is dense, the receiving AI should crop the original screenshot using the exported `x, y, w×h px` rectangle (plus ~16px context padding) before reading it, rather than estimating percentages by eye.

After fixes land, take fresh screenshots and run another redline pass to verify every item is resolved.

## Notes

- **Keep the board standalone**: it is a zero-dependency review tool, not application code.
- Works 100% offline with local files; zip the folder to share a review package.
- `sessionStorage` lasts until the tab closes; export JSON/Markdown to archive long-term.
- Avoid `loading="lazy"` on screenshots — dimensions must load immediately for accurate coordinates.
