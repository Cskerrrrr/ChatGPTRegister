# ChatRegister

## 使用 CDK 激活方法

1. 打开 Chrome 扩展侧边栏，进入 ChatRegister 主界面。
2. 在 `插件CDK` 输入框粘贴客户收到的 CDK。
3. 点击 `激活`，等待提示 `插件激活成功，CDK 已使用。`
4. 激活成功后，状态会显示为已激活，自动运行不再受未激活免费额度限制。
5. 后续仍然可以填写自己的 `SUB2API 地址`，用于账号导入、账号检测等功能；

注意事项：

- 每个 CDK 只能使用一次，请不要发给其他设备重复激活。
- 如果提示激活失败，请检查 CDK 是否输入完整，或联系管理员确认 CDK 是否已被使用。

`ChatRegister` 是一个 Chrome 侧边栏扩展，用来批量处理 ChatGPT / OpenAI 账号注册、授权、Plus 支付和平台接入流程。

它的定位不是“单个按钮脚本”，而是把注册、验证码、OAuth、Plus 支付、账号导入、自动重试和记录管理放进同一套可持续使用的工具里。

## Codex 任务计划：配置 Sub2API 可用账号数接口

### 目标

在远端服务器上为现有 Sub2API 增加一个只读接口，用于返回“当前可调度、没在限速/冷却中”的账号数量，供 ChatGPT_Register 调用。

### 环境信息

- 远端主机：`<远端主机 IP 或域名>`
- SSH 用户：`<SSH 用户名>`
- SSH 密码：`<SSH 密码>`
- Sub2API 公网域名：`<Sub2API 公网域名>`
- Sub2API 后台账号：`<Sub2API 管理员账号>`
- Sub2API 后台密码：`<Sub2API 管理员密码>`
- Sub2API Docker 容器名：`<Sub2API 容器名，例如 sub2api>`
- Sub2API Postgres 容器名：`<Postgres 容器名，例如 sub2api-postgres>`
- Nginx：运行在远端服务器上

### 接口要求

1. 新增本地服务 `sub2api-availability.service`，监听 `127.0.0.1:3101`。
2. Nginx 暴露路径：`https://<Sub2API 公网域名>/app/sub2api/available-accounts`。
3. 接口必须鉴权，不能裸露。
4. 外部请求必须带 HTTP Basic Auth。
5. Basic Auth 的账号密码使用现有 Sub2API 后台账号密码。
6. 服务收到 Basic Auth 后，调用本机 Sub2API 登录接口验证账号密码：`POST http://127.0.0.1:<Sub2API 本机端口>/api/v1/auth/login`。
7. 只有验证成功并且用户角色是 `admin` 时，才允许返回账号数量。
8. 未带认证或认证失败时返回 HTTP 401：`{"ok":false,"error":"unauthorized"}`。

### 计数 SQL 条件

统计 `accounts` 表中满足以下条件的账号：

```sql
deleted_at is null
and status = 'active'
and coalesce(schedulable, true)
and (temp_unschedulable_until is null or temp_unschedulable_until <= now())
and (overload_until is null or overload_until <= now())
and (rate_limit_reset_at is null or rate_limit_reset_at <= now())
and (expires_at is null or expires_at > now())
```

### 返回 JSON 示例

```json
{
  "ok": true,
  "available_count": 2,
  "active_count": 37,
  "active_schedulable_count": 37,
  "rate_limited_count": 35,
  "overload_count": 0,
  "temp_unschedulable_count": 0,
  "expired_count": 0,
  "total_not_deleted_count": 55,
  "cached": false,
  "cache_seconds": 5,
  "checked_at_unix": 1782729664
}
```

### 实现要求

1. 用 Python 标准库实现小服务，不引入额外依赖。
2. 服务文件建议放：`/usr/local/lib/sub2api-availability/server.py`。
3. systemd unit 建议放：`/etc/systemd/system/sub2api-availability.service`。
4. 服务需要开机自启：`systemctl enable --now sub2api-availability.service`。
5. 加 5 秒结果缓存，避免频繁查询数据库。
6. 认证成功缓存 60 秒，避免每次都登录 Sub2API。
7. Nginx 配置修改前先备份。
8. Nginx location 插入到 `/api/v1/` 规则前，避免被 Sub2API 主反代吞掉。
9. 配置完成后执行：`nginx -t` 和 `systemctl reload nginx`。

### Nginx 路由示例

```nginx
location = /app/sub2api/available-accounts {
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 30s;
    proxy_pass http://127.0.0.1:3101/api/sub2api/available-accounts;
}
```

### 验证步骤

1. 本地健康检查：`curl http://127.0.0.1:3101/health`
2. 不带认证访问：`curl -i https://<Sub2API 公网域名>/app/sub2api/available-accounts`，必须返回 401。
3. 带认证访问：`curl -u '<Sub2API 管理员账号>:<Sub2API 管理员密码>' https://<Sub2API 公网域名>/app/sub2api/available-accounts`，必须返回 `ok: true` 和 `available_count`。
4. 确认服务状态：`systemctl status sub2api-availability.service`

### ChatGPT_Register 调用要求

1. 从现有 SUB2API 地址字段解析 origin。例如 `https://<Sub2API 公网域名>/admin/accounts` 解析为 `https://<Sub2API 公网域名>`。
2. 请求 `${origin}/app/sub2api/available-accounts`。
3. 请求头必须带 `Authorization: Basic ${base64("<Sub2API 管理员账号>:<Sub2API 管理员密码>")}`。
4. 不要把账号密码显示在 UI 状态文案或日志里。
5. 如果接口返回 401，显示验证失败，不启动自动注册。
6. 如果接口请求失败，显示检测失败，不启动自动注册。
7. 如果接口返回 `ok: true`，读取 `available_count` 用于阈值判断。
