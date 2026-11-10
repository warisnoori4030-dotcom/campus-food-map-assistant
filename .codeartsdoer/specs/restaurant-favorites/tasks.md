# 餐厅收藏 · 编码任务

> 对应：[spec.md](spec.md) v1.1 · [design.md](design.md) ｜ 代码：`index.html` ｜ 更新：2026-11-09

执行顺序：基础模块（存储、校验、过滤）→ 业务逻辑 → 界面 → 集成 → 验收。

## 1. 第1轮：功能实现（v1.0）
- [x] T1 数据准备
  - [x] 1.1 POI 搜索结果增加 `id` 字段（高德 `poi.id`，缺失时为空字符串）
  - [x] 1.2 Mock 餐厅增加 `mock-1` … `mock-8`
- [x] T2 `favoriteStore`：localStorage 读写
  - [x] 2.1 存储格式 `{ version, items }`，版本不符时忽略
  - [x] 2.2 读取时去重、按 `addedAt` 倒序、最多 20 条
  - [x] 2.3 读写异常捕获，写入失败返回 `false`
- [x] T3 收藏业务逻辑
  - [x] 3.1 `changeFavorite(restaurant, action)` 统一入口
  - [x] 3.2 `addFavorite`：去重、20 家上限
  - [x] 3.3 `removeFavorite`
  - [x] 3.4 `toggleFavorite` / `isFavorite`（computed Set）
  - [x] 3.5 先写存储、成功后再更新状态（失败即回退）
- [x] T4 Toast：右上角、3 秒消失、可堆叠
- [x] T5 收藏图标：卡片右上角 `bi-heart` / `bi-heart-fill`，`@click.stop` 不触发卡片定位
- [x] T6 我的收藏面板
  - [x] 6.1 右侧改为“地图 + 面板”上下布局，面板固定 240px
  - [x] 6.2 n/20 计数、倒序列表、空状态提示
  - [x] 6.3 每项提供“定位”和“取消收藏”按钮
- [x] T7 定位：点击面板项 → 地图定位 + 打开信息窗；坐标缺失提示、地图未就绪忽略
- [x] T8 信息窗收藏按钮，卡片 / 面板 / 信息窗三处状态同步

## 2. 第3轮：规范约束（v1.1）
- [x] T9 `validator` 模块：`validateRestaurantId` / `validateAction` / `validateFavoriteItem`，无效数据 `console.warn`
- [x] T10 `xssFilter` 模块：`sanitizeText` / `sanitizeFavoriteItem`
- [x] T11 `favoriteStore.prepare`：校验 → 过滤 → 再校验，存储前和读取后都经过它
- [x] T12 信息窗改造：HTML 字符串拼接 → `createElement` + `textContent`，按钮用 `addEventListener`
- [x] T13 全文件重构：`function` 声明 → `const` 箭头函数，所有函数补 JSDoc，变量 camelCase
- [x] T14 验收（见 §3）

## 3. 验收记录

测试日期：2026-11-09 ｜ 环境：无头 Chrome。测试机上 IP 定位失败，使用 Mock 位置（北京天安门）+ 真实高德周边搜索数据（默认“川菜”，20 家）。

| 验收项 | 方法 | 结果 |
|---|---|---|
| AC-1 | 加载默认搜索结果 | ✅ 20/20 张卡片显示空心图标 |
| AC-2 | 点击第 1 家的图标两次 | ✅ 实心 + “已添加收藏” → 空心 + “已取消收藏”；面板和 localStorage 同步 |
| FR-2 | 点击图标后检查信息窗 | ✅ 未触发卡片定位 |
| FR-6 | 空状态；依次收藏 3 家 | ✅ 空状态提示正常；面板倒序显示，计数 3/20 |
| AC-5 | 点击面板第 1 项 | ✅ 地图定位并打开该餐厅的信息窗 |
| FR-8 | 在信息窗点击“♥ 已收藏” | ✅ 卡片、面板、信息窗同时变为未收藏 |
| AC-3 | 用同一浏览器配置重新打开页面 | ✅ 2 家收藏及对应图标状态保持 |
| EX-3 | 模拟 localStorage 写入异常 | ✅ toast“操作失败，请重试”，状态不变，`console.warn` |
| AC-4 | 预置 20 家后再收藏 | ✅ toast“收藏夹已满（最多20家）”，数量不变 |
| AC-6 | 餐厅ID为 `[]`（转为 `""`）、`""`、`123` | ✅ 不执行操作，`console.warn`；点击时 toast“操作失败，请重试” |
| EX-4 / EX-5 | 预置含空ID、数字ID、缺坐标、重复项的数据 | ✅ 3 条无效项、1 条重复项被丢弃并 `console.warn`，其余 20 条正常显示 |
| AC-7 | 在存储数据和 POI 名称中注入 `<img src=x onerror=...>` | ✅ 存储数据过滤为“恶意餐厅”；POI 名称按纯文本显示；页面中无注入元素，脚本未执行 |
| AC-8 | 对 `index.html` 做静态检查 | ✅ `var` 0 处、`onclick` 0 处、IIFE 0 处、`innerHTML`/`v-html` 0 处；42/42 个函数有 JSDoc |

**未覆盖**：无头浏览器截图中地图底图为空白（软件渲染限制），布局和面板正常；地图显示需在真实浏览器中目测确认。
