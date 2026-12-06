---
title: 'Umami 自建网站统计教程：Docker 部署 + Astro 博客集成'
author: 'freebird2913'
published: 2026-12-06
description: 'Umami 自建网站统计完整教程：用 Docker Compose 在自己的服务器上部署 Umami + PostgreSQL，配反向代理和 HTTPS，再接入 Astro 博客。无 Cookie、数据在自己手里，替代 Google Analytics 的隐私友好方案。'
tags: ['Umami', '网站统计', 'Docker', 'Astro', '自托管', 'PostgreSQL']
category: '技术教程'
draft: false
lang: 'zh-CN'
excerpt: '今天同步博客主题，64 个上游提交只冲突了一个文件，就是 Umami 的配置。顺手把自建 Umami 从头写清楚：Docker 部署服务端，再用四行配置接回博客。'
keywords: ['Umami 自建', 'Umami Docker 部署', '网站统计', '自托管分析', 'Astro Umami 集成']
readingTime: 6
---

今天同步博客的上游主题，64 个新提交合并下来，只冲突了一个文件：`umamiConfig.ts`。上游把统计的默认值改成了关闭，我这边是开着的，合并时得选一边。

选完之后想想，Umami 这事我写过两篇了——[集成追踪脚本和浏览量组件](/posts/umami-analytics-integration/)、[修 API 数据格式](/posts/umami-api-fix-cloudflare-worker/)——但服务端自己怎么搭，一直没写。这篇补上：从一台空服务器开始，把 Umami 部署起来，再接回博客。

## 为什么要自建

Google Analytics 免费、强大，但数据在 Google 手里，脚本还会被各种拦截规则盯上。Umami 是开源的替代品：不用 Cookie、不跨站追踪访客，统计的就是浏览量、来源、设备、国家这些够用的东西。官方有云服务，但自建的理由很简单，数据在自己的服务器上，想留多久留多久，也不用担心哪天免费额度改规则。

代价是要养一台能跑 Docker 的小服务器。Umami 本身很轻，个人博客的量级，1 核 1G 的机器都够。

## 准备工作

两样东西：

- 一台装好 Docker 和 Docker Compose 的服务器；
- 一个子域名专门给统计用，我用的是 `views.freebird2913.tech`，DNS 里加一条 A 记录指到服务器。

子域名单独拆出来有个好处：采集脚本和后台都在自己域名下，不容易被广告拦截规则误伤，博客主站也不用暴露统计服务的端口。

## Docker Compose 部署

Umami 3.x 只支持 PostgreSQL（MySQL 在 v3 被砍掉了），官方仓库的 compose 文件就是应用加数据库两个容器。先生成密钥，写进 `.env`：

```bash
mkdir umami && cd umami
cat > .env <<EOF
POSTGRES_PASSWORD=$(openssl rand -hex 32)
APP_SECRET=$(openssl rand -hex 32)
TWO_FACTOR_ENCRYPTION_KEY=$(openssl rand -hex 32)
EOF
chmod 600 .env
```

然后写 `compose.yaml`。下面这份以官方文件为底，改了两处：密钥从 `.env` 读，端口只绑本机（对外走反向代理，不直接暴露 3000 端口）：

```yaml
services:
  umami:
    image: ghcr.io/umami-software/umami:latest
    ports:
      - "127.0.0.1:3000:3000"
    environment:
      DATABASE_URL: postgresql://umami:${POSTGRES_PASSWORD}@db:5432/umami
      APP_SECRET: ${APP_SECRET}
      TWO_FACTOR_ENCRYPTION_KEY: ${TWO_FACTOR_ENCRYPTION_KEY}
    depends_on:
      db:
        condition: service_healthy
    init: true
    restart: always
    healthcheck:
      test: ["CMD-SHELL", "curl http://localhost:3000/api/heartbeat"]
      interval: 5s
      timeout: 5s
      retries: 5
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: umami
      POSTGRES_USER: umami
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - umami-db-data:/var/lib/postgresql/data
    restart: always
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 5
volumes:
  umami-db-data:
```

启动：

```bash
docker compose up -d
docker compose logs -f umami
```

看到日志里数据库迁移跑完、服务监听 3000 端口，就可以了。有两个值定了就别改：`POSTGRES_PASSWORD` 改了应用就连不上数据库（报 28P01 认证失败），`APP_SECRET` 参与登录令牌签名和匿名会话 ID，换了等于所有人被踢下线。`.env` 文件本身要备份好，它丢了比数据库丢了还麻烦。

## 反向代理和 HTTPS

Umami 后台和采集脚本都应该走 HTTPS。反代用 Caddy 最省事，证书自动申请续期，配置就两行：

```
views.example.com {
    reverse_proxy 127.0.0.1:3000
}
```

把 `views.example.com` 换成你自己的子域名。已经在用 Nginx 的话，普通的 `proxy_pass http://127.0.0.1:3000;` 加上 certbot 证书也一样，没必要为这个换工具。

## 首次登录，建站，拿分享链接

打开 `https://views.example.com`，初始账号 `admin`、密码 `umami`。第一件事是改密码，这个默认口令全网都知道。

然后在后台添加网站：填名称和博客域名，保存后会生成一个 Website ID。再到网站的设置里创建 Share URL，拿到一条形如 `https://views.example.com/share/xxxx` 的分享链接。后面集成博客要用的就是这两样：Website ID 和分享链接。

## 接入博客

以前我集成 Umami 是自己动手的：写追踪组件、写浏览量显示组件，还套了个 Cloudflare Worker 代理 API 解决跨域。能用，但维护成本摆在那里，API 格式一变数据就变 0。

现在 Shirone 主题把这事内置了，配置就四行，`src/config/umamiConfig.ts`：

```ts
export const umamiConfig: UmamiConfig = withUserConfig("umami", {
  enable: true,
  shareUrl: "https://views.freebird2913.tech/share/<你的shareId>",
  websiteId: "<你的Website ID>",
  scriptUrl: "https://views.freebird2913.tech/script.js",
});
```

四个字段分工很清楚：`shareUrl` 只负责读取公开统计（文章浏览量、站点总访客这些显示在页面上的数字），`websiteId` 和 `scriptUrl` 必须同时填，页面才会加载官方采集脚本上报访问；只填一个等于没填，不加载。`enable: false` 时更彻底，零请求、零 DOM，页面上什么都不多。

用的不是 Shirone 也没关系，任何网站在 `<head>` 里加官方脚本就行：

```html
<script defer src="https://views.example.com/script.js" data-website-id="<你的Website ID>"></script>
```

## 验证和维护

部署完自己打开博客逛两页，Umami 后台的实时访客里能看到自己，就算通了。文章页的浏览量数字要等采集到数据后才有，第一天显示 0 是正常的，别急着排查。

日常维护就三件事：

- **备份**：定时 `pg_dump` 导出数据库，连同 `.env` 一起存到别处。统计数据丢了补不回来；
- **更新**：`docker compose pull && docker compose up -d`，大版本升级前先看一眼官方的迁移说明，v2 到 v3 砍 MySQL 就是那种要提前知道的变更；
- **别乱改密钥**：上面说了，`POSTGRES_PASSWORD` 和 `APP_SECRET` 动了就是事故。

说到底，自建统计图的就是数据在自己手里。代价是多养一个服务、多记一次备份。对我这种本来就有服务器折腾的人来说，这笔账是划算的；如果只是想看个大概的访问量，官方云服务或者干脆不装，也完全没问题。
