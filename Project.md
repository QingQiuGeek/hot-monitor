# HotPulse - AI 热点雷达 项目深度拆解

## 一、项目概述

**一句话定位：** 一个基于 AI 的多平台热点监控系统，用户添加关键词后，系统自动从 Twitter、Bing、微博、B站等 6+ 平台抓取内容，通过 AI 分析相关性和真实性，实时推送给用户。

**核心价值：** 解决信息过载问题 —— 不是简单的搜索引擎，而是带 AI 过滤的"智能雷达"。

---

## 二、技术栈全景

| 层级     | 技术               | 版本     | 作用                  |
| -------- | ------------------ | -------- | --------------------- |
| 前端框架 | React + TypeScript | React 19 | SPA 单页应用          |
| 构建工具 | Vite               | 7.x      | 开发热更新 + 生产构建 |
| 样式     | Tailwind CSS       | 4.x      | 原子化 CSS            |
| 动画     | Framer Motion      | 12.x     | 页面过渡、卡片动画    |
| 图标     | Lucide React       | 0.563    | 图标库                |
| 后端框架 | Express            | **5.x**  | HTTP 服务             |
| 实时通信 | Socket.io          | 4.x      | WebSocket 推送        |
| ORM      | Prisma             | 6.x      | 数据库操作            |
| 数据库   | SQLite             | -        | 轻量级本地存储        |
| 定时任务 | node-cron          | 4.x      | 每 30 分钟自动检查    |
| AI       | AI-SDK             |          | 内容分析、查询扩展    |
| 爬虫     | Cheerio + Axios    | -        | HTML 解析、网页抓取   |
| 邮件     | Nodemailer         | 8.x      | SMTP 邮件通知         |

---

## 三、项目文件目录结构

```
yupi-hot-monitor/
├── client/                          # 前端 React 应用
│   ├── src/
│   │   ├── App.tsx                  # 主应用组件（~1100行，核心UI逻辑）
│   │   ├── main.tsx                 # 入口文件
│   │   ├── index.css                # 全局样式
│   │   ├── components/
│   │   │   ├── FilterSortBar.tsx    # 筛选排序栏组件
│   │   │   └── ui/                  # 通用UI特效组件
│   │   │       ├── background-beams.tsx
│   │   │       ├── meteors.tsx
│   │   │       ├── moving-border.tsx
│   │   │       ├── spotlight.tsx
│   │   │       └── text-generate-effect.tsx
│   │   ├── services/
│   │   │   ├── api.ts               # HTTP API 封装（fetch 请求）
│   │   │   └── socket.ts            # Socket.io 客户端封装
│   │   ├── utils/
│   │   │   ├── relativeTime.ts      # 相对时间工具
│   │   │   └── sortHotspots.ts      # 前端排序工具（与后端共用逻辑）
│   │   └── lib/
│   │       └── utils.ts             # cn() 工具函数
│   ├── vite.config.ts               # Vite 配置（含代理）
│   └── package.json
│
├── server/                          # 后端 Express 应用
│   ├── src/
│   │   ├── index.ts                 # 服务入口（Express + Socket.io + Cron）
│   │   ├── db.ts                    # Prisma 客户端单例
│   │   ├── types.ts                 # TypeScript 类型定义
│   │   ├── routes/                  # Express 路由
│   │   │   ├── keywords.ts          # 关键词 CRUD
│   │   │   ├── hotspots.ts          # 热点查询/搜索/删除
│   │   │   ├── notifications.ts     # 通知管理
│   │   │   └── settings.ts          # 系统设置
│   │   ├── services/                # 核心业务服务
│   │   │   ├── ai.ts                # AI 分析（查询扩展 + 内容分析）
│   │   │   ├── search.ts            # 国际搜索（Bing/Google/DuckDuckGo/HN）
│   │   │   ├── chinaSearch.ts       # 国内搜索（搜狗/B站/微博）
│   │   │   ├── twitter.ts           # Twitter 搜索（高级搜索语法）
│   │   │   └── email.ts             # 邮件通知服务
│   │   ├── jobs/
│   │   │   └── hotspotChecker.ts    # 核心定时任务（数据采集+AI分析管道）
│   │   ├── utils/
│   │   │   └── sortHotspots.ts      # 排序工具（前后端共用）
│   │   └── __tests__/               # 单元测试
│   │       ├── aiRelevance.test.ts
│   │       └── sortHotspots.test.ts
│   ├── prisma/
│   │   ├── schema.prisma            # 数据库模型定义
│   │   └── migrations/              # 数据库迁移文件
│   ├── .env.example                 # 环境变量模板
│   └── package.json
│
└── docs/                            # 项目文档
```

