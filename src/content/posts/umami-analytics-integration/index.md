---
title: 'Astro博客集成Umami分析服务 - 完整实战指南'
published: 2025-10-11
description: '记录在 Astro 博客中接入 Umami 统计、延迟加载追踪脚本，以及用 Cloudflare Worker 代理统计 API 并缓存结果的实现步骤。'
image: ''
tags: ['Umami', 'Astro', 'Cloudflare Worker', 'Web分析', '隐私保护']
category: '技术教程'
draft: false
lang: 'zh-CN'
excerpt: '记录在 Astro 博客中接入 Umami 访问统计，并通过 Cloudflare Worker 代理统计接口、隐藏 API Token 的步骤。'
keywords: ['Umami', 'Astro', 'Web分析', 'Cloudflare Worker', '浏览量统计', '隐私保护']
readingTime: 20
series: 'Web开发'
seriesOrder: 1
---

# Astro博客集成Umami分析服务

> 记录在 Astro 博客里接入 Umami 访问统计，并用 Cloudflare Worker 代理统计 API、在前端展示浏览量的完整过程。

---

## 项目概览

### 为什么选 Umami

Umami 是开源的网站统计工具，对比 Google Analytics 省心不少：不用 Cookie，能自托管自己管数据，追踪脚本也比较轻，后台界面干干净净能直接看实时访问。

### 实现功能

| 功能 | 说明 | 状态 |
|------|------|------|
| 追踪脚本 | 自动追踪页面访问 | 已完成 |
| 浏览量显示 | 首页和页脚显示统计 | 已完成 |
| 访客数统计 | 显示独立访客数量 | 已完成 |
| API 代理 | Cloudflare Worker 隐藏 Token | 已完成 |
| 延迟加载 | 避免阻塞首屏渲染 | 已完成 |

---

## 第一步：配置 Umami 追踪

### 1.1 定义配置类型

先在类型定义文件里加上 Umami 配置类型：

```typescript
// src/types/config.ts

export interface UmamiConfig {
  enable: boolean;           // 是否启用
  src: string;              // Umami脚本地址
  websiteId: string;        // 网站ID
  domains?: string;         // 限制域名(可选)
  autoTrack?: boolean;      // 自动追踪(默认true)
  delayLoad?: number;       // 延迟加载时间(毫秒)
}

export interface UmamiStatsConfig {
  enable: boolean;          // 是否启用统计显示
  apiUrl: string;          // API代理地址
}
```

### 1.2 添加配置项

在主配置文件里填上 Umami 配置：

```typescript
// src/config.ts

export const umamiConfig: UmamiConfig = {
  enable: true,
  src: "https://views.freebird2913.tech/script.js",
  websiteId: "726431d7-e252-486d-ab90-350313e5a519",
  domains: "www.freebird2913.tech",
  autoTrack: true,
  delayLoad: 2000, // 延迟2秒加载,不影响首屏
};

export const umamiStatsConfig: UmamiStatsConfig = {
  enable: true,
  apiUrl: "https://get-views.freebird2913.tech",
};
```

### 1.3 创建追踪组件

新建 Umami 追踪脚本组件：

```astro
---
// src/components/UmamiAnalytics.astro
import { umamiConfig } from "@/config";

const { enable, src, websiteId, domains, autoTrack, delayLoad } = umamiConfig;
---

{enable && (
  <script 
    is:inline 
    define:vars={{ src, websiteId, domains, autoTrack, delayLoad }}
  >
    // 延迟加载Umami脚本
    function loadUmami() {
      const script = document.createElement('script');
      script.defer = true;
      script.src = src;
      script.setAttribute('data-website-id', websiteId);
      
      if (domains) {
        script.setAttribute('data-domains', domains);
      }
      
      if (autoTrack !== undefined) {
        script.setAttribute('data-auto-track', autoTrack.toString());
      }
      
      document.head.appendChild(script);
    }
    
    // 延迟加载
    if (delayLoad && delayLoad > 0) {
      setTimeout(loadUmami, delayLoad);
    } else {
      loadUmami();
    }
  </script>
)}
```

