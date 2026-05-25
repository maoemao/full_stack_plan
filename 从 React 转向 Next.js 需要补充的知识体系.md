# 从 React 转向 Next.js 需要补充的知识体系

既然你已经有 React 基础，那么 Next.js 不是"从零学起"，而是在 React 之上叠加"全栈框架"和"渲染范式"的能力。下面按从易到难、从必学到进阶的顺序梳理。

------

## 一、思维转变（最重要的"前置知识"）

在写代码之前，先建立这几个核心认知，能少走 80% 的弯路：

| 旧 React 思维                    | Next.js 思维                                         |
| :------------------------------- | :--------------------------------------------------- |
| 一切都是 Client Component（CSR） | 默认是 Server Component，需要时才标 `"use client"`   |
| 路由用 `react-router` 配置       | 基于文件系统的约定式路由（App Router）               |
| 数据请求用 `useEffect` + `fetch` | 在 Server 组件里直接 `await fetch()`，无需 useEffect |
| 状态管理是核心问题               | 服务端状态优先，客户端状态变少                       |
| 只有浏览器一个运行环境           | 三个运行环境：Node.js / Edge Runtime / Browser       |
| 打包后是纯静态文件               | 混合渲染：SSR + SSG + ISR + CSR + Streaming          |

核心心智模型：Next.js 是一个"运行在服务端、把结果流式发给浏览器"的 React。

------

## 二、必学知识（核心，按顺序学）

### 1. App Router（路由系统）⭐⭐⭐⭐⭐

这是 Next.js 13+ 的核心，与传统 React 路由差异最大。

- 文件约定

  ：

  - `page.tsx`：页面
  - `layout.tsx`：布局（嵌套、持久化）
  - `loading.tsx`：加载 UI（自动接 Suspense）
  - `error.tsx`：错误边界
  - `not-found.tsx`：404 页面
  - `template.tsx`：每次切换都重新渲染的布局

- 动态路由：`[id]`、`[...slug]`、`[[...slug]]`

- 路由组：`(group)` 不影响 URL，仅组织代码

- 并行路由 / 拦截路由：`@modal`、`(.)photo`（如做图片弹窗预览）

- 导航：`<Link>`、`useRouter()`（来自 `next/navigation`，不是 `next/router`）

- 元数据：`metadata` 导出、`generateMetadata`（替代 react-helmet）

### 2. Server Components vs Client Components ⭐⭐⭐⭐⭐

这是 Next.js 时代最核心的概念，必须吃透：

- 默认是 Server Component（不能用 `useState`、`useEffect`、浏览器 API、事件处理）
- `"use client"` 指令：标记客户端边界
- 不能把 Server Component 作为子组件传给 Client Component，但可以通过 `children` props 传递
- 数据序列化边界：Server 传 Client 的 props 必须是可序列化的（不能传函数、Date 之外的复杂对象会有限制）
- 何时用 Client Component：需要交互、状态、浏览器 API、第三方需 hooks 的库

> 这一点是新手最容易踩坑的地方，建议专门花时间练习。

### 3. 数据获取（Data Fetching）⭐⭐⭐⭐⭐

完全不同于 CSR React：

- Server Component 中直接 `await`：

async function Page() {

  const data = await fetch('https://api.example.com/posts').then(r => r.json())

  return <div>{data.title}</div>

}

- Next.js 增强的 `fetch`

  ：

  - `cache: 'force-cache'` / `'no-store'`
  - `next: { revalidate: 60 }`（ISR）
  - `next: { tags: ['posts'] }`（按 tag 重新验证）

- `revalidatePath` / `revalidateTag`：手动刷新缓存

- 请求去重：同一渲染周期内自动 dedupe

- `unstable_cache`：缓存任意函数（不限于 fetch）

### 4. 渲染策略 ⭐⭐⭐⭐

理解每种模式适用场景：

- SSG（静态生成）：博客、文档、营销页
- SSR（服务端渲染）：用户相关、实时数据
- ISR（增量静态再生成）：电商、CMS
- CSR（客户端渲染）：管理后台
- Streaming + Suspense：分块发送、提升 TTFB
- PPR（Partial Prerendering，实验性）：静态外壳 + 动态内容

### 5. Server Actions ⭐⭐⭐⭐

替代传统 API 路由处理表单/Mutation：

'use server'

async function createPost(formData: FormData) {

  await db.post.create({ data: { title: formData.get('title') } })

  revalidatePath('/posts')

}

- 用法：表单 `action={createPost}`、`useFormState`、`useFormStatus`、`useTransition`
- 安全：Server Actions 是"暴露的 endpoint"，必须做权限校验
- 与传统 API Route 的区别和取舍

### 6. Route Handlers（API 路由）⭐⭐⭐⭐

`app/api/xxx/route.ts` 中导出 `GET / POST / PUT / DELETE`：

export async function GET(req: Request) {

  return Response.json({ ok: true })

}

- 处理 `Request` / `Response`（Web 标准 API）
- 动态路由参数、searchParams
- Edge Runtime 还是 Node Runtime
- 中间件 `middleware.ts`（边缘运行）

------

## 三、进阶知识（项目质量）

### 7. 缓存系统 ⭐⭐⭐⭐⭐（Next.js 最难点）

Next.js 有 4 层缓存，必须搞清楚，否则会遇到"为什么我的数据不更新"：

1. Request Memoization（请求级别去重）
2. Data Cache（fetch 数据缓存，跨请求）
3. Full Route Cache（路由级别 HTML/RSC 缓存）
4. Router Cache（客户端路由缓存）

