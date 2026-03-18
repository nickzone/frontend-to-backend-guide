# 第六章：ORM —— 用代码操作数据库

## 什么是 ORM？

**ORM（Object-Relational Mapping）** 把数据库表映射成代码中的对象。

```javascript
// 不用 ORM：写 SQL
const result = await db.query('SELECT * FROM users WHERE id = ?', [1])

// 用 ORM：写代码
const user = await User.findByPk(1)
```

## 为什么用 ORM？

| 优点 | 说明 |
|------|------|
| 类型安全 | TypeScript 自动补全 |
| 防 SQL 注入 | 参数自动转义 |
| 跨数据库 | 换数据库不用改代码 |
| 代码可读 | 比 SQL 更直观 |

| 缺点 | 说明 |
|------|------|
| 性能损耗 | 比原生 SQL 稍慢 |
| 复杂查询 | 有时还是要写原生 SQL |
| 学习成本 | 又一个要学的东西 |

## Node.js ORM 选择

| ORM | 特点 | 适合 |
|-----|------|------|
| **Prisma** | 现代、类型安全、Schema 驱动 | 新项目首选 |
| **TypeORM** | 功能全、装饰器风格 | 熟悉 Java/C# 的人 |
| **Sequelize** | 老牌、生态大 | 传统项目 |
| **Drizzle** | 轻量、接近 SQL | 喜欢 SQL 的人 |

**本书使用 Prisma**：最现代、类型支持最好。

## Prisma 快速开始

### 1. 安装

```bash
npm install prisma @prisma/client
npx prisma init
```

### 2. 定义 Schema

```prisma
// prisma/schema.prisma
datasource db {
  provider = "mysql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  posts     Post[]   // 一对多关系
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String?
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id])
  authorId  Int
  tags      Tag[]    // 多对多关系
  createdAt DateTime @default(now())
}

model Tag {
  id    Int    @id @default(autoincrement())
  name  String @unique
  posts Post[]
}
```

### 3. 生成客户端 & 迁移数据库

```bash
# 生成 Prisma Client
npx prisma generate

# 创建迁移并应用
npx prisma migrate dev --name init

# 查看数据库（GUI）
npx prisma studio
```

### 4. 使用 Prisma Client

```typescript
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

// 创建用户
const user = await prisma.user.create({
  data: {
    email: 'alice@example.com',
    name: 'Alice',
  },
})

// 查询用户
const users = await prisma.user.findMany()

// 条件查询
const user = await prisma.user.findUnique({
  where: { email: 'alice@example.com' },
})

// 更新
const updated = await prisma.user.update({
  where: { id: 1 },
  data: { name: 'Alice Updated' },
})

// 删除
await prisma.user.delete({
  where: { id: 1 },
})
```

## 常用查询模式

### 条件查询

```typescript
// 等于
where: { email: 'alice@example.com' }

// 不等于
where: { email: { not: 'alice@example.com' } }

// 包含
where: { name: { contains: 'ali' } }

// 开头/结尾
where: { name: { startsWith: 'A' } }
where: { name: { endsWith: 'e' } }

// 范围
where: { age: { gte: 18, lte: 65 } }

// 空值
where: { name: null }
where: { name: { not: null } }

// OR
where: {
  OR: [
    { email: { contains: 'gmail' } },
    { email: { contains: 'qq' } },
  ],
}

// AND
where: {
  AND: [
    { age: { gte: 18 } },
    { verified: true },
  ],
}
```

### 关联查询

```typescript
// 查询用户时包含文章
const userWithPosts = await prisma.user.findUnique({
  where: { id: 1 },
  include: {
    posts: true,  // 包含所有文章
  },
})

// 只选择特定字段
const userWithPosts = await prisma.user.findUnique({
  where: { id: 1 },
  select: {
    name: true,
    posts: {
      select: {
        title: true,
      },
    },
  },
})

// 嵌套过滤
const usersWithPublishedPosts = await prisma.user.findMany({
  where: {
    posts: {
      some: { published: true },
    },
  },
  include: {
    posts: {
      where: { published: true },
    },
  },
})
```

### 分页与排序

```typescript
const posts = await prisma.post.findMany({
  skip: 20,    // 跳过前 20 条
  take: 10,    // 取 10 条
  orderBy: {
    createdAt: 'desc',
  },
})

// 游标分页（性能更好）
const posts = await prisma.post.findMany({
  take: 10,
  cursor: {
    id: lastPostId,
  },
  skip: 1,  // 跳过游标本身
  orderBy: {
    id: 'asc',
  },
})
```

### 聚合

```typescript
// 计数
const count = await prisma.user.count({
  where: { verified: true },
})

// 分组统计
const grouped = await prisma.post.groupBy({
  by: ['authorId'],
  _count: { id: true },
  _sum: { viewCount: true },
})
```

### 创建关联数据

```typescript
// 创建用户同时创建文章
const user = await prisma.user.create({
  data: {
    email: 'bob@example.com',
    name: 'Bob',
    posts: {
      create: [
        { title: '第一篇文章' },
        { title: '第二篇文章' },
      ],
    },
  },
  include: { posts: true },
})

// 关联现有记录
const post = await prisma.post.create({
  data: {
    title: '新文章',
    author: {
      connect: { id: 1 },  // 关联已存在的用户
    },
    tags: {
      connect: [{ id: 1 }, { id: 2 }],  // 关联多个标签
    },
  },
})
```

## 事务

```typescript
// 交互式事务
const result = await prisma.$transaction(async (tx) => {
  // 扣减库存
  const product = await tx.product.update({
    where: { id: 1 },
    data: { stock: { decrement: 1 } },
  })
  
  if (product.stock < 0) {
    throw new Error('库存不足')
  }
  
  // 创建订单
  const order = await tx.order.create({
    data: { productId: 1, quantity: 1 },
  })
  
  return order
})

// 批量事务
const [user, posts] = await prisma.$transaction([
  prisma.user.create({ data: { email: 'test@test.com' } }),
  prisma.post.findMany(),
])
```

## 原生 SQL

有时 ORM 表达不了复杂查询：

```typescript
// 原生查询
const result = await prisma.$queryRaw`
  SELECT u.*, COUNT(p.id) as post_count
  FROM users u
  LEFT JOIN posts p ON u.id = p.author_id
  GROUP BY u.id
  HAVING post_count > 5
`

// 原生执行
await prisma.$executeRaw`
  UPDATE users SET last_login = NOW() WHERE id = ${userId}
`
```

## 最佳实践

### 1. 单例模式

```typescript
// lib/prisma.ts
import { PrismaClient } from '@prisma/client'

const globalForPrisma = global as unknown as { prisma: PrismaClient }

export const prisma = globalForPrisma.prisma || new PrismaClient()

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma
}
```

### 2. 软删除

```typescript
// 中间件实现软删除
prisma.$use(async (params, next) => {
  if (params.action === 'delete') {
    params.action = 'update'
    params.args['data'] = { deletedAt: new Date() }
  }
  return next(params)
})
```

### 3. 日志

```typescript
const prisma = new PrismaClient({
  log: ['query', 'info', 'warn', 'error'],
})
```

## 本章小结

- ORM 让数据库操作更简单、更安全
- Prisma 是 Node.js 最现代的 ORM
- Schema 驱动，类型自动生成
- 复杂查询还是要会写原生 SQL

## 练习

1. 用 Prisma 创建博客系统的 Schema
2. 实现 CRUD 操作
3. 写一个查询：获取发布文章数最多的前 10 个用户

---

下一章：[Redis：缓存与会话](./07-redis.md)
