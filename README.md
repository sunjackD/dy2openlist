# dy2openlist

一个偏私用、偏内部工具风格的小站：把抖音链接贴进页面，后端自动下载并上传到 **OpenList / AList** 指定目录。

现在这个项目已经按“**OpenList 优先、尽量少配**”的思路整理过：

- 默认**不启用**网页 Basic Auth
- 优先只需要配置 **OpenList** 相关信息
- 部署后可通过首页状态卡、首启向导、诊断页快速判断是否可直接使用

---

## 最短使用路径（推荐）

如果你想尽量少折腾，直接运行：

```bash
bash scripts/quick_start.sh
```

它会：

1. 自动进入极简初始化
2. 重点只询问 OpenList 相关配置
3. 让你决定是否启用网页密码（默认不启用）
4. 自动执行 `docker compose up -d --build`

启动后：

1. 打开首页
2. 看顶部“**系统可用状态**”
3. 如果显示已就绪，直接粘贴抖音链接
4. 系统自动上传到 OpenList

---

## 你最少需要配置什么

核心只需要：

- `OPENLIST_URL`
- `OPENLIST_TOKEN`
  - 或 `OPENLIST_USERNAME` + `OPENLIST_PASSWORD`
- `OPENLIST_TARGET_DIR`

### 内置解析服务

- 默认使用第三方抖音解析接口
- 默认地址：`https://api.tangdouz.com/dy.php`
- 默认超时：`30` 秒

### 默认不需要配置

- `WEB_USERNAME`
- `WEB_PASSWORD`

只有你把：

```env
WEB_AUTH_ENABLED=true
```

时，它们才真正生效。

---

## 环境变量说明（精简版）

### 必填 / 核心

```env
OPENLIST_URL=https://pan.example.com
OPENLIST_TOKEN=
OPENLIST_USERNAME=
OPENLIST_PASSWORD=
OPENLIST_TARGET_DIR=/抖音
```

> `OPENLIST_TOKEN` 优先；如果已填写，则用户名密码会被忽略。

### 常用可选

```env
DOUYIN_API_URL=https://api.tangdouz.com/dy.php
DOUYIN_API_TIMEOUT_SECONDS=30
OPENLIST_VERIFY_SSL=true
HOST_PORT=18086
```

### 网页访问密码（可选）

```env
WEB_AUTH_ENABLED=false
WEB_USERNAME=admin
WEB_PASSWORD=change-me-now
```

默认关闭。

---

## 手动部署方式

如果你不想用 `quick_start.sh`，也可以手动：

```bash
cp .env.example .env
mkdir -p data downloads
# 编辑 .env
docker compose up -d --build
```

默认访问：

```text
http://服务器IP:18086
```

---

## 页面入口说明

### 首页
适合日常直接使用：

- 看系统是否就绪
- 粘贴抖音链接
- 看最近任务 / 最近成功 / 最近失败

### 首启向导 `/welcome`
适合首次部署后检查：

- OpenList 是否正常
- Worker 是否运行
- 解析接口配置是否正确
- 下一步该做什么

### 诊断页 `/diagnostics`
适合排障：

- OpenList 连通性测试
- Webhook 测试
- 关键配置总览
- 风险提示

### 状态页 `/status`
适合看运行态和失败分析：

- 当前队列情况
- 今日成功 / 失败
- 最近失败任务
- 失败阶段分布
- 常见错误摘要

---

## 已有能力概览

### 任务能力

- 单条 / 批量提交抖音链接
- 自动解析元信息
- 自动下载、处理、上传
- 自动去重

### 管理能力

- 搜索任务
- 单条删除
- 批量删除
- 一键重试失败任务
- 清理历史任务

### 队列控制

- 暂停 / 恢复 worker
- 取消单个排队任务
- 批量取消排队任务

### 可视化与排障

- 首页可用状态卡
- 首启向导
- 状态页
- 诊断页
- 失败原因统计
- 关键配置总览与风险提示

### 集成能力

- Webhook 成功 / 失败回调
- 手动发送测试 Webhook

---

## 常见问题

### 1. 我是不是只配 OpenList 就能用？

**基本可以。**

更准确地说：

- 只配 OpenList，系统就能启动并进入可用流程

所以最佳实践是：

- **最少配置**：OpenList
- **解析配置**：默认使用 `TangDouz API`

### 2. 为什么首页提示还没完全就绪？

通常是这几类：

- OpenList 连通失败
- Worker 没运行
- 第三方解析接口返回异常或超时

建议先看：

- 首页顶部状态卡
- `/welcome`
- `/diagnostics`

### 3. OpenList 认证失败怎么办？

检查：

- `OPENLIST_URL` 是否写成根地址，而不是带 `/api`
- token 是否有效
- 如果用用户名密码，账号是否确实能登录
- 目标目录是否有权限

### 4. 抖音下载失败怎么办？

常见原因：

- 第三方解析接口暂时不可用
- 分享链接失效

优先处理：

1. 用网页确认视频仍然存在
2. 在诊断页确认解析接口配置和超时设置
3. 稍后重试，或更换解析接口

---

## 原生 Linux 启动（可选）

如果你不走 Docker，也可以直接运行：

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdir -p data downloads
cp .env.example .env
uvicorn app.main:app --host 0.0.0.0 --port 8080
```

> 需要系统已安装 `ffmpeg`。

---

## 说明

- “无水印”依赖平台给出的源流；如果视频本身把水印烙进画面，本项目不会做去水印算法。
- 当前实现仍然是 **单 worker、偏私用、偏内部工具** 的取向，重点是简单、稳定、易维护。
