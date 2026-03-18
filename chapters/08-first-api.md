# 第八章：第一个 API —— 从 Hello World 开始

## 项目结构

```
my-backend/
├── src/
│   ├── routes/           # 路由
│   │   ├── index.ts
│   │   └── users.ts
│   ├── controllers/      # 控制器（业务逻辑）
│   │   └── userController.ts
│   ├── services/         # 服务层（复杂业务）
│   │   └── userService.ts
│   ├── middlewares/      # 中间件
│   │   └── auth.ts
│   ├── utils/            # 工具函数
│   ├── types/            # 类型定义
│   ├── config/           # 配置
│   └── index.ts          # 入口
├── prisma/
│   └── schema.prisma
├── package.json
└── tsconfig.json
```

## 完整项目搭建

### 1. 初始化

```bash
mkdir my-backend && cd my-backend
npm init -y
npm install express cors helmet morgan dotenv
npm install -D typescript @types/express @types/node @types/cors @types/morgan ts-node nodemon
npx tsc --init
```

### 2. 配置 tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### 3. 配置环境变量

```bash
# .env
NODE_ENV=development
PORT=3000
DATABASE_URL="mysql://root:123456@localhost:3306/myapp"
```

### 4. 入口文件

```typescript
// src/index.ts
import express from 'express'
import cors from 'cors'
import helmet from 'helmet'
import morgan from 'morgan'
import dotenv from 'dotenv'

dotenv.config()

const app = express()
const PORT = process.env.PORT || 3000

// 中间件
app.use(helmet())           // 安全头
app.use(cors())             // 跨域
app.use(morgan('dev'))      // 日志
app.use(express.json())     // 解析 JSON
app.use(express.urlencoded({ extended: true }))  // 解析表单

// 健康检查
app.get('/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date().toISOString() })
})

// 路由
app.get('/api/hello', (req, res) => {
  res.json({ message: 'Hello, World!' })
})

// 404 处理
app.use((req, res) => {
  res.status(404).json({ error: 'Not Found' })
})

// 错误处理
app.use((err: Error, req: express.Request, res: express.Response, next: express.NextFunction) => {
  console.error(err.stack)
  res.status(500).json({ error: 'Internal Server Error' })
})

app.listen(PORT, () => {
  console.log(`🚀 Server running at http://localhost:${PORT}`)
})
```

### 5. 开发脚本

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

## 实现用户 CRUD

### 路由层

```typescript
// src/routes/users.ts
import { Router } from 'express'
import * as userController from '../controllers/userController'

const router = Router()

router.get('/', userController.getUsers)
router.get('/:id', userController.getUserById)
router.post('/', userController.createUser)
router.put('/:id', userController.updateUser)
router.delete('/:id', userController.deleteUser)

export default router
```

### 控制器层

```typescript
// src/controllers/userController.ts
import { Request, Response, NextFunction } from 'express'
import * as userService from '../services/userService'

export async function getUsers(req: Request, res: Response, next: NextFunction) {
  try {
    const { page = '1', limit = '10' } = req.query
    const users = await userService.getUsers(
      parseInt(page as string),
      parseInt(limit as string)
    )
    res.json(users)
  } catch (error) {
    next(error)
  }
}

export async function getUserById(req: Request, res: Response, next: NextFunction) {
  try {
    const { id } = req.params
    const user = await userService.getUserById(parseInt(id))
    
    if (!user) {
      return res.status(404).json({ error: '用户不存在' })
    }
    
    res.json(user)
  } catch (error) {
    next(error)
  }
}

export async function createUser(req: Request, res: Response, next: NextFunction) {
  try {
    const { email, name } = req.body
    
    // 简单验证
    if (!email) {
      return res.status(400).json({ error: '邮箱不能为空' })
    }
    
    const user = await userService.createUser({ email, name })
    res.status(201).json(user)
  } catch (error: any) {
    if (error.code === 'P2002') {  // Prisma 唯一约束错误
      return res.status(409).json({ error: '邮箱已存在' })
    }
    next(error)
  }
}

export async function updateUser(req: Request, res: Response, next: NextFunction) {
  try {
    const { id } = req.params
    const { name } = req.body
    
    const user = await userService.updateUser(parseInt(id), { name })
    res.json(user)
  } catch (error: any) {
    if (error.code === 'P2025') {
      return res.status(404).json({ error: '用户不存在' })
    }
    next(error)
  }
}

export async function deleteUser(req: Request, res: Response, next: NextFunction) {
  try {
    const { id } = req.params
    await userService.deleteUser(parseInt(id))
    res.status(204).send()
  } catch (error: any) {
    if (error.code === 'P2025') {
      return res.status(404).json({ error: '用户不存在' })
    }
    next(error)
  }
}
```

### 服务层

```typescript
// src/services/userService.ts
import { prisma } from '../lib/prisma'

interface CreateUserData {
  email: string
  name?: string
}

interface UpdateUserData {
  name?: string
}

export async function getUsers(page: number, limit: number) {
  const skip = (page - 1) * limit
  
  const [users, total] = await Promise.all([
    prisma.user.findMany({
      skip,
      take: limit,
      orderBy: { createdAt: 'desc' },
    }),
    prisma.user.count(),
  ])
  
  return {
    data: users,
    pagination: {
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit),
    },
  }
}

export async function getUserById(id: number) {
  return prisma.user.findUnique({
    where: { id },
  })
}

export async function createUser(data: CreateUserData) {
  return prisma.user.create({
    data,
  })
}

export async function updateUser(id: number, data: UpdateUserData) {
  return prisma.user.update({
    where: { id },
    data,
  })
}

export async function deleteUser(id: number) {
  return prisma.user.delete({
    where: { id },
  })
}
```

### 注册路由

```typescript
// src/index.ts
import userRoutes from './routes/users'

// ... 其他代码

app.use('/api/users', userRoutes)
```

## 测试 API

```bash
# 创建用户
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","name":"测试用户"}'

# 获取用户列表
curl http://localhost:3000/api/users

# 获取单个用户
curl http://localhost:3000/api/users/1

# 更新用户
curl -X PUT http://localhost:3000/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"新名字"}'

# 删除用户
curl -X DELETE http://localhost:3000/api/users/1
```

## 统一响应格式

```typescript
// src/utils/response.ts
export interface ApiResponse<T = any> {
  success: boolean
  data?: T
  error?: string
  message?: string
}

export function success<T>(data: T, message?: string): ApiResponse<T> {
  return {
    success: true,
    data,
    message,
  }
}

export function error(message: string): ApiResponse {
  return {
    success: false,
    error: message,
  }
}

// 使用
res.json(success(user, '创建成功'))
res.status(400).json(error('参数错误'))
```

## 本章小结

- 按层级组织代码：Routes → Controllers → Services
- 路由只负责解析请求、调用控制器
- 控制器处理请求响应，调用服务
- 服务层包含核心业务逻辑
- 统一错误处理和响应格式

## 练习

1. 添加 `POST /api/users/:id/posts` 创建用户的文章
2. 添加 `GET /api/users/:id/posts` 获取用户的所有文章
3. 添加分页参数支持 `?page=1&limit=10`

---

下一章：[RESTful API 设计](./09-restful-api.md)
