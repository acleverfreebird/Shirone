---
title: '修复Umami统计数据显示问题 - 适配新版API响应格式'
published: 2025-11-15
description: '记录修复 Cloudflare Worker 中 Umami 统计代理脚本的过程：旧版嵌套对象响应变为新版扁平结构后，数据一直显示为 0 的排查与适配。'
image: ''
tags: ['Umami', 'Cloudflare Worker', 'API', '故障排查', 'Bug修复']
category: '技术教程'
draft: false
lang: 'zh-CN'
excerpt: '记录修复 Cloudflare Worker 中 Umami 统计代理的过程，解决新版 API 响应格式变化导致的归零问题。'
keywords: ['Umami', 'Cloudflare Worker', 'API修复', '数据格式', '故障排查', 'Bug修复']
readingTime: 8
series: 'Web开发'
seriesOrder: 2
---

> 记录一次因 Umami API 响应结构变更导致博客浏览量统计全部归零的排查与修复过程。

---

## 问题现象

用 Cloudflare Worker 代理 Umami 统计 API 时，发现网站的浏览量和访客数一直显示为 0：

```json
{
  "total": 0,
  "visitors": 0,
  "visits": 0,
  "bounces": 0,
  "totaltime": 0,
  "cached": false,
  "timestamp": 1763208601158
}
```

这明显不对，后台里其实有不少访问记录。

---

## 问题诊断

### 初步排查

先过了一遍基础配置，API Token、网站 ID、Worker 部署状态和 CORS 配置都正常。那问题大概率出在响应数据的解析上。

### 排查结果

加了调试日志后发现，Umami API 确实返回了数据，只是 Worker 脚本没有提取到。翻了一下 Umami 文档，发现 API 的响应格式变了。

---

## API 格式变化对比

### 旧版格式（嵌套对象）

```json
{
  "pageviews": {
    "value": 34210,
    "change": 10
  },
  "visitors": {
    "value": 9401,
    "change": 7
  },
  "visits": {
    "value": 12726,
    "change": 8
  }
}
```

### 新版格式（扁平化）

```json
{
  "pageviews": 34210,
  "visitors": 9401,
  "visits": 12726,
  "bounces": 7918,
  "totaltime": 5214477,
  "comparison": {
    "pageviews": 30818,
    "visitors": 8776,
    "visits": 11756,
    "bounces": 7396,
    "totaltime": 1704355
  }
}
```

改动就三处：旧版把数值包在 `value` 字段里，新版直接放在顶层字段，另外多了 `comparison` 对比数据。

---

## 修复方案

### 问题代码

旧代码尝试从 `value` 字段提取数据：

```javascript
const result = {
  total: data.pageviews?.value || 0,  // ❌ 新版API中不存在value字段
  visitors: data.visitors?.value || 0,
  visits: data.visits?.value || 0,
  bounces: data.bounces?.value || 0,
  totaltime: data.totaltime?.value || 0,
};
```

### 修复后代码

直接从顶层字段获取数据：

```javascript
const result = {
  total: data.pageviews || 0,  // ✅ 直接获取数值
  visitors: data.visitors || 0,
  visits: data.visits || 0,
  bounces: data.bounces || 0,
  totaltime: data.totaltime || 0,
  cached: false,
  timestamp: Date.now(),
};
```

---

## 完整修复步骤

### 1. 修复总浏览量API

修改 [`getTotalPageviews`](cloudflare-worker/umami-stats-proxy.js:82) 函数：

```javascript
async function getTotalPageviews(request) {
  const cacheUrl = new URL(request.url);
  cacheUrl.pathname = "/cache/total";
  const cacheKey = new Request(cacheUrl);

  // 尝试从缓存获取
  const cached = await getCache(cacheKey);
  if (cached) {
    return cached;
  }

  // 计算时间范围 (所有时间)
  const endDate = new Date();
  const startDate = new Date("2020-01-01"); // 获取全部历史数据
  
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
    const errorText = await response.text();
    throw new Error(`Umami API error: ${response.status} - ${errorText}`);
  }

  const data = await response.json();

  // ✅ 直接从顶层字段获取数据
  const result = {
    total: data.pageviews || 0,
    visitors: data.visitors || 0,
    visits: data.visits || 0,
    bounces: data.bounces || 0,
    totaltime: data.totaltime || 0,
    cached: false,
    timestamp: Date.now(),
  };

  // 缓存结果
  await setCache(cacheKey, result, CONFIG.CACHE_TTL);

  return jsonResponse(result, 200, request);
}
```

### 2. 修复页面浏览量API

修改 [`getPagePageviews`](cloudflare-worker/umami-stats-proxy.js:135) 函数：

