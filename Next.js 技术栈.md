# Next.js 技术栈

 Next.js / Node.js 生态中常见且主流的技术栈和三方库，按用途分类。

------

## 一、Next.js 核心生态

| 类型     | 代表方案                                                     | 说明                                                       |
| :------- | :----------------------------------------------------------- | :--------------------------------------------------------- |
| 框架     | Next.js 14/15                                                | App Router、RSC（React Server Components）、Server Actions |
| 渲染模式 | SSR / SSG / ISR / RSC / Streaming                            | 按需选择，App Router 默认 RSC                              |
| 路由     | App Router（推荐） / Pages Router                            | App Router 支持嵌套布局、并行路由                          |
| 部署     | Vercel / Netlify / Cloudflare Pages / 自建 Node Server / Docker | Vercel 与 Next.js 原生契合                                 |
| 中间件   | `middleware.ts`                                              | 边缘运行时（Edge Runtime）                                 |

------

## 二、UI / 样式

- Tailwind CSS：原子化 CSS，主流方案
- shadcn/ui：基于 Radix + Tailwind 的可拷贝组件库（非常流行）
- Radix UI / Headless UI：无样式组件，配合 Tailwind 用
- Ant Design / Arco Design / Semi Design：国内中后台常用
- Material UI (MUI) / Mantine / Chakra UI：海外常见
- CSS-in-JS：`styled-components`、`emotion`（注意 RSC 兼容性问题，新项目建议 Tailwind）
- 图标：`lucide-react`、`react-icons`、`@heroicons/react`
- 动画：`framer-motion`、`auto-animate`
- 主题：`next-themes`（深浅色切换）

------

## 三、状态管理 & 数据获取

| 场景            | 推荐                                                |
| :-------------- | :-------------------------------------------------- |
| 服务端数据/缓存 | TanStack Query (React Query)、SWR                   |
| 客户端全局状态  | Zustand（轻量首选）、Jotai、Redux Toolkit、Valtio   |
| 表单            | React Hook Form + Zod（搭配 `@hookform/resolvers`） |
| 校验            | Zod（生态最全）、Yup、Valibot                       |
| URL 状态        | `nuqs`（query string 状态管理，与 Next.js 适配好）  |

------

## 四、后端 / API 层

- Next.js Route Handlers（`app/api/*/route.ts`）：原生方式
- Server Actions：表单/Mutation 直接写在 Server 上

- tRPC：端到端类型安全，适合 monorepo 全栈项目

- GraphQL：`Apollo Server`、`GraphQL Yoga`、`Pothos`（schema builder）

- REST 框架

  （独立 Node 服务）：

  - NestJS（企业级、装饰器、模块化）
  - Fastify（高性能）
  - Express / Koa（老牌）
  - Hono（边缘运行时友好，轻量）

- API 文档：`swagger-jsdoc`、`@nestjs/swagger`、`scalar`

------

## 五、数据库 & ORM

| 类型     | 推荐                                                         |
| :------- | :----------------------------------------------------------- |
| ORM      | Prisma（最流行）、Drizzle ORM（轻量、SQL-like、RSC 友好）、TypeORM、MikroORM |
| 关系型   | PostgreSQL（首选）、MySQL、SQLite                            |
| 云数据库 | Neon、Supabase、PlanetScale、Turso（SQLite at Edge）         |
| NoSQL    | MongoDB（`mongoose`）、Redis、DynamoDB                       |
| 缓存     | Redis（`ioredis`）、Upstash Redis（Serverless 友好）         |
| 搜索     | Elasticsearch、MeiliSearch、Algolia、Typesense               |

------

## 六、认证 & 授权

- Auth.js (NextAuth v5)：Next.js 官方推荐
- Clerk：开箱即用、UI 完善（付费）
- Lucia（已停止维护，建议迁移）
- better-auth：新兴框架，TS 友好
- Supabase Auth / Firebase Auth
- Keycloak / Casdoor：自建方案
- 加密：`bcrypt`、`argon2`、`jose`（JWT）

