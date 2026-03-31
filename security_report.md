# 🛡️ 安全审计报告 — 猫咪小恐龙游戏（Cat Runner）

**审计日期**：2026-03-31
**审计人**：Brigitte
**版本**：v1.1

---

## 一、总体评估

| 维度 | 风险等级 | 说明 |
|------|----------|------|
| XSS 风险 | ✅ 低 | Canvas 渲染，无 DOM 注入 |
| LocalStorage 安全 | ⚠️ 中 | JSON.parse 无异常保护 |
| 数据校验 | ⚠️ 中 | 边界条件未校验 |
| 输入安全 | ✅ 低 | 键盘/触摸事件处理规范 |

---

## 二、详细审计

### 2.1 LocalStorage XSS 风险检查

| 存储 Key | 用途 | XSS 风险 | 说明 |
|----------|------|----------|------|
| `cat_dino_sound` | 音效开关 | ✅ 安全 | 仅有 `on`/`off` 两种值 |
| `cat_dino_high_score` | 最高分 | ✅ 安全 | `parseInt` 强制转数字 |
| `cat_dino_total_score` | 累计分 | ✅ 安全 | `parseInt` 强制转数字 |
| `cat_dino_unlocked_skins` | 皮肤解锁 | ✅ 安全 | `JSON.parse` 后校验包含性 |
| `cat_dino_selected_skin` | 当前皮肤 | ✅ 安全 | 有 `SKINS[currentSkin]` 存在性校验 |

**渲染层**：游戏全程使用 Canvas 2D API 绘制，无 `innerHTML`、`document.write` 或动态 `<script>` 插入，**XSS 风险极低**。

**皮肤 Modal**：`buildSkinModal()` 中所有 DOM 元素通过 `createElement` + `textContent` 构建，**无 XSS 风险**。

**Toast 通知**：`t.textContent = msg`，**安全**。

---

### 2.2 LocalStorage 数据校验问题 ⚠️

#### 【中危】`loadSkinData()` 缺少 JSON 异常保护

```javascript
// 第 95 行
function loadSkinData() {
  const unl = JSON.parse(localStorage.getItem('cat_dino_unlocked_skins') || '["orange"]');
  // ...
}
```

**问题**：若用户在 DevTools 中手动将 `cat_dino_unlocked_skins` 改为非 JSON 字符串（如 `abc`），`JSON.parse` 将抛出 `SyntaxError`，游戏立即崩溃，无任何降级处理。

**修复建议**：
```javascript
function loadSkinData() {
  try {
    const raw = localStorage.getItem('cat_dino_unlocked_skins');
    const unl = raw ? JSON.parse(raw) : ['orange'];
    // ...正常逻辑
  } catch (e) {
    // JSON 损坏时回退到默认皮肤
    Object.keys(SKINS).forEach(k => SKINS[k].unlocked = k === 'orange');
  }
}
```

---

### 2.3 游戏内数据校验

#### 【低危】LocalStorage 数值可被任意篡改

**问题**：最高分、累计分存储在 LocalStorage 中，用户可通过 DevTools 直接修改为任意值（如 `Number.MAX_SAFE_INTEGER`）。

**影响**：
- 大量修改最高分不会直接危害游戏逻辑（仅影响显示）
- 累计分异常大可能导致 `totalAllTimeScore >= 1000` 提前解锁奶牛猫

**评估**：纯前端单机游戏，此问题优先级**低**。若后续版本接入后端，需在后端校验。

#### 【低危】`speed` 硬上限可被 score 触发异常

```javascript
speed = Math.min(13, 5 + Math.floor(score / 100) * 0.5);
```

**问题**：`Math.floor(score / 100) * 0.5` 若 `score` 异常大（如 `1e15`），理论上可触发浮点精度问题。

**评估**：当前有硬上限 `13px/帧`，实际风险**极低**。

---

### 2.4 输入验证

#### ✅ 键盘输入（安全）
- 空格键（跳跃）、ESC 键（暂停）：无注入风险，逻辑简单。

#### ✅ 鼠标点击（安全）
- Canvas 点击根据游戏状态路由到 `resetGame()` 或 `cat.jump()`，无用户输入传递到渲染逻辑。

#### ✅ 触摸输入（安全）
```javascript
canvas.addEventListener('touchstart', e => {
  e.preventDefault(); // 正确使用 passive: false
  handleAction();
}, { passive: false });
```
- `preventDefault()` 正确阻止默认行为，防触摸穿透。
- 无触摸坐标注入到游戏逻辑。

---

### 2.5 其他安全问题

#### 【信息】AudioContext 自动播放限制

```javascript
const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
```

**说明**：现代浏览器要求用户交互后才能播放音频。当前代码 `playTone()` 在音效开关关闭时直接 `return`，规避了自动播放限制。**不属于安全漏洞**。

#### 【低危】Service Worker 未实现

PRD 中提到"支持 Service Worker 缓存，可断网运行"，但当前 `index.html` 中**未实现 Service Worker**。不影响当前版本安全，但若未来实现需注意：
- Service Worker 劫持请求风险
- 缓存策略需防恶意缓存投毒

---

## 三、修复建议汇总

| 优先级 | 问题 | 位置 | 修复方案 |
|--------|------|------|----------|
| **中** | `JSON.parse` 无异常保护 | `loadSkinData()` | 加 `try-catch`，回退默认皮肤 |
| 低 | LocalStorage 数值未校验 | 所有 score 存储 | 建议游戏初始化时校验范围 |
| 低 | Service Worker 未实现 | PRD vs 代码 | 后续实现时参考安全实现规范 |

---

## 四、结论

**整体安全评级：🟡 中低风险**

游戏代码整体质量良好，渲染层无 XSS 风险，输入处理规范。主要安全隐患为 `loadSkinData()` 中 `JSON.parse` 缺乏异常保护，可能因用户手动破坏 LocalStorage 数据导致游戏崩溃。建议优先修复该问题。

---
*审计完成 — Brigitte*
