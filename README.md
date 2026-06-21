## 一、项目介绍

AI 热点监控工具，基于 Express 5 + React 19 + AI-SDK + Socket.io，

输入要监控的关键词，系统自动从 Twitter、Bing、HackerNews、搜狗、B 站等 **8+** 个信息源聚合抓取内容，利用 AI 进行真假识别和相关性分析，并通过 WebSocket 实时推送和邮件通知用户。此外，还将热点监控能力封装为 **Agent Skills 技能包**，让 Cursor、VSCode Copilot、Claude Code 等 AI 编程工具也能直接使用。

### 6 大核心能力

1）配置监控关键词，支持激活 / 暂停。

2）AI 自动从 8+ 数据源抓取和分析热点，利用 AI 进行查询扩展、真假识别、相关性分析和智能摘要。

3）多维度筛选和排序，按来源、重要性、时间范围筛选，按热度、相关性、时间排序。

4）全网搜索，输入关键词从多个数据源聚合搜索。

5）实时通知，WebSocket 实时推送 + 邮件通知。

6）Agent Skills 技能包，安装后在 Cursor、VSCode Copilot、Claude Code 中都能直接使用。