---

## 四、数据库设计（Prisma Schema）

### 4 张表，4 个关系

```
┌─────────────┐       1:N       ┌─────────────┐
│   Keyword   │───────────────→│   Hotspot   │
│             │                 │             │
│ id (UUID)   │                 │ id (UUID)   │
│ text (唯一) │                 │ title       │
│ category    │                 │ content     │
│ isActive    │                 │ url         │
│ createdAt   │                 │ source      │
│ updatedAt   │                 │ isReal      │
└─────────────┘                 │ relevance   │
                                │ importance  │
                                │ summary     │
                                │ keywordId (FK) │
                                └─────────────┘

┌──────────────┐                 ┌─────────────┐
│ Notification │                 │   Setting   │
│              │                 │             │
│ id           │                 │ id          │
│ type         │                 │ key (唯一)  │
│ title        │                 │ value       │
│ content      │                 └─────────────┘
│ isRead       │
│ hotspotId    │
└──────────────┘
```

**关键设计点：**

- `Hotspot` 表有 `@@unique([url, source])` 联合唯一约束 → 同一 URL+来源不会重复入库
- `Keyword` 的 `text` 字段有唯一约束 → 防止重复添加关键词
- `Hotspot.keywordId` 是可选外键，`onDelete: SetNull` → 删除关键词不会级联删除热点
- 使用 UUID 作为主键，不是自增 ID → 分布式友好，无序不可预测

**Prisma 语法速记（面试常问）：**

```prisma
model Keyword {
  id        String    @id @default(uuid())   // 主键，UUID 默认值
  text      String    @unique                // 唯一约束
  isActive  Boolean   @default(true)         // 默认值
  hotspots  Hotspot[]                        // 一对多关系（反向引用）
}

model Hotspot {
  keyword   Keyword?  @relation(fields: [keywordId], references: [id], onDelete: SetNull)
  @@unique([url, source])                    // 联合唯一约束
}
```

---

## 五、核心功能实现详解

### 5.1 定时数据采集管道（最核心）

> 文件：[server/src/jobs/hotspotChecker.ts](server/src/jobs/hotspotChecker.ts)

这是整个系统的"心脏"。每 30 分钟由 `node-cron` 触发一次。

**执行流程：**

```
用户关键词
    │
    ▼
① 账号检测（detectAndFetchAccount）
    │  → 检测关键词是否为 B站某个up账号
    │  → 如果是，直接拉取该账号最新内容
    ▼
② 查询扩展（expandKeyword）
    │  → AI 将 "Claude Sonnet 4.6" 扩展为
    │    ["Claude Sonnet", "Sonnet 4.6", "claude-sonnet-4.6", ...]
    ▼
③ 多源并行采集（Promise.allSettled）
    │  → 6 个数据源同时请求：
    │    Twitter / Bing / HackerNews / 搜狗 / B站 / 微博
    ▼
④ 去重 → 新鲜度过滤 → 来源优先级排序
    │  → URL 标准化去重
    │  → 丢弃 >7 天的内容
    │  → 排序：Twitter > 微博 > B站 > HN > 搜狗 > Bing
    ▼
⑤ 配额控制 + AI 分析
    │  → Twitter 最多处理 15 条，其他来源共享 10 条
    │  → 对每条内容：预匹配 → AI 分析真实性/相关性/重要性
    ▼
⑥ 过滤 + 入库 + 通知
    │  → 过滤：isReal=false 或 relevance<50 的丢弃
    │  → 规则：关键词未直接提及 + relevance<65 → 丢弃
    │  → 存入 SQLite
    │  → WebSocket 推送给前端
    │  → 高重要性发送邮件
    ▼
完成，等待下次 30 分钟触发
```

**面试要点：**

- 用 `Promise.allSettled` 而不是 `Promise.all` → 某个源失败不影响其他源
- 配额控制避免 AI 分析过多浪费 token
- 关键词之间 `await new Promise(resolve => setTimeout(resolve, 2000))` → 避免请求过快

### 5.2 AI 分析服务

> 文件：[server/src/services/ai.ts](server/src/services/ai.ts)

**三层 AI 能力：**

**① 查询扩展（Query Expansion）**

```typescript
// 用户输入 "Claude Sonnet 4.6"
// AI 扩展为：["Claude Sonnet", "Sonnet 4.6", "claude-sonnet-4.6", "Anthropic Sonnet"]
// 目的：提高搜索召回率
```

