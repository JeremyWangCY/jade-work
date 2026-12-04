# 数据格式

`board.html` 读 `window.REVIEW_DATA`。三种来源，优先级从高到低：

1. `?data=<文件名>.js` 显式指定（无参打开时不会自动探测同名文件，避免控制台 404）
2. 页面里拖入或选择的 `.js` / `.json` 文件（支持 `window.REVIEW_DATA = {...}` 及标准 JSON）
3. 拖入图片自动生成（无 issues）

---

## 顶层结构

```js
window.REVIEW_DATA = {
  meta: { … },
  shots: [ … ],
};
```

### meta

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `title` | string | 是 | 显示在顶栏，同时是 localStorage 键的一部分。换标题等于换一份评审记录。 |
| `commit` | string | 否 | 版本或 commit，显示在顶栏。 |
| `viewports` | string | 否 | 例如 `桌面 1440×900 / 移动 390×844`。 |
| `dir` | string | 否 | 图片目录前缀。图片和 `board.html` 同级时留空。 |

### shots[]

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | string | 是 | 截图编号，`"01"`。用于拼问题 id，稳定不复用。 |
| `file` | string | 是 | 图片文件名。也接受 `data:` / `blob:` / `http(s):` 绝对地址。 |
| `w` `h` | number | 是 | 图片像素尺寸。导出时的 px 坐标靠它换算，写错坐标就错。 |
| `name` | string | 是 | 截图名称，如 `对话页 · 首屏`。 |
| `group` | string | 是 | 左侧栏分组，如 `桌面 · 对话`。同组连续出现才合并成一组标题。 |
| `invalid` | boolean | 否 | 标记这张截图无效（拍错了），会显示角标。 |
| `issues` | array | 是 | 问题清单，可以是空数组。 |

### issues[]

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | string | 是 | `<截图号>-<字母>`，如 `01-a`。全局唯一。 |
| `sev` | string | 是 | `critical` / `high` / `medium` / `low`。 |
| `where` | string | 是 | 位置，写清是哪个控件。 |
| `problem` | string | 是 | 观察到什么、为什么是问题。 |
| `fix` | string | 是 | 具体怎么改，能落到数值最好。 |
| `b` | number[4] | 否 | 归一化框 `[x, y, w, h]`，全部 0–1。不给就不在图上画框。 |
| `alias` | string | 否 | 重复项指向主条目 id。给了 `alias` 就不要再写 `problem` / `fix`。 |

---

## 归一化坐标

`b: [0.42, 0.55, 0.16, 0.05]` 表示：距左边 42%、距顶部 55%，宽 16%、高 5%。

像素换算（导出时自动做）：

```text
x_px = round(x * w)    y_px = round(y * h)
w_px = round(w * w)    h_px = round(h * h)   // 注意 w 既是归一化宽度也是图片宽，变量名别混
```

实际代码里用 `pxOfBox(shot, b)`，直接给 `{ x, y, w, h }` 像素值。

**只写归一化值。** 写像素会在不同分辨率下错位。

---

## 重复项（alias）

同一问题在多张截图出现时，只写一次描述：

```js
// 主条目
{ id: "01-a", sev: "high", where: "右栏两块大卡", problem: "…", fix: "…", b: [0.78, 0.13, 0.20, 0.10] }

// 别处的同问题
{ id: "05-b", alias: "01-a", where: "右检查器", b: [0.78, 0.13, 0.20, 0.10] }
```

- 重复项只保留定位框，不占问题清单。
- 勾选主条目，所有重复项一起变成已采纳。
- 导出的 Markdown 里，重复项以「同问题也出现于」附在主条目下面，带各自坐标。

哪些情况算重复：同一个组件在多个页面重复出现同样的毛病。**不算**重复：症状相同但改法不同（不同代码位置），那种要各写一条。

---

## 完整示例

```js
window.REVIEW_DATA = {
  meta: {
    title: "Parink v0.4.0 · UI 评审",
    commit: "abef634",
    viewports: "桌面 1524×694 / 移动 390×844 @DPR2",
    dir: "shots/",
  },
  shots: [
    {
      id: "01", file: "d01-library.png", w: 1524, h: 694,
      name: "角色卡库 · 空对话态", group: "桌面 · 库",
      issues: [
        { id: "01-a", sev: "high", where: "主区空态",
          problem: "空态垂直居中在内容区，但顶栏 48px 未计入，视觉重心偏低。",
          fix: "容器高度扣掉顶栏，或把 h1 上移补偿。",
          b: [0.335, 0.470, 0.330, 0.075] },
        { id: "01-b", sev: "low", where: "顶栏标题",
          problem: "只有两个字，无数量、无上下文。",
          fix: "补上数量「角色卡 · 3」。",
          b: [0.070, 0.010, 0.070, 0.050] },
      ],
    },
    {
      id: "05", file: "d05-chat-top.png", w: 1524, h: 694,
      name: "对话页 · 滚到顶部", group: "桌面 · 对话",
      issues: [
        { id: "05-b", alias: "01-a", where: "右检查器", b: [0.790, 0.300, 0.200, 0.680] },
      ],
    },
  ],
};
```

---

## 导出格式

### Markdown

```markdown
# <meta.title>

- 版本：`<meta.commit>`
- 视口：<meta.viewports>
- 统计：采纳 3/12，框 5 个（含评论 4），未处理 9

> 框坐标格式：`框N @ x,y · w×h px`，以截图左上角为原点。

## 桌面 · 库

### 01 角色卡库 · 空对话态
`d01-library.png` (1524×694)

**我圈的框：**

- **框1** @ `x216 y180 · 468×216px`（相对 14.2%, 25.9%，尺寸 30.7%×31.1%）
  - 这里的留白太大

**问题清单：**

- [x] `01-a` [HIGH] 采纳 — 主区空态 @ `x511 y326 · 503×52px`（相对 33.5%, 47.0%，尺寸 33.0%×7.5%）
  - 问题：…
  - 建议：…
```

用户画的所有框都会导出（未写备注的标为 `（无备注）`）；问题清单里只有**勾选过或写过备注**的条目才进导出，不勾选即忽略（暂不改动）。

### JSON

`{ meta, exportedAt, shots: [{ id, name, group, file, width, height, extra, regions: [{ index, px, norm, note }], issues: [{ id, sev, where, problem, fix, box, px, accepted, note, also }] }] }`

`regions` 是你画的框，`issues` 是清单里的条目，两者独立。`also` 列出该问题的重复出现位置及各自像素坐标。
