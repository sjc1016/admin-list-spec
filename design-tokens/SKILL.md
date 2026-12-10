---
name: design-tokens
description: >-
  企业管理系统前端的 Design Tokens 三层分级体系：primitive 原子层 / semantic 语义层 / CSS 规则层。
  禁止规则层硬编码颜色、尺寸、圆角、阴影、间距、字号；禁止越级引用 primitive token。
  含跨页统一的 9 级字号、控件高度（按钮 28/32、输入 32）、表格/标签/分页/卡片实值，以及 `:root` 骨架与自检命令。
  设计/改管理系统列表、详情、表单、原型 HTML 时，或用户提到「字号不统一」「颜色不一致」「视觉乱」「规范」时必读。
  本 skill 管所有视觉 token，与 table-align（列对齐）、component-rules（组件尺寸）、list-pagination（分页）等业务层子 skill 互补不重叠。
---

# Design Tokens 三层分级契约（视觉单一真源）

所有企业管理系统前端（后台 / 管理端）原型、生产 HTML/CSS 页面**必须遵守**。禁止规则层出现任何硬编码的 `#hex`、`px`（token 值本身除外）、`rgba()`（shadow primitive 除外）。

> **强制、无例外**：本 skill 没有触发条件，只要交付物含 HTML/CSS（包括列表页、详情页、弹窗、原型、演示页、临时页）就必须执行。业务子 skill（list-page / table-align / list-pagination …）管「做什么」，本 skill 管「视觉怎么落」，两者必须同时跑。未通过第八节自检（五个数全为 0 + `node --check` exit 0）不得交付，也不得以「只是原型 / 先看效果」为由跳过。

## 一、三层架构

```
┌─ L1 PRIMITIVE 原子层 ──────────────────────────────────────────┐
│  职责：存放颜色 hex、尺寸 px、字号 px、阴影 rgba、字族、常量     │
│  命名：--{类别}-{层次}                                         │
│  例： --blue-50, --sp-4, --radius-lg, --fz-hero, --white       │
│  消费：只允许 L2 semantic 层消费                                │
│  禁止：规则层直接 var(--blue-50)                               │
├─ L2 SEMANTIC 语义层 ──────────────────────────────────────────┤
│  职责：给"用途"起名字，不暴露底层类别                          │
│  命名：--{用途}-{修饰}                                         │
│  例： --text-primary, --bg-card, --accent, --table-stripe      │
│  消费：只允许 L3 CSS 规则层、L2 自己互引                        │
│  禁止：在语义层写 #fff、#333 等裸值（裸 white 可用 primitive  --white ）
├─ L3 CSS 规则层 ──────────────────────────────────────────────┤
│  职责：组件视觉实现                                            │
│  写法：.btn-primary { background: var(--accent); }             │
│  允许：只有 var(--semantic-token)                              │
│  禁止：直接写 #hex、px、rgba；禁止 var(--primitive-color-N) 越级
└───────────────────────────────────────────────────────────────┘
```

### 为什么分层

| 场景 | 如果不分层 | 分层后 |
|------|-----------|--------|
| 改品牌蓝从 `#0b6bcb` 到 `#2563eb` | 要搜几百处改 hex | 改 L1 一行，全站联动 |
| 换灰度体系（Ant Design → Tailwind） | 改几十处 `#f5f5f5` | 改 L1 gray 系列值即可 |
| 深色模式 | 每个组件写 dark 覆盖 | L1 换颜色值，组件零改动 |
| 新人写样式 | 想不出该用什么灰 | 语义 token 即文档——`--text-tertiary` 告诉你"最弱辅助文字" |

## 二、命名规范

### 颜色（L1 primitive）

