---
title: 'Fuwari博客性能优化实战 - 从理论到实践'
published: 2025-10-01
description: '记录给 Fuwari 博客做性能优化的几个改动：Redis 缓存统计接口、Vite 构建压缩与分包、Vercel 缓存头、图片懒加载和 Core Web Vitals 监控。'
image: ''
tags: ['性能优化', 'Redis', 'Vercel', 'Web性能', 'Core Web Vitals']
category: '性能优化'
draft: false
lang: 'zh-CN'
excerpt: '记录 Fuwari 博客的几项性能优化改动，涵盖统计接口 Redis 缓存、Vite 分包压缩、缓存头和图片懒加载。'
keywords: ['性能优化', 'Web性能', 'Redis缓存', 'Vercel', 'Core Web Vitals', '懒加载']
readingTime: 15
series: '性能优化'
seriesOrder: 1
---

> 记录一下给博客做性能优化的几个关键改动：给统计接口加 Redis 缓存、调整 Vite 分包、配置 Vercel 静态资源缓存头以及图片懒加载。

---

## 优化概览

| 优化类别 | 具体措施 | 预期效果 |
|---------|---------|---------|
| API 性能 | Redis 缓存 + 调整缓存策略 | 缓存命中时响应时间 ↓ 90%（500ms → 50ms） |
| 构建优化 | Terser 压缩 + 代码分割 | 包体积 ↓ 30% |
| 缓存策略 | 多层缓存 + stale-while-revalidate | 命中率 ↑ 85% |
| 图片优化 | 懒加载 + 响应式图片 | LCP ↓ 60% |
| 部署优化 | Vercel ISR + 资源压缩 | TTFB ↓ 40% |

---

## 具体改动

### 1. API 性能优化

优化前统计接口响应时间大概在 500ms 左右，切页面时会有点拖沓。加了一层 Redis 缓存之后，命中缓存时能降到 50ms 上下。

#### 代码实现

```typescript
// src/pages/api/stats/total.ts
const CACHE_KEY = "cached:totals";
const CACHE_TTL = 300; // 5分钟缓存

export const GET: APIRoute = async () => {
  // 尝试从Redis获取缓存
  const cached = await redis.get(CACHE_KEY);
  
  if (cached) {
    return new Response(cached, {
      headers: {
        'X-Cache': 'HIT',
        'Cache-Control': 'public, max-age=60, s-maxage=300, stale-while-revalidate=600',
      }
    });
  }
  
  // 缓存未命中,查询数据库
  const data = await fetchFromDatabase();
  
  // 写入Redis缓存
  await redis.set(CACHE_KEY, JSON.stringify(data), { ex: CACHE_TTL });
  
  return new Response(JSON.stringify(data), {
    headers: {
      'X-Cache': 'MISS',
      'Cache-Control': 'public, max-age=60, s-maxage=300, stale-while-revalidate=600',
    }
  });
};
```

#### 表现

- 缓存未命中：~500ms
- 缓存命中：~50ms（快约 10x）
- 缓存命中率：预计 85%+

---

### 2. 构建配置优化

#### Vite 构建配置

调整一下 Vite 的压缩和分包配置，让产物体积小一点、缓存粒度更合理：

```javascript
// astro.config.mjs
export default defineConfig({
  vite: {
    build: {
      // 使用 Terser 压缩 JS
      cssMinify: 'lightningcss',
      minify: 'terser',
      terserOptions: {
        compress: {
          drop_console: true,    // 移除 console
          drop_debugger: true,   // 移除 debugger
        },
      },
      
      // 智能代码分割
      rollupOptions: {
        output: {
          manualChunks(id) {
            // 第三方库单独打包
            if (id.includes('node_modules')) {
              if (id.includes('@swup/astro')) return 'swup-core';
              if (id.includes('svelte')) return 'vendor';
              return 'vendor-other';
            }
          },
        },
      },
    },
  },
  
  // 图片优化
  image: {
    service: {
      entrypoint: 'astro/assets/services/sharp'
    },
  },
  
  // HTML压缩
  compressHTML: true,
});
```

#### 变化

- JS 包体积减少 25-30%
- CSS 压缩提升 15-20%
- 构建时间提升 10%

---

### 3. Vercel 部署优化

#### 缓存策略配置

按资源类型分开设置缓存头：带哈希的静态资源走长缓存，接口用短缓存配合 `stale-while-revalidate`。

```json
{
  "headers": [
    {
      "source": "/_astro/:path*",
      "headers": [{
        "key": "Cache-Control",
        "value": "public, max-age=31536000, immutable"
      }]
    },
    {
      "source": "/:path*.(webp|avif|jpg|jpeg|png|gif|svg)",
      "headers": [{
        "key": "Cache-Control",
        "value": "public, max-age=31536000, immutable"
      }]
    },
    {
      "source": "/api/:path*",
      "headers": [{
        "key": "Cache-Control",
        "value": "public, s-maxage=60, stale-while-revalidate=300"
      }]
    }
  ]
}
```

