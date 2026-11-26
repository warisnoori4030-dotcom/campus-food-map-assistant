# 最近搜索 · 实现方案

> 对应规格：[spec.md](spec.md) v1.0 ｜ 代码：`index.html` ｜ 更新：2026-11-26

## 1. 现状
- `searchFood()` 读取搜索框关键词并执行周边搜索；搜索按钮、回车、口味速选都调用它。
- 页面加载时 `onMounted` 把关键词设为“川菜”后也调用 `searchFood()`，因此需要把“记录关键词”和“执行搜索”分开，避免默认搜索被记录。

## 2. 模块

| 层 | 模块 | 位置 | 职责 |
|---|---|---|---|
| 基础设施层 | `recentSearchStore` | 脚本顶层 | 关键词过滤（复用 `xssFilter`）、去重入队、localStorage 读写、版本检查 |
| 业务逻辑层 | `addRecentSearch` / `clearRecentSearches` / `pickRecent` | `setup()` 内 | 更新 `recentSearches` ref 并保存 |
| 业务逻辑层 | `searchFood` → `runSearch` | `setup()` 内 | `searchFood` 记录关键词后调用 `runSearch`；`runSearch` 只负责搜索 |
| 表现层 | 最近搜索标签行 | Vue 模板，搜索框下方 | 标签、高亮、清空按钮 |

## 3. 数据模型
键 `campusFoodMap.recentSearches`，值 `{"version":1,"items":["火锅","奶茶",...]}`，最新在前，最多 5 个。

常量：`RECENT_SEARCHES_STORAGE_KEY`、`RECENT_SEARCHES_SCHEMA_VERSION = 1`、`MAX_RECENT_SEARCHES = 5`、`MAX_SEARCH_TERM_LENGTH = 30`。

## 4. 数据流

```
用户搜索（按钮 / 回车 / 口味速选 / 点击标签）
  → searchFood()：trim，为空则返回
  → addRecentSearch(kw)
      → recentSearchStore.normalize：xssFilter 过滤、截断 30 字符（为空则不记录）
      → recentSearchStore.push：移到最前、去重、截断为 5 个
      → recentSearchStore.save（失败只 console.warn）
      → 更新 recentSearches ref
  → runSearch(kw)：周边搜索 + 渲染标记（与原逻辑相同）

页面加载
  recentSearchStore.load() → JSON 解析 → 版本检查 → 逐条 normalize → 去重 → 最多 5 个
  onMounted → runSearch("川菜")（不经过 searchFood，因此不记录）
```

## 5. 设计取舍
- **写入失败仍更新页面**：与收藏不同，最近搜索丢失不影响用户数据，优先保证界面响应；所以不回退、不弹 toast。
- **口味速选也记录**：它是用户主动发起的搜索，记录后行为一致、易于理解。
- **标签用 `<button>`**：可用键盘聚焦和触发；复用 `.chip` 样式，并补充按钮的字体 / 颜色重置。
