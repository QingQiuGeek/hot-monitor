# Hot Monitor 产品需求文档（PRD）

## 1. 文档信息

- 产品名称：Hot Monitor（热点监控工具）
- 文档版本：v1.0
- 更新时间：2026-04-18
- 文档目的：沉淀当前版本完整产品设计，统一产品、前端、后端、运维认知，并为后续迭代提供基线。

---

## 2. 产品概述

### 2.1 背景与问题

AI 领域信息更新快、噪声大。目标用户（如技术博主、内容创作者、研究者）需要：

1. 持续追踪某些关键词对应的新动态。
2. 从多个平台汇聚信息，不依赖单一来源。
3. 对内容真实性与相关性做初筛，减少手工甄别成本。
4. 在有高价值热点时获得实时提醒。

### 2.2 产品定位

一个“多源抓取 + AI 甄别 + 实时通知”的轻量热点监控系统。

### 2.3 目标用户

1. AI 方向内容创作者
2. 技术社区运营人员
3. 对某些关键词有持续监控需求的个人开发者

### 2.4 核心价值

1. 自动化：按周期自动运行热点检查。
2. 多源覆盖：国际与中文平台混合抓取。
3. 智能过滤：AI 判断真假、相关性、重要程度。
4. 实时触达：Socket.IO 实时通知，邮件高优先级补充通知。

---

## 3. 产品范围（当前版本）

### 3.1 In Scope（已实现）

1. 关键词管理：增删改查、启停监控。
2. 热点采集：Twitter / Bing / Hacker News / 搜狗 / Bilibili / 微博。
3. 账号识别与补充抓取：针对关键词尝试识别平台账号并补充内容。
4. AI 分析：
   - Query Expansion（关键词扩展）
   - 关键词预匹配
   - 真伪判断（isReal）
   - 相关性评分（relevance）
   - 重要程度分级（importance）
   - 摘要生成（summary）
5. 热点数据持久化：SQLite + Prisma。
6. 热点筛选与排序：来源、重要程度、时间范围、真实性、关键词、排序字段。
7. 通知中心：通知记录查询/已读/清空。
8. 实时推送：按关键词房间推送热点 + 全局通知事件。
9. 手动触发检查：提供 API 立即运行一次热点检查。

### 3.2 Out of Scope（当前未完整实现）

1. 多租户/用户体系。
2. 权限与角色管理。
3. 集群化任务调度与分布式锁。
4. 完整可视化告警策略（阈值自定义、静默规则）。
5. 全面可观测体系（链路追踪、指标看板、告警平台集成）。

---

## 4. 业务流程设计

### 4.1 端到端主流程（系统视角）

1. 定时任务触发（默认每 30 分钟）或手动触发。
2. 读取所有激活关键词。
3. 对每个关键词：
   - 账号检测与账号内容抓取
   - 关键词扩展（Query Expansion）
   - 多数据源并行抓取
   - 聚合结果
   - 去重 + 新鲜度过滤 + 来源优先级排序
4. 对候选内容逐条处理（串行）：
   - URL+source 去重检查（数据库）
   - 关键词预匹配
   - AI 分析
   - 阈值过滤（真实性、相关性、关键词提及规则）
5. 对通过项：
   - 保存 hotspot
   - 创建 notification
   - WebSocket 推送
   - 高重要级别发送邮件
6. 任务结束，输出统计日志。

### 4.2 数据处理规则（关键）

1. 新鲜度过滤：默认保留 7 天内内容（无发布时间的搜索结果暂保留）。
2. 来源优先级：Twitter > Weibo > Bilibili > HackerNews > Sogou > Bing > Google > DuckDuckGo。
3. 处理配额：Twitter 15 条 + 其他来源 10 条（单关键词一次任务上限 25 条）。
4. 去重约束：Hotspot 使用 `@@unique([url, source])`，并在代码侧先查重。
5. AI 阈值：
   - `isReal = false` 直接过滤。
   - `relevance < 50` 过滤。
   - 若 `keywordMentioned = false` 且 `relevance < 65` 再次过滤。

---

## 5. 功能设计

## 5.1 关键词管理

### 功能目标

让用户定义监控对象，并控制关键词是否参与周期任务。

### 核心能力

1. 列表查询（含热点数量统计）。
2. 新建关键词（可带 category）。
3. 编辑关键词文本、分类、启用状态。
4. 删除关键词。

### 主要接口

1. `GET /api/keywords`
2. `GET /api/keywords/:id`
3. `POST /api/keywords`
4. `PUT /api/keywords/:id`
5. `DELETE /api/keywords/:id`

---

## 5.2 热点列表与搜索

### 功能目标