- 有缓存（`expansionCache` Map），同一关键词不会重复调用 AI
- 有 fallback：AI 不可用时，用纯文本方式提取核心词（按空格/连字符分割）

**② 搜索结果的文本内容关键词预匹配（PreMatch）**

```typescript
// 纯文本匹配，不调用 AI
// 检查内容中是否包含任一扩展关键词
// 返回 { matched: boolean, matchedTerms: string[] }
// 作用：给 AI 分析提供上下文提示，提高判断准确率
```

**③ 内容分析（Analyze Content）**

```typescript
// 调用 AI
// 输入：内容文本 + 关键词 + 预匹配结果
// 输出：{
//   isReal: boolean,        // 是否真实有价值
//   relevance: 0-100,       // 相关性评分
//   relevanceReason: string,// 评分理由
//   keywordMentioned: boolean, // 是否直接提及关键词
//   importance: 'low'|'medium'|'high'|'urgent',
//   summary: string         // 与关键词的关联说明
// }
```

**面试要点：**

- `temperature: 0.2` → 低温提高判断一致性，减少随机性
- `maxTokens: 500` → 限制输出长度节省 token
- 内容截断 `content.slice(0, 2000)` → 避免超出模型上下文窗口
- JSON 解析容错：用正则 `\{[\s\S]*\}` 提取 JSON，处理模型输出不规范的情况
- 完整的 fallback 链：AI 不可用 → 预匹配结果给默认分；AI 调用失败 → 也给默认分

### 5.3 多源搜索服务

#### Twitter 搜索

> 文件：[server/src/services/twitter.ts](server/src/services/twitter.ts)

- 使用第三方 API `twitterapi.io`（非官方 Twitter API）
- 构建高级搜索语法：`keyword -filter:retweets -filter:replies since:2026-05-27 min_faves:10`
- 分两次搜索：Top（高质量，7天内） + Latest（最新，3天内）
- Top 搜索翻 2 页（~40 条），Latest 搜索 1 页（~20 条）
- **本地质量过滤**：排除回复推文、最低互动阈值（likes≥10, RT≥5, views≥500, followers≥100）
- 蓝V用户阈值减半（`factor = 0.5`）→ 认证用户的内容更容易通过过滤

#### 国际搜索（Bing/Google/DuckDuckGo/HN）

> 文件：[server/src/services/search.ts](server/src/services/search.ts)

- **Bing**：直接爬取 HTML，用 Cheerio 解析 `li.b_algo` 选择器
- **Google**：爬取 `div.g` 选择器（反爬较严，不一定稳定）
- **DuckDuckGo**：使用 HTML 版本，处理重定向 URL（`uddg=` 参数）
- **Hacker News**：使用官方 Algolia API，只搜最近 24 小时的故事

#### 国内搜索（搜狗/B站/微博）

> 文件：[server/src/services/chinaSearch.ts](server/src/services/chinaSearch.ts)

- **搜狗**：替代百度（反爬更宽松），解析 `.vrwrap, .rb` 选择器
- **B站**：使用公开 API `api.bilibili.com`，需要生成 `buvid3` cookie 避免 412 错误
- **微博**：使用热搜公开 API `weibo.com/ajax/side/hotSearch`，匹配热搜话题

**通用设计模式：**

- **频率限制器（RateLimiter）**：每个搜索源有独立的最小请求间隔
- **随机 User-Agent**：从预设列表中随机选择，降低被封风险
- **超时控制**：所有请求 15 秒超时

### 5.4 Socket.io 实时推送

> 服务端：[server/src/index.ts](server/src/index.ts) / 客户端：[client/src/services/socket.ts](client/src/services/socket.ts)

**架构：**

```
┌──────────┐    WebSocket     ┌──────────┐
│  Client   │←───────────────→│  Server   │
│           │                 │           │
│ subscribe │─── keyword ───→│ join room │
│           │                 │           │
│           │←─ hotspot:new ──│ emit to   │
│           │                 │   room    │
└──────────┘                 └──────────┘
```

**服务端关键代码：**

```typescript
// 客户端订阅关键词 → 加入对应 room
socket.on('subscribe', (keywords: string[]) => {
  keywords.forEach(kw => socket.join(`keyword:${kw}`));
});

// 发现新热点时 → 推送到对应 room
io.to(`keyword:${keyword.text}`).emit('hotspot:new', hotspot);
// 同时全局广播通知
io.emit('notification', { type: 'hotspot', title: '发现新热点', ... });
```

