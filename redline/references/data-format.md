# Data Format

`board.html` reads `window.REVIEW_DATA` from three sources (highest priority first):

1. Explicit `?data=<file>.js` query parameter (opening with no parameter does not auto-probe files, avoiding console 404s)
2. Dropped or selected `.js` / `.json` file on the boot screen (supports `window.REVIEW_DATA = {...}` and standard JSON)
3. Dropped or selected images (auto-generates shots with empty `issues`)

---

## Top-Level Structure

```js
window.REVIEW_DATA = {
  meta: { … },
  shots: [ … ],
};
```

### `meta`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | Yes | Displayed in the topbar and used as part of the `localStorage` key (`redline::<title>`). Changing the title starts a new review record. |
| `lang` | string | No | Board UI language (`"en"` or `"zh"`). Used automatically when neither `?lang=` nor a manual toggle is set; falls back to browser language. |
| `commit` | string | No | Version or commit hash shown in the topbar. |
| `viewports` | string | No | Viewport summary, e.g. `Desktop 1440×900 / Mobile 390×844`. |
| `dir` | string | No | Image directory prefix. Leave empty `""` when images sit next to `board.html`. |

### `shots[]`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Yes | Shot identifier, e.g. `"01"`. Used as prefix for issue IDs; keep stable. |
| `file` | string | Yes | Image filename, or absolute `data:` / `blob:` / `http(s):` URL. |
| `w`, `h` | number | Yes | Native pixel dimensions used to compute exported `px` coordinates. |
| `name` | string | Yes | Display name, e.g. `Dashboard · Overview`. |
| `group` | string | Yes | Sidebar group heading, e.g. `Desktop · Core`. Consecutive shots with the same group share one heading. |
| `invalid` | boolean | No | Flags a bad/mis-captured screenshot with a warning badge. |
| `issues` | array | Yes | Preset issue list (may be empty `[]`). |

### `issues[]`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Yes | Globally unique `<shot>-<letter>` ID, e.g. `01-a`. |
| `sev` | string | Yes | `critical` / `high` / `medium` / `low`. |
| `where` | string | Yes | Target UI control or area. |
| `problem` | string | Yes | What is observed and why it is a problem. |
| `fix` | string | Yes | Concrete fix, ideally with exact values. |
| `b` | number[4] | No | Normalized bounding box `[x, y, w, h]`, all `0–1`. Omit if no overlay box is needed. |
| `alias` | string | No | Points a duplicate occurrence to its primary issue ID. Omit `problem` and `fix` when `alias` is set. |

---

## Normalized Coordinates

`b: [0.42, 0.55, 0.16, 0.05]` means: 42% from left, 55% from top, 16% wide, 5% tall.

Pixel conversion (computed automatically on export):

```text
x_px = round(b[0] * shot.w)    y_px = round(b[1] * shot.h)
w_px = round(b[2] * shot.w)    h_px = round(b[3] * shot.h)
```

In `board.html`, `pxOfBox(shot, b)` returns `{ x, y, w, h }`.

**Always store normalized `0–1` values.** Hardcoded pixels drift across resolutions.

---

## Duplicate Issues (`alias`)

When the same issue appears across multiple screenshots, describe it once:

```js
// Primary issue
{ id: "01-a", sev: "high", where: "Primary action button", problem: "…", fix: "…", b: [0.78, 0.13, 0.20, 0.10] }

// Duplicate occurrence on another shot
{ id: "05-b", alias: "01-a", where: "Detail action button", b: [0.78, 0.13, 0.20, 0.10] }
```

- Aliases draw their own box on the screenshot without duplicating the issue card.
- Accepting the primary issue automatically marks all aliases as accepted.
- Exported Markdown lists aliases under `Also appears in:` with each shot's pixel coordinates.

Use `alias` only when the **same component** causes the **same bug** across pages. If two bugs look similar but require different fixes in different code paths, write two separate issues.

---

## Full Example

```js
window.REVIEW_DATA = {
  meta: {
    title: "Acme Workspace v1.2 · UI Review",
    lang: "en",
    commit: "a1b2c3d",
    viewports: "Desktop 1440×900 / Mobile 390×844",
    dir: "shots/",
  },
  shots: [
    {
      id: "01", file: "d01-dashboard.png", w: 1440, h: 900,
      name: "Dashboard · Empty State", group: "Desktop · Core",
      issues: [
        { id: "01-a", sev: "high", where: "Empty-state block",
          problem: "Vertically centered without subtracting the 56px topbar, so visual weight sits low.",
          fix: "Subtract topbar height from container or offset vertical center by -28px.",
          b: [0.335, 0.470, 0.330, 0.075] },
        { id: "01-b", sev: "low", where: "Header title",
          problem: "Shows only a generic label with no item count or context.",
          fix: "Include count, e.g. 'Projects · 3'.",
          b: [0.070, 0.010, 0.070, 0.050] },
      ],
    },
    {
      id: "05", file: "d05-detail.png", w: 1440, h: 900,
      name: "Project Detail · Top", group: "Desktop · Detail",
      issues: [
        { id: "05-b", alias: "01-a", where: "Right inspector", b: [0.790, 0.300, 0.200, 0.680] },
      ],
    },
  ],
};
```

---

## Export Formats

### Markdown

```markdown
# <meta.title>

- Version: `<meta.commit>`
- Viewports: <meta.viewports>
- Summary: Accepted 3/12, Boxes 5 (with notes 4), Unchecked 9

> Box coordinate format: `Box N @ x,y · w×h px`, origin at top-left of screenshot.

## Desktop · Core

### 01 Dashboard · Empty State
`d01-dashboard.png` (1440×900)

**My Boxes:**

- **Box 1** @ `x216 y180 · 468×216px` (15.0%, 20.0%, size 32.5%×24.0%)
  - Too much whitespace here

**Issue List:**

- [x] `01-a` [HIGH] Accepted — Empty-state block @ `x482 y423 · 475×68px` (33.5%, 47.0%, size 33.0%×7.5%)
  - Problem: …
  - Fix: …
```

All user-drawn boxes are exported (empty notes appear as `(No note)`). Preset issues are exported only when **accepted or commented**; unchecked items are ignored.

### JSON

`{ meta, exportedAt, shots: [{ id, name, group, file, width, height, extra, regions: [{ index, px, norm, note }], issues: [{ id, sev, where, problem, fix, box, px, accepted, note, also }] }] }`

`regions` holds user-drawn boxes and `issues` holds preset items independently. `also` lists duplicate occurrences with their shot ID, filename, normalized box, and pixel coordinates.
