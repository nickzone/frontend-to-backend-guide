# 第四章：SQL 基础 —— 数据的持久化

## 为什么需要数据库？

前端的数据存在内存里，刷新就没了。后端需要把数据**持久化**到数据库。

```javascript
// 前端：刷新就没了
let users = [{ id: 1, name: '张三' }]

// 后端：存到数据库，永久保存
INSERT INTO users (id, name) VALUES (1, '张三')
```

## 数据库分类

### 关系型数据库（SQL）
- **MySQL** —— 最流行，免费，社区大
- **PostgreSQL** —— 功能最强，支持 JSON
- **SQLite** —— 嵌入式，适合开发和小项目

### 非关系型数据库（NoSQL）
- **MongoDB** —— 文档型，灵活
- **Redis** —— 键值型，超快，用于缓存
- **Elasticsearch** —— 搜索引擎

**本书重点**：MySQL/PostgreSQL（关系型） + Redis（缓存）

## SQL 快速入门

### 创建表

```sql
CREATE TABLE users (
    id          INT PRIMARY KEY AUTO_INCREMENT,
    name        VARCHAR(100) NOT NULL,
    email       VARCHAR(255) UNIQUE NOT NULL,
    age         INT DEFAULT 0,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 插入数据（INSERT）

```sql
-- 插入单条
INSERT INTO users (name, email, age) VALUES ('张三', 'zhangsan@example.com', 25);

-- 插入多条
INSERT INTO users (name, email, age) VALUES 
    ('李四', 'lisi@example.com', 30),
    ('王五', 'wangwu@example.com', 28);
```

### 查询数据（SELECT）

```sql
-- 查询所有
SELECT * FROM users;

-- 查询特定字段
SELECT id, name, email FROM users;

-- 条件查询
SELECT * FROM users WHERE age > 25;

-- 排序
SELECT * FROM users ORDER BY created_at DESC;

-- 分页
SELECT * FROM users LIMIT 10 OFFSET 20;  -- 第3页，每页10条

-- 统计
SELECT COUNT(*) FROM users WHERE age > 25;
```

### 更新数据（UPDATE）

```sql
-- 更新单个字段
UPDATE users SET age = 26 WHERE id = 1;

-- 更新多个字段
UPDATE users SET name = '张三丰', age = 30 WHERE id = 1;

-- ⚠️ 危险：没有 WHERE 会更新所有行！
UPDATE users SET age = 0;  -- 千万别这么干
```

### 删除数据（DELETE）

```sql
-- 删除特定记录
DELETE FROM users WHERE id = 1;

-- ⚠️ 危险：没有 WHERE 会删除所有数据！
DELETE FROM users;  -- 删库跑路

-- 清空表（更快，但不可回滚）
TRUNCATE TABLE users;
```

## WHERE 条件详解

```sql
-- 等于
WHERE age = 25

-- 不等于
WHERE age != 25
WHERE age <> 25

-- 大于/小于
WHERE age > 25
WHERE age >= 25
WHERE age < 25
WHERE age <= 25

-- 范围
WHERE age BETWEEN 20 AND 30

-- 列表
WHERE age IN (20, 25, 30)

-- 模糊匹配
WHERE name LIKE '张%'      -- 以"张"开头
WHERE name LIKE '%三'      -- 以"三"结尾
WHERE name LIKE '%小%'     -- 包含"小"

-- 空值
WHERE email IS NULL
WHERE email IS NOT NULL

-- 逻辑组合
WHERE age > 25 AND name LIKE '张%'
WHERE age < 20 OR age > 30
WHERE NOT (age = 25)
```

## JOIN —— 表关联

假设有两个表：

```sql
-- 用户表
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);

-- 订单表
CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT,
    amount DECIMAL(10, 2),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### INNER JOIN（内连接）
只返回两个表都有的数据。

```sql
SELECT users.name, orders.amount
FROM users
INNER JOIN orders ON users.id = orders.user_id;
```

### LEFT JOIN（左连接）
返回左表所有数据，右表没有的填 NULL。

