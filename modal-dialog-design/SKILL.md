---
name: modal-dialog-design
description: >-
  弹窗/模态框 UI 设计规范：禁止点击遮罩层关闭。在创建或修改 modal、dialog、drawer、
  uiAlert/uiConfirm/uiPrompt、mask 遮罩层时使用；用户提到弹窗误关、点外面就关闭时必读。
---

# 弹窗设计规则

## 核心规则（必须遵守）

**不可以点击弹窗外区域（遮罩层 / backdrop）就关闭弹窗。**

用户只能通过以下方式关闭：

- 明确的「关闭 / 取消 / 确定」按钮
- 弹窗标题栏右上角 × 按钮
- （可选）Esc 键——仅当产品已有统一 Esc 行为时保持一致

## 禁止写法

```javascript
// ❌ 禁止：点击遮罩关闭
mask.onclick = (e) => {
  if (e.target === mask) mask.classList.remove("show");
};

// ❌ 禁止：在 mask 上绑定关闭逻辑
mask.addEventListener("click", closeModal);
```

## 正确写法

```javascript
// ✅ 遮罩层绑定空处理，防止误触关闭
mask.onclick = () => {};

// 或
mask.addEventListener("click", () => {});
```

弹窗内容区阻止冒泡（若 mask 上有其它逻辑）：

```html
<div class="modal-box" onclick="event.stopPropagation()">
```

## 项目内参考实现

- 有统一弹窗工具则与其行为对齐（遮罩不关闭）
- 各页 mask：注释「禁止点击遮罩层关闭」+ `onclick = () => {}`

## 自检清单

新建或改弹窗时逐项确认：

- [ ] 遮罩层未绑定「点击自身即关闭」
- [ ] 有可见的关闭/取消入口
- [ ] 表单类弹窗：未保存数据不会因误点遮罩丢失
- [ ] 与项目内统一弹窗（如有 `uiAlert` / `uiConfirm` / `uiPrompt`）行为一致
- [ ] 确认文案里的姓名 / 手机 / 身份证 / 邮箱 / 卡号已脱敏（`data-masking`）
- [ ] 操作类按钮是否走二次确认（`action-confirm`），查询/查看没有误加确认

## 说明

遮罩层仅用于视觉聚焦与阻断背景操作，**不是**关闭手势。误触关闭会导致未保存配置丢失、用户挫败感高——此前多次犯错，务必默认采用「仅按钮关闭」。
