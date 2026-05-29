# ESR 深入：缓存通知机制 & Nitro 的 CDN 配置原理

---

## 问题 1：后台在另一个项目更新数据，如何通知缓存更新？

这是生产中最常见的场景——**你的 Nuxt 项目和后台管理系统是两套独立的项目，甚至不同的技术栈**。后台改了数据，怎么告诉 Nuxt 的 CDN 缓存"该刷新了"？

### 架构方案

```
┌──────────────────┐     数据变更      ┌──────────────────┐
│  后台管理系统    │ ──────────────→   │   Nuxt 应用      │
│  (独立项目)       │   写数据库         │   (ESR 部署)     │
│  React/Vue/其他  │                   │                  │
└────────┬─────────┘                   └────────┬─────────┘
         │                                      │
         │ ① 更新数据库                        │ ④ 缓存被清除
         ▼                                      ▼
   ┌──────────────┐                    ┌──────────────────┐
   │   数据库      │                    │  CDN 边缘节点    │
   │   MySQL/     │                    │  Cache           │
   │   PostgreSQL │                    └──────────────────┘
   └──────────────┘
```

后台不能直接操作 Nuxt 项目，所以需要一个**接口作为桥梁**。

### 方案一：Nuxt 暴露一个清除缓存的 API（推荐）

```typescript
// Nuxt 项目中暴露一个 API 路由
// server/api/cache/purge.post.ts
export default defineEventHandler(async (event) => {
  // 1. 验证调用方身份（必须！防止被恶意调用）
  const token = getHeader(event, 'x-purge-token')
  if (token !== process.env.PURGE_API_TOKEN) {
    throw createError({ statusCode: 401, message: 'Unauthorized' })
  }

  // 2. 接收要清除的路径或标签
  const body = await readBody(event)
  const { paths, tags } = body
  // body 示例：{ paths: ['/products/123'], tags: ['product:123'] }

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
// 后台项目中的代码（任何技术栈都可以）
// 当管理员编辑了一个产品后：
await fetch('https://your-nuxt-app.com/api/cache/purge', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-purge-token': process.env.NUXT_PURGE_TOKEN,  // 共享密钥
  },
  body: JSON.stringify({
    paths: [`/products/${productId}`],
    tags: [`product:${productId}`, `category:${categoryId}`],
  }),
})
```

### 方案二：Webhook 模式（后台无法改代码时）

如果后台是第三方 CMS（如 Strapi、Contentful、WordPress），它们通常支持配置 Webhook：

```typescript
// Nuxt 项目中接收 Webhook
// server/api/webhook/contentful.post.ts
export default defineEventHandler(async (event) => {
  // 1. 验证 Webhook 签名
  const signature = getHeader(event, 'x-contentful-webhook-signature')
  // 验证逻辑...

  // 2. 解析 Webhook 事件
  const body = await readBody(event)
  const { entity, action } = body.sys  // 如：{ entity: 'Entry', action: 'publish' }

  // 3. 根据事件类型决定清除什么缓存
  if (entity === 'Entry' && action === 'publish') {
    const slug = body.fields?.slug?.['en-US']
    if (slug) {
      await purgeCDNCache(`/blog/${slug}`)
    }
  }

  return { received: true }
})
```

然后在 CMS 后台配置 Webhook URL：`https://your-nuxt-app.com/api/webhook/contentful`

### 方案三：消息队列模式（高流量/微服务架构）

```typescript
// Nuxt 项目监听消息队列
// server/api/cache/purge.consumer.ts
export default defineEventHandler(async (event) => {
  // 从 Redis/ RabbitMQ / SQS 消费消息
  const message = await consumeQueue('cache:purge')
  if (message) {
    await purgeCDNCache(message.path)
  }
})
```

### 安全要点

