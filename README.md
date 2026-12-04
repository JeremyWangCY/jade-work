# jade-work

两个 agent skill：**把界面问题框出来，把改动质量判出来。**

```text
jade-work/
├── redline/     截图 → 框选 → 评论 → 导出，交给 AI 或人执行
└── judge-me/    Worker 做、Judge 判，只保留经独立评审证明更好的版本
```

## redline

界面走查、设计稿验收、竞品拆解、bug 标注。

打开 `redline/assets/board.html`，把截图拖进去，在图上拖拽画框，框下面直接写评论。AI 提的问题清单也能带定位框一起显示，双方在同一张图上对齐。导出 Markdown 或 JSON，坐标同时给像素和百分比。

单文件、零依赖、不联网。

```
拖拽画框 → 写一句人话 → 导出
```

关键点：**人和 AI 用同一块板子**。AI 生成带框的初版清单，人补充框和评论，导出的东西谁都改得动。

→ [完整说明](redline/SKILL.md) · [数据格式](redline/references/data-format.md)

## judge-me

复杂任务的改进闭环，或 Best-of-N 多方案择优。

- **Worker** 做，交产物和验证证据
- **Judge** 每次在全新上下文里评审，不继承 Worker 对话
- **调度者** 管版本、评分、采纳

Judge 只输出 JSON 评分：分项得分、扣分理由（必须带可定位证据）、建议、阻断性问题、与已采纳基线的 `delta`。只有 `delta > 0` 且无阻断缺陷才采纳。

默认达标线 `0.90`，最多 5 轮；连续两轮增益 < `0.02` 视为收敛。

→ [完整说明](judge-me/SKILL.md)

## 一起用

```text
Worker 交截图
   ↓
Judge 开 redline，把问题框在图上 → 导出 Markdown
   ↓
Judge 按 judge-me 给分，deductions 引用框号
   ↓
Worker 按框改 → 重新截图
   ↓
新一轮 Judge 复用同一套框坐标做前后对比
```

评分说「差多少」，红线圈出「差在哪」。框坐标是跨轮的锚点——同一位置的框改前改后都能对上，比文字描述稳。

## 安装

把 `redline/` 和 `judge-me/` 各自整个目录放进宿主 skill 目录：

| 宿主 | 路径 |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| DeepSeek Harness | `~/.agents/skills/` |
| Cursor / 其他 | 按宿主约定，认 `SKILL.md` 即可 |

`SKILL.md` 顶部的 YAML frontmatter 含 `name` 和 `description`，宿主靠它决定何时加载。

## 单独用 redline

不需要任何 AI：

1. 下载 `redline/assets/board.html`
2. 双击打开（或拖进浏览器）
3. 把截图拖进页面
4. 画框、写评论
5. 导出

浏览器本地运行，图片不上传。

## License

MIT
