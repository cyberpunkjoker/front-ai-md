# Client-First vs Server-First 架构及 Next.js/Nuxt 对比深度解析

> 整理自系列对话，涵盖架构哲学、框架对比、渲染机制、SEO 影响等核心话题

---

## 目录

1. [Client-First vs Server-First 架构](#1-client-first-vs-server-first-架构)
2. [Nuxt 属于哪一种](#2-nuxt-属于哪一种)
3. [Next.js vs Nuxt 全面对比](#3-nextjs-vs-nuxt-全面对比)
4. [导航模型：SSR 首屏 → CSR 跳转 → SSR 刷新](#4-导航模型ssr-首屏--csr-跳转--ssr-刷新)
5. [Next.js 的 Server/Client 组件一致性机制](#5-nextjs-的-serverclient-组件一致性机制)
6. [RSC（React Server Components）规则详解](#6-rscreact-server-components规则详解)
7. [RSC wire format 与 SEO](#7-rsc-wire-format-与-seo)
8. [`'use client'` 组件如何做 SEO](#8-use-client-组件如何做-seo)
9. [Nuxt 如何同时支持 SSR/SSG/ISR/SPA](#9-nuxt-如何同时支持-ssrssgisrspa)
10. [常见问题与误区](#10-常见问题与误区)

---

## 1. Client-First vs Server-First 架构

### 基础说明

**Client-First（客户端优先）** 和 **Server-First（服务端优先）** 是两种截然不同的前端架构哲学。它们决定的是：**"渲染的默认立场在哪一端"**——你的组件默认跑在客户端还是服务端。

### 核心哲学对比

| 维度 | Server-First（服务端优先） | Client-First（客户端优先） |
|------|---------------------------|---------------------------|
| **默认立场** | 所有组件默认是服务端组件，只有标明 `'use client'` 的才跑在客户端 | 所有组件默认是客户端组件（SSR + 水合），只有明确 opt-in 才跑在服务端 |
| **代表框架** | Next.js App Router（RSC 默认）、Remix | TanStack Start、传统 SPA（React/Vue CSR） |
| **交互路径** | 服务端组件不可用 state/effects/事件，需逐层标记 `'use client'` 才能交互 | 组件天然拥有 state 和事件处理能力，服务端能力需显式调用 `createServerFn` |
| **心智模型** | "内容是默认的，交互是例外" | "应用是默认的，服务端优化是工具" |
| **数据获取** | Server Components 内直接 `await fetch()` 或查数据库 | `TanStack Query` + `createServerFn`（类型安全的 RPC 调用） |
| **部署绑定** | 深度绑定特定平台（如 Vercel），利用平台缓存/边缘能力 | 厂商中立，可部署到任何兼容的托管平台 |

### Server-First 的运作方式

```
客户端请求 → 服务端获取数据 → 服务端渲染完整 HTML → 发送到浏览器 → 水合（添加交互）
          ↑                           ↑
    默认所有组件在此执行       只有标记 "use client" 的才需要水合
```

**关键机制 - React Server Components (RSC)**：
- 服务端组件可以**直接访问数据库、文件系统、敏感密钥**
- 服务端组件的依赖**不会发送到客户端**，极大减小 JS 体积
- RSC 返回的不是 HTML，而是一种特殊序列化格式（RSC Payload），可以保持客户端状态的同时更新 UI

```tsx
// Next.js - Server-First 默认
// 这个组件默认跑在服务端，不会在客户端执行
// app/posts/page.tsx
async function PostsPage() {
  // 可以直接查数据库，API key 不会暴露给客户端
  const posts = await db.posts.findMany({ take: 20 })

  return (
    <div>
      {posts.map(post => (
        <PostCard key={post.id} post={post} />
      ))}
    </div>
  )
}

// 直到你需要交互了，才标 "use client"
// app/posts/_components/like-button.tsx
'use client'
function LikeButton({ postId }: { postId: string }) {
  const [liked, setLiked] = useState(false)
  return <button onClick={() => setLiked(!liked)}>❤️</button>
}
```

### Client-First 的运作方式

```
客户端请求 → 服务端发送 HTML 壳 + JS -> 浏览器下载并执行 JS → 获取数据 → 渲染 UI
                                 ↑
                          TanStack Start 默认 SSR + 水合
                          组件天然拥有 state 和事件
```

**关键机制 - Server Functions（RPC 模式）**：
- 服务端能力通过显式的函数定义暴露，就像调用一个类型安全的 API
- 不走 RSC 的 wire format，而是传统的请求-响应模式
- 路由、状态管理、数据获取全部由开发者显式控制

```tsx
// TanStack Start - Client-First 默认
// 组件默认是可交互的，SSR 后水合
// src/routes/posts.tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/posts')({
  loader: async () => {
    const posts = await fetchPosts()
    return posts
  },
  component: PostsPage,
})

function PostsPage() {
  const posts = Route.useLoaderData()
  const [liked, setLiked] = useState(false) // 直接可用，无需 "use client"

  return (
    <div>
      {posts.map(post => (
        <div key={post.id}>
          <h2>{post.title}</h2>
          <button onClick={() => setLiked(!liked)}>❤️</button>
        </div>
      ))}
    </div>
  )
}
```

### 业务场景对照表

| 业务类型 | 推荐模式 | 原因 |
|---------|---------|------|
| **内容型网站**（博客、新闻、文档、营销页） | **Server-First** | SEO 要求高、首屏速度关键、交互需求少 |
| **电商产品页** | **Server-First** | 需要 SEO 曝光、产品信息变化不频繁、CDN 缓存友好 |
| **SEO 敏感型网站** | **Server-First** | 搜索引擎爬虫直接看到完整 HTML |
| **管理后台 / Dashboard** | **Client-First** | 需登录才能访问（无 SEO 需求）、高频交互 |
| **交互密集型应用**（在线文档、Figma 类） | **Client-First** | 重度依赖客户端 state、DOM 操作频繁 |
| **内部工具 / 企业级 SPA** | **Client-First** | 无 SEO 需求、交互复杂 |
| **SaaS 应用**（有公开 Landing Page + 内部交互） | **混合模式** | Landing Page 用 Server-First，应用内用 Client-First |
| **低代码平台 / 可视化编辑器** | **Client-First** | 极端依赖客户端 DOM 操作和浏览器 API |

### 决策树

```
你的应用是否需要 SEO？
├── 是 → 用户是否需要登录才能看到内容？
│   ├── 是 → 只有 Landing Page 需要 SEO → 混合模式（Next.js/Nuxt）
│   └── 否 → Server-First（Next.js/Nuxt/Astro）
└── 否 → 用户交互是否频繁且复杂？
    ├── 是 → Client-First（TanStack Start/React SPA/Vue SPA）
    └── 否 → 评估其他因素
```

---

## 2. Nuxt 属于哪一种

### 结论：Nuxt 既不完全是 Server-First，也不完全是 Client-First

Nuxt 走了一条**"中间道路"——Universal Rendering（通用渲染）**。可以理解为两端之间最**务实、灵活**的选项：默认 SSR，但组件代码天然在两端都能跑，一条配置就能切到 SPA 模式。

### Nuxt 的渲染模型

```
浏览器请求 → 服务端执行 Vue 代码 → 返回完整 HTML → 浏览器显示内容
                                                      ↓
                                          水合（Hydration），Vue 接管
                                          绑定事件监听器，变为可交互
```

### Nuxt vs Server-First vs Client-First 对比

| 维度 | **Server-First** (Next.js RSC) | **Nuxt** (Universal) | **Client-First** (TanStack Start) |
|------|-------------------------------|---------------------|----------------------------------|
| **默认渲染** | 服务端组件（RSC） | SSR + 水合 | CSR + SSR 可选 |
| **组件默认在哪跑** | 服务端，需 `'use client'` 才到客户端 | **两端都跑**（同一份代码） | 客户端，需 opt-in 服务端 |
| **交互屏障** | 有，Server/Client 组件不可相互 import | **无**，所有 .vue 文件天然全能 | 无，组件默认拥有 state |
| **服务端能力** | RSC 直接查数据库 | Nitro 引擎 + `server/` 目录 + useFetch | `createServerFn` 显式定义 |
| **心智模型** | "内容优先，交互是例外" | **"同一份代码，两个环境"** | "应用优先，服务端是工具" |
| **厂商绑定** | 深度绑定 Vercel | 无绑定，可部署到任意平台 | 无绑定，Vite/Nitro 生态 |
| **灵活性** | 较低，受 RSC 规则约束 | **极高**，routeRules 混合模式 | 高，完全控制权 |

### 核心差异：Vue SFC 的"同一份代码"哲学

和 React 的 RSC 不同，Vue 的单文件组件（`.vue`）**天然就是同构的**：

```vue
<!-- Nuxt 中不需要 "use client" -->
<script setup lang="ts">
const counter = ref(0)

const handleClick = () => {
  counter.value++
}

// 服务端专用代码需要用 process.server 显式判断
const dbData = process.server ? await db.query() : null

// 客户端专用代码
const geo = process.client ? navigator.geolocation : null
</script>

<template>
  <div>
    <p>Count: {{ counter }}</p>
    <button @click="handleClick">Increment</button>
  </div>
</template>
```

### 一句话总结

> **Nuxt 不是 Server-First，也不是 Client-First。它是 "All-in-One"——用一套代码同时覆盖 SSR、SSG、ISR、SPA、Edge，你可以为每个页面选择最合适的策略。**

---

## 3. Next.js vs Nuxt 全面对比

### 一图总览

| 维度 | Next.js | Nuxt |
|------|---------|------|
| **底层框架** | React | Vue |
| **默认渲染** | Server Components（Server-First） | Universal Rendering（两端同构） |
| **服务端引擎** | Turbopack + 自定义 Server | **Nitro**（独立通用引擎） |
| **构建工具** | Turbopack（Rust） | Vite 6 |
| **路由** | 文件系统路由（App Router） | 文件系统路由（pages/） |
| **自动导入** | ❌ 需要手动 import | ✅ 组件/composable/工具自动导入 |
| **数据获取** | RSC + Server Actions | `useFetch` / `useAsyncData` + server/api |
| **状态管理** | 无内置（需 Zustand/Redux） | **Pinia** + `useState` |
| **模块系统** | ❌ 无（npm 手动配） | ✅ `nuxt.config.ts` 一行引入模块 |
| **部署锁定** | ⚠️ Vercel 深度优化，迁移有成本 | ✅ 完全厂商中立 |
| **混合渲染** | ✅ route handlers + ISR | ✅ **routeRules**（更直观） |
| **生态规模** | ✅ React 最大生态（10/10） | ⚠️ Vue 较小但够用（7/10） |
| **学习曲线** | App Router + RSC 规则复杂 | 约定大于配置，入门极快 |
| **SEO 工具** | `generateMetadata` API | `useHead` + `@nuxtjs/seo` 模块 |
| **就业市场** | 岗位最多 | Vue 岗位较少但稳定 |

### Next.js 优势

**1. 最大生态 + 最佳就业市场**
```tsx
// 任何第三方库、UI 组件、工具链都有 React 版本
import { useQuery } from '@tanstack/react-query'
import { Button } from '@radix-ui/themes'
```

**2. RSC 架构领先**
- 组件级渲染拆分，客户端 JS 可减少 30%-50%
- React Compiler 自动记忆化，零手写优化
- ISR + Streaming SSR 的灵活组合

**3. 深度 Vercel 集成**
- 一键部署、自动 Preview Deployments
- Edge Functions、Analytics、Image Optimization 开箱即用

### Next.js 劣势

| 痛点 | 具体表现 |
|------|---------|
| **App Router 复杂度高** | RSC 的 server/client 边界、`use client` 规则、缓存策略令人困惑 |
| **频繁 Breaking Changes** | Pages Router 到 App Router 几乎是重写 |
| **Vercel 锁定风险** | Edge Middleware、ISR 等核心功能在 Vercel 外效果差 |
| **没有模块系统** | 每个集成都需手动配置 |
| **没有自动导入** | 每写一个组件都要写 import |

### Nuxt 优势

**1. 开发者体验（DX）碾压级领先**
```typescript
// Nuxt: 一行不用写
// 组件自动导入 → 直接用
<MyButton />

// composables 自动导入 → 直接用
const count = useCounter()
```

**2. Nitro 引擎 = 真·全栈 + 零锁定**
```typescript
export default defineNuxtConfig({
  nitro: {
    preset: 'vercel'  // 或 'cloudflare-pages', 'netlify', 'node-server'
  }
})
```

**3. routeRules 混合渲染最直观**
```typescript
export default defineNuxtConfig({
  routeRules: {
    '/':            { prerender: true },   // SSG
    '/products/**': { swr: 3600 },         // ISR
    '/search':      { ssr: true },         // SSR
    '/admin/**':    { ssr: false },        // SPA
  }
})
```

**4. 小型团队/个人开发者友好**
- 从 `npx nuxi init` 到跑起来最快
- 无需做大量的架构决策

### Nuxt 劣势

| 痛点 | 具体表现 |
|------|---------|
| **生态较小** | UI 组件库、第三方集成选择远少于 React |
| **就业市场小** | 大厂招聘以 React 为主 |
| **"魔法"可能隐藏问题** | 自动导入出问题难排查 |
| **性能上限稍低** | Vue 响应式系统在极端场景不如 React Fiber + RSC 灵活 |
| **React 创新滞后** | RSC、React Compiler 等前沿技术需等 Nuxt 自己实现 |

### 选型建议

| 你的情况 | 推荐 |
|---------|------|
| 大厂就业/跳槽 | **Next.js**（React 岗位最多） |
| 个人项目/创业快速验证 | **Nuxt**（开发效率最高） |
| 内容型网站（博客/营销/电商） | 均可，但 Nuxt routeRules 更直观 |
| 重度交互 SPA（Dashboard/编辑器） | **Nuxt**（无 RSC 边界负担） |
| 大团队企业级应用 | **Next.js**（React 生态 + 大厂最佳实践多） |
| 部署灵活性要求高（多平台） | **Nuxt**（Nitro 零锁定） |
| SEO 极致优化需求 | **Next.js**（RSC 更精细） |

---

## 4. 导航模型：SSR 首屏 → CSR 跳转 → SSR 刷新

### 关键修正

> **一个常见的误解**："Nuxt 是首屏 SSR → 跳转 CSR → 刷新 SSR，而 Next.js 全程 SSR。"

**这是错的。Next.js 也是"首屏 SSR → 跳转 CSR → 刷新 SSR"。**

### 两者的导航模型完全一致

```
首次访问 /blog
    │
    ▼
浏览器请求 → 服务端渲染完整 HTML → 返回给浏览器 → 显示内容 → 水合
(SSR)                                                   (Hydration)
                                                            │
点击 <Link href="/about">                                    │
    │                                                       │
    ▼                                                       │
客户端 JS 接管 → 请求 RSC Payload（Next）/ JSON（Nuxt）
→ 局部更新 DOM（CSR 跳转，无整页刷新）
    │
    ▼
页面切换完成，内容变化，浏览器图标不转
    │
点击浏览器刷新按钮
    │
    ▼
重新走 SSR 全流程
```

### Next.js 的导航流程（官方文档）

```tsx
import Link from 'next/link'

// 当 Link 出现在视口中 → 自动预取目标页面的 RSC Payload
// 用户点击 Link → 客户端直接使用预取的数据渲染
// 不需要向服务端发送完整请求 → 跳转"近乎瞬时的"
export default function Nav() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/about">About</Link>
    </nav>
  )
}
```

> Next.js 官方文档："Client-side transitions are what makes a server-rendered app feel like client-rendered apps."

### 那 CSR 跳转时，数据库代码在哪执行？

这是最核心的机制。点击跳转时，B 页面的 `db.query()` **依然在服务端执行**：

```
用户在 A 页面，点击 <Link href="/b">
            │
            ▼
    客户端拦截导航（浏览器图标不转）
            │
            ▼
    客户端向服务端发送 HTTP 请求
    请求 B 页面的 RSC Payload（非整页 HTML）
            │
            ▼
    🔴 服务端接收到请求
    → 执行 B 页面的 Server Component 代码
    → db.query('SELECT * FROM products') ← ✅ 在服务端执行
    → 生成 RSC Payload（序列化组件树）
            │
            ▼
    服务端返回 RSC Payload
            │
            ▼
    客户端 React 接收 RSC Payload
    → 解析 payload，对比当前 DOM
    → 只更新变化的部分
    → 页面从 A 变成 B
```

| | 首次访问 | 点击 Link 跳转 |
|--|---------|---------------|
| **请求什么** | 请求完整 HTML 页面 | 请求 **RSC Payload**（轻量 JSON） |
| **服务端做什么** | 执行全部 Server Component → 产出 HTML + RSC Payload | **再次执行** B 页面的 Server Component → 产出 RSC Payload |
| **`db.query()` 在哪执行** | ✅ 服务端 | ✅ **仍然是服务端** |
| **客户端做什么** | 显示 HTML → 水合 | 接收 RSC Payload → 局部更新 DOM |
| **浏览器刷新** | ✅ 是 | ❌ 无刷新 |

### Next 与 Nuxt 导航的差异

```
Next.js 客户端导航：
  Link 点击 → fetch RSC Payload (MIME: text/x-component)
           → Payload 包含组件树 + 数据
           → 客户端直接根据 Payload 更新 DOM
           → 不需要客户端重新执行组件代码

Nuxt 客户端导航：
  NuxtLink 点击 → fetch API JSON (MIME: application/json)
                → 返回纯数据
                → 客户端 Vue 拿到数据后自行渲染模板
                → 客户端重新执行组件代码
```

| | Next.js（RSC Payload） | Nuxt（useFetch） |
|--|----------------------|-----------------|
| **客户端导航时发什么** | 请求 RSC Payload | 请求 API JSON |
| **额外 API 层** | 不需要，Server Component 直查数据库 | 需要 `server/api/` 作为桥梁 |
| **返回什么** | 序列化的组件树（数据和结构一体） | 纯 JSON 数据 |
| **谁负责渲染** | 客户端 React 根据 payload 更新 DOM | 客户端 Vue 拿到数据后自行渲染 |
| **`db.query()` 在哪执行** | 在 Server Component 中直查 | 在 API Route 中查 |

---

## 5. Next.js 的 Server/Client 组件一致性机制

### 核心认知：Server 和 Client 是"不同世界的代码"

Server Components 和 Client Components 的代码**不是同一份代码在两个环境执行**，而是：
- **Server Component 的代码** → 只在服务端执行，**客户端永远不会看到这段代码**
- **Client Component 的代码** → 先后在两端执行（先服务端 SSR 产出 HTML，再客户端水合绑定事件）

### Server Component：只在服务端跑一次

```tsx
// 这是一个 Server Component（默认）
// app/page.tsx
async function Page() {
  // ⚡ 这行代码只在服务端执行
  const friends = await db.query('SELECT * FROM friends')

  // ⚡ 服务端将数据渲染为 HTML
  return (
    <div>
      {friends.map(f => <a key={f.id} href={f.url}>{f.name}</a>)}
    </div>
  )
}
```

**流程**：
```
服务端执行 Page()
  → db.query() 查数据库 ✅（没问题，这是在服务端）
  → 渲染 HTML: <a href="...">name</a> ✅
  → 生成 RSC Payload
  → 将 HTML + RSC Payload 发给客户端

客户端收到
  → 直接显示 HTML（无需执行 Page 的代码）
  → Page 函数的代码永远不会下载到客户端
```

**Server Components 没有"两端都执行"的环节**。它只在服务端执行一次，输出 HTML 给客户端直接展示。

### Client Component：服务端和客户端各执行一次

```tsx
'use client'
function Counter() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>
}
```

**流程**：
```
服务端渲染阶段
  → 执行 Counter 函数
  → useState(0) → count = 0
  → 渲染 <button>0</button>
  → 产出 HTML 发给客户端

客户端水合阶段
  → 下载 Counter 的 JS bundle
  → React 在浏览器中"重新执行"Counter
  → useState(0) → count = 0（必须和服务端一致）
  → 将虚拟 DOM 与已有 HTML 匹配（水合）
  → 绑定 onClick 事件
```

**一致性要求**：服务端和客户端两次执行 Counter，**必须得到完全相同的输出**。

### 关键限制：Client Component 不能访问数据库

```tsx
'use client'
function FriendsList() {
  // ❌ 下面这段代码在客户端执行时根本跑不了
  // const friends = await db.query('SELECT * FROM friends')
  // → 客户端没有数据库连接，会直接报错
}
```

**正确模式**：Server Component 查数据库，通过 props 传给 Client Component

```tsx
// Server Component
async function Page() {
  const friends = await db.query('SELECT * FROM friends')  // 服务端查
  return <FriendsList friends={friends} />                  // 传给客户端
}

// 'use client'
function FriendsList({ friends }: { friends: Friend[] }) {
  const [filter, setFilter] = useState('')
  const filtered = friends.filter(f => f.name.includes(filter))

  return (
    <div>
      <input onChange={e => setFilter(e.target.value)} />
      {filtered.map(f => <a key={f.id} href={f.url}>{f.name}</a>)}
    </div>
  )
}
```

### 对比 Nuxt 的"同构"模型

```
Next.js 模型（分离式）：
  Server Code ──→ RSC Payload ──→ Client 解析组装
                                       ↑
  Client Code ──────────────────────────┘
  （两部分代码物理隔离）

Nuxt 模型（同构式）：
  .vue 文件 ──→ 服务端执行 ──→ HTML ──→ 客户端显示
            ──→ 客户端再执行 ──→ 水合绑定事件
  （同一份代码跑两次）
```

| 场景 | Next.js | Nuxt |
|------|---------|------|
| **代码只应跑服务端**（查 db、读密钥） | 默认就是，放心写 | 需 `process.server` 或 `server/` 目录 |
| **代码只应跑客户端**（`window`、`localStorage`） | 必须移入 `'use client'` 文件 | 需 `onMounted()` 或 `<ClientOnly>` |
| **代码两端都能跑**（纯渲染、计算） | 取决于有无 `'use client'` | 默认就是，什么也不用做 |
| **加一个交互按钮** | 新建 `'use client'` 文件 | 直接在 `.vue` 中写 `onClick` |

---

## 6. RSC（React Server Components）规则详解

### 规则速查表

| 能力 | 服务端组件（RSC） | 客户端组件（`'use client'`） |
|------|-----------------|--------------------------|
| `useState` / `useReducer` | ❌ | ✅ |
| `useEffect` / `useLayoutEffect` | ❌ | ✅ |
| `useRef` | ❌ | ✅ |
| `useContext` | ❌ | ✅ |
| `onClick` / `onChange` 等事件 | ❌ | ✅ |
| `window` / `document` / `localStorage` | ❌ | ✅ |
| **async/await**（直接） | ✅ | ❌ |
| **直接访问数据库/文件系统** | ✅ | ❌ |
| **读取环境变量** | ✅ | ❌ |
| **传函数 prop 给子组件** | ❌（不可序列化） | ✅ |

### 序列化规则

从服务端组件传递 props 给客户端组件时，数据类型有限制：

```tsx
// ✅ 可以传递的
<ClientComponent
  str="hello"
  num={42}
  bool={true}
  arr={[1, 2, 3]}
  obj={{ a: 1 }}
  nullVal={null}
  date={date.toISOString()}
  map={Object.fromEntries(map)}
/>

// ❌ 不能传递的
<ClientComponent
  date={new Date()}          // ❌ Date 不可序列化
  map={new Map()}            // ❌ Map 不可序列化
  set={new Set()}            // ❌ Set 不可序列化
  fn={() => {}}              // ❌ 函数不可序列化
  undefined={undefined}      // ❌ undefined
  classInstance={new MyClass()} // ❌ class 实例
/>
```

### 服务端组件的关键特征

```tsx
// 1. 可以是 async 函数
async function ServerComponent() {
  const data = await db.query(...)
  return <div>{data.title}</div>
}

// 2. 代码不会打包到客户端 JS 中
// 可以安全引入大体积库
import { marked } from 'marked'  // 这个库不会发送到客户端
function MarkdownRenderer({ content }: { content: string }) {
  return <div dangerouslySetInnerHTML={{ __html: marked(content) }} />
}

// 3. 不能在服务端组件中使用 Context
```

### 推荐架构模式：Server Parent + Client Children

```tsx
// ✅ 推荐的最佳实践
export default async function ProductPage({ params }: { params: { id: string } }) {
  const product = await db.products.findUnique({ where: { id: params.id } })
  const reviews = await db.reviews.findMany({ where: { productId: params.id } })

  return (
    <div>
      {/* 服务端渲染：SEO 友好，零 JS 开销 */}
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      <PriceTag price={product.price} />

      {/* 客户端叶子节点：最小化 use client 范围 */}
      <AddToCartButton productId={product.id} />
      <ReviewSection reviews={reviews} />
    </div>
  )
}
```

---

## 7. RSC wire format 与 SEO

### 需要澄清的误解

RSC 的 wire format（RSC Payload）**不等于最终输出给浏览器的内容**。

```
RSC Payload（内部序列化格式）
↓
Next.js 将其嵌入 HTML 中的 <script> 标签
↓
浏览器收到的实际 HTML：
  - 完整的 HTML 内容（爬虫看到的内容）
  - 一个 <script> 标签中包含 RSC Payload 数据
```

### 爬虫看到的内容

```html
<!-- 浏览器收到的实际 HTML（爬虫看到的内容） -->
<html>
  <head>
    <title>博客文章 - SEO 友好标题</title>
    <meta name="description" content="..." />
  </head>
  <body>
    <h1>这是一篇博客文章</h1>
    <p>文章正文内容... 爬虫可以直接抓取</p>

    <!-- RSC Payload 只是一个 script 标签，不影响内容 -->
    <script>
      self.__RSC__ = { /* 序列化数据，用于客户端恢复 */ }
    </script>
  </body>
</html>
```

**结论**：**RSC 的 wire format 完全不影响 SEO**。因为爬虫看到的是完整 HTML，内容已经渲染为真实 DOM 元素。

### ⚠️ 但有一个重要限制

**爬虫不会解析 `__RSC__` 中的数据**。

| 数据位置 | 爬虫能否理解 | 原因 |
|---------|------------|------|
| **真实 HTML 标签**（`<a>`、`<h1>`、`<p>`） | ✅ **能** | 爬虫解析 DOM 树直接获取 |
| **JSON-LD 结构化数据**（`<script type="application/ld+json">`） | ✅ **能** | Google 专门解析此类标签 |
| **RSC Payload**（`<script>self.__RSC__ = {...}</script>`） | ❌ **不能** | 框架内部数据格式，非标准化 SEO 数据 |
| **JS 动态渲染的内容** | ⚠️ 有时能 | Google 会执行 JS，但延迟大、不可靠 |

**所以**：SEO 内容必须渲染为真实 HTML 标签，不能只存在于 RSC Payload 中再通过客户端 JS 渲染。

### 正确的 SEO 做法

```tsx
// ✅ 正确：SEO 内容作为真实 HTML 渲染
async function FriendsPage() {
  const friends = await getFriends()

  return (
    <div>
      {/* ✅ 友链作为真实 <a> 标签渲染到 HTML */}
      <ul>
        {friends.map(f => (
          <li key={f.id}>
            <a href={f.url} target="_blank" rel="noopener">{f.name}</a>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

```tsx
// ✅ 配合 JSON-LD 结构化数据增强 SEO
async function ProductPage({ params }) {
  const product = await getProduct(params.id)

  return (
    <>
      {/* ✅ JSON-LD：爬虫专门解析这个标签 */}
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{
          __html: JSON.stringify({
            "@context": "https://schema.org",
            "@type": "Product",
            "name": product.name,
            "description": product.description,
            "offers": {
              "@type": "Offer",
              "price": product.price,
            }
          })
        }}
      />

      {/* ✅ 内容也渲染为真实 HTML */}
      <h1>{product.name}</h1>
      <p>{product.description}</p>
    </>
  )
}
```

---

## 8. `'use client'` 组件如何做 SEO

### 关键理解：`'use client'` ≠ 纯 CSR

```tsx
// ❌ 很多人以为的：
'use client' → 组件只在浏览器运行 → 爬虫看不到内容

// ✅ 实际的情况：
'use client' → 组件在服务端也渲染（产出 HTML）→ 然后在水合阶段接管
```

**`'use client'` 组件的生命周期**：

```
1. 服务端渲染（SSR phase）
   ↓ 产出完整 HTML → 发送给浏览器
2. 浏览器显示 HTML（爬虫此刻已经抓到内容）
   ↓
3. 下载 JS bundle → 水合（Hydration）
   ↓
4. 组件变为可交互（绑定 onClick 等事件）
```

### LikeButton 的例子

```tsx
// components/LikeButton.tsx
'use client'
function LikeButton({ postId }: { postId: string }) {
  const [liked, setLiked] = useState(false)
  return <button onClick={() => setLiked(!liked)}>❤️ {liked ? '已赞' : '点赞'}</button>
}

// app/posts/[id]/page.tsx（服务端组件）
async function PostPage({ params }: { params: { id: string } }) {
  const post = await getPost(params.id)

  return (
    <article>
      <h1>{post.title}</h1>           {/* ✅ 爬虫能看到 */}
      <p>{post.content}</p>           {/* ✅ 爬虫能看到 */}
      <LikeButton postId={post.id}/>  {/* ✅ 按钮 HTML 也在页面中 */}
    </article>
  )
}
```

**LikeButton 的 SEO 表现**：
- 服务端渲染阶段，LikeButton **确实产出了 HTML**：`<button>❤️ 点赞</button>`
- **爬虫能看到这个按钮的文字内容**
- 水合后，按钮才获得交互能力

### ❌ 这样做会毁掉 SEO

```tsx
// ❌ 错误：整个 page.tsx 都标为 'use client'
'use client'
function PostPage({ params }: { params: { id: string } }) {
  const [post, setPost] = useState(null)
  useEffect(() => {
    fetch(`/api/posts/${params.id}`).then(...)
  }, [params.id])
  // 内容在 useEffect 中获取，爬虫抓取不到
}
```

### 正确策略：Leaf Component 模式

> **"Move interactivity as far down the component tree as possible."**

```
┌─────────────────────────────┐
│ page.tsx（Server Component）│ ← 内容、SEO 元数据在这里
├─────────────────────────────┤
│  ProductCard（Server）      │ ← 产品信息 HTML
├─────────────────────────────┤
│  LikeButton（'use client'）  │ ← 只在叶子节点标 use client
└─────────────────────────────┘
```

---

## 9. Nuxt 如何同时支持 SSR/SSG/ISR/SPA

### 三层架构

#### 第一层：Nitro 服务端引擎

Nitro 是独立于 Vue 的通用服务端引擎，统一了所有渲染模式的实现：

```typescript
// Nitro 处理请求的简化逻辑
async function handleRequest(url: string): Promise<Response> {
  const rule = matchRouteRule(url)

  switch (rule.mode) {
    case 'prerender':
      return serveStaticFile(url)  // 返回构建时生成的 HTML
    case 'ssr':
      return renderOnServer(url)   // 每次请求实时渲染
    case 'spa':
      return serveShell(url)       // 返回空的 HTML 壳
    case 'swr':
      return serveWithRevalidate(url, rule.swr)  // ISR 策略
  }
}
```

#### 第二层：Route Rules

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    // SSG：构建时生成 HTML → CDN → 永远不变
    '/':              { prerender: true },
    '/about':         { prerender: true },
    '/blog/**':       { prerender: true },

    // ISR：构建时生成 → 缓存 1 小时 → 后台重新生成
    '/products/**':   { swr: 3600 },

    // SSR：每次请求实时渲染
    '/user/**':       { ssr: true },
    '/search':        { ssr: true },

    // SPA：返回空 HTML 壳 → 客户端渲染全部
    '/dashboard/**':  { ssr: false },
    '/admin/**':      { ssr: false },
  }
})
```

#### 第三层：构建时的三步处理

```
                         Nuxt Build
                              │
         ┌────────────────────┼────────────────────┐
         ▼                    ▼                    ▼
    Step 1:              Step 2:              Step 3:
    Prerender            Bundle App           Build Nitro Server
         │                    │                    │
    prerender:true       .output/public/      .output/server/
    的页面生成            静态资源              Nitro 运行时
    静态 HTML
```

### 实际部署后的运行流程

```
用户请求 /blog/hello-world
              │
              ▼
    CDN (Cloudflare/Vercel/Netlify)
              │
    命中 prerender 页面？
    ├── 是 → 直接返回构建时生成的 HTML（SSG）
    │
    └── 否 → 请求到达 Nitro 服务
              │
              检查 routeRules
              ├── swr: 3600 → 缓存有效？是 → 返回缓存
              │                         否 → SSR + 缓存
              ├── ssr: true  → 执行 Vue SSR 渲染完整 HTML
              ├── ssr: false → 返回 SPA 壳
              │
              ▼
          返回响应给浏览器
```

### 例子：电商站点的混合渲染

| 页面 | 渲染模式 | 速度 | SEO | 数据新鲜度 |
|------|---------|------|-----|-----------|
| 首页 `/` | SSG | ⚡ 极快（CDN） | ✅ 完美 | 构建时固定 |
| 产品 `/products/123` | ISR（5min） | ⚡ 快（缓存） | ✅ 完美 | 最多 5 分钟旧 |
| 搜索 `/search?q=xxx` | SSR | 🔄 中等 | ✅ 完美 | 实时 |
| 后台 `/dashboard` | SPA | 🐢 首屏慢 | ❌ 不需要 | 实时 |

---

## 10. 常见问题与误区

### 误区 1：对交互密集型应用全程使用 Server-First

```tsx
// ❌ 错误：实时协作编辑器，所有组件都用 RSC
async function EditorPage() {
  const doc = await db.docs.findUnique({ where: { id: '...' } })
  return <Editor doc={doc} />  // 编辑器重度依赖 DOM 操作
}
```

```tsx
// ✅ 正确：编辑器作为客户端岛屿
async function EditorPage() {
  const doc = await db.docs.findUnique({ where: { id: '...' } })
  return <EditorWrapper doc={doc} />
}

'use client'
function EditorWrapper({ doc }: { doc: Doc }) {
  return <Editor doc={doc} />
}
```

### 误区 2：对内容型网站使用纯 Client-First SPA

```tsx
// ❌ 错误：博客用纯 CSR SPA
function BlogApp() {
  const [posts, setPosts] = useState([])
  useEffect(() => {
    fetch('/api/posts').then(r => r.json()).then(setPosts)
  }, [])
  // 搜索引擎看到的是空白 HTML
}
```

```tsx
// ✅ 正确：博客用 Server-First
async function BlogPage() {
  const posts = await fetchPosts() // 服务端执行
  return posts.map(p => <ArticleCard key={p.id} post={p} />)
}
```

### 误区 3：认为 Next.js "全程 SSR"，Nuxt "跳转 CSR"

**事实**：两者的导航模型完全一致——首屏 SSR，跳转 CSR，刷新重新 SSR。

### 误区 4：认为 `'use client'` 不做 SSR

**事实**：`'use client'` 组件在服务端也会渲染产出 HTML，爬虫能看到内容。问题只出现在你把整页标为 `'use client'` 且在 `useEffect` 中获取数据时。

### 误区 5：认为 RSC Payload 中的数据爬虫能理解

**事实**：`__RSC__` 是框架内部序列化格式，爬虫不会解析。SEO 内容必须渲染为真实的 HTML 标签。JSON-LD（`<script type="application/ld+json">`）是 Google 专门支持的结构化数据格式，与 `__RSC__` 不同。

---

## 参考资源

- [React Official - 'use client' directive](https://react.dev/reference/rsc/use-client)
- [React Server Components RFC](https://github.com/reactjs/rfcs/blob/main/text/0188-server-components.md)
- [Next.js 官方 - Linking and Navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
- [Nuxt 官方 - Rendering Modes](https://nuxt.com/docs/4.x/guide/concepts/rendering)
- [TanStack Start vs Next.js 官方对比](https://tanstack.com/start/latest/docs/framework/react/start-vs-nextjs)
- [Google - JavaScript SEO Basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics)
- [Google - Structured Data with JavaScript](https://developers.google.com/search/docs/appearance/structured-data/generate-structured-data-with-javascript)