> Next.js 15 默认行为已调整为更直觉化（`fetch` 默认不缓存），但理解这套机制是必修课。

### 8. 性能优化 ⭐⭐⭐⭐

- `next/image`：自动优化、`priority`、`sizes`
- `next/font`：自动托管字体、避免 CLS
- `next/script`：第三方脚本加载策略（`beforeInteractive` / `afterInteractive` / `lazyOnload`）
- `next/dynamic`：动态导入 + SSR 控制
- Bundle 分析：`@next/bundle-analyzer`
- React `<Suspense>` + Streaming
- `loading.tsx` 配合骨架屏

### 9. 中间件 & 边缘计算 ⭐⭐⭐

- `middleware.ts`：鉴权、A/B 测试、地域重定向、灰度发布
- `matcher` 配置
- Edge Runtime 限制（无 Node API）

### 10. 国际化（i18n）⭐⭐⭐

- 基于路由的 i18n：`/en/about`、`/zh/about`
- 推荐 `next-intl`（与 App Router 适配最好）

### 11. 部署 & 运维 ⭐⭐⭐⭐

- Vercel 部署（最简单，Next 原厂）
- Docker 自建：`output: 'standalone'`
- Cloudflare Pages / Workers（OpenNext）
- Node Server：`next start`
- 环境变量：`NEXT_PUBLIC_*` 暴露给客户端，其他仅服务端
- 日志、监控、告警

### 12. TypeScript 强化 ⭐⭐⭐

如果之前 TS 用得不深，Next.js 项目会逼你补强：

- `Page` / `Layout` 的类型（`params`、`searchParams` 是 Promise，需 `await`）
- `Metadata` 类型
- Server Action 的输入校验（搭配 `zod`）
- 路径别名 `@/*`

------

## 四、配套生态（与 Next.js 协作的库）

这些不是 Next.js 本身，但你迟早要碰：

| 类型 | 必学                                          |
| :--- | :-------------------------------------------- |
| 样式 | Tailwind CSS（Next.js 项目的事实标准）        |
| 组件 | shadcn/ui（拷贝式组件，与 RSC 友好）          |
| 表单 | React Hook Form + Zod                         |
| 数据 | TanStack Query（客户端）/ Zustand（轻量状态） |
| ORM  | Prisma 或 Drizzle                             |
| 鉴权 | Auth.js (NextAuth v5) 或 Clerk                |
| 校验 | Zod（贯穿前后端）                             |

------

## 五、容易踩的坑（提前避雷）

1. `useRouter` 来自 `next/navigation`，不是 `next/router`（那是旧的 Pages Router）
2. Server Component 不能用 `onClick` 等事件，会报错
3. `window` / `localStorage` 只能在 Client Component，否则 SSR 报错
4. Hydration mismatch：服务端渲染结果和客户端首次渲染不一致（最常见于 `Date.now()`、`Math.random()`、主题色等）
5. `fetch` 默认行为（Next 14 默认缓存、Next 15 默认不缓存），版本之间有差异
6. Server Actions 必须 `'use server'`，且参数要可序列化
7. 环境变量：忘了加 `NEXT_PUBLIC_` 导致客户端取不到
8. `"use client"` 是边界，不是污染：标了之后整个组件树往下都是客户端，但子组件依然可以接收 Server Component 作为 children
9. 图片域名白名单：`next.config.js` 的 `images.remotePatterns` 必须配置
10. App Router 的 `params` 在 Next 15 是 Promise：必须 `await`

------

## 六、推荐学习路径（4 周计划）

| 阶段          | 内容                                                         | 产出                                 |
| :------------ | :----------------------------------------------------------- | :----------------------------------- |
| 第 1 周：基础 | 官方教程 + App Router + RSC vs CSC                           | 跑通官方 Learn 教程的 Dashboard 项目 |
| 第 2 周：数据 | 数据获取、缓存、Server Actions、Route Handlers               | 写一个带 CRUD 的博客                 |
| 第 3 周：进阶 | Streaming、Suspense、性能优化、middleware、i18n              | 优化首屏、加上鉴权                   |
| 第 4 周：实战 | 配套生态（Tailwind + shadcn + Drizzle + Auth.js） + 部署 Vercel | 上线一个完整 SaaS Demo               |

------

## 七、推荐资源（高质量、不踩坑）

1. 官方

   （最权威，必看）：

   - [Next.js Learn](https://nextjs.org/learn)（官方互动教程，强烈推荐第一站）
   - [Next.js Docs](https://nextjs.org/docs)
   - [React Docs - Server Components](https://react.dev/reference/rsc/server-components)

2. 视频

   ：

   - Lee Robinson（Next.js VP）的 YouTube 频道
   - Theo (`t3.gg`)：吐槽和讲解都很犀利
   - Jack Herrington：深入原理

3. 开源参考项目

   ：

   - [`next.js/examples`](https://github.com/vercel/next.js/tree/canary/examples)
   - [`taxonomy`](https://github.com/shadcn-ui/taxonomy)（shadcn 作者的示范项目）
   - [`create-t3-app`](https://create.t3.gg/)（全栈最佳实践脚手架）

4. 进阶

   ：

   - Next.js 缓存机制图解（搜 "Next.js Caching"）
   - Vercel 官方 Blog（每次大版本都会写深度文章）

------

## 八、一句话总结

> React 教你"组件怎么写"，Next.js 教你"应用怎么跑"。 重点不是新 API，而是 "服务端优先" 的思维转换 + "路由/渲染/缓存" 三件套。

