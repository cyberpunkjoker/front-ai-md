# 边缘节点（Edge）完整指南

> 涵盖：ESR 原理、Nitro 的 CDN 集成、缓存配置与调试、实际响应头分析、常见问题排查

---

## 目录

1. [Edge-Side Rendering（ESR）原理](#1-edge-side-renderingesr原理)
2. [Nitro 如何使 ESR 成为可能](#2-nitro-如何使-esr-成为可能)
3. [ESR 需要多国服务器吗](#3-esr-需要多国服务器吗)
4. [外部后台如何通知缓存更新](#4-外部后台如何通知缓存更新)
5. [响应头分析：真实问题诊断](#5-响应头分析真实问题诊断)
6. [CDN 缓存为什么不生效（常见问题排查）](#6-cdn-缓存为什么不生效常见问题排查)
7. [Nuxt routeRules 完整配置指南](#7-nuxt-routerules-完整配置指南)
8. [判断请求是否命中 CDN 缓存](#8-判断请求是否命中-cdn-缓存)
9. [Nitro 的缓存体系](#9-nitro-的缓存体系)
10. [各 CDN 平台对比与配置](#10-各-cdn-平台对比与配置)

---

## 1. Edge-Side Rendering（ESR）原理

### 1.1 核心概念

ESR **不是一个独立的渲染模式，而是一种部署策略**。

```
普通 SSR：
  用户 → CDN（只做静态缓存）→ 回源到中央服务器渲染 SSR → CDN → 用户

ESR：
  用户 → 最近的边缘服务器（直接在这里执行 Vue SSR 渲染！）→ 用户
```

### 1.2 三个角色的配合

| 角色 | 职责 |
|------|------|
| **源站（Origin Server）** | 数据库读写、写操作 API、兜底渲染 |
| **边缘服务器（Edge Server）** | 直接执行 Vue SSR 渲染、缓存热数据、处理请求 |
| **用户浏览器** | 接收 HTML → 显示 → 水合 → 交互 |

### 1.3 一次完整的 ESR 请求流程

```
用户请求（如东京用户访问）
  ↓
DNS 解析 → 路由到东京最近的边缘节点
  ↓
边缘节点检查是否有缓存的 HTML？
  ├── 有 → 直接返回（Cache Hit）
  └── 无 → 边缘节点直接执行 Vue SSR
            → 如果需要数据，从本地缓存或回源获取
            → 生成完整 HTML
            → 缓存到边缘节点
            → 返回给用户
```

### 1.4 ESR 与 Route Rules 的配合

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  nitro: { preset: 'cloudflare-pages' },
  routeRules: {
    '/':            { prerender: true },  // 完全静态，边缘直接返回
    '/products/**': { isr: 3600 },        // ISR，边缘缓存 + 后台重新生成
    '/search':      { ssr: true },        // SSR，边缘实时渲染
    '/admin/**':    { ssr: false },       // SPA，边缘返回空壳
  }
})
```

### 1.5 ESR 的优缺点

| ✅ 优势 | ❌ 劣势 |
|--------|--------|
| 全球低延迟（TTFB 从 200ms 降到 20ms） | 冷启动（边缘节点首次需回源） |
| 自动伸缩，流量爆发自动分摊 | 数据库不能直连，需通过 API 层 |
| 无厂商锁定（Nitro 支持切换 preset） | 写操作需要回源到中央服务器 |
| SEO 友好（仍然是 SSR） | 调试困难（分布式环境） |
| 可混合 SSG/ISR/SSR/SPA | 成本不确定（按执行次数计费） |

### 1.6 何时使用 ESR

| ✅ 适合 | ❌ 不适合 |
|--------|----------|
| 全球用户分布 | 用户集中在单一区域 |
| 读多写少（内容型网站、电商） | 写操作极频繁 |
| 内容动态但变化不频繁（配合 ISR） | 强实时需求（协同编辑） |
| 需要 SEO | 数据库查询极重 |

---

## 2. Nitro 如何使 ESR 成为可能

### 2.1 Preset 机制

Nitro 做了一层**平台抽象**，同一份代码可部署到任何边缘平台：

```typescript
// nuxt.config.ts — 只需一行配置
export default defineNuxtConfig({
  nitro: {
    preset: 'cloudflare-pages',  // Cloudflare Workers
    // preset: 'vercel-edge',    // Vercel Edge
    // preset: 'netlify-edge',   // Netlify Edge
    // preset: 'node-server',    // 普通 Node.js
  }
})
```

### 2.2 Nitro 构建时做了什么

```
你写的代码（通用）              Nitro Build                   平台特定输出
                                │
server/api/*.ts                 │
pages/*.vue                     │           Cloudflare Workers:
middleware/*.ts        ────────→│────→      export default { async fetch(...) }
plugins/*.ts                    │
                                │           Vercel Edge:
                                │           export const config = { ... }
                                │           export default async (...)
```

具体步骤：

1. **Tree-shake** 无用代码
2. **打包依赖**
3. **应用平台适配器**（将通用 API 转为平台 API）
4. **生成平台特定的输出**

### 2.3 Nitro 自动为你做的 CDN 配置

| Nitro 自动完成的（你不需要操心） |
|--------------------------------|
| 生成平台特定的函数签名（Workers fetch / Lambda handler） |
| 根据 routeRules 自动设置 `Cache-Control` 头 |
| 自动生成 CDN 路由映射（vercel.json / _redirects） |
| 处理缓存读写逻辑（读缓存→命中返回→未命中渲染→写入） |
| 添加平台 CDN 需要的标记头 |
| 处理环境变量的跨平台兼容 |

| 你需要做的 |
|-----------|
| 选对 preset |
| 配置 routeRules |
| 在平台控制台连接 Git 仓库 |
| 在平台控制台设置环境变量 |

### 2.4 Nitro 的 CDN 集成原理

```typescript
// Nitro 构建后为 Cloudflare 生成的代码（非用户编写）
export default {
  async fetch(request, env, ctx) {
    // 1. 尝试从 Cloudflare 缓存读取
    const cacheKey = new Request(url.toString())
    const cached = await caches.default.match(cacheKey)

    if (cached) {
      // 命中缓存，直接返回（这行代码让 CF-Cache-Status: HIT）
      return cached
    }

    // 2. 未命中，执行 SSR
    const response = await renderNuxtApp(request)

    // 3. 将响应存入 Cloudflare 缓存
    ctx.waitUntil(caches.default.put(cacheKey, response.clone()))

    return response
  }
}
```

包含预设构建、路由规则编译和响应头注入：

```typescript
// 你的 routeRules 配置：
routeRules: { '/products/**': { swr: 3600 } }

// Nitro 生成的运行时逻辑：
async function handleRequest(url, event) {
  if (url.match(/^\/products\//)) {
    // 自动添加 Cache-Control 头
    setHeader(event, 'Cache-Control',
      'public, s-maxage=3600, stale-while-revalidate=3600'
    )
    // 自动添加 CDN 需要的标记头
    setHeader(event, 'CDN-Cache-Control',
      'public, s-maxage=3600'
    )
  }
}
```

---

## 3. ESR 需要多国服务器吗

### 3.1 核心澄清：边缘节点不是你部署的

**边缘节点是 CDN 平台提供的，你不需要自己部署服务器到全球各地。**

```
你的服务器（只有一台，在中国）
  │ 回源获取数据
  ▼
Cloudflare / Vercel / Netlify（拥有全球 300+ 边缘节点）
  │
  ▼
┌────┬────┬────┬────┬────┬────┬────┐
│东京│纽约│伦敦│巴黎│悉尼│新加坡│上海│  ← 这些节点是平台的，不是你的
└─┬──┴─┬──┴─┬──┴─┬──┴─┬──┴─┬──┴─┬──┘
  │    │    │    │    │    │    │
 用户  用户 用户 用户 用户 用户 用户
```

### 3.2 你的场景分析

| 你的服务器位置 | 用户位置 | 传统 SSR | ESR |
|--------------|---------|---------|-----|
| 中国 | 中国 | ✅ 30-50ms，够用 | ❌ 没必要 |
| 中国 | 全球 | ❌ 200-300ms | ✅ 20-50ms |
| 中国 | 中国 + 全球 | ❌ 海外慢 | ✅ 用阿里云/腾讯云边缘平台 |

### 3.3 注意：中国大陆的特殊性

| 平台 | 中国大陆覆盖 |
|------|-------------|
| **Cloudflare** | 企业版 + 备案（京东云合作节点） |
| **Vercel** | ❌ 无中国节点 |
| **Netlify** | ❌ 无中国节点 |
| **阿里云 ESA** | ✅ 中国大陆 + 全球 |
| **腾讯云 EdgeOne** | ✅ 中国大陆 + 全球 |

---

## 4. 外部后台如何通知缓存更新

### 4.1 核心架构

当后台管理系统（独立项目，不同技术栈）更新数据后，需要通知 Nuxt 应用清除 CDN 缓存：

```
后台管理系统（独立项目）
  │ ① 更新数据库
  │ ② 调用 Nuxt 的 Purge API
  ▼
Nuxt 应用
  │ ③ 清除 CDN 缓存 + Nitro 内部缓存
  ▼
CDN 边缘节点缓存被清除
  │ ④ 下次用户请求 → MISS → 重新渲染 → 缓存新版本
  ▼
用户看到最新内容
```

### 4.2 方案一：Nuxt 暴露 Purge API（推荐）

```typescript
// server/api/cache/purge.post.ts
export default defineEventHandler(async (event) => {
  // 1. 鉴权
  const token = getHeader(event, 'x-purge-token')
  if (token !== process.env.PURGE_API_TOKEN) {
    throw createError({ statusCode: 401, message: 'Unauthorized' })
  }

  // 2. 接收要清除的路径或标签
  const body = await readBody(event)
  const { paths, tags } = body

  // 3. 清除 CDN 缓存
  if (paths) {
    for (const p of paths) {
      await purgeCDNCache(p)
    }
  }
  if (tags) {
    await purgeByTags(tags)
  }

  // 4. 清除 Nitro 内部缓存
  if (tags) {
    for (const tag of tags) {
      await useCache().deleteByTags([tag])
    }
  }

  return { success: true, purged: { paths, tags } }
})
```

后台调用：

```typescript
// 后台项目中的代码（任何技术栈都可）
await fetch('https://your-nuxt-app.com/api/cache/purge', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-purge-token': process.env.NUXT_PURGE_TOKEN,
  },
  body: JSON.stringify({
    paths: [`/products/${productId}`],
    tags: [`product:${productId}`, `category:${categoryId}`],
  }),
})
```

### 4.3 方案二：Webhook 模式（第三方 CMS）

```typescript
// server/api/webhook/contentful.post.ts
export default defineEventHandler(async (event) => {
  // 验证签名
  const signature = getHeader(event, 'x-contentful-webhook-signature')

  // 解析事件
  const body = await readBody(event)
  const { entity, action } = body.sys

  // 根据事件类型清除缓存
  if (entity === 'Entry' && action === 'publish') {
    const slug = body.fields?.slug?.['en-US']
    if (slug) {
      await purgeCDNCache(`/blog/${slug}`)
    }
  }

  return { received: true }
})
```

在 CMS 后台配置 Webhook URL：`https://your-nuxt-app.com/api/webhook/contentful`

### 4.4 安全要点

```typescript
// ✅ 必须做鉴权
if (token !== process.env.PURGE_API_TOKEN) {
  throw createError({ statusCode: 401 })
}

// ✅ 必须限制 HTTP 方法
if (event.method !== 'POST') {
  throw createError({ statusCode: 405 })
}

// ✅ 必须记录操作日志
console.log(`[Cache Purge] paths: ${paths}, by: ${getRequestIP(event)}`)

// ✅ 建议使用 IP 白名单
const allowedIPs = process.env.ALLOWED_PURGE_IPS?.split(',') || []
if (!allowedIPs.includes(getRequestIP(event))) {
  throw createError({ statusCode: 403 })
}
```

---

## 5. 响应头分析：真实问题诊断

### 5.1 一个"CDN 不工作"的典型响应头

```http
content-type: text/html;charset=utf-8
date: Fri, 29 May 2026 07:15:31 GMT
x-powered-by: Nuxt
server: nginx/1.28.3
x-device: desktop
last-modified: Fri, 29 May 2026 01:18:33 GMT
etag: W/"Pcu5vUZ6sk"
cache-control: no-cache, no-store, private
vary: Accept-Encoding
via: 1.1 20705cbe18fe1ff7d66690eea1d38876.cloudfront.net (CloudFront)
alt-svc: h3=":443"; ma=86400
set-cookie: i18n=es; Path=/; Expires=Sat, 29 May 2027 01:18:33 GMT; SameSite=Lax
set-cookie: ac-uuid=j9k3tgosnda6; Max-Age=31536000; Path=/; Secure; SameSite=Lax
set-cookie: ac-version=stable; Max-Age=1209600; Path=/; Secure; SameSite=Lax
x-cache: Miss from cloudfront
x-amz-cf-pop: HKG62-P1
x-amz-cf-id: fvuEEkGfRDJ9K3tGOSNda6TsJ2t2TGcvik4RgPoWuUUn6eQJWg6j_w==

# 🚨 核心问题在这里
cache-control: no-cache, no-store, private

# ❌ CDN 未命中
x-cache: Miss from cloudfront

# ⚠️ Cookie 进一步阻止缓存
set-cookie: i18n=es; Path=/; ...
set-cookie: ac-uuid=j9k3tgosnda6; ...
set-cookie: ac-version=stable; ...

# 🌏 边缘节点信息
x-amz-cf-pop: HKG62-P1          # 香港边缘节点
via: 1.1 20705cbe18fe1ff7...cloudfront.net (CloudFront)

# ⚡ HTTP/3 支持
alt-svc: h3=":443"; ma=86400
```

### 5.2 逐头分析

```txt
用户浏览器
    ↓
CloudFront CDN（边缘节点：香港 HKG62-P1）
    ↓ 回源
Nginx 反向代理（server: nginx/1.28.3）
    ↓
Nuxt 应用服务（x-powered-by: Nuxt）
```

| 响应头 | 含义 | 正常状态 |
|--------|------|---------|
| `cache-control: no-cache, no-store, private` | **禁止任何缓存**（CDN + 浏览器） | 应该为 `public, s-maxage=3600` |
| `x-cache: Miss from cloudfront` | CDN 未命中，每次回源 | 应该为 `Hit from cloudfront` |
| `set-cookie` × 3 | 语言、用户标识、版本 | 公开页面不应有 Cookie |
| `x-amz-cf-pop: HKG62-P1` | 香港边缘节点处理请求 | 正常，说明 CloudFront 在工作 |
| `etag: W/"Pcu5vUZ6sk"` | 弱 ETag，可用于条件请求 | 但被 no-store 废掉了 |

### 5.3 诊断结论

```
cache-control: no-cache, no-store, private
+ set-cookie × 3
  ↓
CDN 拒绝缓存任何响应
  ↓
x-cache: Miss from cloudfront（永远 Miss）
  ↓
每次请求都回源 → TTFB 高 → 服务器负载大
```

### 5.4 修复方案

**Step 1：消除不必要的 Set-Cookie**

```bash
# 查找项目中设置 Cookie 的地方
grep -r "setCookie\|setHeader.*Set-Cookie\|\.cookie\s*=" app/ server/ --include="*.ts"
```

常见来源及修复：

| 来源 | 解决方案 |
|------|---------|
| 语言切换（i18n Cookie） | 改用 URL 路径 `/es/products/123` |
| 用户追踪（UUID Cookie） | 移到客户端 JS 中设置 |
| AB 测试/版本号 | 移到客户端或 API 层 |

**Step 2：修正 routeRules 语法**

```typescript
// nuxt.config.ts — ✅ 正确写法
export default defineNuxtConfig({
  routeRules: {
    '/products/**': { swr: 60 * 60 * 24 },   // 24 小时
    '/blog/**':     { swr: 60 * 60 },         // 1 小时
    '/':            { swr: true },
  }
})
```

**Step 3：配置 CloudFront Cache Policy**

在 AWS CloudFront 控制台：

```
Cache Policy → Create Policy
  TTL: min=0, default=3600, max=86400
  Cookies: None          ← 忽略 Cookie
  Query Strings: All
  Headers: None
```

---

## 6. CDN 缓存为什么不生效（常见问题排查）

### 6.1 检查清单

```bash
# 1. 看实际返回的 Cache-Control
curl -I https://your-site.com/products/123 | grep -i 'cache-control'
# 期望：cache-control: public, s-maxage=3600
# 如果看到：no-cache / no-store / private → 有问题

# 2. 看是否有 Set-Cookie
curl -I https://your-site.com/products/123 | grep -i 'set-cookie'
# 如果有 Set-Cookie，CDN 默认不缓存

# 3. 看 CDN 缓存状态
curl -I https://your-site.com/products/123 | grep -i 'x-cache\|cf-cache-status\|x-vercel-cache'
# 期望：HIT / Hit from cloudfront
# 如果：MISS / Miss from cloudfront → 需要排查

# 4. 连续请求两次验证
curl -I https://your-site.com/products/123 | grep -i 'cf-cache-status'
# 第一次：MISS
curl -I https://your-site.com/products/123 | grep -i 'cf-cache-status'
# 第二次：HIT（如果缓存正常工作）
```

### 6.2 常见原因速查表

| 现象 | 常见原因 | 解决方案 |
|------|---------|---------|
| `cache-control: no-cache, no-store, private` | ① Nuxt 检测到 Set-Cookie 自动降级 ② 中间件或插件主动设置 | ① 消除公开页面的 Cookie ② 检查代码中的 `setHeader` |
| `x-cache: Miss`（永远 Miss） | ① Cache-Control 不对 ② CloudFront 未配置 Cache Policy ③ 每个请求不同（Query String / Cookie） | 见本表各条目 |
| `x-cache: Miss`（第一次请求后变 Hit） | ✅ **正常**——首次访问未命中是预期行为 | 不需要修复 |
| `x-cache: Hit` 但内容不是最新的 | ① SWR 过期时间太长 ② 数据变化后未 purge 缓存 | ① 调短 TTL ② 数据变更时调用 Purge API |
| 响应中有 Set-Cookie | ① 语言 Cookie ② 用户追踪 ③ Session | 公开页面不该有 Cookie；移到客户端或改用 URL 路径 |
| routeRules 配置了但未生效 | ① 语法错误 ② 被 Set-Cookie 覆盖 | 检查语法；消除 Cookie |
| 页面加载慢（TTFB 高） | ① CDN 未命中（MISS）导致回源延迟 ② 回源路径远 | 让 CDN 缓存命中；部署 ESR 到边缘 |

### 6.3 Nuxt 的 Cookie 自动降级机制

Nuxt/Nitro 的**安全行为**：

```
Nuxt 应用设置了 Set-Cookie
  ↓
Nitro 检测到 Set-Cookie
  ↓
自动覆盖 Cache-Control: private（或 no-cache, no-store）
  ↓
你的 routeRules: { swr: 86400 } 被覆盖
  ↓
CDN 看到 no-store → 不缓存 → x-cache: Miss（永远）
```

**这就是为什么你配置了 routeRules 但 CDN 仍然不缓存的最常见原因。**

---

## 7. Nuxt routeRules 完整配置指南

### 7.1 支持的属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `redirect` | `string` | 服务端重定向 |
| `ssr` | `boolean` | `false` 时禁用 SSR，仅在浏览器渲染 |
| `cors` | `boolean` | 自动添加 CORS 头 |
| `headers` | `object` | 为特定路由添加响应头 |
| `swr` | `number \| boolean` | 缓存 + stale-while-revalidate |
| `isr` | `number \| boolean` | 同 swr，但额外写入 CDN 缓存 |
| `prerender` | `boolean` | 构建时预渲染为静态 HTML |
| `noScripts` | `boolean` | 禁用 Nuxt 脚本和 JS 资源提示 |

### 7.2 正确语法

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    // ✅ 正确写法
    '/products/**': { swr: 3600 },

    // ❌ 错误写法（Nitro defineCachedEventHandler 的语法，不是 routeRules 的）
    // '/products/**': { cache: { maxAge: 3600, swr: true, varies: ['User-Agent'] } },
  }
})
```

### 7.3 各模式的 Cache-Control 自动生成

| routeRules | 生成的 Cache-Control |
|------------|---------------------|
| `{ swr: 3600 }` | `public, s-maxage=3600, stale-while-revalidate=3600` |
| `{ swr: true }` | `public, stale-while-revalidate=`（无 MaxAge，永不过期） |
| `{ isr: 3600 }` | 同上 swr，但额外写入 CDN（Netlify/Vercel） |
| `{ prerender: true }` | 构建时静态 HTML，CDN 可无限缓存 |
| `{ ssr: false }` | 无 Cache-Control（SPA 壳，不缓存） |

### 7.4 场景示例

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    // 首页：构建时静态生成，CDN 边缘命中
    '/': { prerender: true },

    // 产品页：ISR，每 5 分钟重新生成
    '/products/**': { isr: 300 },

    // 博客：ISR，CDN 缓存到下次部署
    '/blog/**': { isr: true },

    // 搜索：SSR，不缓存（每次重新渲染）
    '/search': { ssr: true },

    // 管理后台：SPA（客户端渲染）
    '/admin/**': { ssr: false },

    // API：CORS
    '/api/**': { cors: true },

    // 旧 URL：重定向
    '/old-page': { redirect: '/new-page' },
  }
})
```

---

## 8. 判断请求是否命中 CDN 缓存

### 8.1 各平台缓存状态头

| 平台 | 响应头 | 状态值 |
|------|--------|--------|
| **Cloudflare** | `CF-Cache-Status` | `HIT` / `MISS` / `EXPIRED` / `STALE` / `BYPASS` / `DYNAMIC` |
| **AWS CloudFront** | `X-Cache` | `Hit from cloudfront` / `Miss from cloudfront` |
| **Vercel** | `x-vercel-cache` | `HIT` / `MISS` / `STALE` |
| **Netlify** | `X-Cache` | `HIT` / `MISS` |
| **Fastly** | `X-Cache` | `HIT` / `MISS` |
| **Akamai** | `X-Cache` | `TCP_HIT` / `TCP_MISS` |

### 8.2 各状态含义

```
CF-Cache-Status 各值含义（以 Cloudflare 为例）：

HIT       ✅ 命中缓存，从边缘节点直接返回（最快的响应）
MISS      ⚠️ 未命中，请求到达了源站（首次请求或缓存被清除）
EXPIRED   ⚠️ 缓存过期，已从源站获取新内容
STALE     ⚠️ 缓存过期但源站不可用，使用过期缓存（降级策略）
BYPASS    ❌ 跳过缓存（可能因为有 Cookie/Authorization 头或 Cache-Control: no-cache）
DYNAMIC   ❌ 动态内容，默认不缓存（需要配置缓存规则）
NONE      ⚠️ Cloudflare Worker 直接生成的响应（ESR 场景）
```

### 8.3 在线工具

- [webpagetest.org](https://www.webpagetest.org) — 选不同位置测试 + 看缓存头
- [tools.pingdom.com](https://tools.pingdom.com) — 检查响应头

---

## 9. Nitro 的缓存体系

### 9.1 缓存层级

```
Nuxt/Nitro 的缓存分为多层：

① Nuxt 应用层（useAsyncData / useFetch）
   → 客户端导航时复用缓存数据

② Nitro API 层（defineCachedEventHandler）
   → 服务端 API 响应缓存（内存 / Redis / KV）

③ Nitro routeRules 层
   → 页面级缓存策略（swr / isr）

④ CDN 层（基于 HTTP Cache-Control 头）
   → 边缘节点缓存 HTML

⑤ 浏览器层（基于 Cache-Control / ETag）
   → 浏览器本地缓存
```

### 9.2 Nitro 级别的精细缓存

```typescript
// server/api/products/[id].get.ts
// defineCachedEventHandler 提供了比 routeRules 更精细的控制
export default defineCachedHandler(async (event) => {
  const { id } = getRouterParams(event)
  const product = await db.products.findUnique({ where: { id } })
  return product
}, {
  maxAge: 60 * 60 * 24,    // 缓存 24 小时
  swr: true,                // 过期后提供 stale 同时在后台刷新
  varies: ['User-Agent'],   // 按 User-Agent 分别缓存
  getKey: (event) => {
    // 自定义缓存 key
    return `product:${getRouterParams(event).id}`
  },
})
```

### 9.3 缓存函数

```typescript
// 缓存任意函数的返回值
const cachedGHStars = defineCachedFunction(async (repo: string) => {
  const data = await fetch(`https://api.github.com/repos/${repo}`).then(r => r.json())
  return data.stargazers_count
}, {
  maxAge: 60 * 60,
  name: 'ghStars',
  getKey: (repo: string) => repo,
})
```

### 9.4 Cache-Tag 精准清除

```typescript
// 构建时给数据打标签
// server/api/products/[id].get.ts
export default defineEventHandler(async (event) => {
  const { id } = getRouterParams(event)
  const product = await db.products.findUnique({ where: { id } })

  // 返回数据时带上 cache tags
  setHeader(event, 'Cache-Tag',
    `product:${id},category:${product.categoryId},brand:${product.brandId}`
  )

  return product
})

// 更新时，只清除关联 tag 的缓存
// server/api/products/[id].patch.ts
export default defineEventHandler(async (event) => {
  const { id } = getRouterParams(event)
  await db.products.update({
    where: { id },
    data: await readBody(event)
  })

  // 清除所有包含这个 tag 的 CDN 缓存
  // 分类页、品牌页如果展示了这个产品，也会被清除
  await purgeByTags([
    `product:${id}`,
    `category:${categoryId}`,
    `brand:${brandId}`,
  ])

  return { success: true }
})
```

### 9.5 Nitro 缓存的请求方法过滤

只有 `GET` 和 `HEAD` 请求被缓存。所有其他 HTTP 方法（POST、PUT、DELETE 等）自动绕过缓存。

### 9.6 自动 HTTP 头管理

当使用 `defineCachedHandler` 时，Nitro 自动管理：

- **`etag`** — 从响应体哈希生成弱 ETag（`W/"..."`）
- **`last-modified`** — 首次缓存时设置为当前时间
- **`cache-control`** — 根据 `swr`、`maxAge`、`staleMaxAge` 自动生成

---

## 10. 各 CDN 平台对比与配置

### 10.1 平台对比

| 特性 | Cloudflare | AWS CloudFront | Vercel | Netlify |
|------|-----------|---------------|--------|---------|
| 边缘节点数 | 330+ | 600+ | 100+ | 30+ |
| 中国大陆覆盖 | 企业版需备案 | ❌ 无 | ❌ 无 | ❌ 无 |
| Nuxt Nitro Preset | `cloudflare-pages` / `cloudflare-module` | 无原生 preset（需自定义） | `vercel-edge` | `netlify-edge` |
| 缓存状态头 | `CF-Cache-Status` | `X-Cache` | `x-vercel-cache` | `X-Cache` |
| 边缘计算 | Workers | Lambda@Edge / CloudFront Functions | Edge Functions | Edge Functions |
| Purge API | 支持单文件/Tag/前缀/全量 | 支持单文件/批量失效 | 支持自动增量部署 | 支持单文件 |

### 10.2 Cloudflare 配置

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  nitro: { preset: 'cloudflare-pages' },
})
```

调试 Cloudflare 缓存：

```bash
curl -I https://your-site.com/products/123 | grep -i 'cf-cache-status'
# cf-cache-status: HIT
```

### 10.3 AWS CloudFront 配置

CloudFront 需要**额外两步配置**才能让 Nuxt 的缓存生效：

**Step 1：确认 Nuxt 返回正确的 Cache-Control**

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    '/products/**': { swr: 3600 },
  }
})
```

**Step 2：在 CloudFront 控制台创建 Cache Policy**

```
CloudFront → Cache Policies → Create Cache Policy
  Name: Nuxt-Public-Cache
  TTL:
    Minimum TTL: 0
    Maximum TTL: 86400
    Default TTL: 3600
  Cookies: None              ← 忽略 Cookie
  Query Strings: All         ← 保留全部 Query String
  Headers: None              ← 不基于请求头变体

把此 Policy 关联到你的 Behavior
```

**Step 3：确认回源请求不发送 Cookie**

```
CloudFront → Origins → Edit
  Origin Protocol Policy: HTTPS-only
  Origin Request Policy:
    创建一个不包含 Cookie 的策略
    或使用 Managed-AllViewerExceptHostHeader
```

---

## 附录：速查命令

```bash
# 检查 CDN 缓存是否工作
curl -I https://your-site.com/products/123 | grep -E 'cache-control|set-cookie|x-cache|cf-cache-status|x-vercel-cache|age'

# 检查实际返回的 Cache-Control
curl -I https://your-site.com/products/123 | grep -i 'cache-control'

# 检查是否有 Cookie 阻止缓存
curl -I https://your-site.com/products/123 | grep -i 'set-cookie'

# 检查 CDN 缓存状态
curl -I https://your-site.com/products/123 | grep -E 'x-cache|cf-cache-status|x-vercel-cache'

# 查看完整响应头
curl -v https://your-site.com/products/123 2>&1 | grep -E '^< '

# 追踪项目中设置 Cookie 的位置
grep -r "setCookie\|setHeader.*Set-Cookie\|\.cookie\s*=" --include="*.ts" app/ server/
```