提供热点信息浏览与检索，支持多维筛选和多排序策略。

### 核心能力

1. 热点分页查询。
2. 多条件筛选：来源、重要程度、关键词、真实性、时间范围。
3. 多排序：
   - 最新发现（createdAt）
   - 最新发布（publishedAt）
   - 重要程度（importance）
   - 相关性（relevance）
   - 热度综合（hot）
4. 手动搜索（临时检索）
5. 热点统计：总量、今日新增、紧急数、来源分布。

### 排序规则定义

1. `relevance`：直接按数值排序。
2. `importance`：`urgent > high > medium > low`。
3. `hot` 计算公式：

$$
hot = likes \times 10 + retweets \times 5 + \log_{10}(\max(views, 1)) \times 2
$$

### 主要接口

1. `GET /api/hotspots`
2. `GET /api/hotspots/:id`
3. `GET /api/hotspots/stats`
4. `POST /api/hotspots/search`

---

## 5.3 通知中心

### 功能目标

实现“实时提醒 + 历史追溯”。

### 核心能力

1. 通知列表分页。
2. 未读统计。
3. 单条已读、全部已读。
4. 单条删除、全部清空。

### 通知触发条件

1. 当新热点入库成功后，创建通知记录。
2. 若 `importance in [high, urgent]`，发送邮件通知。
3. 同步触发 Socket 事件：
   - `hotspot:new`（关键词房间）
   - `notification`（全量广播）

### 主要接口

1. `GET /api/notifications`
2. `PATCH /api/notifications/:id/read`
3. `PATCH /api/notifications/read-all`
4. `DELETE /api/notifications/:id`
5. `DELETE /api/notifications`

---

## 5.4 设置中心

### 功能目标

提供 key-value 形式的运行参数持久化。

### 核心能力

1. 获取全部设置。
2. 批量 upsert 设置。
3. 获取单项设置。
4. 更新单项设置。

### 主要接口

1. `GET /api/settings`
2. `PUT /api/settings`
3. `GET /api/settings/:key`
4. `PUT /api/settings/:key`

---

## 6. 前端设计

## 6.1 信息架构

1. Dashboard：热点总览、列表、筛选排序、手动触发。
2. Keywords：关键词 CRUD 与启停。
3. Search：手动查询结果页（支持本地筛选与排序）。
4. Notifications：通知抽屉/面板与未读状态。

## 6.2 交互机制

1. 首次加载：并行请求关键词、热点、统计、通知。
2. 关键词变化：自动向后端发送 `subscribe` 更新订阅房间。
3. WebSocket 事件处理：
   - 收到 `hotspot:new`：插入列表头、toast 提示、触发 reload。
   - 收到 `notification`：未读数 +1。
4. 筛选变化：重置分页并重新拉取。

## 6.3 样式与体验

1. React + TailwindCSS。
2. 动效：framer-motion。
3. 图标：lucide-react。
4. 视觉方向：科技风仪表盘，支持高密度信息展示。

---

## 7. 后端与技术架构设计

## 7.1 总体架构

1. 接入层：Express REST API。
2. 实时层：Socket.IO（同 HTTP Server）。
3. 任务层：node-cron + hotspot checker。
4. 服务层：搜索服务、AI 服务、邮件服务。
5. 数据层：Prisma ORM + SQLite。

## 7.2 核心模块职责

1. `index.ts`：应用启动、路由装配、WebSocket 初始化、定时任务注册。
2. `jobs/hotspotChecker.ts`：完整抓取分析流水线。
3. `services/*.ts`：
   - `twitter.ts`：Twitter API 请求与质量过滤
   - `search.ts`：国际搜索抓取和去重
   - `chinaSearch.ts`：中文源抓取与账号检测
   - `ai.ts`：关键词扩展、预匹配、AI 分析
   - `email.ts`：SMTP 邮件发送
4. `routes/*.ts`：资源化 API。

## 7.3 并发策略

1. 抓取阶段：多源并行（`Promise.allSettled`）。
2. 分析阶段：按条串行（便于控制配额、顺序与日志定位）。
3. 批量分析函数存在，但主流水线当前未启用。

## 7.4 容错策略

1. 单数据源失败不影响其他源（allSettled）。
2. AI 不可用时走 fallback 评分。
3. 通知与邮件发送放在入库之后，降低一致性风险。

---

## 8. 数据库与数据模型设计

## 8.1 数据库选型

1. SQLite（本地文件数据库，依赖 `DATABASE_URL=file:...`）。
2. 适合单机部署、轻量开发与中低规模数据。

## 8.2 关键表设计

1. `Keyword`
   - 关键词主体
   - `text` 唯一约束
   - `isActive` 控制是否参与监控

