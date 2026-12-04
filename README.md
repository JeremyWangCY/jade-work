<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="jade-work：包含 redline 界面截图框选评审板与 judge-me 独立评审迭代闭环两个独立 Agent Skill">
</p>

# jade-work

两个**完全独立**的 Agent Skill，按需单独安装与使用：

- **`redline/`** — 界面截图框选、评论与坐标导出，让人和 AI 在同一块板子上对齐问题。
- **`judge-me/`** — Worker 执行 + 全新上下文 Judge 评分的改进闭环与 Best-of-N 多方案择优。

---

## redline — 界面框选评审板

单文件 HTML、零依赖、不联网，浏览器本地运行。支持直接拖入或选择截图与 `.js`/`.json` 数据文件，或通过 `?data=` 加载预设清单。

<p align="center">
  <img src="./assets/readme/redline-showcase.png" width="100%" alt="redline 评审板实机界面：左侧截图列表、中间深色画布框选与双环标记、右侧我的框与问题清单">
</p>

- **双向标注**：AI 生成带定位框的初版问题清单，人直接在图上拖拽画框、写评论或勾选采纳。
- **精准坐标**：导出 Markdown 或 JSON 时同时附带像素坐标与百分比定位，并支持跨截图 `alias` 关联。
- **高可读界面**：深色画布舞台、50%–250% 缩放、浅色/深色主题切换与大字号高对比控件。

→ [完整说明](redline/SKILL.md) · [数据格式](redline/references/data-format.md)

---

## judge-me — 独立评审迭代闭环

让 Worker 做，让 Judge 判；只保留经独立评审证明更好的版本。

<p align="center">
  <img src="./assets/readme/judge-loop.svg" width="100%" alt="judge-me 流程：Worker 修改提交 → 全新独立上下文 Judge 输出 JSON 评分 → delta 与无阻断采纳或回退 → 达标或收敛交付，以及 Best-of-N 多分支择优">
</p>

- **上下文隔离**：Judge 每次在全新独立上下文中评审，不继承 Worker 对话，避免同一上下文自改自夸。
- **量化采纳门槛**：Judge 仅输出结构化 JSON（分项分、可定位证据、`blocking_issues`、`delta`）；仅在满足改进条件且无阻断性缺陷时更新基线，否则回退本轮改动。
- **收敛与 Best-of-N**：默认达标线 `0.90`，初版后最多修改 `5` 轮，连续两轮净增益 `< 0.02` 自动收敛；支持多 Worker 独立 worktree 并行探索并由 Judge 统一择优。

→ [完整说明](judge-me/SKILL.md)

---

## 安装

两个 Skill 互不依赖，按需将 `redline/` 或 `judge-me/` 目录复制到宿主 Skill 目录即可：

| 宿主 | 路径 |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| DeepSeek Harness | `~/.agents/skills/` |
| Cursor / 其他 | 按宿主约定，识别 `SKILL.md` 即可 |

每个 `SKILL.md` 顶部的 YAML frontmatter 均包含 `name` 与 `description`，宿主据此决定何时触发。

## License

MIT