```typescript
// ✅ 必须做鉴权
if (token !== process.env.PURGE_API_TOKEN) {
  throw createError({ statusCode: 401 })
}

// ✅ 必须限制 HTTP 方法（只能用 POST）
if (event.method !== 'POST') {
  throw createError({ statusCode: 405 })
}

// ✅ 必须记录操作日志
console.log(`[Cache Purge] paths: ${paths}, by: ${getHeader(event, 'x-request-id')}`)

// ✅ 建议使用 IP 白名单
const allowedIPs = process.env.ALLOWED_PURGE_IPS?.split(',') || []
if (!allowedIPs.includes(getRequestIP(event))) {
  throw createError({ statusCode: 403 })
}
```

---

## 问题 2：Nitro 到底做了什么 CDN 配置？如何判断是否命中？

### Nitro 的 CDN 集成原理

当你在 `nuxt.config.ts` 中设置 `preset: 'cloudflare-pages'` 时，Nitro 在构建时做的不仅仅是"换一个输出格式"。它做了三件事：

#### 第一件事：生成平台特定的运行时代码

```typescript
// 你的代码（通用）
export default defineEventHandler(async (event) => {
  const products = await $fetch('/api/products')
  setHeader(event, 'Cache-Control', 'public, s-maxage=300')
  return products
})
```

Nitro 构建后，针对不同平台生成的代码：

```
对于 Cloudflare Pages（cloudflare-pages preset）：
  .output/server/index.ts
    → 自动适配 Cloudflare Workers 的 fetch() 签名
    → 自动用 Cloudflare 的 KV / DO 替代 Nitro Storage
    → 自动处理 Workers 的环境变量注入

对于 Vercel（vercel-edge preset）：
  .output/server/index.ts
    → 自动适配 Vercel Edge Functions 的格式
    → 自动生成 vercel.json 配置路由映射
    → 自动处理 Edge Config 作为缓存后端

对于 Netlify（netlify-edge preset）：
  .output/server/index.ts
    → 自动适配 Netlify Edge Functions
    → 自动生成 _redirects 文件处理路由
```

#### 第二件事：根据 routeRules 自动设置响应头

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    '/products/**': { swr: 3600 },
  }
})
```

Nitro 构建时会将 routeRules 编译为运行时逻辑：

```typescript
// 实际 Nitro 生成的代码（简化）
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
    // 后续 CDN 识别这些头后，就会缓存响应
  }
}
```

#### 第三件事：自动注入 CDN 平台需要的手续

以 Cloudflare Pages 为例，Nitro 生成代码时会自动处理 Worker 特有的缓存 API：

```typescript
// Nitro 为 Cloudflare 生成的代码（片段，非用户编写）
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
    //    存入后，下次请求就会走缓存
    ctx.waitUntil(caches.default.put(cacheKey, response.clone()))

    return response
  }
}
```

### 总结：Nitro 为你做的 CDN 配置

| Nitro 做了的（你不需要操心） | 你需要做的 |
|---------------------------|----------|
| 生成平台特定的函数签名（Workers fetch/Lambda handler） | 选对 preset |
| 自动设置 `Cache-Control` 头（基于 routeRules） | 配置 routeRules |
| 自动生成 CDN 路由映射（vercel.json/_redirects） | 在平台控制台连 Git 仓库 |
| 处理缓存写入/读取的代码 | 定义缓存策略参数（swr/isr） |
| 添加平台 CDN 需要的标记 | 无 |
| 处理环境变量的跨平台兼容 | 在平台控制台设置环境变量 |

---

### 如何判断请求是否命中 CDN 缓存？

这是诊断 CDN 是否正常工作的最直接方法。

#### 方法一：看响应头（最常用）

不同 CDN 平台会在响应中注入特定的缓存状态头：

| 平台 | 响应头 | 示例值 |
|------|--------|--------|
| **Cloudflare** | `CF-Cache-Status` | `HIT` / `MISS` / `EXPIRED` / `BYPASS` / `DYNAMIC` |
| **Vercel** | `x-vercel-cache` | `HIT` / `MISS` / `STALE` |
| **Netlify** | `x-nf-request-id` + `age` | 结合 `age` 头判断 |
| **Akamai** | `X-Cache` | `TCP_HIT` / `TCP_MISS` |
| **Fastly** | `X-Cache` | `HIT` / `MISS` / `HIT, HIT` |

##### 实际操作

```bash
# 用 curl 查看响应头
curl -I https://your-nuxt-app.com/products/123

