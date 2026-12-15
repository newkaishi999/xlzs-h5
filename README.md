# 线缆知识助手 · 手机版 H5

**线上地址：https://newkaishi999.github.io/xlzs-h5/**（微信里直接发链接/二维码即可）

## 架构

```
微信浏览器 ── https ──▶ GitHub Pages  (index.html，静态页面)
                        │ fetch / XHR
                        ▼
                Cloudflare Worker  xlzs-proxy   (route: h5.751512.xyz/*)
                        │ 反代 + CORS 白名单
                        ▼
                http://wiki.sd-chat.com  (Zero · 线缆知识助手)
```

| 件 | 位置 |
|---|---|
| H5 页面 | https://github.com/newkaishi999/xlzs-h5 （本仓库，index.html 单文件） |
| GitHub Pages | https://newkaishi999.github.io/xlzs-h5/ |
| 代理 Worker | Cloudflare account → script `xlzs-proxy`，route `h5.751512.xyz/*` |
| 代理地址 | https://h5.751512.xyz （仅放行 Origin = https://newkaishi999.github.io） |
| 原站 | http://wiki.sd-chat.com （未改动） |

## 功能（与原站 Zero 对齐）

| 原站 | H5 |
|---|---|
| 提问 → 流式回答 | ✅ NDJSON 流式，XHR 边收边显示 |
| Markdown 表格 | ✅ 自带渲染 |
| 新建对话 | ✅ 顶部「新对话」 |
| 恢复对话（服务器会话） | ✅ 历史 →「全部会话」 |
| 本机历史 | ✅ 历史 →「本机历史」（localStorage） |
| 模型 / 推理强度 / 模式 / Yolo | ✅ ⚙ 设置 |
| 附件上传 | ✅ 📎 |
| 待办事项 | ✅ 有任务时显示卡片 |
| 工具授权审批 | ✅ 允许一次 / 始终允许 / 拒绝 |
| 思考过程（折叠） | ✅ |
| 复制回复 | ✅ |
| 停止生成 | ✅ |

未搬：管理台（MCP/Skills/Config/频道）与主题切换。
给客户用时可把 `SHOW_SERVER_TAB` 改 `false`，隐藏「全部会话」。

## 改版 / 更新

1. 改本仓库 `index.html`，commit + push 到 main → Pages 自动重建（约 1 分钟）。
2. 改 Worker：改 `worker.js` 后用 Cloudflare API 重传（PUT /accounts/.../workers/scripts/xlzs-proxy，
   文件 part 的 Content-Type 必须是 `application/javascript+module`）。
3. 本地联调：`python dev_server.py`（同源反代 http://127.0.0.1:8787），`node test_e2e.mjs`（线上 E2E）。

## 实测

- 手机视口 390×844 + 微信 UA：加载 1.1s → 点示例问题 → 流式逐段出现（4.7s 起 text 增长）→ 46s 完成 → 自动贴底（scroll gap 0）。
- CORS 白名单：allowed origin 200，其他 origin 403；OPTIONS 预检 204。
- 附件中文名、设置改「推理强度=高」服务端回读一致。
- 测试产生的会话已全部清理（列表回到 247 条）。
