# 第二章：HTTP 深入 —— 你以为你懂的 HTTP

## 前端视角的 HTTP

你可能觉得 HTTP 就是：
```javascript
fetch('/api/users', {
  method: 'POST',
  body: JSON.stringify({ name: '张三' })
})
```

但作为后端，你需要理解完整的 HTTP 请求生命周期。

## HTTP 请求的完整旅程

```
浏览器                                                服务器
  │                                                    │
  │  1. DNS 解析 (api.example.com → 1.2.3.4)           │
  │  ─────────────────────────────────────────────→    │
  │                                                    │
  │  2. TCP 三次握手                                    │
  │  ←─────────────────────────────────────────────→   │
  │                                                    │
  │  3. TLS 握手 (HTTPS)                               │
  │  ←─────────────────────────────────────────────→   │
  │                                                    │
  │  4. 发送 HTTP 请求                                  │
  │  ─────────────────────────────────────────────→    │
  │                                                    │
  │  5. 服务器处理                                      │
  │                        ┌─────────────────────┐     │
  │                        │ 路由 → 中间件 → 业务 │     │
  │                        └─────────────────────┘     │
  │                                                    │
  │  6. 返回 HTTP 响应                                  │
  │  ←─────────────────────────────────────────────    │
  │                                                    │
```

## 请求报文详解

```http
POST /api/users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
User-Agent: Mozilla/5.0 ...
Accept: application/json
Content-Length: 27
Cookie: session_id=abc123

{"name":"张三","age":25}
```

### 请求行
```
POST /api/users HTTP/1.1
方法  路径        协议版本
```

### 常用请求头

| Header | 作用 | 后端如何使用 |
|--------|------|-------------|
| `Content-Type` | 请求体格式 | 决定如何解析 body |
| `Authorization` | 认证信息 | 验证用户身份 |
| `Cookie` | 会话信息 | 获取登录态 |
| `User-Agent` | 客户端信息 | 统计、反爬虫 |
| `Accept` | 期望的响应格式 | 内容协商 |
| `Accept-Language` | 语言偏好 | 国际化 |
| `X-Forwarded-For` | 真实 IP | 经过代理时获取原始 IP |
| `X-Request-ID` | 请求追踪 ID | 日志追踪 |

## 响应报文详解

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Cache-Control: no-cache
Set-Cookie: session_id=xyz789; HttpOnly; Secure
X-Request-Id: req_abc123
Date: Wed, 18 Mar 2026 14:30:00 GMT
Content-Length: 45

{"id":1,"name":"张三","createdAt":"2026-03-18"}
```

### 状态码分类

| 范围 | 类别 | 常用状态码 |
|------|------|-----------|
| 1xx | 信息 | 101 Switching Protocols (WebSocket) |
| 2xx | 成功 | 200 OK, 201 Created, 204 No Content |
| 3xx | 重定向 | 301 永久, 302 临时, 304 Not Modified |
| 4xx | 客户端错误 | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found |
| 5xx | 服务器错误 | 500 Internal Error, 502 Bad Gateway, 503 Service Unavailable |

### 后端视角的状态码选择

```javascript
// 创建资源成功
res.status(201).json({ id: 1 })

// 删除成功，无返回内容
res.status(204).send()

// 参数错误
res.status(400).json({ error: '邮箱格式不正确' })

// 未登录
res.status(401).json({ error: '请先登录' })

// 已登录但没权限
res.status(403).json({ error: '无权访问' })

// 资源不存在
res.status(404).json({ error: '用户不存在' })

// 服务器内部错误（不要暴露细节给客户端）
res.status(500).json({ error: '服务器错误' })
```

## HTTP 方法的语义

| 方法 | 语义 | 幂等性 | 请求体 |
|------|------|--------|--------|
| GET | 获取资源 | ✅ 幂等 | ❌ 无 |
| POST | 创建资源 | ❌ 非幂等 | ✅ 有 |
| PUT | 全量更新 | ✅ 幂等 | ✅ 有 |
| PATCH | 部分更新 | ❌ 非幂等 | ✅ 有 |
| DELETE | 删除资源 | ✅ 幂等 | ❌ 无 |
| OPTIONS | 预检请求 | ✅ 幂等 | ❌ 无 |

### 什么是幂等？

**幂等**：同样的请求执行多次，效果一样。

```javascript
// GET 是幂等的：请求 100 次，结果一样
GET /api/users/1

// POST 不是幂等的：请求 100 次，创建 100 条数据
POST /api/users { name: '张三' }

// DELETE 是幂等的：删一次和删 100 次，结果都是「不存在」
DELETE /api/users/1
```

## Content-Type 详解

### 请求的 Content-Type

```javascript
// JSON（最常用）
Content-Type: application/json
body: {"name":"张三"}

// 表单（传统 HTML 表单）
Content-Type: application/x-www-form-urlencoded
body: name=%E5%BC%A0%E4%B8%89

// 文件上传
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary
body: 二进制数据
```

### 后端解析

```javascript
// Express 示例
app.use(express.json())  // 解析 JSON
app.use(express.urlencoded({ extended: true }))  // 解析表单
```

## CORS —— 前端的老朋友，后端来处理

跨域错误是前端的噩梦，但解决方案在后端。

### 简单请求 vs 预检请求

**简单请求**（无预检）：
- GET、POST、HEAD
- 只有基本 Header
- Content-Type 仅限 `text/plain`、`application/x-www-form-urlencoded`、`multipart/form-data`

**预检请求**（需要 OPTIONS）：
- PUT、DELETE、PATCH
- 自定义 Header（如 `Authorization`）
- Content-Type 为 `application/json`

### 后端设置 CORS

```javascript
// Node.js
app.use((req, res, next) => {
  res.header('Access-Control-Allow-Origin', 'https://your-frontend.com')
  res.header('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE')
  res.header('Access-Control-Allow-Headers', 'Content-Type, Authorization')
  res.header('Access-Control-Allow-Credentials', 'true')
  
  if (req.method === 'OPTIONS') {
    return res.status(204).send()
  }
  next()
})
```

## Cookie vs Token

### Cookie

```http
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Strict
```

- `HttpOnly`：JS 无法读取，防 XSS
- `Secure`：仅 HTTPS 传输
- `SameSite`：防 CSRF

### Token（JWT）

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

| 对比 | Cookie | Token |
|------|--------|-------|
| 存储 | 浏览器自动管理 | 前端手动存储 |
| 发送 | 自动携带 | 手动加 Header |
| 跨域 | 受限 | 灵活 |
| CSRF | 需防护 | 天然防护 |

## Keep-Alive 与连接复用

HTTP/1.1 默认启用 Keep-Alive，一个 TCP 连接可以发多个请求。

```http
Connection: keep-alive
Keep-Alive: timeout=5, max=100
```

## 本章小结

- HTTP 不只是 `fetch`，还有请求头、状态码、方法语义
- 状态码选择要精确，不要全用 200
- CORS 是后端的责任
- 理解 Cookie 和 Token 的区别

## 练习

1. 用 `curl` 命令发送一个 POST 请求，观察完整的请求和响应
2. 在浏览器 DevTools 中找一个预检请求（OPTIONS），分析它的 Header

---

下一章：[选择你的武器：后端语言与框架](./03-language-and-framework.md)