**客户端关键代码：**

```typescript
// 连接 Socket
const socket = io(window.location.origin, {
	path: '/socket.io',
	transports: ['websocket', 'polling'], // 先尝试 WebSocket，降级到轮询
});

// 监听事件
s.on('hotspot:new', callback);
s.on('notification', callback);
```

**Vite 代理配置（开发环境）：**

```typescript
// vite.config.ts
proxy: {
  '/api': { target: 'http://localhost:3001', changeOrigin: true },
  '/socket.io': { target: 'http://localhost:3001', ws: true }  // ws: true 代理 WebSocket
}
```

### 5.5 前端筛选排序系统

> 文件：[client/src/components/FilterSortBar.tsx](client/src/components/FilterSortBar.tsx) + [server/src/utils/sortHotspots.ts](server/src/utils/sortHotspots.ts)

**5 种排序方式：**

1. **最新发现**（createdAt）→ 数据库直接排序
2. **最新发布**（publishedAt）→ 数据库直接排序
3. **重要程度**（importance）→ 内存排序（urgent > high > medium > low）
4. **相关性**（relevance）→ 数据库直接排序
5. **热度综合**（hot）→ 内存排序，公式：`likes*10 + retweets*5 + log10(views)*2`

**5 种筛选维度：**

- 来源（source）、重要程度（importance）、关键词（keywordId）、时间范围（timeRange）、真实性（isReal）

**前后端共用排序逻辑：**

- `sortHotspots.ts` 同时存在于 client 和 server（代码一致）
- importance 和 hot 排序在内存中完成（Prisma 不支持自定义排序表达式）
- 服务端先查全量数据 → 内存排序 → slice 分页返回

---

## 六、Express 5 核心知识点（面试重点）

### 6.1 与 Express 4 的区别

```typescript
// Express 5 的路由定义方式（与 4 相同）
import { Router } from 'express';
const router = Router();
router.get('/', async (req, res) => { ... });
```

**关键变化：**

- `express@5.x` 原生支持 `async` 路由处理函数，未捕获的 Promise rejection 自动传递给错误中间件
- 路径匹配算法改进，不再依赖 `path-to-regexp` 的旧版本
- `req.query` 返回的对象不再有原型链污染风险

### 6.2 中间件注册顺序

```typescript
app.use(cors()); // 1. CORS 跨域
app.use(express.json()); // 2. JSON body 解析
app.use('/api/keywords', keywordsRouter); // 3. 路由挂载
```

---

## 七、Socket.io 核心知识点（面试重点）

### 7.1 服务端架构

```typescript
import { createServer } from 'http';
import { Server } from 'socket.io';

const httpServer = createServer(app); // 用 http.createServer 包装 Express
const io = new Server(httpServer, {
	cors: { origin: 'http://localhost:5173', methods: ['GET', 'POST'] },
});
```

**为什么需要 `createServer`？**

- Socket.io 需要挂载在 HTTP 服务器上，不能直接挂载在 Express app 上
- `createServer(app)` 返回的 http.Server 同时支持 HTTP 请求和 WebSocket 升级

### 7.2 Room 机制

```typescript
// 客户端加入 room
socket.join(`keyword:${keyword}`);
// 向特定 room 广播
io.to(`keyword:${keyword}`).emit('hotspot:new', data);
// 向所有客户端广播
io.emit('notification', data);
```

Room 是 Socket.io 的核心抽象，类似"频道"概念。本项目用 `keyword:xxx` 作为 room 名，实现关键词级别的精准推送。

### 7.3 客户端连接策略

```typescript
transports: ['websocket', 'polling'];
```

- 优先使用 WebSocket（全双工、低延迟）
- 降级到 HTTP 长轮询（兼容性好）

---

## 八、Prisma 核心知识点（面试重点）

### 8.1 Client 单例模式

```typescript
// server/src/db.ts
import { PrismaClient } from '@prisma/client';
export const prisma = new PrismaClient();
```

**为什么是单例？**

- PrismaClient 在每次实例化时会建立数据库连接池
- 开发环境热重载会创建多个实例 → 连接泄漏
- 生产环境应确保只有一个实例

### 8.2 常用查询 API