------

## 七、文件 / 媒体

- 图片：`next/image`（内置优化）、`sharp`（服务端处理）
- 上传：`uploadthing`、`AWS S3 SDK`、`@vercel/blob`、`Cloudflare R2`
- 富文本：`Tiptap`、`Lexical`（Meta）、`Slate`、`Quill`
- Markdown：`react-markdown`、`remark`、`rehype`、`shiki`（代码高亮）
- MDX：`@next/mdx`、`contentlayer`、`velite`、`fumadocs`（文档站）

------

## 八、工程化 & 工具链

| 类型      | 推荐                                         |
| :-------- | :------------------------------------------- |
| 包管理    | pnpm（首选）、bun、yarn                      |
| Monorepo  | Turborepo（Vercel 出品）、Nx                 |
| 代码规范  | ESLint + Prettier + Biome（一站式，高性能）  |
| Git Hooks | `husky` + `lint-staged` + `commitlint`       |
| 类型      | TypeScript（必备）                           |
| 环境变量  | `@t3-oss/env-nextjs`（带类型校验）、`dotenv` |
| 打包工具  | Turbopack（Next 内置）、Webpack、Rspack      |

------

## 九、测试

- 单元/集成：Vitest（推荐）、Jest
- 组件：Testing Library (`@testing-library/react`)
- E2E：Playwright（首选）、Cypress
- Mock：MSW (Mock Service Worker)
- 可视化：Storybook（组件开发与文档）

------

## 十、可观测性 / 性能 / 安全

- 错误监控：Sentry、Bugsnag
- 日志：`pino`（高性能）、`winston`、Logtail
- APM：Datadog、New Relic、OpenTelemetry
- 分析：Vercel Analytics、PostHog、Plausible、Umami
- 限流/防护：`@upstash/ratelimit`、Cloudflare Turnstile（验证码）
- 安全：`helmet`（Express）、`csrf`、`zod` 校验输入

------

## 十一、其他高频实用库

- 日期：date-fns（推荐）、Day.js、Luxon（不再推荐 moment）
- HTTP 客户端：`fetch`（原生，Next 已增强）、`axios`、`ky`、`ofetch`
- 工具函数：`lodash-es`、`radash`、`es-toolkit`（更现代的 lodash 替代）
- 国际化（i18n）：next-intl（推荐）、`next-i18next`、`react-i18next`、Lingui
- 邮件：`Resend` + `react-email`（最佳组合）、Nodemailer、SendGrid
- 支付：Stripe SDK、Paddle
- 队列/任务：BullMQ + Redis、Inngest（Serverless 友好）、Trigger.dev
- WebSocket / 实时：Socket.IO、Pusher、Ably、Soketi、`partykit`
- AI / LLM：Vercel AI SDK (`ai`)、`langchain`、`llamaindex`、OpenAI SDK
- 图表：Recharts、Chart.js、ECharts、`visx`、Tremor（仪表盘）
- 表格：`@tanstack/react-table`、AG Grid
- 拖拽：`dnd-kit`（推荐）、react-dnd
- PDF：`@react-pdf/renderer`、`pdf-lib`、`puppeteer`（生成）

------

## 十二、推荐"开箱即用"组合（2025 现代栈）

如果你新起一个 Next.js 项目，下面这套组合是目前社区最主流、生产可用的：

Next.js 15 (App Router)

\+ TypeScript

\+ Tailwind CSS + shadcn/ui

\+ Drizzle ORM (或 Prisma) + PostgreSQL (Neon/Supabase)

\+ Auth.js v5 (或 Clerk)

\+ TanStack Query + Zustand

\+ React Hook Form + Zod

\+ next-intl (i18n)

\+ Resend + react-email

\+ Vitest + Playwright

\+ Sentry + PostHog

\+ pnpm + Turborepo (如果是 monorepo)

\+ Biome (或 ESLint + Prettier)

\+ 部署到 Vercel / Cloudflare