```
--blue-50   #eff6ff   ← 50 最浅（5%灰度）
--blue-100  #dbeafe
--blue-200  #bfdbfe
--blue-400  #93c5fd   ← 400 一般作为 focus ring / soft border
--blue-500  #3b82f6
--blue-600  #1d4ed8
--blue-700  #1e40af   ← 700 一般作为 link / 强文字
--blue-800  #0b4a8f   ← 800 一般作为 KPI 大数字
--blue-900  #0b6bcb   ← 900 作为 primary brand accent
--gray-50   #f8fafc   ← 表头背景 / readonly
--gray-100  #f1f5f9   ← 表格行分隔线
--gray-200  #e2e8f0   ← tag bg / 次级边框
--gray-300  #cbd5e1   ← 默认边框 border-default
--gray-400  #94a3b8   ← text-tertiary / crumbs 分隔
--gray-500  #64748b   ← text-muted / 表头文字
--gray-600  #475569   ← text-secondary
--gray-700  #334155   ← text-tag
--gray-800  #1e293b   ← text-strong（原则公式、图表标题）
--gray-900  #0f172a   ← text-primary
--amber-50  #fffbeb   ← notice bg
--amber-600 #d97706   ← warning left-border
--amber-700 #b45309   ← warning 状态文字
--amber-900 #78350f   ← notice p 正文
--green-200 #dcfce7   ← tag-ok-bg / 标记行 bg
--green-700 #047857   ← success / text-tag-ok
--red-200   #fee2e2   ← border-marked-bg / tag-bad-bg
--red-700   #b91c1c   ← danger / text-tag-bad
--white     #fff
```

### 语义 token（L2）— 前缀即分类

| 前缀 | 用途 | 例子 |
|------|------|------|
| `--bg-` | 背景 | `--bg-page`, `--bg-card`, `--bg-hover` |
| `--text-` | 文字颜色 | `--text-primary`, `--text-muted`, `--text-notice` |
| `--border-` | 边框/outline | `--border-default`, `--border-focus`, `--border-notice-accent` |
| `--accent` / `--accent-soft` | 品牌主色（深浅两档） | 按钮、active 态、图表主色 |
| `--success` / `--warning` / `--danger` | 状态色（仅文字用，背景另开） | tag 文字、abnormal 角标 |
| `--table-` | 表格专用 | `--table-stripe`, `--table-hover`, `--table-mark` |
| `--tag-` + `--text-tag-` | badge / tag 徽章三态 | `--tag-ok-bg`, `--text-tag-warn` |

### 禁止的语义命名

- ❌ `--blue` / `--primary-blue` / `--color1` — 暴露底层类别，换色要改语义层
- ❌ `--big` / `--middle` / `--small` — 语义模糊
- ❌ `--btn-blue-bg` / `--btn-height-32px` — 组件级 token 应该直接引用语义（btn 高是 `--h-btn-md`，颜色是 `--accent`），**除非是组件独有的尺寸常量**
- ❌ 在 L2 写裸 hex —— 裸值只能在 L1 primitive

## 三、字号梯度（L1 → L2 直接引用，9 级唯一）

```
--fz-display 30px  结果页超大数值（评定结果、配方主值等 > hero 的场景）
--fz-hero   18px   KPI 大数字（.kpi .v）、计算器结果主值（.res .ri b）
--fz-page   16px   顶栏页面标题、原型桌面 panel 内 h3、spec h3
--fz-panel  15px   原型桌面/侧栏面板标题（.desk-hd h2, .side h2）
--fz-sec    14px   section h4 标题（.sec-hd h4）、spec h4、图表读法标题（.cr-hd）
--fz-body   13px   需求说明正文 p/ul、顶部 lead 导语、toast 正文
--fz-wh     12px   主力操作尺寸：所有按钮三档 + 表格表头+正文 + 分页条 + 侧导航 + 条件标签 + 图注 + 演示按钮 + 卡片标题
--fz-label  11px   字段标签、tag 徽章、KPI 小标题（.kpi .k/.n）、crumb、提示标签、tip-line、notice chip
--fz-chip   10px   最小角标：表格里「异常」badge 的 i 标签
```