```typescript
// 创建
prisma.keyword.create({ data: { text, category } });

// 查询（带关联计数）
prisma.keyword.findMany({
	include: { _count: { select: { hotspots: true } } },
});

// 更新
prisma.keyword.update({ where: { id }, data: { isActive: !keyword.isActive } });

// 删除
prisma.keyword.delete({ where: { id } });

// Upsert（存在则更新，不存在则创建）
prisma.setting.upsert({
	where: { key },
	update: { value: String(value) },
	create: { key, value: String(value) },
});

// 分组统计
prisma.hotspot.groupBy({
	by: ['source'],
	_count: { source: true },
});

// 关联查询
prisma.hotspot.findMany({
	include: { keyword: { select: { id: true, text: true, category: true } } },
});
```

### 8.3 错误处理

```typescript
try {
	await prisma.keyword.create({ data: { text } });
} catch (error: any) {
	if (error.code === 'P2002') {
		// 唯一约束冲突
		return res.status(409).json({ error: 'Keyword already exists' });
	}
	if (error.code === 'P2025') {
		// 记录不存在
		return res.status(404).json({ error: 'Not found' });
	}
}
```

---

## 九、API 接口设计

### 9.1 RESTful 路由

| 方法    | 路径                          | 功能                      | 返回                                 |
| ------- | ----------------------------- | ------------------------- | ------------------------------------ |
| GET     | `/api/keywords`               | 获取所有关键词            | `Keyword[]`                          |
| POST    | `/api/keywords`               | 创建关键词                | `Keyword`                            |
| PUT     | `/api/keywords/:id`           | 更新关键词                | `Keyword`                            |
| DELETE  | `/api/keywords/:id`           | 删除关键词                | 204                                  |
| PATCH   | `/api/keywords/:id/toggle`    | 切换启用状态              | `Keyword`                            |
| GET     | `/api/hotspots`               | 获取热点列表（分页+筛选） | `{ data, pagination }`               |
| GET     | `/api/hotspots/stats`         | 获取统计信息              | `{ total, today, urgent, bySource }` |
| GET     | `/api/hotspots/:id`           | 获取单个热点              | `Hotspot`                            |
| POST    | `/api/hotspots/search`        | 手动搜索                  | `{ results }`                        |
| DELETE  | `/api/hotspots/:id`           | 删除热点                  | 204                                  |
| GET     | `/api/notifications`          | 获取通知列表              | `{ data, unreadCount, pagination }`  |
| PATCH   | `/api/notifications/:id/read` | 标记已读                  | `Notification`                       |
| PATCH   | `/api/notifications/read-all` | 全部已读                  | 204                                  |
| GET/PUT | `/api/settings`               | 系统设置                  | KV 对象                              |
| POST    | `/api/check-hotspots`         | 手动触发检查              | `{ message }`                        |
| GET     | `/api/health`                 | 健康检查                  | `{ status: 'ok' }`                   |

### 9.2 查询参数设计（热点列表）

```
GET /api/hotspots?page=1&limit=20&source=twitter&importance=high&sortBy=hot&sortOrder=desc&timeRange=7d
```

---

## 十、前端架构要点

### 10.1 状态管理

纯 React `useState`，没有用 Redux/Zustand。状态集中在 `App.tsx`：

- `keywords` - 关键词列表
- `hotspots` - 热点列表
- `stats` - 统计数据
- `notifications` - 通知列表
- `dashboardFilters` / `searchFilters` - 筛选条件
- `currentPage` / `totalPages` - 分页

### 10.2 实时更新机制

```typescript
// 监听 WebSocket 事件 → 更新本地状态
useEffect(() => {
	const unsubHotspot = onNewHotspot((hotspot) => {
		setHotspots((prev) => [hotspot, ...prev.slice(0, 19)]); // 插入到列表头部，保持 20 条
		showToast('发现新热点: ' + hotspot.title, 'success');
		loadData(); // 刷新统计数据
	});
	return () => {
		unsubHotspot();
	}; // 清理函数
}, [loadData]);
```

### 10.3 热度计算算法

```typescript
// 前端计算热度分数（0-100）
const raw =
	likes * 2 +
	retweets * 3 +
	replies * 1.5 +
	comments * 1.5 +
	quotes * 2 +
	views / 100;
const score = Math.min(100, Math.round(Math.log10(raw + 1) * 25));

// 热度等级
if (score >= 80) '爆';
if (score >= 60) '热';
if (score >= 40) '温';
if (score >= 20) '凉';
else '冷';
```

### 10.4 API 层封装

```typescript
// 通用请求函数
async function request<T>(
	endpoint: string,
	options: RequestInit = {},
): Promise<T> {
	const response = await fetch(`/api${endpoint}`, {
		headers: { 'Content-Type': 'application/json', ...options.headers },
		...options,
	});
	if (!response.ok) {
		const error = await response.json();
		throw new Error(error.error || 'Request failed');
	}
	if (response.status === 204) return undefined as T;
	return response.json();
}
```

