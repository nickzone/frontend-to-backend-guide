# 第十章：认证与授权 —— JWT、OAuth、Session

## 认证 vs 授权

- **认证（Authentication）**：你是谁？
- **授权（Authorization）**：你能做什么？

## 三种主流方案

### 1. Session + Cookie

```
浏览器                          服务器
   │                              │
   │  POST /login                 │
   │  {email, password}           │
   │ ─────────────────────────→   │
   │                              │ 验证密码
   │                              │ 创建 Session
   │                              │ 存入 Redis
   │  Set-Cookie: sid=abc123      │
   │ ←─────────────────────────   │
   │                              │
   │  GET /api/me                 │
   │  Cookie: sid=abc123          │
   │ ─────────────────────────→   │
   │                              │ 查 Redis
   │                              │ 获取用户信息
   │  { user: ... }               │
   │ ←─────────────────────────   │
```

**优点**：简单、安全（HttpOnly Cookie）
**缺点**：有状态、跨域麻烦、不适合移动端

### 2. JWT（JSON Web Token）

```
浏览器                          服务器
   │                              │
   │  POST /login                 │
   │  {email, password}           │
   │ ─────────────────────────→   │
   │                              │ 验证密码
   │                              │ 生成 JWT
   │  { token: "eyJhbG..." }      │
   │ ←─────────────────────────   │
   │                              │
   │  GET /api/me                 │
   │  Authorization: Bearer xxx   │
   │ ─────────────────────────→   │
   │                              │ 验证 JWT 签名
   │                              │ 解析用户信息
   │  { user: ... }               │
   │ ←─────────────────────────   │
```

**优点**：无状态、跨域友好、适合微服务
**缺点**：无法主动失效、Token 体积大

### JWT 实现

```typescript
import jwt from 'jsonwebtoken'

const JWT_SECRET = process.env.JWT_SECRET!
const JWT_EXPIRES_IN = '7d'

// 生成 Token
export function generateToken(userId: number): string {
  return jwt.sign({ userId }, JWT_SECRET, { expiresIn: JWT_EXPIRES_IN })
}

// 验证 Token
export function verifyToken(token: string): { userId: number } {
  return jwt.verify(token, JWT_SECRET) as { userId: number }
}

// 认证中间件
export async function authMiddleware(req: Request, res: Response, next: NextFunction) {
  const authHeader = req.headers.authorization
  
  if (!authHeader?.startsWith('Bearer ')) {
    return res.status(401).json({ error: '未登录' })
  }
  
  const token = authHeader.split(' ')[1]
  
  try {
    const payload = verifyToken(token)
    req.userId = payload.userId
    next()
  } catch (error) {
    return res.status(401).json({ error: 'Token 无效或已过期' })
  }
}
```

### 3. OAuth 2.0

用于第三方登录（微信、GitHub、Google）。

```
用户  →  你的应用  →  GitHub
          ↓
    1. 跳转到 GitHub 授权页
          ↓
    2. 用户同意授权
          ↓
    3. GitHub 回调到你的应用，带上 code
          ↓
    4. 你的后端用 code 换 access_token
          ↓
    5. 用 access_token 获取用户信息
```

## 密码存储

**永远不要明文存储密码！**

```typescript
import bcrypt from 'bcrypt'

const SALT_ROUNDS = 12

// 加密
export async function hashPassword(password: string): Promise<string> {
  return bcrypt.hash(password, SALT_ROUNDS)
}

// 验证
export async function verifyPassword(password: string, hash: string): Promise<boolean> {
  return bcrypt.compare(password, hash)
}
```

## 完整登录流程

```typescript
// 注册
app.post('/api/register', async (req, res) => {
  const { email, password, name } = req.body
  
  const passwordHash = await hashPassword(password)
  
  const user = await prisma.user.create({
    data: { email, passwordHash, name },
  })
  
  const token = generateToken(user.id)
  
  res.status(201).json({ user: { id: user.id, email, name }, token })
})

// 登录
app.post('/api/login', async (req, res) => {
  const { email, password } = req.body
  
  const user = await prisma.user.findUnique({ where: { email } })
  
  if (!user || !(await verifyPassword(password, user.passwordHash))) {
    return res.status(401).json({ error: '邮箱或密码错误' })
  }
  
  const token = generateToken(user.id)
  
  res.json({ user: { id: user.id, email: user.email, name: user.name }, token })
})

// 获取当前用户
app.get('/api/me', authMiddleware, async (req, res) => {
  const user = await prisma.user.findUnique({
    where: { id: req.userId },
    select: { id: true, email: true, name: true },
  })
  res.json(user)
})
```

## 权限控制

### 基于角色的访问控制（RBAC）

```typescript
// 角色检查中间件
export function requireRole(...roles: string[]) {
  return async (req: Request, res: Response, next: NextFunction) => {
    const user = await prisma.user.findUnique({
      where: { id: req.userId },
      include: { roles: true },
    })
    
    const userRoles = user?.roles.map(r => r.name) || []
    const hasRole = roles.some(role => userRoles.includes(role))
    
    if (!hasRole) {
      return res.status(403).json({ error: '权限不足' })
    }
    
    next()
  }
}

// 使用
app.delete('/api/users/:id', authMiddleware, requireRole('admin'), deleteUser)
```

## Refresh Token 机制

解决 JWT 无法主动失效的问题：

```
Access Token:  短期（15分钟）
Refresh Token: 长期（7天），存数据库，可主动失效
```

```typescript
// 登录时返回两个 Token
res.json({
  accessToken: generateAccessToken(user.id),   // 15分钟
  refreshToken: await generateRefreshToken(user.id),  // 7天，存DB
})

// 刷新接口
app.post('/api/refresh', async (req, res) => {
  const { refreshToken } = req.body
  
  // 验证 Refresh Token
  const token = await prisma.refreshToken.findUnique({
    where: { token: refreshToken },
  })
  
  if (!token || token.expiresAt < new Date()) {
    return res.status(401).json({ error: 'Refresh Token 无效' })
  }
  
  // 生成新的 Access Token
  const accessToken = generateAccessToken(token.userId)
  
  res.json({ accessToken })
})
```

## 本章小结

- Session 适合传统 Web、Cookie 友好
- JWT 适合前后端分离、微服务、移动端
- 密码必须 bcrypt 加密
- 敏感操作要用 Refresh Token 机制
- RBAC 实现权限控制

---

下一章：[中间件与请求生命周期](./11-middleware.md)