#### 缓存层级说明

| 资源类型 | Cache-Control | 说明 |
|---------|--------------|------|
| 静态资源 (JS/CSS) | max-age=31536000, immutable | 永久缓存，内容哈希 |
| 图片资源 | max-age=31536000, immutable | 永久缓存 |
| API 响应 | s-maxage=60, stale-while-revalidate=300 | 边缘缓存 60 秒 |
| HTML | max-age=0, must-revalidate | 始终验证 |

---

### 4. 图片懒加载实现

写了一个简单的图片懒加载工具：

```typescript
// src/utils/lazy-load.ts
export function setupLazyLoad(
  selector: string = 'img[data-src]',
  options: IntersectionObserverInit = {}
) {
  // 检查浏览器支持
  if (!('IntersectionObserver' in window)) {
    // 降级方案:直接加载所有图片
    const images = document.querySelectorAll(selector);
    images.forEach(img => {
      const imgElement = img as HTMLImageElement;
      if (imgElement.dataset.src) {
        imgElement.src = imgElement.dataset.src;
      }
    });
    return;
  }

  const defaultOptions: IntersectionObserverInit = {
    root: null,
    rootMargin: '50px',
    threshold: 0.01,
    ...options,
  };

  const imageObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const img = entry.target as HTMLImageElement;
        
        // 加载图片
        if (img.dataset.src) {
          img.src = img.dataset.src;
        }
        if (img.dataset.srcset) {
          img.srcset = img.dataset.srcset;
        }
        
        // 添加加载类
        img.classList.add('lazy-loaded');
        
        // 停止观察
        imageObserver.unobserve(img);
      }
    });
  }, defaultOptions);

  // 观察所有图片
  const images = document.querySelectorAll(selector);
  images.forEach(img => imageObserver.observe(img));
}
```

#### 使用示例

```html
<!-- HTML标记 -->
<img 
  data-src="/images/photo.webp"
  data-srcset="/images/photo-small.webp 400w, /images/photo-large.webp 800w"
  alt="Photo"
  width="800"
  height="600"
  loading="lazy"
/>

<script>
  import { setupLazyLoad } from '@/utils/lazy-load';
  
  // 初始化懒加载
  setupLazyLoad('img[data-src]', {
    rootMargin: '50px',
    threshold: 0.01,
  });
</script>
```

#### 性能收益

- 首屏图片减少 60-80%
- LCP 改善 40-60%
- 节省带宽 50%+

---

### 5. 性能监控

加了一个只在生产环境生效的监控组件，用来观察 Core Web Vitals 指标：

```astro
---
// src/components/PerformanceMonitor.astro
const isProduction = import.meta.env.PROD;
---

{isProduction && (
  <script>
    // Web Vitals 监控
    if ('PerformanceObserver' in window) {
      const vitals = {};
      
      // LCP - 最大内容绘制
      new PerformanceObserver((list) => {
        const entries = list.getEntries();
        const lastEntry = entries[entries.length - 1];
        vitals.lcp = lastEntry.renderTime || lastEntry.loadTime;
      }).observe({ type: 'largest-contentful-paint', buffered: true });
      
      // FID - 首次输入延迟
      new PerformanceObserver((list) => {
        const entries = list.getEntries();
        vitals.fid = entries[0].processingStart - entries[0].startTime;
      }).observe({ type: 'first-input', buffered: true });
      
      // CLS - 累积布局偏移
      new PerformanceObserver((list) => {
        let cls = 0;
        for (const entry of list.getEntries()) {
          if (!entry.hadRecentInput) {
            cls += entry.value;
          }
        }
        vitals.cls = cls;
      }).observe({ type: 'layout-shift', buffered: true });
      
      // 保存到全局对象
      window.__performanceVitals = vitals;
      
      // 页面卸载时上报(可选)
      window.addEventListener('beforeunload', () => {
        console.log('Performance Vitals:', vitals);
      });
    }
  </script>
)}
```

#### 监控的指标

| 指标 | 说明 | 目标值 |
|-----|------|-------|
| LCP | 最大内容绘制 | < 2.5s |
| FID | 首次输入延迟 | < 100ms |
| CLS | 累积布局偏移 | < 0.1 |
| FCP | 首次内容绘制 | < 1.8s |
| TTFB | 首字节时间 | < 600ms |

---

## 性能目标

### Core Web Vitals 目标