**字号唯一性：** 每层只允许一个 fz token，**不能两个 fz token 同尺寸**。如果 `.btn-sm` 和 `.tag` 都要 12px，按钮用 `--fz-wh`、tag 用 `--fz-label`（11px）——**用尺寸不同来区分层级**，不要重复尺寸。

## 三之二、控件高度与组件实值（跨页必须一致）

| token | 值 | 用在哪 |
|-------|----|--------|
| `--h-btn-sm` | 28px | 仅表格行内按钮、分页条按钮、卡片头小按钮 |
| `--h-btn-md` | 32px | 页头主按钮（新建/评定）、筛选区「查询 / 重置」、弹窗底部按钮 |
| `--h-input` | 32px | 筛选输入框、表单输入框、筛选下拉 |
| `--h-input-sm` | 26px | 矩阵单元格内输入 |
| `--h-input-lg` | 34px | 主表单强调输入（如配方名称） |

组件固定值（写进规则层时直接引用 token，不写裸值）：

- 表格：`th, td { padding: var(--sp-4) var(--sp-5); }`（8px 10px），行高 36px
- tag：`font-size: var(--fz-label); line-height: var(--lh-dense); padding: var(--sp-1) var(--sp-3);`（2px 6px），无边框高 19px、有边框 21px
- 分页条：整条高 49px，左右 padding `var(--sp-5) var(--sp-6)`
- 卡片头 `.card-hd`：padding `var(--sp-5) var(--sp-6)`（10px 12px），标题 `var(--fz-wh)` / 600 / `var(--text-secondary)`
- 纵向块间距：统一 `var(--sp-6)`（12px），不许 10/11/13 混用
- 页码跳转框：宽 `var(--w-jump)`（52px）；每页条数下拉与翻页同一行

## 四、间距（L1 4px 基线）

```
--sp-1   2px    最小 padding（tag pill, chip）
--sp-2   4px    crumb 分隔、tag margin
--sp-3   6px    tip-line margin、pager select padding
--sp-4   8px    常用 padding（td padding、notice gap、principle code padding、chart canvas margin）
--sp-5   10px   notice padding、kpi padding、pager padding、btn-sm padding
--sp-6   12px   btn-ghost padding、chart padding、spec td padding
--sp-7   14px   desk-hd padding、notice pager 元素间距、panel padding
--sp-8   16px   toast padding、topbar padding、spec padding
--sp-9   18px   spec 上边距、notice pager 间距
--sp-10  20px   side-nav a.sub padding-left（缩进等级）
```

## 五、硬规则（10 条）

| # | 规则 | 理由 |
|---|------|------|
| 1 | **L3 CSS 规则层禁止 `#hex`、裸 `px`、直接 `rgba()`** | 违反视觉单一真源，改品牌色要搜几百处 |
| 2 | **L3 禁止 `var(--blue-500)` 越级到 L1 primitive** | 换灰度体系时 semantic 不动，越级会被绕开 |
| 3 | **L2 语义层禁止裸 `#fff`、`#000`（可以写 `var(--white)`）** | 裸值不暴露语义，加 `--white` 收敛 |
| 4 | **L2 semantic token 名不许带颜色类别（`--primary-blue` 禁）** | 换品牌色时语义层零改动 |
| 5 | **同一用途只许一个 token** | 比如"表格表头文字颜色"——只能是 `--text-muted`（table-stripe 背景是 `--table-stripe`，表头用 `text-muted`），不许每个表头单独写一种灰 |
| 6 | **字号梯度不许重复尺寸** | `fz-wh=12px` 已经是主力，tag 若要 12px 就应改成 11px 形成层级 |
| 7 | **L1 不许引用 L2（只能 L2 引 L1）** | 反向引用造成循环依赖 |
| 8 | **JS Canvas / inline-style 必须用 `TOKENS` 对象读值** | Canvas 无 DOM，无法用 `var()`，统一 `getComputedStyle` 读 |
| 9 | **`--font-mono` 不自引用** | 之前踩过的坑：`--font-mono: var(--font-mono)` 是死循环 |
| 10 | **所有 CSS token 声明集中在 `:root {}` 一个块** | 找 token 只翻一处，不要散在 `.box-sizing` 前、`@media` 内 |
| 11 | **`:root` 选择器必须写对**：只能写 `:root {`，**禁止 `:root :root {`** | `:root :root` 永远不匹配，整块 token 失效，页面会退化成无样式纯文本 |
| 12 | **控件高度只许用 `--h-btn-*` / `--h-input*` token** | 禁止在 `.btn`、`input` 上写 `height: 28px`，否则各页高低不一 |