2. `Hotspot`
   - 采集内容主体
   - 含原始元数据（source/url/sourceId）、AI 字段（isReal/relevance/importance/summary）
   - 含互动指标（likes/retweets/views/comments 等）
   - 唯一约束：`(url, source)`

3. `Notification`
   - 通知记录
   - `isRead` 未读状态
   - 可关联 hotspotId

4. `Setting`
   - 通用 KV 存储
   - `key` 唯一

---

## 9. API 设计摘要

## 9.1 通用约定

1. Base Path：`/api`
2. 返回格式：以 JSON 为主，列表接口通常附带分页信息。
3. 错误处理：返回 4xx/5xx 与 `error` 字段。

## 9.2 热点查询关键参数

1. `page`, `limit`
2. `source`, `importance`, `keywordId`, `isReal`
3. `timeRange`（1h/today/7d/30d）或 `timeFrom/timeTo`
4. `sortBy`（createdAt/publishedAt/importance/relevance/hot）
5. `sortOrder`（asc/desc）

---

## 10. 实时通信设计（Socket.IO）

## 10.1 连接

1. 客户端使用 `socket.io-client`，连接 `path=/socket.io`。
2. 开发环境通过 Vite 代理转发 `/socket.io` 到后端 3001。

## 10.2 事件协议

1. 客户端 -> 服务端
   - `subscribe: string[]`
   - `unsubscribe: string[]`
2. 服务端 -> 客户端
   - `hotspot:new`：关键词房间定向事件
   - `notification`：全局广播事件

## 10.3 断开场景

1. 页面刷新/关闭。
2. 服务重启或网络中断。
3. 手动 `disconnect()`（代码支持）。

---

## 11. 配置与环境变量

## 11.1 核心配置

1. `DATABASE_URL`
2. `PORT`
3. `CLIENT_URL`
4. `TWITTER_API_KEY`（可选）
5. `SMTP_HOST/PORT/SECURE/USER/PASS`
6. `NOTIFY_EMAIL`

## 11.2 运行方式（开发）

1. 启动后端（Express + Prisma + Cron + Socket）
2. 启动前端（Vite）
3. 前端通过 `/api` 与 `/socket.io` 代理访问后端

---

## 12. 非功能需求

## 12.1 性能

1. 多源抓取并行，降低单次任务总耗时。
2. 查询接口支持分页，避免单次返回过大。
3. 排序在必要时内存处理（importance/hot），需关注大数据量性能。

## 12.2 可用性

1. 单源失败降级。
2. AI 服务失败降级。
3. 通知支持“实时 + 持久化”双通道。

## 12.3 安全

1. 敏感信息放在 `.env`。
2. 当前版本未实现鉴权，默认用于受控内网/本地环境。

---

## 13. 已知限制与风险

1. 无用户体系：无法进行多用户隔离与权限控制。
2. 任务串行分析：关键词和结果数量增大时，单次任务耗时上升。
3. SQLite 单文件：高并发写入场景扩展性有限。
4. 抓取依赖外部平台结构/API：可能因反爬或接口变化失效。
5. AI 打分稳定性：模型输出受提示词与上下文质量影响。
6. 可观测性不足：缺少系统化指标、告警和链路追踪。

---

## 14. 迭代建议（Roadmap）

## 14.1 短期（1-2 个迭代）

1. 增加任务执行指标（抓取成功率、AI耗时、过滤率）。
2. 将分析阶段升级为可控并发（带限流），缩短任务时长。
3. 通知策略增强：去重窗口、静默时段、关键词级阈值。
4. 提供“来源权重/热度权重”可配置化。

## 14.2 中期（3-5 个迭代）

1. 引入用户体系与鉴权。
2. 数据库从 SQLite 演进到 PostgreSQL。
3. 引入任务队列（如 BullMQ）和分布式调度。
4. 增强可观测性（日志聚合 + 指标 + 告警）。

---

## 15. 验收标准（基于当前版本）

1. 能创建并启停关键词。
2. 定时任务可按周期执行并写入新热点。
3. 热点列表支持筛选、排序、分页。
4. 新热点产生时，前端可实时收到 Socket 事件。
5. 通知中心可看到通知记录并支持已读/清理。
6. AI 异常时系统仍可继续运行（fallback 生效）。

---

## 16. 附录：技术栈清单

1. 前端：React、TypeScript、Vite、TailwindCSS、framer-motion、socket.io-client
2. 后端：Node.js、Express、TypeScript、Socket.IO、node-cron
3. 数据层：Prisma、SQLite
4. 外部服务：twitterapi.io、SMTP（Nodemailer）
5. 其他：axios、cheerio（网页抓取/解析）
