<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="jade-work：包含 redline 界面截图框选评审板与 judge-me 独立评审迭代闭环两个独立 Agent Skill">
</p>

<p align="center">

[English](README.md) | 简体中文

</p>

# jade-work

两个**完全独立**的 Agent Skill，按需单独安装与使用：

- **`redline/`** — 在截图上框选界面问题、原地写评论，并导出像素与百分比坐标供人或 AI 执行。
- **`judge-me/`** — Worker 执行、全新上下文 Judge 独立输出 JSON 评分，只采纳经评审证明更好的版本。

---

## redline — 界面框选评审板

单文件 HTML、零依赖、浏览器本地离线运行。支持直接拖入或选择截图与 `.js`/`.json` 数据文件，或通过 `?data=` 加载预设问题清单。

<p align="center">
  <img src="./assets/readme/redline-showcase.png" width="100%" alt="redline 评审板界面：左侧截图列表、中间深色画布舞台与双环定位框、右侧我的框与问题清单">
</p>

- **人机同板协作**：AI 生成带定位框的初版问题清单（`A`、`B`……）；人直接在图上拖拽画框（`1`、`2`……，支持框内套框）、填写备注并勾选采纳。
- **精确双坐标导出**：导出 Markdown 与 JSON 时同时附带像素坐标（`x, y, w×h px`）与相对百分比，支持跨截图 `alias` 关联。
- **高可读与双语切换**：深色画布舞台、`50%–250%` 缩放、浅色/深色主题、高对比大字号控件，以及顶部 `EN` / `中文` 实时切换。

→ [完整说明](redline/SKILL.md) · [数据格式](redline/references/data-format.md)

---

## judge-me — 独立评审迭代闭环

让 Worker 做，让 Judge 判；只保留经独立评审证明更好的版本。

<p align="center">
  <img src="./assets/readme/judge-loop.svg" width="100%" alt="judge-me 流程：Worker 基于基线修改、全新上下文 Judge 输出 JSON 评分、正 delta 且无阻断时采纳否则回退、达标或收敛停止以及 Best-of-N 多分支择优">
</p>

- **严格上下文隔离**：每次评审都在全新 Judge 上下文中进行，不继承 Worker 对话历史，杜绝同一上下文自改自夸。
- **量化采纳门槛**：Judge 仅输出结构化 JSON（分项得分、可定位 `deductions`、`blocking_issues`、`delta`）；仅在满足改进条件且无阻断性缺陷时更新基线，否则回退本轮改动。
- **收敛与 Best-of-N**：默认达标线 `0.90`，初版后最多修改 `5` 轮，连续两轮净增益 `< 0.02` 自动收敛；支持多 Worker 在独立 worktree 并行探索并由 Judge 统一择优。

→ [完整说明](judge-me/SKILL.md)

---

## 安装

两个 Skill 完全独立，按需将 `redline/` 和/或 `judge-me/` 目录复制到宿主 Skill 目录即可：

| 宿主 | 路径 |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| DeepSeek Harness | `~/.agents/skills/` |
| Cursor / 其他 | 按宿主约定（识别 `SKILL.md`） |

每个 `SKILL.md` 顶部的 YAML frontmatter 均包含 `name` 与 `description`，宿主据此自动发现与加载。

## License

MIT
