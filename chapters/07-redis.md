# 第七章：Redis —— 缓存与会话

## 为什么需要 Redis？

数据库查询慢，Redis 超快：
- MySQL 读：**毫秒级**
- Redis 读：**微秒级**（快 100-1000 倍）

## Redis 是什么？

- **内存数据库**：数据存在内存里
- **键值存储**：像一个超级 Map
- **丰富数据结构**：字符串、列表、哈希、集合、有序集合

## 常见使用场景

| 场景 | 说明 |
|------|------|
| **缓存** | 热点数据缓存，减轻数据库压力 |
| **Session** | 存储用户登录状态 |
| **排行榜** | 有序集合实现 |
| **计数器** | 点赞数、阅读量 |
| **限流** | API 频率限制 |
| **消息队列** | 简单的任务队列 |
| **分布式锁** | 防止并发问题 |

## 快速开始

### Docker 启动 Redis

```bash
docker run -d --name redis -p 6379:6379 redis:7
```

### Node.js 连接

```bash
npm install ioredis
```

```typescript
import Redis from 'ioredis'

const redis = new Redis({
  host: 'localhost',
  port: 6379,
})

// 或使用 URL
const redis = new Redis('redis://localhost:6379')
```

## 基本数据类型

### 1. String（字符串）

最简单的键值对。

```typescript
// 设置
await redis.set('name', '张三')

// 获取
const name = await redis.get('name')  // '张三'

// 设置过期时间（秒）
await redis.set('token', 'abc123', 'EX', 3600)  // 1小时后过期

// 或用 setex
await redis.setex('token', 3600, 'abc123')

// 只在不存在时设置（用于分布式锁）
const ok = await redis.set('lock:order:123', '1', 'EX', 10, 'NX')

// 自增/自减
await redis.set('counter', '0')
await redis.incr('counter')   // 1
await redis.incrby('counter', 5)  // 6
await redis.decr('counter')   // 5
```

### 2. Hash（哈希）

存储对象，比 JSON 字符串更灵活。

```typescript
// 设置单个字段
await redis.hset('user:1', 'name', '张三')
await redis.hset('user:1', 'age', '25')

// 设置多个字段
await redis.hset('user:1', {
  name: '张三',
  age: '25',
  email: 'zhangsan@example.com',
})

// 获取单个字段
const name = await redis.hget('user:1', 'name')

// 获取多个字段
const [name, age] = await redis.hmget('user:1', 'name', 'age')

// 获取所有字段
const user = await redis.hgetall('user:1')
// { name: '张三', age: '25', email: 'zhangsan@example.com' }

// 字段自增
await redis.hincrby('user:1', 'age', 1)  // 26
```

### 3. List（列表）

有序列表，支持两端操作。

```typescript
// 左侧插入
await redis.lpush('messages', 'msg3', 'msg2', 'msg1')

// 右侧插入
await redis.rpush('messages', 'msg4', 'msg5')

// 获取范围（0 到 -1 表示全部）
const all = await redis.lrange('messages', 0, -1)
// ['msg1', 'msg2', 'msg3', 'msg4', 'msg5']

// 弹出
const first = await redis.lpop('messages')  // 'msg1'
const last = await redis.rpop('messages')   // 'msg5'

// 长度
const len = await redis.llen('messages')

// 阻塞弹出（用于消息队列）
const [key, value] = await redis.blpop('queue', 0)  // 0 表示永久等待
```

### 4. Set（集合）

无序、不重复。

```typescript
// 添加
await redis.sadd('tags', 'javascript', 'typescript', 'nodejs')

// 获取所有成员
const tags = await redis.smembers('tags')

// 是否存在
const exists = await redis.sismember('tags', 'javascript')  // 1 or 0

// 删除
await redis.srem('tags', 'javascript')

// 交集
await redis.sinter('user:1:tags', 'user:2:tags')

// 并集
await redis.sunion('user:1:tags', 'user:2:tags')
```

### 5. Sorted Set（有序集合）

带分数的集合，按分数排序。

```typescript
// 添加（分数, 成员）
await redis.zadd('leaderboard', 100, 'alice', 200, 'bob', 150, 'charlie')

// 获取排名（从高到低）
const top3 = await redis.zrevrange('leaderboard', 0, 2, 'WITHSCORES')
// ['bob', '200', 'charlie', '150', 'alice', '100']

// 获取某人排名
const rank = await redis.zrevrank('leaderboard', 'alice')  // 2（从0开始）

// 增加分数
await redis.zincrby('leaderboard', 50, 'alice')  // alice: 150

// 获取分数
const score = await redis.zscore('leaderboard', 'alice')
```

## 实战场景

### 1. 缓存模式