```sql
-- 查询所有用户及其订单（没订单的也显示）
SELECT users.name, orders.amount
FROM users
LEFT JOIN orders ON users.id = orders.user_id;
```

### 多表 JOIN

```sql
SELECT 
    users.name,
    orders.id AS order_id,
    products.name AS product_name
FROM users
JOIN orders ON users.id = orders.user_id
JOIN order_items ON orders.id = order_items.order_id
JOIN products ON order_items.product_id = products.id;
```

## 聚合函数

```sql
-- 计数
SELECT COUNT(*) FROM users;

-- 求和
SELECT SUM(amount) FROM orders;

-- 平均值
SELECT AVG(age) FROM users;

-- 最大/最小
SELECT MAX(age), MIN(age) FROM users;

-- 分组统计
SELECT user_id, SUM(amount) AS total
FROM orders
GROUP BY user_id;

-- 分组过滤（HAVING）
SELECT user_id, SUM(amount) AS total
FROM orders
GROUP BY user_id
HAVING total > 1000;
```

## 索引 —— 性能的关键

### 为什么需要索引？

没有索引，查询要扫描全表：
```sql
-- 100万用户，找 email = 'x@y.com'
-- 需要逐行扫描 100 万次
SELECT * FROM users WHERE email = 'x@y.com';
```

有索引，直接定位：
```sql
-- 有索引，几乎瞬间找到
CREATE INDEX idx_email ON users(email);
```

### 创建索引

```sql
-- 普通索引
CREATE INDEX idx_name ON users(name);

-- 唯一索引
CREATE UNIQUE INDEX idx_email ON users(email);

-- 复合索引
CREATE INDEX idx_name_age ON users(name, age);

-- 建表时创建
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(255) UNIQUE,  -- 自动创建唯一索引
    name VARCHAR(100),
    INDEX idx_name (name)       -- 普通索引
);
```

### 索引原则

1. **主键自动有索引**
2. **WHERE 经常用的字段加索引**
3. **不要过度索引**（增删改会变慢）
4. **复合索引遵循最左原则**

```sql
-- 复合索引 (a, b, c)
-- ✅ 有效：WHERE a = 1
-- ✅ 有效：WHERE a = 1 AND b = 2
-- ✅ 有效：WHERE a = 1 AND b = 2 AND c = 3
-- ❌ 无效：WHERE b = 2（没有 a）
-- ❌ 无效：WHERE c = 3（没有 a, b）
```

## 事务 —— 保证数据一致性

### 什么是事务？

一组操作，要么全成功，要么全失败。

```sql
-- 转账：A 给 B 转 100 元
BEGIN;  -- 开始事务

UPDATE accounts SET balance = balance - 100 WHERE user_id = 'A';
UPDATE accounts SET balance = balance + 100 WHERE user_id = 'B';

COMMIT;  -- 提交事务
-- 如果中间出错：ROLLBACK;  -- 回滚事务
```

### ACID 特性

- **A (Atomicity)** —— 原子性：要么全成功，要么全失败
- **C (Consistency)** —— 一致性：事务前后数据合法
- **I (Isolation)** —— 隔离性：并发事务互不干扰
- **D (Durability)** —— 持久性：提交后数据永久保存

## 本地开发：Docker 启动 MySQL

```bash
docker run -d \
  --name mysql \
  -e MYSQL_ROOT_PASSWORD=123456 \
  -e MYSQL_DATABASE=myapp \
  -p 3306:3306 \
  mysql:8
```

连接：
```bash
# 命令行
docker exec -it mysql mysql -u root -p123456

# 或用 GUI 工具：DBeaver、Navicat、TablePlus
```

## 本章小结

- 数据库是后端的核心，SQL 必须掌握
- CRUD：INSERT / SELECT / UPDATE / DELETE
- JOIN 用于关联多表
- 索引是性能关键，但不要滥用
- 事务保证数据一致性

## 练习

1. 用 Docker 启动一个 MySQL，创建 `users` 表
2. 插入 5 条用户数据
3. 写一个查询：找出年龄大于 25 的用户，按创建时间倒序
4. 给 `email` 字段加唯一索引

---

下一章：[数据库设计：表结构与关系](./05-database-design.md)