```javascript
async function getPagePageviews(request, pageUrl) {
  const cacheUrl = new URL(request.url);
  cacheUrl.pathname = `/cache/page${pageUrl.startsWith("/") ? pageUrl : "/" + pageUrl}`;
  const cacheKey = new Request(cacheUrl);

  // 尝试从缓存获取
  const cached = await getCache(cacheKey);
  if (cached) {
    return cached;
  }

  // 计算时间范围 (所有时间)
  const endDate = new Date();
  const startDate = new Date("2020-01-01");
  const startAt = startDate.getTime();
  const endAt = endDate.getTime();

  // 使用 /stats API 并通过 url 参数过滤
  const apiUrl = `${CONFIG.UMAMI_API_URL}/websites/${CONFIG.UMAMI_WEBSITE_ID}/stats?startAt=${startAt}&endAt=${endAt}&url=${encodeURIComponent(pageUrl)}`;

  const response = await fetch(apiUrl, {
    headers: {
      Authorization: `Bearer ${CONFIG.UMAMI_API_TOKEN}`,
      "Content-Type": "application/json",
    },
  });

  if (!response.ok) {
    const errorText = await response.text();
    throw new Error(`Umami API error: ${response.status} - ${errorText}`);
  }

  const data = await response.json();

  // ✅ 直接从顶层字段获取数据
  const result = {
    url: pageUrl,
    pageviews: data.pageviews || 0,
    visitors: data.visitors || 0,
    cached: false,
    timestamp: Date.now(),
  };

  // 缓存结果
  await setCache(cacheKey, result, CONFIG.CACHE_TTL);

  return jsonResponse(result, 200, request);
}
```

### 3. 优化缓存机制

将简单的内存缓存升级为Cloudflare Cache API：

```javascript
/**
 * 使用 Cloudflare Cache API 进行缓存
 */
async function getCache(cacheKey) {
  const cache = caches.default;
  const response = await cache.match(cacheKey);
  if (!response) {
    return null;
  }

  // 检查缓存是否过期
  const expiry = response.headers.get("Cache-Expiry");
  if (expiry && Date.now() > parseInt(expiry, 10)) {
    caches.default.delete(cacheKey);
    return null;
  }
  return response;
}

async function setCache(cacheKey, data, ttlSeconds) {
  const cache = caches.default;
  const responseBody = JSON.stringify(data);
  const headers = {
    "Content-Type": "application/json",
    "Cache-Control": `public, max-age=${ttlSeconds}`,
    "Cache-Expiry": (Date.now() + ttlSeconds * 1000).toString(),
  };
  const response = new Response(responseBody, { headers });
  await cache.put(cacheKey, response);
}
```

---

## 修复效果

修复后，API 返回正常数据：

```json
{
  "total": 34210,
  "visitors": 9401,
  "visits": 12726,
  "bounces": 7918,
  "totaltime": 5214477,
  "cached": false,
  "timestamp": 1763209211581
}
```

网站上的统计数据也恢复正常了。

---

## 主要改动

除了把 `.value` 改成直接读取顶层字段之外，这次还顺手做了三处调整：把时间范围从“最近 30 天”改成“所有时间”（从 `2020-01-01` 起），把内存 `Map` 缓存换成了 Cloudflare 的 Cache API（边缘节点之间能共享），并在 `!response.ok` 时带上状态码和响应文本方便后续排查。

---

## 排查思路

遇到这类统计突然归零的问题，基本按这几步查下来很快能定位：

1. 先核对 Token、接口 URL 和权限。
2. 打印原始响应体，对照官方文档看字段结构是不是变了。
3. 检查字段访问路径、数据类型和空值兜底。
4. 清缓存重新部署，把每个端点再请求一遍。

### 顺手加的几条写法建议

1. **版本兼容性**
   ```javascript
   // 同时支持新旧格式
   const value = data.field?.value || data.field || 0;
   ```

2. **错误处理**
   ```javascript
   if (!response.ok) {
     const errorText = await response.text();
     throw new Error(`API error: ${response.status} - ${errorText}`);
   }
   ```

3. **缓存策略**
   ```javascript
   // 使用合适的TTL
   const CACHE_TTL = 300; // 5分钟
   ```

4. **调试信息**
   ```javascript
   // 开发环境添加debug字段
   if (isDev) {
     result.debug = { apiUrl, rawData: data };
   }
   ```

---

## 相关资源

- [Umami API文档](https://umami.is/docs/api)
- [Cloudflare Workers文档](https://developers.cloudflare.com/workers/)
- [Cache API文档](https://developers.cloudflare.com/workers/runtime-apis/cache/)

---

## 小结

第三方或自托管服务升级后，接口字段常常会在不报错的情况下直接改结构。写中间层 Worker 代理时，最好在解析处同时兼容新旧两种字段格式（例如 `data.pageviews?.value ?? data.pageviews ?? 0`），并在返回空值时保留状态检查，避免把错误的 `0` 写进长效缓存里。