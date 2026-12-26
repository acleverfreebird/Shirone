---
title: 'Docker日志清理完全指南：从常规清理到紧急强制清理'
author: 'freebird2913'
published: 2025-11-08
description: '整理了 Docker 容器日志占满磁盘时的排查与清理方法，包括 truncate 清空、批量脚本、紧急处理，以及通过 daemon.json、compose 和 logrotate 限制日志大小的配置。'
image: ''
tags: ['Docker', '日志管理', '运维', 'Linux', '容器技术']
category: '运维技术'
draft: false
lang: 'zh-CN'
excerpt: 'Docker 容器日志默认不限制大小，跑久了容易撑爆磁盘。这里整理了排查、清空、紧急清理和配置日志轮转的方法。'
keywords: ['Docker日志', '日志清理', 'Docker运维', '容器日志', '磁盘空间管理']
readingTime: 15
series: 'Docker运维'
seriesOrder: 1
---

## 1. 为什么 Docker 日志经常把磁盘撑爆

服务器跑 Docker 久了，经常会遇到根分区莫名其妙满掉的情况，一查多半是 `/var/lib/docker/containers` 下的 `-json.log` 涨到了几十个 GB。

Docker 默认不限制容器日志文件的大小，应用往 stdout 和 stderr 打的日志会一直往里追加。容器跑久了、数量一多，没做轮转的话很容易把磁盘撑满。

### 1.2 日志文件位置

Docker日志默认存储在：

```bash
/var/lib/docker/containers/<容器ID>/<容器ID>-json.log
```

## 2. 检查Docker日志占用情况

### 2.1 查看所有容器日志大小

```bash
# 查看所有容器日志文件大小
sudo du -sh /var/lib/docker/containers/*/*-json.log

# 按大小排序显示
sudo du -h /var/lib/docker/containers/*/*-json.log | sort -rh | head -20
```

### 2.2 查看特定容器日志大小

```bash
# 通过容器名称查看
docker inspect --format='{{.LogPath}}' <容器名称> | xargs ls -lh

# 或者直接查看
docker inspect <容器名称> | grep LogPath
```

### 2.3 查看Docker总体磁盘占用

```bash
docker system df
docker system df -v  # 详细信息
```

## 3. 常规日志清理方法

### 3.1 方法一：清空特定容器日志

最安全也最常用的方式，容器不需要停机：

```bash
# 清空单个容器的日志
sudo truncate -s 0 $(docker inspect --format='{{.LogPath}}' <容器名称>)

# 或者使用cat命令
sudo sh -c "cat /dev/null > $(docker inspect --format='{{.LogPath}}' <容器名称>)"
```

### 3.2 方法二：使用脚本批量清理

创建一个清理脚本 [`cleanup-docker-logs.sh`](cleanup-docker-logs.sh):

```bash
#!/bin/bash
# Docker日志清理脚本

echo "开始清理Docker容器日志..."

# 获取所有运行中的容器
containers=$(docker ps -q)

if [ -z "$containers" ]; then
    echo "没有运行中的容器"
    exit 0
fi

# 遍历每个容器
for container in $containers; do
    container_name=$(docker inspect --format='{{.Name}}' $container | sed 's/\///')
    log_path=$(docker inspect --format='{{.LogPath}}' $container)
    
    if [ -f "$log_path" ]; then
        log_size=$(du -h "$log_path" | cut -f1)
        echo "清理容器 $container_name 的日志 (当前大小: $log_size)"
        sudo truncate -s 0 "$log_path"
        echo "✓ 已清理"
    fi
done

echo "日志清理完成！"
```

使用方法：

```bash
chmod +x cleanup-docker-logs.sh
./cleanup-docker-logs.sh
```

### 3.3 方法三：重启容器清理日志

```bash
# 重启容器会创建新的日志文件
docker restart <容器名称>

# 然后删除旧的日志文件（需要先停止容器）
docker stop <容器名称>
sudo rm $(docker inspect --format='{{.LogPath}}' <容器名称>)
docker start <容器名称>
```

## 4. 紧急情况：强制清理所有Docker日志

:::caution[警告]
以下方法会清空所有 Docker 容器的日志，仅在磁盘快满等紧急情况下使用。执行前确认没有需要留存的排查日志。
:::

### 4.1 方法一：清空所有容器日志文件

```bash
# 清空所有运行中容器的日志
sudo sh -c "truncate -s 0 /var/lib/docker/containers/*/*-json.log"

# 或者使用find命令
sudo find /var/lib/docker/containers/ -name "*-json.log" -exec truncate -s 0 {} \;
```