## 六、Good / Bad 示例

### 颜色

```css
/* ❌ Bad: 规则层硬编码 */
.btn-primary { background: #0b6bcb; color: #fff; }
th { color: #64748b; background: #f8fafc; }

/* ❌ Bad: 规则层越级 primitive */
.btn-primary { background: var(--blue-900); }

/* ❌ Bad: 语义层裸值 */
--bg-card: #fff;

/* ✅ Good: 全层 token 化 */
/* L1 */   --blue-900: #0b6bcb; --white: #fff; --gray-500: #64748b; --gray-50: #f8fafc;
/* L2 */   --accent: var(--blue-900); --bg-card: var(--white);
/* L3 */   .btn-primary { background: var(--accent); color: var(--text-white); }
          th { color: var(--text-muted); background: var(--table-stripe); }
```

### 间距

```css
/* ❌ Bad: 硬编码 + 乱尺寸 */
.panel { padding: 9px 11px; border-radius: 8px; }
.btn-sm { padding: 0 10px; height: 28px; }

/* ✅ Good: 走间距 token */
.panel { padding: var(--sp-4) var(--sp-5); border-radius: var(--radius-lg); }
.btn-sm { padding: 0 var(--sp-5); height: var(--h-btn-sm); }
```

### 字号

```css
/* ❌ Bad: 字号层级混乱 */
.kpi .v { font-size: 18px; }
.btn-sm { font-size: 11.5px; }        /* 半像素，不允许 */
.tag { font-size: 12px; }             /* 和按钮同尺寸，层级倒挂 */

/* ✅ Good: 严格走梯度 */
.kpi .v { font-size: var(--fz-hero); }   /* 18px */
.btn-sm { font-size: var(--fz-wh); }      /* 12px */
.tag { font-size: var(--fz-label); }      /* 11px — 比按钮小，层级清晰 */
```

### JS Canvas

```javascript
// ❌ Bad: Canvas 里写死颜色
ctx.strokeStyle = "#0b6bcb";

// ✅ Good: 统一 TOKENS 对象
const _CS = getComputedStyle(document.documentElement);
const T = (n) => _CS.getPropertyValue(n).trim();
const TOKENS = {
  brand:  T('--accent'),          // 从 CSS 读品牌蓝
  fit:    '#dc2626',              // Canvas 专属调色板（非品牌，集中声明）
  grid:   T('--border-soft'),
  gridBg: '#fff',                 // chart 背景色（无 DOM 对应，集中声明）
};
ctx.strokeStyle = TOKENS.brand;
```

## 七、怎么落地新页面

**Step 1：先抄 L1 骨架**（调色板按品牌改，间距/圆角/字号/阴影/控件尺寸直接用统一值）

**Step 2：写 L2 语义层**——别等写完 L3 再补，**边写规则边补语义 token**。碰到新用途（比如 `.notice .nt` 的文字颜色）就先加 `--text-notice-chip: var(--amber-800)`，再在规则层写 `var(--text-notice-chip)`。

**Step 3：写 L3 规则层**——每写一条 CSS rule，先问：这个颜色/尺寸/圆角该走什么语义？想不出来就翻 L2 token 列表，没有就加。

