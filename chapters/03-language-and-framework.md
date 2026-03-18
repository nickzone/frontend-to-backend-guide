# 第三章：选择你的武器 —— 后端语言与框架

## 主流后端语言对比

| 语言 | 类型系统 | 学习曲线 | 性能 | 适用场景 |
|------|----------|----------|------|----------|
| **Node.js** | 动态/TS | ⭐ 最低 | 中 | Web API、实时应用 |
| **Go** | 静态 | ⭐⭐ 中 | 高 | 微服务、高并发 |
| **Python** | 动态 | ⭐ 低 | 低 | AI/ML、脚本、API |
| **Java** | 静态 | ⭐⭐⭐ 高 | 高 | 企业级、大型系统 |
| **Rust** | 静态 | ⭐⭐⭐⭐ 极高 | 极高 | 系统级、性能敏感 |

## 为什么本书选择 Node.js + TypeScript

### 1. 零语言学习成本
你已经会 JavaScript/TypeScript 了。

### 2. 前后端同构
```typescript
// 同一个类型，前后端共享
interface User {
  id: number
  name: string
  email: string
}

// 后端
const user: User = await db.query('SELECT * FROM users WHERE id = ?', [1])

// 前端
const user: User = await fetch('/api/users/1').then(r => r.json())
```

### 3. 生态丰富
npm 是最大的包管理器，几乎什么轮子都有。

### 4. 适合 Web 开发
Node.js 本身就是为 Web 设计的。

## Node.js 后端框架对比

### Express —— 经典老牌

```javascript
const express = require('express')
const app = express()

app.get('/api/users', (req, res) => {
  res.json([{ id: 1, name: '张三' }])
})

app.listen(3000)
```

**优点**：简单、灵活、生态最大
**缺点**：太自由，需要自己组织架构

### Koa —— 更现代的 Express

```javascript
const Koa = require('koa')
const app = new Koa()

app.use(async ctx => {
  ctx.body = [{ id: 1, name: '张三' }]
})

app.listen(3000)
```

**优点**：更优雅的中间件模型（洋葱模型）
**缺点**：需要更多配置

### Fastify —— 性能优先

```javascript
const fastify = require('fastify')()

fastify.get('/api/users', async () => {
  return [{ id: 1, name: '张三' }]
})

fastify.listen({ port: 3000 })
```

**优点**：性能最好，内置 JSON Schema 验证
**缺点**：生态比 Express 小

### NestJS —— 企业级框架

```typescript
@Controller('users')
export class UsersController {
  @Get()
  findAll(): User[] {
    return [{ id: 1, name: '张三' }]
  }
}
```

**优点**：类似 Angular 的架构，依赖注入，强类型
**缺点**：学习曲线陡峭，代码量大

### Hono —— 新星

```typescript
const app = new Hono()

app.get('/api/users', c => {
  return c.json([{ id: 1, name: '张三' }])
})

export default app
```

**优点**：超轻量，支持 Cloudflare Workers / Deno / Bun
**缺点**：生态还在发展

## 本书使用：Express + TypeScript

原因：
1. 最简单，概念最少
2. 生态最大，遇到问题容易搜到答案
3. 学会了可以轻松迁移到其他框架

## 快速开始

### 1. 初始化项目

```bash
mkdir my-backend && cd my-backend
npm init -y
npm install express
npm install -D typescript @types/express @types/node ts-node nodemon
```

### 2. 配置 TypeScript

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true
  }
}
```

### 3. 编写入口文件

```typescript
// src/index.ts
import express, { Request, Response } from 'express'

const app = express()
const PORT = 3000

// 解析 JSON 请求体
app.use(express.json())

// 第一个路由
app.get('/api/hello', (req: Request, res: Response) => {
  res.json({ message: 'Hello, Backend!' })
})

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`)
})
```

### 4. 配置开发脚本

```json
// package.json
{
  "scripts": {
    "dev": "nodemon --exec ts-node src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js"
  }
}
```

### 5. 运行

```bash
npm run dev
# 访问 http://localhost:3000/api/hello
```

## 其他语言一瞥

### Go + Gin

```go
package main

import "github.com/gin-gonic/gin"

func main() {
    r := gin.Default()
    
    r.GET("/api/users", func(c *gin.Context) {
        c.JSON(200, []map[string]any{
            {"id": 1, "name": "张三"},
        })
    })
    
    r.Run(":3000")
}
```

### Python + FastAPI

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/api/users")
def get_users():
    return [{"id": 1, "name": "张三"}]
```

### Java + Spring Boot

```java
@RestController
@RequestMapping("/api")
public class UserController {
    
    @GetMapping("/users")
    public List<User> getUsers() {
        return List.of(new User(1, "张三"));
    }
}
```

## 如何选择？

| 场景 | 推荐 |
|------|------|
| 快速原型、前端工程师转型 | Node.js |
| 高并发、微服务 | Go |
| AI/ML 相关 | Python |
| 大型企业项目、金融 | Java |
| 需要极致性能 | Rust |

## 本章小结

- 没有最好的语言，只有最适合的语言
- 前端转后端首选 Node.js，学习成本最低
- Express 是最简单的入门框架
- 学会一个框架的思想，其他框架触类旁通

## 练习

1. 用上面的模板创建一个 Express + TypeScript 项目
2. 添加一个 `POST /api/users` 路由，接收 JSON 并返回
3. 尝试用 Go 或 Python 写一个同样的 Hello World API

---

下一章：[SQL 基础：数据的持久化](./04-sql-basics.md)
