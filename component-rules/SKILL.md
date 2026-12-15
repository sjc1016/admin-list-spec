---
name: component-rules
description: >-
  企业管理系统前端组件尺寸与命名统一规则：按钮、输入框、卡片、标签、表格、分页条、弹窗、页签、页头。
  规定每类组件的唯一高度、padding、字号、圆角与稳定 class 名，禁止各页各写一套（按钮 28/32 混用、输入框 30/32 混用、卡片头 padding 不一）。
  设计/改管理系统页面、需求原型 HTML、组件 CSS，或用户提到「组件不统一」「按钮高低不一」「卡片样式不一致」时必读。
  视觉 token 值以 design-tokens 为准，本 skill 只管「组件该用哪一档、叫什么名」。
---

# 组件统一规则（企业管理系统前端）

同一套系统里，同类组件只能有一种写法。本 skill 给每类组件的**唯一档位、实值和稳定 class 名**；颜色/尺寸 token 的定义见 `design-tokens`，对齐见 `table-align`。

## 一、统一档位（跨页不得改）

| 组件 | 唯一档位 | 实值 |
|------|----------|------|
| 页头主按钮（新建 / 评定 / 提交） | `--h-btn-md` | 高 32、字号 `--fz-wh`、padding `0 var(--sp-7)`、圆角 `--radius-md` |
| 筛选区「查询 / 重置」 | `--h-btn-md` | 高 32、字号 `--fz-wh`、padding `0 var(--sp-6)` |
| 表格行内按钮 | `--h-btn-sm` | 高 28、字号 `--fz-wh`、padding `0 var(--sp-5)` |
| 分页条按钮 / 页码 | `--h-btn-sm` | 高 28、字号 `--fz-wh` |
| 弹窗底部按钮 | `--h-btn-md` | 高 32，取消在左、确定在右 |
| 筛选输入框 / 下拉 | `--h-input` | 高 32、字号 `--fz-wh`、padding `0 var(--sp-4)` |
| 表单输入框 | `--h-input` | 高 32；只有主字段可用 `--h-input-lg`（34） |
| 矩阵单元格输入 | `--h-input-sm` | 高 26 |
| 页头标题 | `--fz-page` | 16 / 600 |
| 卡片标题 | `--fz-wh` | 12 / 600 / `--text-secondary` |
| 表格表头 / 正文 | `--fz-wh` | 12；表头 `--text-muted`、正文 `--text-primary` |
| 字段标签 | `--fz-label` | 11 / `--text-muted` |
| 标签 tag | `--fz-label` | 11；`padding: var(--sp-1) var(--sp-3)`；`line-height: var(--lh-dense)` |

**禁止**：同一个页面里出现 28 与 32 两个档的页头主按钮；筛选区用 32、表格行内也用 32；输入框 30 与 32 并存。高度只许写 `var(--h-btn-*)` / `var(--h-input*)`。

## 二、组件与稳定 class

| 组件 | 约定 class | 要点 |
|------|------------|------|
| 主按钮 | `.btn-primary` | 背景 `--accent`、文字 `--text-white`、无边框 |
| 次按钮 | `.btn-ghost` | 白底、`--border-default` 边框、文字 `--text-primary` |
| 小按钮 | `.btn-sm` | **只用于表格行内、分页**，不得用于页头与筛选 |
| 输入 / 下拉 | `.input` / `.select` | 高度走 `--h-input`；focus 边框 `--border-focus`；只读背景 `--bg-input-readonly`。原生 `<select>` 必须挂同一个类，与输入框同高、同边框、同圆角、同内距，右侧用系统箭头；自绘可检索下拉也照此档位画，宽度由 `.w-xxx` 类 + token 给 |
| 数值输入 | `.input.num` | 框内右对齐（见 `table-align`） |
| 卡片 | `.card` + `.card-hd` | 白底、`--radius-lg`、`--border-soft`；卡片头 padding `var(--sp-5) var(--sp-6)` |
| 标签 | `.tag` | 无边框高 19、有边框高 21；不写死颜色，走 `--tag-*` / `--text-tag-*` |
| 表格 | `table.data` | `width:100%`、`border-collapse:collapse`、`font-size: var(--fz-wh)`；`th,td` padding `var(--sp-4) var(--sp-5)`，行高 36 |
| 金额列 | `.amt-col` | 右对齐；只许货币金额列使用 |
| 只读数值列 | `.num` | 只设 `--font-mono`，不设 `text-align` |
| 操作列 | `.col-action` | 表头与单元格同时用，`text-align:center` |
| 分页条 | `.pager` | 整条高 49；左「共 N 条 / 第 x/y 页」，右「每页条数 / 首页 / 上一页 / 下一页 / 跳至 / 跳转」 |
| 页签 | `.tabs` / `.tab` | 高走 `--h-btn-md`，选中态用 `--accent` 下划线或 `--bg-highlight` |
| 弹窗 | `.modal` / `.modal-hd` / `.modal-bd` / `.modal-ft` | 头 44、体 padding `var(--sp-7) var(--sp-8)`、底按钮 32；点遮罩不关闭 |