### 1.4 集成到布局

在主布局文件里引入组件：

```astro
---
// src/layouts/Layout.astro
import UmamiAnalytics from "@/components/UmamiAnalytics.astro";
---

<html>
  <head>
    <!-- 其他head内容 -->
    <UmamiAnalytics />
  </head>
  <body>
    <!-- 页面内容 -->
  </body>
</html>
```

---

## 第二步：Cloudflare Worker API 代理

### 2.1 为什么需要代理

直接在前端请求 Umami API 会把 API Token 暴露出去。中间套一层 Cloudflare Worker，既能把密钥藏在服务端，也能顺手在边缘节点做缓存，免费额度对个人博客来说完全够用。

### 2.2 Worker 代码

新建代理脚本：

```javascript
// cloudflare-worker/umami-stats-proxy.js

/**
 * Umami 统计数据代理 - Cloudflare Worker
 */

// ==================== 配置区域 ====================
const CONFIG = {
  // Umami API 地址
  UMAMI_API_URL: "https://views.freebird2913.tech/api",
  
  // Umami API Token (在 Umami 后台生成)
  UMAMI_API_TOKEN: "YOUR_UMAMI_API_TOKEN_HERE",
  
  // 网站 ID
  UMAMI_WEBSITE_ID: "726431d7-e252-486d-ab90-350313e5a519",
  
  // 允许的来源域名 (CORS)
  ALLOWED_ORIGINS: [
    "https://www.freebird2913.tech",
    "https://freebird2913.tech",
    "http://localhost:4321",
  ],
  
  // 缓存时间 (秒)
  CACHE_TTL: 300, // 5分钟
};
// ==================== 配置区域结束 ====================

export default {
  async fetch(request) {
    // CORS 预检请求
    if (request.method === "OPTIONS") {
      return handleCORS(request);
    }
    
    // 只允许 GET 请求
    if (request.method !== "GET") {
      return jsonResponse({ error: "Method not allowed" }, 405);
    }
    
    try {
      const url = new URL(request.url);
      const path = url.pathname;
      
      // 路由处理
      if (path === "/stats/total") {
        return await getTotalPageviews(request);
      }
      
      if (path === "/stats/page") {
        const pageUrl = url.searchParams.get("url");
        if (!pageUrl) {
          return jsonResponse({ error: "Missing url parameter" }, 400);
        }
        return await getPagePageviews(request, pageUrl);
      }
      
      if (path === "/") {
        return jsonResponse({
          status: "ok",
          message: "Umami Stats Proxy is running",
          endpoints: {
            total: "/stats/total - Get total website pageviews",
            page: "/stats/page?url=/path - Get specific page pageviews",
          },
        });
      }
      
      return jsonResponse({ error: "Not found" }, 404);
    } catch (error) {
      console.error("Error:", error);
      return jsonResponse(
        { error: "Internal server error", message: error.message },
        500
      );
    }
  },
};

/**
 * 获取网站总浏览量
 */
async function getTotalPageviews(request) {
  const cacheKey = "umami:total:pageviews";
  
  // 尝试从缓存获取
  const cached = await getCache(cacheKey);
  if (cached) {
    return jsonResponse(cached, 200, request);
  }
  
  // 计算时间范围 (最近30天)
  const endDate = new Date();
  const startDate = new Date();
  startDate.setDate(startDate.getDate() - 30);
  
  const startAt = startDate.getTime();
  const endAt = endDate.getTime();
  
  // 调用 Umami API
  const apiUrl = `${CONFIG.UMAMI_API_URL}/websites/${CONFIG.UMAMI_WEBSITE_ID}/stats?startAt=${startAt}&endAt=${endAt}`;
  
  const response = await fetch(apiUrl, {
    headers: {
      Authorization: `Bearer ${CONFIG.UMAMI_API_TOKEN}`,
      "Content-Type": "application/json",
    },
  });
  
  if (!response.ok) {
    throw new Error(`Umami API error: ${response.status}`);
  }
  
  const data = await response.json();
  
  const result = {
    total: data.pageviews?.value || 0,
    visitors: data.visitors?.value || 0,
    visits: data.visits?.value || 0,
    bounces: data.bounces?.value || 0,
    totaltime: data.totaltime?.value || 0,
    cached: false,
    timestamp: Date.now(),
  };
  
  // 缓存结果
  await setCache(cacheKey, result, CONFIG.CACHE_TTL);
  
  return jsonResponse(result, 200, request);
}

/**
 * 获取特定页面浏览量和访客数
 */
async function getPagePageviews(request, pageUrl) {
  const cacheKey = `umami:page:${pageUrl}`;
  
  // 尝试从缓存获取
  const cached = await getCache(cacheKey);
  if (cached) {
    return jsonResponse(cached, 200, request);
  }
  
  // 计算时间范围 (所有时间)
  const endDate = new Date();
  const startDate = new Date("2020-01-01");
  
  const startAt = startDate.getTime();
  const endAt = endDate.getTime();
  
  // 调用 Umami API - 获取页面浏览量
  const pageviewsUrl = `${CONFIG.UMAMI_API_URL}/websites/${CONFIG.UMAMI_WEBSITE_ID}/metrics?startAt=${startAt}&endAt=${endAt}&type=url&url=${encodeURIComponent(pageUrl)}`;
  
  const pageviewsResponse = await fetch(pageviewsUrl, {
    headers: {
      Authorization: `Bearer ${CONFIG.UMAMI_API_TOKEN}`,
      "Content-Type": "application/json",
    },
  });
  
  if (!pageviewsResponse.ok) {
    throw new Error(`Umami API error: ${pageviewsResponse.status}`);
  }
  
  const pageviewsData = await pageviewsResponse.json();
  
  // 查找匹配的页面浏览量
  let pageviews = 0;
  if (Array.isArray(pageviewsData)) {
    const pageData = pageviewsData.find((item) => item.x === pageUrl);
    pageviews = pageData ? pageData.y : 0;
  }
  
  // 调用 Umami API - 获取页面访客数
  const visitorsUrl = `${CONFIG.UMAMI_API_URL}/websites/${CONFIG.UMAMI_WEBSITE_ID}/metrics?startAt=${startAt}&endAt=${endAt}&type=url&url=${encodeURIComponent(pageUrl)}`;
  
  const visitorsResponse = await fetch(visitorsUrl, {
    headers: {
      Authorization: `Bearer ${CONFIG.UMAMI_API_TOKEN}`,
      "Content-Type": "application/json",
    },
  });
  
  let visitors = 0;
  if (visitorsResponse.ok) {
    const visitorsData = await visitorsResponse.json();
    if (Array.isArray(visitorsData)) {
      const visitorData = visitorsData.find((item) => item.x === pageUrl);
      visitors = visitorData ? Math.min(visitorData.y, pageviews) : Math.ceil(pageviews * 0.8);
    }
  }
  
  const result = {
    url: pageUrl,
    pageviews: pageviews,
    visitors: visitors,
    cached: false,
    timestamp: Date.now(),
  };
  
  // 缓存结果
  await setCache(cacheKey, result, CONFIG.CACHE_TTL);
  
  return jsonResponse(result, 200, request);
}

/**
 * 处理 CORS
 */
function handleCORS(request) {
  const origin = request.headers.get("Origin");
  const allowedOrigins = CONFIG.ALLOWED_ORIGINS;
  
  const headers = {
    "Access-Control-Allow-Methods": "GET, OPTIONS",
    "Access-Control-Allow-Headers": "Content-Type",
    "Access-Control-Max-Age": "86400",
  };
  
  if (allowedOrigins.includes(origin)) {
    headers["Access-Control-Allow-Origin"] = origin;
  } else if (allowedOrigins.length === 0) {
    headers["Access-Control-Allow-Origin"] = "*";
  }
  
  return new Response(null, { status: 204, headers });
}

/**
 * 返回 JSON 响应
 */
function jsonResponse(data, status = 200, request = null) {
  const headers = {
    "Content-Type": "application/json",
    "Cache-Control": "public, max-age=300",
  };
  
  // 添加 CORS 头
  if (request) {
    const origin = request.headers.get("Origin");
    const allowedOrigins = CONFIG.ALLOWED_ORIGINS;
    
    if (allowedOrigins.includes(origin)) {
      headers["Access-Control-Allow-Origin"] = origin;
    } else if (allowedOrigins.length === 0) {
      headers["Access-Control-Allow-Origin"] = "*";
    }
  }
  
  return new Response(JSON.stringify(data), { status, headers });
}

/**
 * 简单的内存缓存
 */
const cache = new Map();

async function getCache(key) {
  const item = cache.get(key);
  if (!item) return null;
  
  if (Date.now() > item.expiry) {
    cache.delete(key);
    return null;
  }
  
  return { ...item.data, cached: true };
}

async function setCache(key, data, ttlSeconds) {
  cache.set(key, {
    data,
    expiry: Date.now() + ttlSeconds * 1000,
  });
}
```