### 4.2 方法二：删除所有日志文件（更彻底）

```bash
# 停止Docker服务
sudo systemctl stop docker

# 删除所有日志文件
sudo find /var/lib/docker/containers/ -name "*-json.log" -delete

# 启动Docker服务
sudo systemctl start docker
```

### 4.3 方法三：一键清理脚本

创建紧急清理脚本 [`emergency-cleanup.sh`](emergency-cleanup.sh):

```bash
#!/bin/bash
# Docker日志紧急清理脚本

echo "⚠️  警告：此操作将清空所有Docker容器日志！"
read -p "确认继续？(yes/no): " confirm

if [ "$confirm" != "yes" ]; then
    echo "操作已取消"
    exit 0
fi

echo "开始紧急清理..."

# 显示清理前的磁盘使用情况
echo "清理前磁盘使用："
df -h /var/lib/docker

# 清空所有日志
echo "正在清空所有容器日志..."
sudo find /var/lib/docker/containers/ -name "*-json.log" -exec truncate -s 0 {} \;

# 显示清理后的磁盘使用情况
echo "清理后磁盘使用："
df -h /var/lib/docker

echo "✓ 紧急清理完成！"
```

## 5. 预防措施：配置日志限制

### 5.1 全局配置

编辑或创建 [`/etc/docker/daemon.json`](/etc/docker/daemon.json):

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

配置说明：
- `max-size`: 单个日志文件最大大小（如10m、100m）
- `max-file`: 保留的日志文件数量

应用配置：

```bash
sudo systemctl restart docker
```

### 5.2 单个容器配置

在启动容器时指定日志限制：

```bash
docker run -d \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  --name myapp \
  nginx
```

或在 [`docker-compose.yml`](docker-compose.yml) 中配置：

```yaml
version: '3.8'
services:
  web:
    image: nginx
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

### 5.3 其他日志驱动

也可以把日志交给外部日志系统或 `journald`：

```bash
# 使用syslog
docker run -d \
  --log-driver=syslog \
  --log-opt syslog-address=tcp://192.168.0.42:514 \
  nginx

# 使用journald
docker run -d \
  --log-driver=journald \
  nginx

# 禁用日志（不推荐）
docker run -d \
  --log-driver=none \
  nginx
```

## 6. 自动化日志清理

### 6.1 使用Cron定时清理

创建定时任务：

```bash
# 编辑crontab
sudo crontab -e

# 添加以下行（每天凌晨2点清理）
0 2 * * * /path/to/cleanup-docker-logs.sh >> /var/log/docker-cleanup.log 2>&1
```

### 6.2 使用logrotate

创建 [`/etc/logrotate.d/docker-container`](/etc/logrotate.d/docker-container):

```
/var/lib/docker/containers/*/*.log {
    rotate 7
    daily
    compress
    size=10M
    missingok
    delaycompress
    copytruncate
}
```

## 7. 监控和告警

### 7.1 监控脚本

创建监控脚本 [`monitor-docker-logs.sh`](monitor-docker-logs.sh):

```bash
#!/bin/bash
# Docker日志监控脚本

THRESHOLD=1000  # 阈值：1GB (单位MB)
LOG_DIR="/var/lib/docker/containers"

total_size=$(sudo du -sm $LOG_DIR | cut -f1)

if [ $total_size -gt $THRESHOLD ]; then
    echo "警告：Docker日志总大小已超过 ${THRESHOLD}MB (当前: ${total_size}MB)"
    # 这里可以添加发送邮件或其他告警方式
    # 自动执行清理
    /path/to/cleanup-docker-logs.sh
fi
```

### 7.2 集成到监控系统

可以将日志大小监控集成到Prometheus、Grafana等监控系统中。

## 8. 常见问题

**清空日志会影响容器运行吗？**  
用 [`truncate`](truncate) 截断不会影响容器运行，进程会继续往同一个文件里写。

**清空后还能找回吗？**  
不能，需要留底的话清理前先备份。

**改完日志限制后，旧容器会自动生效吗？**  
不会，需要重启或重建容器。

**生产环境日志驱动怎么选？**  
一般用 [`json-file`](json-file) 配上 `max-size` 和 `max-file` 就够；有集中收集需求再接 [`syslog`](syslog) 或 [`fluentd`](fluentd)。

## 9. 小结

应急清空间直接用 `truncate -s 0` 清空 `*-json.log` 最快，不用停容器；但要想一劳永逸，还是得在 `/etc/docker/daemon.json` 或 `docker-compose.yml` 里把 `max-size` 和 `max-file` 加上。注意改完全局配置后，只有重建的容器才会按新规则轮转日志。