---

## 十一、项目亮点（面试加分项）

### 1. 多源数据采集架构

- 6 个数据源并行采集（Promise.allSettled）
- 每个源独立的频率限制器（RateLimiter）
- 统一的 `SearchResult` 接口抽象

### 2. AI 驱动的智能过滤

- 查询扩展（Query Expansion）提高召回率
- 预匹配 + AI 分析的二级过滤
- 多维度评估：真实性、相关性、重要性
- 完整的 fallback 链（AI 不可用时降级）

### 3. 实时推送系统

- Socket.io Room 机制实现关键词级精准推送
- WebSocket + Polling 双传输策略

### 4. 排序算法设计

- 前后端共用排序逻辑
- 热度综合分数使用 log 压缩 + 加权公式
- importance 排序的语义化处理（desc = 最重要在前）

### 5. 防爬虫策略

- 随机 User-Agent 轮换
- 独立频率限制器
- B站 buvid3 cookie 生成
- DuckDuckGo 重定向 URL 解析

---

## 十二、面试高频问答

### Q1: 为什么用 Promise.allSettled 而不是 Promise.all？

**A:** `Promise.all` 中任何一个 Promise reject 就会整体 reject，导致其他正常完成的结果也被丢弃。热点采集场景下，某个数据源挂了不应该影响其他源，`allSettled` 会等待所有 Promise 完成，返回每个的结果状态（fulfilled/rejected）。

### Q2: Socket.io 的 Room 机制是怎么实现的？

**A:** Socket.io 的 Room 是服务端概念。客户端通过 `socket.join(room)` 加入房间，服务端通过 `io.to(room).emit()` 向房间内所有客户端广播。本项目中，每个关键词对应一个 room（`keyword:xxx`），客户端订阅关键词时加入对应 room，新热点发现时推送到对应 room。

### Q3: Prisma 的 upsert 是什么场景下使用？

**A:** Setting 表的更新场景。用户提交一组 KV 设置，需要"存在则更新，不存在则创建"。`upsert` 在一次数据库调用中完成，避免先查后改的竞态条件。

### Q4: 如何保证同一条热点不会重复入库？

**A:** Hotspot 表有 `@@unique([url, source])` 联合唯一约束。入库前先 `findFirst` 检查，如果已存在则跳过。即使并发情况下两个请求同时到达，数据库层面的唯一约束也会保证不会重复（第二次 insert 会抛 P2002 错误）。

### Q5: AI 分析的 fallback 策略是什么？

**A:** 三层 fallback：

1. 未配置 API Key → 使用预匹配结果给默认分（matched=50, unmatched=20）
2. API 调用失败 → 使用预匹配结果给更低分（matched=30, unmatched=10）
3. JSON 解析失败 → 同上

### Q6: 前端如何处理服务端排序和客户端筛选的协调？

**A:** Dashboard 标签页用服务端排序（请求带 sortBy/sortOrder 参数），Search 标签页用客户端排序（搜索结果在 `useMemo` 中排序）。原因是 Dashboard 数据量大需要分页，Search 结果是实时抓取的少量数据可以直接前端处理。

### Q7: RateLimiter 的实现原理？

**A:** 记录上次请求时间戳，每次请求前检查距上次请求是否超过最小间隔，不足则 sleep 等待。这是一个串行的令牌桶简化版本，确保请求之间有固定间隔。

### Q8: Express 5 相比 4 有什么改进？

**A:** 主要改进：原生 async 路由支持（未捕获的 rejection 自动传递给错误中间件）、路径匹配算法改进、移除了对 `path-to-regexp` 旧版本的依赖、更安全的 `req.query` 处理。

### Q9: 为什么选择 SQLite 而不是 MySQL/PostgreSQL？

**A:** 这是一个本地运行的监控工具，数据量不大（单用户），SQLite 零配置、无需安装额外服务、单文件存储方便迁移。Prisma 的抽象层使得未来切换数据库只需改 datasource 配置。

### Q10: Cheerio 爬虫和 Puppeteer 有什么区别？为什么选 Cheerio？

**A:** Cheerio 是轻量级 HTML 解析器，只解析 DOM 不执行 JavaScript，速度快资源占用低。Puppeteer 是无头浏览器，能执行 JS 渲染 SPA 页面，但资源消耗大。本项目爬取的 Bing/DuckDuckGo/搜狗搜索结果页是服务端渲染的纯 HTML，不需要执行 JS，所以 Cheerio 足够。

