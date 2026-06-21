## 环境要求

- Node.js >= 18
- npm >= 9

## 配置 API Key

- AI-SDK 的 API Key 必须有

- Twitter API Key 可选 [https://twitterapi.io/](https://twitterapi.io/)

## 邮件

配置后系统会在发现高重要性热点时自动发送邮件提醒，不配置则只有浏览器实时推送。

需要准备 SMTP 邮箱信息（以 QQ 邮箱为例）：

- SMTP 地址：`smtp.qq.com`
- 端口：`465`
- 账号：你的 QQ 邮箱
- 密码： QQ 邮箱的 **授权码**（不是登录密码，在 QQ 邮箱 → 设置 → 账户 → 生成授权码）

## 环境变量

```env
# 数据库（无需修改）
DATABASE_URL="file:./dev.db"

# 服务器配置（无需修改）
PORT=3001
CLIENT_URL=http://localhost:5173

# 🔧 选填： Twitter API（不填则不抓取 Twitter 数据）
TWITTER_API_KEY= 你的 twitter_api_key

# 🔧 选填：邮件通知（不填则不发送邮件，不影响使用）
SMTP_HOST=smtp.qq.com
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER= 你的邮箱 @qq.com
SMTP_PASS= 你的授权码
NOTIFY_EMAIL= 接收通知的邮箱 @example.com
```

## 初始化数据库

项目使用 SQLite 数据库，不需要额外安装数据库软件， Prisma 会自动在 `server/prisma/` 目录下创建 `dev.db` 文件。

```bash
cd server
npx prisma generate
npx prisma db push
```

## 安装依赖并启动

```bash
cd server
npm install

cd ../client
npm install

cd server
npm run dev

cd client
npm run dev
```
