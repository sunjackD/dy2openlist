# Linux 启动说明书

下面按“最稳、最省事”的方式启动：**Docker Compose**。

## 1. 安装 Docker / Compose

确保 Linux 机器上已经有：

- Docker
- Docker Compose Plugin

验证：

```bash
docker --version
docker compose version
```

## 2. 进入项目目录

```bash
cd /home/1Panel/1panel/apps/douyin-openlist-uploader
```

## 3. 生成配置文件

```bash
cp .env.example .env
mkdir -p data downloads
```

## 4. 编辑 `.env`

至少改这几项：

```dotenv
WEB_USERNAME=你的网站用户名
WEB_PASSWORD=你的网站密码

OPENLIST_URL=https://你的openlist域名
OPENLIST_TOKEN=你的token
# 如果不用 token，就填下面这两个
# OPENLIST_USERNAME=你的用户名
# OPENLIST_PASSWORD=你的密码

OPENLIST_TARGET_DIR=/抖音
```

注意：

- `OPENLIST_URL` 填 **根地址**，不要手动加 `/api`
- 如果你已经有 token，优先填 `OPENLIST_TOKEN`

## 5. 确认解析接口

当前版本默认使用：

```dotenv
DOUYIN_API_URL=https://api.tangdouz.com/dy.php
DOUYIN_API_TIMEOUT_SECONDS=30
```

一般不需要额外改动；如果你后续更换提供方，再修改这两个值。

## 6. 启动服务

最直接：

```bash
docker compose up -d --build
```

或者用封装脚本：

```bash
bash scripts/start_linux.sh
```

## 7. 打开页面

默认端口是 `18086`：

```text
http://你的服务器IP:18086
```

如果你把：

```dotenv
WEB_AUTH_ENABLED=true
```

才会弹 Basic Auth，并使用 `.env` 里的：

- `WEB_USERNAME`
- `WEB_PASSWORD`

## 8. 看日志

```bash
docker compose logs -f web
```

或：

```bash
bash scripts/logs_linux.sh
```

## 9. 停止服务

```bash
docker compose down
```

或：

```bash
bash scripts/stop_linux.sh
```

## 10. 你最常用的几个命令

### 重建并启动

```bash
cd /home/1Panel/1panel/apps/douyin-openlist-uploader
docker compose up -d --build
```

### 查看实时日志

```bash
cd /home/1Panel/1panel/apps/douyin-openlist-uploader
docker compose logs -f web
```

### 停服务

```bash
cd /home/1Panel/1panel/apps/douyin-openlist-uploader
docker compose down
```

## 11. 启动后怎么验证

先看健康接口：

```bash
curl http://127.0.0.1:18086/health
```

返回类似：

```json
{"ok":true,"worker_alive":true,...}
```

然后在网页里贴一个抖音链接测试。

## 12. 出错时先看哪里

优先看这两处：

1. 网页里的任务详情页日志摘要
2. 容器日志 `docker compose logs -f web`

通常 90% 的问题就在：

- 第三方解析接口异常或超时
- OpenList token/账号错误
- OpenList 目录没权限
- 抖音链接本身失效


## 更省事的方式

如果你不想手动编辑 `.env`，直接运行：

```bash
cd /home/1Panel/1panel/apps/douyin-openlist-uploader
bash scripts/init_env.sh
python3 scripts/check_env.py
```

然后再执行：

```bash
docker compose up -d --build
```