---

## 十三、可优化点

### 13.1 性能优化

**① 热点统计接口可加缓存**

`GET /api/hotspots/stats` 每次请求跑 4 个 SQL 查询（count 总数、count 今日、count 紧急、groupBy 来源）。数据变化频率低（每 30 分钟才新增），可以缓存 5 分钟。

```typescript
// 当前：每次请求都查数据库
const [totalHotspots, todayHotspots, urgentHotspots, sourceStats] = await Promise.all([...]);

// 优化：加内存缓存，5 分钟过期
let statsCache: { data: Stats; expireAt: number } | null = null;
if (statsCache && statsCache.expireAt > Date.now()) return statsCache.data;
```

**② 排序优化：内存排序可提前分页**

当前 importance/hot 排序的逻辑是"查全量 → 内存排序 → slice 分页"。当数据量大时，全量查询会很慢。

```typescript
// 当前：查全量再排
const rawHotspots = await prisma.hotspot.findMany({ where }); // 可能上万条
const sorted = sortHotspots(rawHotspots, sort, order);
hotspots = sorted.slice(skip, skip + limitNum);

// 优化思路：
// 1. importance 排序 → 可以拆成多次查询，按 urgent→high→medium→low 顺序查，凑够一页就停
// 2. hot 排序 → 可以在入库时计算 hotScore 存到数据库，直接用数据库排序
```

**③ AI 分析成本控制**

每条搜索结果都调一次 AI（DeepSeek V3.2），每次约 500 token 输出。一个关键词 25 条结果 = 25 次 AI 调用。

```typescript
// 当前：逐条分析
for (const item of sortedResults) {
	const analysis = await analyzeContent(fullText, keyword.text, preMatch);
}

// 优化思路：
// 1. 先用规则预过滤（URL 黑名单、内容长度、关键词密度），减少送入 AI 的数量
// 2. 多条内容合并成一个 prompt 批量分析（batchAnalyze 已有但未使用）
// 3. 相同 URL 的内容缓存 AI 分析结果
```

**④ expandKeyword 缓存可加过期时间**

当前 `expansionCache` 是永久缓存，服务重启才清空。但关键词的扩展词可能随时间变化（新的别称出现）。

```typescript
// 当前：永久缓存
expansionCache.set(keyword, expanded);

// 优化：加 TTL
expansionCache.set(keyword, {
	data: expanded,
	expireAt: Date.now() + 24 * 3600 * 1000,
});
```

**⑤ 数据库查询优化**

热点列表接口带 `include: { keyword: true }` 每次都 JOIN 查询。可以：

- 对高频查询加数据库索引（`source`、`importance`、`createdAt`）
- 统计接口用 Prisma 的 `$queryRaw` 写原生 SQL 减少查询次数

### 13.2 架构优化

**⑥ App.tsx 拆分**

`App.tsx` 约 1100 行，所有逻辑集中在一个组件。应拆分为：

```
App.tsx
├── components/
│   ├── Header.tsx              # 顶部导航 + 通知
│   ├── StatsGrid.tsx           # 统计卡片
│   ├── HotspotList.tsx         # 热点列表
│   ├── HotspotCard.tsx         # 单个热点卡片
│   ├── KeywordManager.tsx      # 关键词管理页
│   ├── SearchPanel.tsx         # 搜索页
│   ├── NotificationPanel.tsx   # 通知面板
│   └── Pagination.tsx          # 分页组件
├── hooks/
│   ├── useKeywords.ts          # 关键词数据 hook
│   ├── useHotspots.ts          # 热点数据 hook
│   └── useSocket.ts            # Socket 连接 hook
```

**⑦ sortHotspots 前后端代码重复**

`sortHotspots.ts` 在 client 和 server 各有一份相同代码。应抽成共享包（monorepo 或 npm 包），避免改一处忘改另一处。

**⑧ 错误重试机制**

外部 API 调用（Twitter、Bing、搜狗等）没有重试逻辑。网络抖动时直接返回空结果。

```typescript
// 当前：失败就失败
const response = await axios.get(url, { timeout: 15000 });
catch (error) { return []; }

// 优化：指数退避重试
async function fetchWithRetry(fn, retries = 3) {
  for (let i = 0; i < retries; i++) {
    try { return await fn(); }
    catch (e) { await sleep(1000 * Math.pow(2, i)); }  // 1s, 2s, 4s
  }
  throw new Error('Max retries exceeded');
}
```

**⑨ API 接口缺少限流**