**Step 4：自检**（见下节）

## 八、自检 Checklist（改完必跑）

- [ ] **L3 规则层 `#hex` = 0** （grep `#[0-9a-fA-F]{3,6}` 看是否全在 `:root {}` 内）
- [ ] **L3 规则层 `rgba()` = 0** （同上）
- [ ] **L3 规则层 `var(--primitive-color-N)` = 0** （grep `var(--(blue|gray|amber|red|green)-\d+)` 看是否全在 `:root {}` 内）
- [ ] **L2 裸 `#fff` / `#333` = 0** （grep `--\w+:\s*#` 看是否是 L1 primitive）
- [ ] **`--font-mono` 不自引用** （`--font-mono: var(--font-mono)` 是死循环）
- [ ] **字号无重复尺寸** （每个 `--fz-xxx` 的 px 唯一）
- [ ] **L1 `:root {}` 一个块集中声明** （不要散在别处）
- [ ] **JS Canvas / inline-style 颜色全进了 `TOKENS` 对象** （无散落的 `"#abc"`）
- [ ] **JS TOKENS 对象里的语义颜色（brand/grid/axis）用 `T('--token-name')` 从 CSS 读值** （非品牌专属色 fit/green/purple 可直接写 hex 但必须集中）
- [ ] **JS 语法通过** （`node --check` exit 0）

## 九、快速核对命令（PowerShell）

```powershell
$f = "你的原型文件.html"
$c = [System.IO.File]::ReadAllText($f, [System.Text.Encoding]::UTF8)
$css = (($c -split '<style>')[1] -split '</style>')[0]
$rootEnd = $css.IndexOf('}', $css.IndexOf(':root'))
$rules = $css.Substring(0, $css.IndexOf(':root')) + $css.Substring($rootEnd + 1)

# 规则层硬编码 hex / rgba / 越级 primitive（都应为 0；:root 内的 hex 是预期的，不计）
$h = ($rules | Select-String '#[0-9a-fA-F]{3,6}' -AllMatches).Matches.Count
$r = ($rules | Select-String 'rgba\(' -AllMatches).Matches.Count
$p = ($rules | Select-String 'var\(--(blue|gray|amber|red|green)-\d+\)' -AllMatches).Matches.Count

# 字号梯度重复尺寸（应为 0）
$fz = [regex]::Matches($css, '--fz-[a-z]+:\s*(\d+px)') | ForEach-Object { $_.Groups[1].Value }
$d = ($fz | Group-Object | Where-Object Count -gt 1).Count

# 行内 style 里的颜色（应为 0）
$i = ([regex]::Matches($c, 'style="[^"]*(#[0-9a-fA-F]{3,6}|rgba?\()')).Count

Write-Output ("hex={0} rgba={1} primitive={2} fzdup={3} inline={4}" -f $h, $r, $p, $d, $i)
```

五个数必须全为 0 才算通过；再把 `node --check` 的 exit 0 一起贴进交付说明。

## 十、可复制 Token 骨架（L1 + L2 全量）

**不依赖任何外部文件**——每次新项目直接把下面 `:root {}` 整块复制进 `<style>` 开头，L1 调色板按品牌色改 hex 值，L2 语义层**不许动**（除非项目明确没有表格/tag/code 等组件，可删对应块）。

