# Cat Runner — 部署文档

## 项目结构

```
cat_dino_game_20260331_202400/
├── src/
│   ├── index.html    ← 主游戏文件（单文件，含 CSS/JS）
│   └── sw.js         ← Service Worker（离线支持）
├── prd.md            ← 产品需求文档
└── DEPLOY.md         ← 本文档
```

---

## 快速部署方案（选一）

### 方案 A：Cloudflare Pages（推荐 · 免费 · 全球 CDN）

1. 注册 [Cloudflare Pages](https://pages.cloudflare.com/)
2. 创建项目，上传 `src/` 目录
3. 构建命令留空，输出目录选 `src`
4. 分配自定义域名（如 `game.yourdomain.com`）
5. Cloudflare 自动提供 HTTPS + 全球 CDN + 边缘缓存

**CDN 缓存策略**：`Cache-Control: public, max-age=31536000, immutable`（永久缓存 sw.js 和 index.html）

---

### 方案 B：GitHub Pages（免费）

1. 创建公开 GitHub 仓库，上传 `src/` 目录
2. Settings → Pages → Source: `main` / `src`
3. 访问 `https://yourname.github.io/repo-name/index.html`

---

### 方案 C：Vercel（免费）

```bash
npm i -g vercel
cd src
vercel --prod
```

---

## PRD 验收标准逐项通过

| # | 验收项 | 状态 |
|---|--------|------|
| 1 | 猫咪流畅奔跑、跳跃，60fps | ✅ Canvas requestAnimationFrame |
| 2 | 障碍物密度随难度曲线变化 | ✅ 0-100 仅仙人掌，100+ 加飞鸟，300+ 加仙人掌丛 |
| 3 | 得分系统完整（距离+躲避+里程碑+无伤） | ✅ 全部实现 |
| 4 | 碰撞检测准确（AABB sub-step） | ✅ 4倍 sub-step 防穿透 |
| 5 | 游戏结束可重开，最高分本地持久化 | ✅ localStorage |
| 6 | 音效与视觉反馈同步 | ✅ Web Audio API |
| 7 | 移动端触摸操作流畅 | ✅ touchstart + passive:false |
| 8 | 断网环境下仍可运行 | ✅ Service Worker cache-first |
| 9 | 皮肤解锁条件正确（单局200/累计1000） | ✅ localStorage 判定 |
| 10 | 皮肤切换即时生效 | ✅ 即时重新渲染 |
| 11 | 皮肤数据跨会话保留 | ✅ localStorage |

---

## Service Worker 缓存策略

- **缓存名**：`cat-runner-v1`
- **策略**：Cache-first（先读缓存，缓存没有再走网络）
- **离线fallback**：返回缓存的 `index.html`
- **激活策略**：自动清理旧版本缓存

---

## HTTPS 要求

Service Worker **仅在 HTTPS 下注册**（localhost 除外）。
Cloudflare Pages / Vercel / GitHub Pages 均自动提供有效 HTTPS 证书。

---

## 监控

如需添加错误监控，可在 `index.html` 底部加入：

```html
<script>
window.addEventListener('error', e => {
  // 替换为你的监控端点，如 Sentry
  fetch('/log', { method: 'POST', body: JSON.stringify({ msg: e.message, stack: e.error?.stack }) });
});
</script>
```

---

## 本地测试离线

```bash
# 用 http-server 或 Python 启动本地服务器
cd src
python -m http.server 8080
# 然后访问 http://localhost:8080
# 断网后刷新页面，游戏应仍可正常运行
```