```typescript
async function getUserById(id: number) {
  const cacheKey = `user:${id}`
  
  // 1. 先查缓存
  const cached = await redis.get(cacheKey)
  if (cached) {
    return JSON.parse(cached)
  }
  
  // 2. 缓存未命中，查数据库
  const user = await prisma.user.findUnique({ where: { id } })
  
  if (user) {
    // 3. 写入缓存，设置过期时间
    await redis.set(cacheKey, JSON.stringify(user), 'EX', 3600)
  }
  
  return user
}

// 更新时删除缓存
async function updateUser(id: number, data: any) {
  await prisma.user.update({ where: { id }, data })
  await redis.del(`user:${id}`)
}
```

### 2. Session 存储

```typescript
import session from 'express-session'
import RedisStore from 'connect-redis'

app.use(session({
  store: new RedisStore({ client: redis }),
  secret: 'your-secret-key',
  resave: false,
  saveUninitialized: false,
  cookie: {
    maxAge: 24 * 60 * 60 * 1000,  // 1天
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
  },
}))
```

### 3. 接口限流

```typescript
async function rateLimit(ip: string, limit = 100, window = 60) {
  const key = `ratelimit:${ip}`
  const current = await redis.incr(key)
  
  if (current === 1) {
    await redis.expire(key, window)
  }
  
  if (current > limit) {
    throw new Error('请求太频繁，请稍后再试')
  }
}

// 中间件
app.use(async (req, res, next) => {
  try {
    await rateLimit(req.ip)
    next()
  } catch (err) {
    res.status(429).json({ error: err.message })
  }
})
```

### 4. 分布式锁

```typescript
async function acquireLock(key: string, ttl = 10) {
  const lockKey = `lock:${key}`
  const token = crypto.randomUUID()
  
  const acquired = await redis.set(lockKey, token, 'EX', ttl, 'NX')
  
  if (acquired) {
    return token
  }
  return null
}

async function releaseLock(key: string, token: string) {
  const lockKey = `lock:${key}`
  const script = `
    if redis.call("get", KEYS[1]) == ARGV[1] then
      return redis.call("del", KEYS[1])
    else
      return 0
    end
  `
  return redis.eval(script, 1, lockKey, token)
}

// 使用
async function processOrder(orderId: string) {
  const token = await acquireLock(`order:${orderId}`)
  if (!token) {
    throw new Error('订单正在处理中')
  }
  
  try {
    // 处理订单逻辑...
  } finally {
    await releaseLock(`order:${orderId}`, token)
  }
}
```

### 5. 排行榜

```typescript
// 更新分数
async function updateScore(userId: string, score: number) {
  await redis.zadd('game:leaderboard', score, userId)
}

// 获取排行榜
async function getLeaderboard(page = 1, pageSize = 10) {
  const start = (page - 1) * pageSize
  const end = start + pageSize - 1
  
  const data = await redis.zrevrange('game:leaderboard', start, end, 'WITHSCORES')
  
  const result = []
  for (let i = 0; i < data.length; i += 2) {
    result.push({
      userId: data[i],
      score: parseInt(data[i + 1]),
      rank: start + i / 2 + 1,
    })
  }
  return result
}
```

## 缓存常见问题

### 缓存穿透
请求不存在的数据，每次都打到数据库。

**解决**：缓存空值
```typescript
if (!user) {
  await redis.set(cacheKey, 'NULL', 'EX', 60)  // 缓存空值1分钟
}
```

### 缓存击穿
热点 key 过期瞬间，大量请求打到数据库。

**解决**：分布式锁 + 双重检查
```typescript
const cached = await redis.get(key)
if (cached) return JSON.parse(cached)

const lock = await acquireLock(key)
if (lock) {
  // 再检查一次
  const cached2 = await redis.get(key)
  if (cached2) return JSON.parse(cached2)
  
  const data = await fetchFromDB()
  await redis.set(key, JSON.stringify(data), 'EX', 3600)
  await releaseLock(key, lock)
  return data
}
```

### 缓存雪崩
大量 key 同时过期。

**解决**：过期时间加随机值
```typescript
const ttl = 3600 + Math.floor(Math.random() * 600)  // 3600-4200秒
```

## 本章小结

- Redis 是高性能内存数据库
- 5 种数据类型各有用途
- 缓存、Session、限流、排行榜是常见场景
- 注意缓存穿透、击穿、雪崩问题

## 练习

1. 用 Redis 实现一个简单的计数器 API（页面访问量）
2. 实现接口限流中间件（每分钟 100 次）
3. 实现一个游戏排行榜 API

---

下一章：[第一个 API：从 Hello World 开始](./08-first-api.md)