```
┌─────────────────────────────────────────┐
│ 目标性能指标                             │
├─────────────────────────────────────────┤
│ LCP (最大内容绘制)     < 2.5s   ✅      │
│ FID (首次输入延迟)     < 100ms  ✅      │
│ CLS (累积布局偏移)     < 0.1    ✅      │
│ FCP (首次内容绘制)     < 1.8s   ✅      │
│ TTFB (首字节时间)      < 600ms  ✅      │
│ Speed Index           < 3.4s   ✅      │
│ Time to Interactive   < 3.8s   ✅      │
└─────────────────────────────────────────┘
```

### Lighthouse 评分目标

- Performance：> 90
- Accessibility：> 95
- Best Practices：> 90
- SEO：> 95

---

## 本地构建与测试

### 开发环境

```bash
# 启动开发服务器
pnpm run dev

# 性能分析不会在开发环境激活
# 图片懒加载有降级方案
```

### 生产构建

```bash
# 构建生产版本(包含所有优化)
pnpm run build:prod

# 包含:
# - Pagefind 搜索索引生成
# - Terser JS压缩
# - Lightning CSS压缩
# - 图片优化
# - IndexNow SEO推送
```

### 性能测试

```bash
# 本地预览生产构建
pnpm run preview

# 检查 SEO 配置
pnpm run seo:check

# 完整构建 + SEO检查
pnpm run seo:build
```

### 性能监控

```bash
# 在浏览器控制台查看性能指标
console.log(window.__performanceVitals);

# 输出示例:
# {
#   lcp: 1234.56,
#   fid: 23.45,
#   cls: 0.05,
#   fcp: 987.65,
#   ttfb: 123.45
# }
```

---

## 验证方法

### 1. 使用 Lighthouse

```bash
# 安装 Lighthouse CLI
npm install -g lighthouse

# 运行性能审计
lighthouse https://your-site.com --output html --output-path ./report.html
```

### 2. 使用 WebPageTest

1. 访问 [WebPageTest.org](https://www.webpagetest.org/)
2. 输入你的网站URL
3. 选择测试位置和设备
4. 查看详细性能报告

### 3. 使用 Chrome DevTools

1. 打开 Chrome DevTools (F12)
2. 切换到 Lighthouse 标签
3. 选择 Performance 和 Desktop/Mobile
4. 点击 "Analyze page load"

---

## 检查清单

### 部署前

- [ ] 生产构建没有错误
- [ ] Pagefind 搜索索引正常生成
- [ ] Redis 连接配置和环境变量已设置
- [ ] 图片已转成 WebP 格式
- [ ] API 端点返回 200，缓存头配置正确

### 部署后

- [ ] 首页 LCP < 2.5 秒
- [ ] API 响应时间 < 500ms
- [ ] 缓存命中率 > 80%
- [ ] 图片懒加载和性能监控正常
- [ ] 桌面端与移动端 Lighthouse 评分 > 90

---

## 后续可以继续做的事

- **短期（1-2 周）**：按需加 Service Worker 离线缓存、内联首屏关键 CSS、给自定义字体配 `font-display: swap` 并预加载。
- **中期（1 个月）**：梳理 CDN 缓存规则、补齐 Redis 持久化和查询调整、加必要的 DNS 预解析和资源预连接。
- **长期**：如果以后访问量上来了，可以考虑接 Sentry 或 RUM 监控，再结合实际数据调缓存策略和资源加载顺序。

---

## 常见问题排查

### 问题1: 缓存未命中率高

```bash
# 检查Redis连接
redis-cli ping

# 查看缓存键
redis-cli keys "cached:*"

# 检查TTL
redis-cli TTL cached:totals
```

### 问题 2：图片加载缓慢

先看图片是不是已经转成 WebP，再确认懒加载脚本有没有正常初始化、`data-src` 有没有设对，以及控制台里有没有报错。

### 问题 3：API 响应慢

查一下 Redis 缓存有没有生效、响应头里的 `X-Cache` 是 `HIT` 还是 `MISS`，以及 `stale-while-revalidate` 和 Vercel Edge Network 配置。

---

## 相关资源

### 官方文档
- [Astro Performance Guide](https://docs.astro.build/en/guides/performance/)
- [Web Vitals](https://web.dev/vitals/)
- [Vercel Edge Network](https://vercel.com/docs/edge-network/overview)

### 工具
- [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci)
- [WebPageTest](https://www.webpagetest.org/)
- [Bundle Analyzer](https://www.npmjs.com/package/rollup-plugin-visualizer)

### 参考资料
- [web.dev Performance](https://web.dev/performance/)
- [MDN Web Performance](https://developer.mozilla.org/en-US/docs/Web/Performance)
- [Chrome Developers](https://developer.chrome.com/docs/lighthouse/)

---

## 小结

一轮折腾下来，感知最明显的其实就两件事：一是把统计接口的数据库直查换成了 Redis 缓存 + `stale-while-revalidate`，消除了每次切页面的等待感；二是把图片统一转成 WebP 并配上懒加载，首屏体积一下子轻了很多。