`POST /api/check-hotspots` 没有限流，恶意用户可以频繁触发扫描，消耗 AI token 和外部 API 配额。

```typescript
// 优化：加简单的内存限流
const checkCooldown = new Map<string, number>();
app.post('/api/check-hotspots', async (req, res) => {
	const last = checkCooldown.get('global') || 0;
	if (Date.now() - last < 60000) {
		return res.status(429).json({ error: '请等待 1 分钟后再试' });
	}
	checkCooldown.set('global', Date.now());
	// ...
});
```

### 13.3 功能优化

**⑩ 热点去重可更智能**

当前只按 `url + source` 去重。同一件事在不同来源可能有不同 URL 但内容高度相似（如 Twitter 转发、B站搬运）。可以用内容相似度（如 simhash）做更智能的去重。

**⑪ 查询扩展词可参与搜索**

当前扩展词只用于预匹配（preMatch），没有用于搜索。可以利用扩展词做多轮搜索，提高召回率。

```typescript
// 当前：只用原始词搜
searchTwitter(keyword.text);

// 优化：用扩展词中的高权重变体也搜一轮
for (const variant of expandedKeywords.slice(0, 3)) {
	await searchTwitter(variant);
}
```

**⑫ 通知系统可更完善**

- 没有通知去重（同一热点可能触发多条通知）
- 没有通知频率控制（短时间内大量热点会轰炸用户）
- 邮件通知只支持单个收件人

---

## 十四、技术难点

### 难点 1：多源数据一致性与聚合

**问题：** 6 个数据源返回的数据格式不同、时间精度不同、去重逻辑不同。Twitter 有精确的互动数据，搜索引擎只有摘要，微博只有热搜排名。

**解决方案：**

- 定义统一的 `SearchResult` 接口抽象差异
- 每个源的适配器负责转换为统一格式
- `deduplicateResults` 按 URL 标准化去重
- 来源优先级排序（Twitter > 微博 > B站 > 搜索引擎）

### 难点 2：AI 成本与质量的平衡

**问题：** 每条内容都调 AI 分析，token 消耗大。但不分析又无法判断真实性和相关性。

**解决方案：**

- 预匹配（preMatchKeyword）先做免费的文本匹配，把结果告诉 AI 作为上下文
- 配额控制：Twitter 15 条 + 其他 10 条，限制每次检查的 AI 调用数
- relevance < 50 直接丢弃，减少无效数据入库
- temperature: 0.2 低温提高一致性，减少重试

### 难点 3：反爬虫对抗

**问题：** 搜索引擎（Bing、搜狗）和社交平台（B站、微博）都有反爬机制。

**解决方案：**

- 每个源独立的 RateLimiter（Bing 5s、Google 10s、B站 2s）
- 随机 User-Agent 轮换
- B站生成 `buvid3` cookie 避免 412 错误
- DuckDuckGo 使用 HTML 版本避开 API 限制
- Twitter 用第三方 API（twitterapi.io）绕开官方 API 限制

### 难点 4：实时推送与前端状态同步

**问题：** 定时任务发现新热点后，需要实时推送到前端，同时前端状态（列表、统计、通知计数）都要同步更新。

**解决方案：**

- Socket.io Room 机制实现关键词级精准推送
- 前端收到 `hotspot:new` 事件后：插入列表头部 + 刷新统计数据 + 显示 toast
- 收到 `notification` 事件后：未读计数 +1
- 组件卸载时清理事件监听（`return () => { unsubHotspot(); }`）

### 难点 5：内存排序与数据库排序的取舍

**问题：** Prisma 不支持自定义排序表达式（如 `IMPORTANCE_ORDER[importance]`），importance 和 hot 排序只能在内存中完成。但内存排序需要查全量数据，数据量大时性能差。

**解决方案：**

- 当前：查全量 → 内存排序 → slice 分页（简单但不 scale）
- 可优化方向：
  - importance 排序拆成多次查询（先查 urgent，不够再查 high...）
  - hot 排序在入库时预计算分数存到数据库字段，用数据库排序
  - 对热点设置 TTL，定期清理过期数据减少总量

### 难点 6：查询扩展的准确性

**问题：** AI 扩展的词可能不准确（太泛化或太偏离原意），影响后续预匹配和 AI 分析的准确率。

**解决方案：**

- prompt 中明确规则："不要加入泛化词"、"总数控制在 5-15 个"
- `extractCoreTerms` 作为纯文本 fallback，AI 不可用时至少有基础变体
- 扩展结果用 `Set` 去重，确保原始关键词一定在列表中