```css
:root {
  /* ============ L1 PRIMITIVE ============ */

  /* 调色板：brand 蓝（改品牌只动这一组） */
  --blue-25:  #e8f1fc;  --blue-50:  #eff6ff;  --blue-100: #dbeafe;  --blue-200: #bfdbfe;
  --blue-400: #93c5fd;  --blue-500: #3b82f6;  --blue-600: #1d4ed8;  --blue-700: #1e40af;
  --blue-800: #0b4a8f;  --blue-900: #0b6bcb;

  /* neutral 灰阶：唯一 10 级，禁止再插 gray-250 之类中间档 */
  --gray-50:  #f8fafc;  --gray-100: #f1f5f9;  --gray-200: #e2e8f0;
  --gray-300: #cbd5e1;  --gray-400: #94a3b8;  --gray-500: #64748b;
  --gray-600: #475569;  --gray-700: #334155;  --gray-800: #1e293b;
  --gray-900: #0f172a;

  /* status 状态色 */
  --green-50:  #f0fdf4;  --green-100: #ecfdf5;  --green-200: #dcfce7;  --green-300: #86efac;  --green-700: #047857;
  --amber-50:  #fffbeb;  --amber-100: #fef3c7;  --amber-200: #fde68a;  --amber-300: #fca5a5;  --amber-400: #fecaca;
  --amber-600: #d97706;  --amber-700: #b45309;  --amber-800: #92400e;  --amber-900: #78350f;
  --red-50:    #fef2f2;  --red-200:   #fee2e2;  --red-300:   #fecaca;  --red-500:   #ef4444;
  --red-700:   #b91c1c;  --red-900:   #7f1d1d;

  /* 扩展色：等级 / 来源标签专用，集中在此，禁止散落 */
  --lime-100: #ecfccb; --lime-700: #4d7c0f;
  --yellow-100: #fef9c3; --yellow-700: #a16207;
  --orange-100: #ffedd5; --orange-700: #c2410c;
  --purple-100: #ede9fe; --purple-200: #ddd6fe; --purple-700: #6d28d9;
  --indigo-100: #e0e7ff; --indigo-800: #3730a3;
  --violet-600: #7c3aed;

  /* constant 常量 */
  --white: #fff;

  /* 间距：4px 基线（固定不动） */
  --sp-1: 2px;   --sp-2: 4px;   --sp-3: 6px;   --sp-4: 8px;
  --sp-5: 10px;  --sp-6: 12px;  --sp-7: 14px;  --sp-8: 16px;
  --sp-9: 18px;  --sp-10: 20px; --sp-12: 24px; --sp-20: 40px; --sp-30: 48px;

  /* 圆角：5 档（固定不动） */
  --radius-sm: 4px; --radius-md: 6px; --radius-lg: 8px; --radius-xl: 12px; --radius-pill: 999px;

  /* 阴影：4 档（固定不动） */
  --shadow-sm:    0 2px 4px rgba(15, 23, 42, .04);
  --shadow-card:  0 8px 24px rgba(0, 0, 0, .06);
  --shadow-float: 0 8px 24px rgba(0, 0, 0, .18);
  --shadow-modal: 0 24px 60px rgba(15, 23, 42, .28);

  /* 描边宽度 */
  --bw: 1px; --bw-2: 2px; --bw-3: 3px;

  /* 控件高度（固定不动，换控件样式只改这里） */
  --h-btn-sm: 28px; --h-btn-md: 32px; --h-input: 32px; --h-input-sm: 26px; --h-input-lg: 34px;
  --h-side-header: 44px;
  --h-desk-min: 560px; --h-pane-max: 780px; --h-canvas: 190px;
  --h-menu: 220px; --h-pick-list: 220px; --h-dropdown: 180px; --h-result-min: 96px;
  --h-swatch: 14px; --h-chart-swatch: 3px;

  /* 容器宽度 */
  --w-side: 156px; --w-demo: 240px; --w-dialog: 1080px; --w-dialog-sm: 440px;
  --w-action: 176px; --w-jump: 52px; --w-swatch: 14px; --w-result: 260px; --w-ficon: 38px;
  --w-filter-xs: 88px;  --w-filter-sm: 96px;  --w-filter-md: 100px;
  --w-filter-lg: 130px; --w-filter-xl: 140px; --w-filter-mini: 62px;
  --w-filter-emp: 140px; --w-filter-no: 178px;
  --w-flabel: 62px; --w-lab: 66px; --w-tol: 56px;
  --w-idx: 70px; --w-num: 110px;
  --w-sup: 150px; --w-sup-input: 176px;
  --w-mx-input-min: 56px; --w-de-cell-min: 210px; --w-matrix-th: 132px;

  /* 定位偏移 */
  --top-pick: 38px;

  /* 字族（固定不动，除非项目有特定品牌字体） */
  --font-sans: "Microsoft YaHei", "PingFang SC", sans-serif;
  --font-mono: Consolas, "JetBrains Mono", monospace; /* 不许自引用 var(--font-mono) */

  /* 字号梯度：9 级唯一（display > hero > page > panel > sec > body > wh > label > chip） */
  --fz-display: 30px;  /* 结果页超大数值（> hero 的场景） */
  --fz-hero:    18px;  /* KPI 大数字、计算器结果主值 */
  --fz-page:    16px;  /* 顶栏页面标题、panel 内 h3 */
  --fz-panel:   15px;  /* 面板/侧栏标题 */
  --fz-sec:     14px;  /* section h4、图表读法标题 */
  --fz-body:    13px;  /* 需求说明正文、toast */
  --fz-wh:      12px;  /* 主力：所有按钮 + 表格 + 分页 + 导航 */
  --fz-label:   11px;  /* 标签、tag、crumb、提示、KPI 副标题 */
  --fz-chip:    10px;  /* 最小角标 */

  /* 行高：4 档（固定不动） */
  --lh-body: 1.6; --lh-dense: 1.4; --lh-relaxed: 1.75; --lh-tight: 1.25;

  /* 层级 */
  --z-pick: 60; --z-menu: 1000; --z-modal: 1000; --z-toast: 2000;

  /* ============ L2 SEMANTIC ============ */
  /* 语义层引用 primitive；除非明确知道为什么，否则不要改 */

  /* 遮罩 */
  --overlay:      rgba(15, 23, 42, .45);
  --overlay-badge: rgba(255, 255, 255, .7);

  /* 背景 */
  --bg-page:          #f5f6f8;          /* 页面背景（原型通用中性） */
  --bg-card:          var(--white);
  --bg-sub:           #fafbfc;          /* 侧栏 / nav 容器 */
  --bg-subtle:        var(--gray-50);
  --bg-input:         var(--white);
  --bg-input-readonly: var(--gray-50);
  --bg-hover:         #f8fbff;          /* 表格行 hover */
  --bg-highlight:     var(--blue-50);   /* active 态、选中态、强调 */
  --bg-marked:        var(--green-100); /* 标记行 / 异常行高亮 */
  --bg-toast:         var(--gray-900);
  --bg-notice:        var(--amber-50);
  --bg-notice-chip:   var(--amber-100);
  --bg-chip-blue:     var(--blue-50);
  --bg-nav-parent:    #f1f7ff;          /* nav 分组项 */
  --bg-code:          #eef2f7;
  --bg-code-spec:     var(--gray-100);
  --bg-error:         var(--red-50);
  --bg-overlay:       var(--overlay);
  --bg-empty:         #fcfdff;
  --bg-matrix-th:     #fcfdfe;
  --bg-badge:         var(--overlay-badge);
  --bg-danger-soft:   var(--red-50);
  --bg-success-soft:  var(--green-50);
  --bg-pane:          var(--gray-50);

  /* 文字 */
  --text-primary:      var(--gray-900);
  --text-body:         var(--gray-700);
  --text-secondary:    var(--gray-600);
  --text-muted:        var(--gray-500);   /* 表头文字 */
  --text-tertiary:     var(--gray-400);   /* 辅助说明、图注底部 */
  --text-quaternary:   var(--gray-300);   /* crumb 分隔符 */
  --text-strong:       var(--gray-800);   /* 原则公式、图表标题、spec h4 */
  --text-white:        var(--white);
  --text-link:         var(--blue-700);
  --text-link-strong:  var(--blue-600);
  --text-brand:        var(--blue-900);   /* primary accent 文字色 */
  --text-nav-on:       var(--blue-600);
  --text-kpi-num:      var(--blue-800);   /* KPI 大数字 */
  --text-notice:       var(--amber-900);  /* notice 正文 */
  --text-notice-chip:  var(--amber-800);  /* notice 标签 */
  --text-danger-strong: var(--red-900);

  /* 边框 */
  --border-default:       var(--gray-300);
  --border-soft:          var(--gray-200);
  --border-focus:         var(--blue-400);
  --border-error:         var(--amber-300);
  --border-ok:            var(--green-300);
  --border-warn:          var(--amber-400);
  --border-success:       var(--green-300);
  --border-danger:        var(--red-300);
  --border-chip-blue:     var(--blue-200);
  --border-marked:        var(--amber-400);
  --border-marked-bg:     var(--red-200);
  --border-notice:        var(--amber-200);
  --border-notice-accent: var(--amber-600);
  --border-demo-active:   var(--blue-400);
  --focus-ring:           var(--blue-200);

  /* 状态 */
  --accent:      var(--blue-900);   /* 按钮、active、图表主色 */
  --accent-soft: var(--bg-highlight);
  --success:     var(--green-700);
  --warning:     var(--amber-700);
  --danger:      var(--red-700);

  /* 表格 */
  --table-stripe:    var(--gray-50);
  --table-row-line:  var(--gray-100);
  --table-hover:     var(--bg-hover);
  --table-mark:      var(--bg-marked);
  --table-highlight: var(--bg-highlight);

  /* 标签 */
  --tag-bg:        var(--gray-200);
  --tag-ok-bg:     var(--green-200);
  --tag-warn-bg:   var(--amber-100);
  --tag-bad-bg:    var(--red-200);
  --tag-base-bg:   var(--indigo-100);
  --tag-none-bg:   var(--gray-100);
  --tag-l1-bg:     var(--lime-100);
  --tag-l2-bg:     var(--yellow-100);
  --tag-l3-bg:     var(--orange-100);
  --tag-src-auto-bg:       var(--blue-25);
  --tag-src-auto-border:   var(--blue-200);
  --tag-src-manual-bg:     var(--purple-100);
  --tag-src-manual-border: var(--purple-200);
  --text-tag:        var(--gray-700);
  --text-tag-ok:     var(--green-700);
  --text-tag-warn:   var(--amber-800);
  --text-tag-bad:    var(--red-700);
  --text-tag-base:   var(--indigo-800);
  --text-tag-l1:     var(--lime-700);
  --text-tag-l2:     var(--yellow-700);
  --text-tag-l3:     var(--orange-700);
  --text-tag-src-auto:   var(--blue-600);
  --text-tag-src-manual: var(--purple-700);

  /* 图表 */
  --chart-series-black: var(--violet-600);
  --chart-threshold:    var(--red-500);
  --chart-grid:         var(--bg-code);

  /* ---- 页面专用尺寸：仅本页使用，值不参与跨页共享（如 --sp-empty-y、--w-qty） ---- */
}
```

新项目步骤：

1. 直接复制上面整块进 `<style>` 开头，**确认选择器是 `:root {`，不是 `:root :root {`**
2. L1 调色板：按品牌改 `--blue-*` 一组 hex（或换成其他品牌色）
3. L1 其他（gray 系列、status、扩展色、sp、radius、shadow、bw、h-*、w-*、fz、lh、z）**原样保留**
4. L2 语义层 **原样保留**；本页独有尺寸只在 `:root` 末尾「页面专用尺寸」区追加，不改跨页共用的值
5. 写规则层时只引用 `var(--semantic-token)`，禁止越级、禁止硬编码
6. 改完跑第九节自检，五个数全 0 才算完成
