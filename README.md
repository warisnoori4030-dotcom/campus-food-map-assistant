# 校园美食地图助手 · Campus Food Map Assistant

基于 Vue 3 + Bootstrap 5 + 高德地图 JS API 2.0 的校园周边美食推荐页面（单文件 `index.html`）。

## 功能
- IP 定位 + 周边 5 km 餐厅搜索（高德 `/v3/place/around`），距离显示为 850m / 1.2km
- 地图标记聚合、信息窗
- 餐厅收藏（实验 7-2）：收藏 / 取消收藏、localStorage 持久化、20 家上限、“我的收藏”面板、点击定位
- 最近搜索：搜索框下方显示最近 5 个关键词标签，localStorage 持久化，点击标签即可再次搜索

## 运行
直接用浏览器打开 `index.html`（需联网加载 CDN 和高德地图）。

## SDD 规格文档（实验 7-2）
- [spec.md](.codeartsdoer/specs/restaurant-favorites/spec.md) — 需求规格
- [design.md](.codeartsdoer/specs/restaurant-favorites/design.md) — 设计方案
- [tasks.md](.codeartsdoer/specs/restaurant-favorites/tasks.md) — 编码任务与验收记录

### 最近搜索
- [spec.md](.codeartsdoer/specs/recent-searches/spec.md) · [design.md](.codeartsdoer/specs/recent-searches/design.md) · [tasks.md](.codeartsdoer/specs/recent-searches/tasks.md)