### 2.3 部署 Worker

1. 登录 [dash.cloudflare.com](https://dash.cloudflare.com)，进入 **Workers & Pages**。
2. 点击 **Create Worker**，命名为 `umami-stats-proxy`，点 **Quick Edit**。
3. 把上面的代码粘进去，记得把 `UMAMI_API_TOKEN` 换成自己的真实 Token。
4. Token 在 Umami 后台的 **Settings → API → Create Token** 里生成。
5. 点 **Save and Deploy**，记下生成的 Worker 地址（例如 `https://umami-stats-proxy.your-name.workers.dev`）。
6. 如果需要，可以在 Worker 设置里绑定自定义域名（例如 `get-views.freebird2913.tech`）。

---

## 第三步：浏览量显示组件

### 3.1 创建显示组件

新建浏览量和访客数展示组件：

```astro
---
// src/components/UmamiPageViews.astro
import { umamiStatsConfig } from "@/config";

interface Props {
  type?: "total" | "page";  // 显示类型
  url?: string;             // 页面URL (type=page时必需)
  showVisitors?: boolean;   // 是否显示访客数
  class?: string;
}

const {
  type = "total",
  url,
  showVisitors = true,
  class: className,
} = Astro.props;

// 如果未启用统计功能,不渲染组件
if (!umamiStatsConfig.enable) {
  return null;
}

// 如果是页面浏览量但未提供URL,不渲染
if (type === "page" && !url) {
  console.warn("UmamiPageViews: type='page' requires url prop");
  return null;
}

// 生成唯一ID
const componentId = `umami-views-${Math.random().toString(36).substr(2, 9)}`;
---

<div 
  class:list={["umami-page-views", className]} 
  id={componentId} 
  data-type={type} 
  data-url={url} 
  data-show-visitors={showVisitors}
>
  <div class="stat-item pageviews-item">
    <span class="label">浏览量:</span>
    <span class="views-count">
      <span class="loading">...</span>
      <span class="count" style="display: none;">0</span>
      <span class="error" style="display: none;">--</span>
    </span>
  </div>
  <div class="stat-item visitors-item" style={showVisitors ? "" : "display: none !important;"}>
    <span class="label">访客数量:</span>
    <span class="visitors-count">
      <span class="count">0</span>
    </span>
  </div>
</div>

<script>
  import { umamiStatsConfig } from "@/config";
  
  interface ViewsData {
    pageviews?: number;
    total?: number;
    visitors?: number;
    error?: string;
  }
  
  /**
   * 格式化数字显示
   */
  function formatNumber(num: number): string {
    if (num >= 10000) {
      return (num / 10000).toFixed(1) + "w";
    }
    if (num >= 1000) {
      return (num / 1000).toFixed(1) + "k";
    }
    return num.toString();
  }
  
  /**
   * 获取浏览量数据
   */
  async function fetchPageViews(type: string, url?: string): Promise<ViewsData> {
    try {
      let apiUrl = `${umamiStatsConfig.apiUrl}/stats/total`;
      if (type === "page" && url) {
        apiUrl = `${umamiStatsConfig.apiUrl}/stats/page?url=${encodeURIComponent(url)}`;
      }
      
      const response = await fetch(apiUrl);
      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
      }
      
      const data = await response.json();
      return data;
    } catch (error) {
      console.error("Failed to fetch Umami page views:", error);
      return { error: (error as Error).message };
    }
  }
  
  /**
   * 更新显示
   */
  function updateDisplay(container: HTMLElement, data: ViewsData) {
    const showVisitors = container.getAttribute("data-show-visitors") === "true";
    const pageviewsItem = container.querySelector(".pageviews-item") as HTMLElement;
    const loadingEl = pageviewsItem?.querySelector(".loading") as HTMLElement;
    const countEl = pageviewsItem?.querySelector(".count") as HTMLElement;
    const errorEl = pageviewsItem?.querySelector(".error") as HTMLElement;
    
    if (loadingEl) loadingEl.style.display = "none";
    
    if (data.error) {
      console.error("Umami stats error:", data.error);
      if (errorEl) {
        errorEl.style.display = "inline";
      }
      return;
    }
    
    // 更新浏览量 (支持 pageviews 和 total 两种字段)
    const viewCount = data.pageviews ?? data.total;
    if (viewCount !== undefined && countEl) {
      countEl.textContent = formatNumber(viewCount);
      countEl.style.display = "inline";
    }
    
    // 更新访问者数量
    if (showVisitors && data.visitors !== undefined) {
      const visitorsItem = container.querySelector(".visitors-item") as HTMLElement;
      const visitorsCountEl = visitorsItem?.querySelector(".count") as HTMLElement;
      
      if (visitorsItem && visitorsCountEl) {
        visitorsCountEl.textContent = formatNumber(data.visitors);
        visitorsItem.style.display = "flex";
      }
    }
  }
  
  /**
   * 初始化组件
   */
  function initUmamiPageViews() {
    if (!umamiStatsConfig.enable) return;
    
    const containers = document.querySelectorAll(".umami-page-views");
    containers.forEach(async (container) => {
      const type = container.getAttribute("data-type") || "total";
      const url = container.getAttribute("data-url") || undefined;
      
      const data = await fetchPageViews(type, url);
      updateDisplay(container as HTMLElement, data);
    });
  }
  
  // 页面加载完成后初始化
  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", initUmamiPageViews);
  } else {
    initUmamiPageViews();
  }
  
  // 支持页面导航后重新加载 (SPA模式)
  document.addEventListener("astro:page-load", initUmamiPageViews);
</script>

<style>
  .umami-page-views {
    display: inline-flex;
    align-items: center;
    gap: 1.5rem;
    font-size: 0.875rem;
    color: var(--color-text-secondary, #666);
  }
  
  .stat-item {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
  }
  
  .label {
    font-size: 0.875rem;
    opacity: 0.9;
    font-weight: 500;
  }
  
  .views-count,
  .visitors-count {
    font-variant-numeric: tabular-nums;
    font-weight: 600;
    color: var(--color-text-primary, #333);
  }
  
  .loading {
    opacity: 0.6;
    font-size: 0.75rem;
  }
  
  .error {
    opacity: 0.4;
  }
  
  /* 深色模式支持 */
  :global(.dark) .umami-page-views {
    color: var(--color-text-secondary-dark, #999);
  }
  
  :global(.dark) .views-count,
  :global(.dark) .visitors-count {
    color: var(--color-text-primary-dark, #eee);
  }
</style>
```

### 3.2 在首页 Profile 中使用

```astro
---
// src/components/widget/Profile.astro
import UmamiPageViews from "@/components/UmamiPageViews.astro";
---

<div class="profile-card">
  <!-- 其他内容 -->
  
  <!-- 总浏览量显示 -->
  <div class="flex justify-center mb-2.5">
    <UmamiPageViews type="total" class="text-sm" />
  </div>
</div>
```

### 3.3 在页脚 Footer 中使用

```astro
---
// src/components/Footer.astro
import UmamiPageViews from "./UmamiPageViews.astro";
---

<footer>
  <!-- 统计信息 -->
  <div class="mb-4">
    <UmamiPageViews type="total" showVisitors={true} />
  </div>
  
  <!-- 其他页脚内容 -->
</footer>
```

---

## 测试与验证

### 开发环境测试

```bash
# 启动开发服务器
pnpm run dev

# 访问 http://localhost:4321
# 打开浏览器控制台查看Umami脚本加载情况
```

### 生产构建

```bash
# 构建生产版本
pnpm run build

# 预览构建结果
pnpm run preview
```

### 验证步骤

1. 打开浏览器开发者工具的 Network 面板，确认 Umami 追踪脚本已经加载。
2. 检查首页 Profile 区域和 Footer 底部，看数字是否正常显示。
3. 直接用 curl 测一下代理接口：
   ```bash
   # 测试总浏览量API
   curl https://get-views.freebird2913.tech/stats/total
   
   # 测试页面浏览量API
   curl https://get-views.freebird2913.tech/stats/page?url=/
   ```

---

## 故障排查

### 问题 1：浏览量一直显示为 "..."

常见原因有 Worker 没部署好、API Token 失效或者 CORS 域名漏配。可以先直接请求 Worker 检查状态和返回值，再看浏览器控制台报错：
```bash
# 1. 检查Worker是否正常运行
curl https://your-worker.workers.dev/

# 2. 检查API响应
curl https://your-worker.workers.dev/stats/total

# 3. 查看浏览器控制台错误信息
```

### 问题 2：追踪脚本未加载

一般先检查 `src/config.ts` 里的 `enable` 是不是 `true`、脚本地址有没有拼错，再确认 Umami 服务本身能不能访问、Network 面板有没有被拦截。

### 问题 3：访客数量显示为 0

可以先看 Worker 日志和 Umami 接口原始返回，检查是不是 API 返回结构变了，然后更新代理脚本里的字段提取逻辑。

---

## 性能与样式调整

### 延迟加载

前面配置里把 `delayLoad` 设成了 2000ms，让统计脚本晚两秒再拉，免得抢首屏带宽：

```typescript
// 配置延迟2秒加载
delayLoad: 2000
```

### 缓存时间

Worker 默认缓存 5 分钟：

```javascript
const CACHE_TTL = 300; // 5分钟
```

### 数字格式化

超过 1000 和 10000 会自动缩成 `k` / `w`：

```typescript
// 10000+ 显示为 "1.0w"
// 1000+ 显示为 "1.0k"
```

---

## 自定义样式

### 修改颜色

```css
.umami-page-views {
  color: #your-color;
}

.views-count {
  color: #your-primary-color;
}
```

### 修改布局

```css
.umami-page-views {
  flex-direction: column; /* 垂直布局 */
  gap: 0.5rem;
}
```

---

## 相关资源

### 官方文档
- [Umami 官方文档](https://umami.is/docs)
- [Cloudflare Workers 文档](https://developers.cloudflare.com/workers/)
- [Astro 文档](https://docs.astro.build/)

### 相关链接
- [Umami Cloud](https://cloud.umami.is/)（托管服务）
- [Umami GitHub](https://github.com/umami-software/umami)（源码仓库）

---

## 小结

这套方案把统计脚本加载和浏览量数据拉取拆成了两条独立链路：页面访问统计直接走 Umami 官方追踪脚本，而前端展示的 PV/UV 数字则通过 Cloudflare Worker 中转并加上边缘缓存，既不会在前端暴露 Umami API Token，也能避免每次刷新页面都打穿后端接口。