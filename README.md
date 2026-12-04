<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="jade-work: two standalone agent skills — redline for screenshot critique and judge-me for independent review loops">
</p>

<p align="center">

English | [简体中文](README.zh-CN.md)

</p>

# jade-work

Two **standalone** agent skills that you can install and use independently:

- **`redline/`** — Frame UI issues on screenshots, comment inline, and export pixel + percentage coordinates for humans or AI.
- **`judge-me/`** — Worker builds, fresh-context Judge scores in JSON, and only proven improvements are adopted.

---

## redline — Visual Critique Board

Single-file HTML, zero dependencies, runs offline in your browser. Drag and drop screenshots plus `.js`/`.json` data files, or load a preset issue list via `?data=`.

<p align="center">
  <img src="./assets/readme/redline-showcase.png" width="100%" alt="redline review board UI showing shot list on the left, dark canvas stage with dual-ring boxes in the center, and drawn boxes plus issue list on the right">
</p>

- **Human + AI on one board**: AI generates preset bounding-box issues (`A`, `B`, ...); humans draw boxes (`1`, `2`, ... — including nested boxes), write notes, and accept items.
- **Exact coordinates**: Exports Markdown and JSON with both pixel (`x, y, w×h px`) and relative percentage coordinates, plus cross-screenshot `alias` linkage.
- **Readable & bilingual**: Dark canvas stage, `50%–250%` zoom, Light/Dark themes, high-contrast senior-friendly sizing, and live `EN` / `中文` toggle.

→ [Full Skill Guide](redline/SKILL.md) · [Data Format](redline/references/data-format.md)

---

## judge-me — Independent Review Loop

Let the Worker build and the Judge decide; keep only versions proven better by independent review.

<p align="center">
  <img src="./assets/readme/judge-loop.svg" width="100%" alt="judge-me workflow: Worker edits from baseline, fresh-context Judge outputs JSON scores, adoption gate checks positive delta and zero blocking issues, stops on target or convergence, plus Best-of-N parallel selection">
</p>

- **Isolated context**: Every review runs in a fresh Judge context without inheriting Worker chat history, preventing same-context self-bias.
- **Strict adoption gate**: Judge outputs structured JSON only (`dimensions`, locatable `deductions`, `blocking_issues`, `delta`). Changes are adopted only when qualified and reverted otherwise.
- **Convergence & Best-of-N**: Defaults to `0.90` target score, up to `5` modification rounds, and stops on convergence (`< 0.02` gain over 2 consecutive rounds); supports parallel Worker exploration in isolated worktrees.

→ [Full Skill Guide](judge-me/SKILL.md)

---

## Install

Both skills are 100% independent. Copy `redline/` and/or `judge-me/` into your agent host's skill directory:

| Host | Path |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| DeepSeek Harness | `~/.agents/skills/` |
| Cursor / Others | Per host convention (reads `SKILL.md`) |

Each `SKILL.md` includes `name` and `description` in YAML frontmatter for automatic discovery.

## License

MIT