命名要求：同类组件全站同名；不同用途用修饰类（`.btn-primary.sm` 不新建 `.small-btn`）。禁止用 `nth-child`、内联 `style` 改组件外观。

## 三、跨页一致

- 同一个组件在 5 个页面里必须同高、同 padding、同字号、同圆角。
- **下拉只许一种外观**：原生 `<select>` 与自绘可检索下拉都必须 32 高、1px `--border-default`、`--radius-md`、`padding: 0 var(--sp-4)`、字号 `--fz-wh`、右侧有箭头；同一页面不得混用两种外观；宽度走 token（`--w-filter-*` 或 `:root` 末尾的 `--w-xxx-sel`），不写魔法数。细则见 `searchable-select`。
- 页面专用尺寸只在 `:root` 末尾「页面专用尺寸」区声明（如 `--sp-empty-y`、`--w-qty`），**不得改共用 token 的值**。
- 新加组件先查本表；没有就按现有档位组合，不新造第 4 种高度。

## 四、不同尺寸混排的对齐

- **按钮**：同一行混用 28 / 32 时，容器 `align-items:center` 中线对齐；页头按钮组右缘、筛选「查询+重置」底边与右缘必须与内容区成垂线；禁止顶对齐、禁止 margin 补高度差。
- **卡片**：同排卡片 `align-items:stretch` 等高，卡片头同高、内容 padding 一致；底部操作区 `margin-top:auto` 对齐到底。
- 细则与自检项见 `table-align` 第四、五节，本 skill 不重复。

## 五、侧边导航（父级 / 子级 + 折叠）

系统侧栏菜单统一结构：父级菜单可折叠，子级默认隐藏，点击父级才展开并高亮父级。

| 元素 | 约定 class | 要点 |
|------|------------|------|
| 普通菜单项 | `.side-nav a` | `display:block`、`padding: var(--sp-3) var(--sp-4)`、`--radius-md`、`--fz-wh` |
| 选中项 | `.side-nav a.on` | 背景 `--accent-soft`（或 `--bg-highlight`）、文字 `--text-link-strong`、600 |
| 父级（可折叠） | `.side-nav a.parent` | flex 两端对齐、右侧放箭头 `.caret`；**默认不显示高亮底色** |
| 展开态父级 | `.side-nav a.parent.expanded` | 背景 `--bg-nav-parent`、文字 `--text-link-strong`；箭头旋转 |
| 折叠箭头 | `.side-nav a.parent .caret` | 内容 `›`、`color: var(--text-muted)`；展开时 `transform: rotate(90deg)` |
| 子级容器 | `.side-nav .sub-group` | 默认 `display:none`；加 `.open` 才 `display:block` |
| 子级菜单项 | `.side-nav a.sub` | `padding-left: var(--sp-10)`、文字 `--text-secondary` |
| 子级选中 | `.side-nav a.sub.on` | 背景/文字同 `.on`，600 |

交互规则：

- 点击父级**只做展开/收起**：切换 `.sub-group.open` 与父级 `.expanded`，不跳转、不弹「仅示意」提示。
- 子级默认收起；**当前页在子级下时，该父级默认展开**（`.parent.expanded` + `.sub-group.open`），保证当前项可见。
- 折叠只针对父级；普通菜单项与子级项的点击行为按业务（跳转 / 提示）。
- 箭头用字符 `›` + `rotate(90deg)` 表示展开，不用图片。
- 颜色只用语义 token（`--bg-nav-parent` / `--text-link-strong` / `--text-secondary` / `--text-muted`），禁止硬编码。

## 六、自检

- [ ] 页头主按钮、筛选查询/重置、弹窗按钮是否都 32？
- [ ] 28 是否只出现在表格行内与分页？
- [ ] 输入框是否统一 32（矩阵 26、主字段 34 例外）？
- [ ] 下拉是否同页同款（原生 select 与可检索控件同高同边框同箭头），宽度是否走 token、无魔法数？
- [ ] 同类组件是否全站同名同值，无 30/31/33 等杂项？
- [ ] 卡片头 padding 是否 `10px 12px`，标题 12/600/`--text-secondary`？
- [ ] tag 是否 `2px 6px`、11px、`line-height` dense？
- [ ] 表格 `th,td` 是否 `8px 10px`、行高 36？
- [ ] 分页条是否 49 高，六要素齐？
- [ ] 有没有页面专用尺寸混进共用 token，或把共用 token 改成本页值？
- [ ] 有无 `nth-child` 指定组件样式、内联 style 改外观？
- [ ] 侧栏父子级：父级可折叠、子级默认收起、点击父级才展开并高亮？
- [ ] 当前页在子级下时，父级是否默认展开且子项高亮？