# 输出示例：
# HTTP/2 200
# content-type: text/html
# cache-control: public, s-maxage=3600, stale-while-revalidate=3600
# cf-cache-status: HIT          ← 命中 CDN 缓存！
# age: 1234                     ← 缓存已存在 1234 秒
# cf-ray: 7a3b...
```

```bash
# 连续请求两次，观察变化
# 第一次请求——未命中
curl -I https://your-site.com/products/123 | grep -i 'cf-cache-status'
# cf-cache-status: MISS

# 第二次请求——命中
curl -I https://your-site.com/products/123 | grep -i 'cf-cache-status'
# cf-cache-status: HIT
```

##### 各状态值含义

```
CF-Cache-Status: HIT       ✅ 命中缓存，从边缘节点直接返回（最快的响应）
CF-Cache-Status: MISS      ⚠️ 未命中，请求到达了源站（Nitro 执行了 SSR）
CF-Cache-Status: EXPIRED   ⚠️ 缓存过期，已从源站获取新内容
CF-Cache-Status: STALE     ⚠️ 缓存过期但源站不可用，使用过期缓存（降级）
CF-Cache-Status: BYPASS    ❌ 跳过缓存（可能因为 Cookie/Authorization 头）
CF-Cache-Status: DYNAMIC   ❌ 动态内容，默认不缓存（需要配置规则）
CF-Cache-Status: NONE      ⚠️ Cloudflare Worker 直接生成的响应（ESR 场景）
```

#### 方法二：用浏览器 DevTools Network 面板

```
F12 → Network → 点击请求 → Headers → Response Headers

┌─────────────────────────────────────────────┐
│ Response Headers                             │
│  CF-Cache-Status: HIT                        │ ← 这里看
│  Age: 1234                                   │ ← 缓存存在时间（秒）
│  Cache-Control: public, s-maxage=3600        │
└─────────────────────────────────────────────┘
```

#### 方法三：在线工具

- https://www.webpagetest.org —— 选择不同位置测试，看是否有缓存头
- https://tools.pingdom.com —— 检查响应头
- https://www.ssllabs.com/ssltest/ —— 也包含 CDN 信息

---

### 一个完整的调试工作流

```bash
# 1. 检查 CDN 是否工作
curl -I https://your-site.com/products/123

# 2. 如果看到 MISS，可能是首次请求，再试一次
curl -I https://your-site.com/products/123

# 3. 如果连续几次都是 MISS，检查 Cache-Control 头
curl -I https://your-site.com/products/123 | grep -i 'cache-control'
# 期望看到：cache-control: public, s-maxage=3600
# 如果看到：cache-control: no-cache 或 private → CDN 不会缓存

# 4. 检查 routeRules 是否生效
# 如果 cache-control 不对，检查 nuxt.config.ts 中的 routeRules

# 5. 检查响应头中是否有 Set-Cookie
# 如果有 Set-Cookie，Cloudflare 默认会 BYPASS 缓存
curl -I https://your-site.com/products/123 | grep -i 'set-cookie'
```

---

## 一句话总结

> **① 外部后台通知缓存更新**：Nuxt 暴露一个带鉴权的 Purge API（`POST /api/cache/purge`），后台通过 HTTP 调用它，传入需要清除的路径或标签。第三方 CMS 走 Webhook 模式。  
> **② Nitro 的 CDN 配置**：Nitro 本质上是**根据 preset 生成平台特定的运行时代码**，自动设置 `Cache-Control` 头、处理缓存读写、生成路由映射。你不需要手动配置 CDN 文件。判断是否命中 CDN 缓存，看响应头：Cloudflare 看 `CF-Cache-Status`，Vercel 看 `x-vercel-cache`。
