# SnapMeal MVP（Merry Shipmas Level 1 用，2026-12-13 备）

单文件 `index.html`，无依赖、无密钥。功能：拍照/上传餐食照片 → 预览 → 分析（当前为演示估算，界面已标注 Demo mode）→ 选份量（半份/常规/大份，营养数值等比换算）→ 点 Add to today 才计入 → 当日汇总与 2000 kcal 目标进度条、单条可删除（localStorage 按本地日期分键，新的一天自动清零；2026-12-13 修复此前跨天不清零的问题，脚本经 node --check 验证）。

## 还差两步（需用户拍板）
1. **选赛道**：先在 app.merryshipmas.com 完成 onboarding 并看 3 个挑战 + 2 个加成，确认 SnapMeal 能否套入；套不进就换题，本骨架弃用或改题。
2. **部署成公开链接**（Level 1 要求）：任选其一，部署动作由用户确认后执行——
   - Vercel / Netlify 拖拽单文件部署（免费，需登录本人账号）；
   - GitHub Pages（需本人仓库）。
   部署后把公开链接填回 app 的 Level 1。

## 接真实识别（Level 2 前）
把 `index.html` 里标 TODO 的演示估算换成对多模态模型的调用；API Key 绝不写进前端文件，走后端/云函数转发，或用活动解锁的额度按其官方方式接入。返回 JSON 字段已定：`{dish,kcal,protein,carbs,fat,tip}`。

## 复用
同一骨架可作睿琪创业营（12 月 19–20 日）SnapMeal Demo 的起点；若入选，黑客松作品建议 12 月 18 日前提交，避免与创业营撞期（提交截止 12 月 20 日 15:59 北京时间）。
