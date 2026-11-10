# 餐厅收藏 · 实现方案

> 对应规格：[spec.md](spec.md) v1.1 ｜ 代码：`index.html`（单文件，Vue 3 + Bootstrap 5 + 高德 JS API 2.0）｜ 更新：2026-11-09

## 1. 现状
- 单页应用，所有代码在 `index.html`：左侧为搜索与结果列表，右侧为地图。
- Vue 3（CDN 全量版，模板直接写在 HTML 中）通过 `setup()` 管理状态；餐厅数据来自高德周边搜索 `/v3/place/around`，失败时使用 Mock 数据。
- 原有餐厅数据没有ID字段，本次需要补上：真实数据使用高德 POI 的 `id`，Mock 数据使用 `mock-1` … `mock-8`。

## 2. 架构与模块

| 层 | 模块 | 位置 | 职责 |
|---|---|---|---|
| 基础设施层 | `validator` | 脚本顶层 | 参数与收藏项校验，无效时 `console.warn` |
| 基础设施层 | `xssFilter` | 脚本顶层 | 文本 XSS 过滤 |
| 基础设施层 | `favoriteStore` | 脚本顶层 | localStorage 读写、版本检查、去重、上限裁剪 |
| 业务逻辑层 | `changeFavorite` / `addFavorite` / `removeFavorite` / `toggleFavorite` / `isFavorite` / `locateFavorite` | `setup()` 内 | 收藏业务规则、状态更新 |
| 表现层 | 收藏图标、我的收藏面板、Toast | Vue 模板 | 渲染与交互 |
| 表现层 | 信息窗收藏按钮 | `buildInfoContent()` | Vue 之外的 DOM，用 `addEventListener` 绑定 |

三个基础模块与 Vue 无关，放在顶层，便于单独测试；业务逻辑需要访问 Vue 响应式状态和地图对象，所以放在 `setup()` 内。

## 3. 数据模型

**FavoriteItem**

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string | 高德 POI ID 或 `mock-N` |
| `name` | string | 已过滤，最长 100 字符 |
| `type` | string | 口味类型（川菜、粤菜…） |
| `avgPrice` | number | 人均（元），取整 |
| `rating` | number | 0–5，保留 1 位小数 |
| `lng` / `lat` | number | 经纬度 |
| `addedAt` | number | 收藏时间戳（毫秒），用于倒序排列 |

**存储格式**：键 `campusFoodMap.favorites`，值 `{"version":1,"items":[FavoriteItem, ...]}`。
- `version` 不符时视为不兼容数据，以空列表启动；以后修改字段时在 `favoriteStore.load()` 中加入迁移逻辑。
- 不保存距离：距离相对于收藏当时的定位，之后会变化。

## 4. 数据流

```
添加 / 取消收藏
点击卡片图标 / 信息窗按钮 / 面板 × 按钮
  → toggleFavorite(restaurant) 或 changeFavorite(restaurant, "remove")
  → validator：餐厅ID、操作类型            （无效 → console.warn + toast“操作失败，请重试”）
  → 业务规则：去重、20 家上限               （已满 → toast“收藏夹已满（最多20家）”）
  → favoriteStore.prepare：校验 → xssFilter → 再校验
  → favoriteStore.save：写入 localStorage   （失败 → 状态不变 + toast“操作失败，请重试”）
  → 更新 favorites ref → toast → 刷新已打开的信息窗

页面启动
favoriteStore.load() → JSON 解析 → 版本检查 → 逐条 prepare → 去重 → 按 addedAt 倒序 → 最多 20 条
```

图标状态：`favoriteIds`（computed Set）由 `favorites` 派生，卡片图标、面板、信息窗都从它读取，因此三处始终一致。

## 5. 接口

| 函数 | 签名 | 说明 |
|---|---|---|
| `changeFavorite` | `(restaurant, action: "add"\|"remove") → boolean` | 统一入口，对应规格 §1.2 的输入 |
| `toggleFavorite` | `(restaurant) → boolean` | 根据当前状态调用 `changeFavorite` |
| `isFavorite` | `(restaurantId: string) → boolean` | 是否已收藏 |
| `locateFavorite` | `(item: FavoriteItem) → void` | 地图定位并打开信息窗 |
| `favoriteStore.load` | `() → FavoriteItem[]` | 读取并清洗存储数据 |
| `favoriteStore.save` | `(items) → boolean` | 写入存储，失败返回 `false` |
| `favoriteStore.prepare` | `(rawItem) → FavoriteItem \| null` | 校验 → 过滤 → 再校验 |
| `validator.validateRestaurantId` | `(id) → boolean` | 非空字符串 |
| `validator.validateAction` | `(action) → boolean` | `add` / `remove` |
| `validator.validateFavoriteItem` | `(item) → boolean` | 全字段校验 |
| `xssFilter.sanitizeText` | `(value, maxLength = 100) → string` | 文本过滤 |
| `xssFilter.sanitizeFavoriteItem` | `(item) → FavoriteItem` | 只保留已知字段并过滤 |

## 6. 布局与样式
- 右侧 `.map-panel` 改为上下布局：`.map-area`（地图，占剩余高度）+ `.fav-panel`（固定 240px，内容滚动）。面板高度固定，地图大小不随收藏数量变化。
- Toast 固定在右上角（顶栏下方），3 秒后消失，可堆叠，最多同时显示 4 条。
- 沿用现有浅色 / 深色主题变量（`--accent` 等）；收藏图标使用 Bootstrap Icons 的 `bi-heart` / `bi-heart-fill`。

## 7. 规范约束增强（v1.1）

| 维度 | 设计 |
|---|---|
| 校验前置 | 所有入口先经过 `validator`：`changeFavorite` 校验ID和操作类型，`favoriteStore.prepare` 校验整条数据 |
| XSS 过滤 | `xssFilter.sanitizeText` 在存储前和读取后各执行一次 |
| 输出安全 | 信息窗原先用 HTML 字符串拼接，餐厅名直接进入 `innerHTML`；改为 `createElement` + `textContent` |
| 事件绑定 | 信息窗按钮使用 `addEventListener`；Vue `@click` 编译为 `addEventListener` |
| 代码风格 | 全文件 `function` 声明改为 `const` 箭头函数，所有函数补 JSDoc，变量 camelCase |

### 设计决策：过滤而不是实体转义
常见做法是存储前把 `<` 转成 `&lt;` 等 HTML 实体。本项目用 Vue `{{ }}` 渲染，Vue 会再转义一次，存进去的实体会原样显示成 `&lt;`、`&amp;`。因此改为存储前**移除**危险字符，输出时再由 Vue 插值和 `textContent` 负责转义：两层防护，也不会出现乱码。
代价：名称中的引号会被去掉（如 `McDonald's` → `McDonalds`）。

## 8. 已知限制
- 收藏只保存在本机浏览器，不跨设备同步。
- Mock 模式下收藏的餐厅（`mock-N`）在切换到真实数据后仍留在面板中，可以正常定位和取消收藏。
- 收藏快照中的评分、人均来自收藏当时的数据，之后不会自动更新。
