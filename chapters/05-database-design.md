# 第五章：数据库设计 —— 表结构与关系

## 好的数据库设计有多重要？

数据库设计是后端的地基。设计得好：
- 查询快，代码简单
- 容易扩展新功能
- 数据一致，不出错

设计得差：
- 到处 hack，技术债堆积
- 性能问题，加索引也救不了
- 数据脏乱，难以维护

## 实体关系模型（ER Model）

### 核心概念

- **实体（Entity）**：现实中的对象，如用户、订单、商品
- **属性（Attribute）**：实体的特征，如用户名、邮箱
- **关系（Relationship）**：实体之间的联系

### 三种关系类型

#### 1. 一对一（1:1）
一个用户对应一个用户详情。

```sql
-- 用户基本信息
CREATE TABLE users (
    id INT PRIMARY KEY,
    username VARCHAR(50)
);

-- 用户详情（可以合并到 users，分开是为了减少主表字段）
CREATE TABLE user_profiles (
    id INT PRIMARY KEY,
    user_id INT UNIQUE,  -- UNIQUE 保证一对一
    bio TEXT,
    avatar_url VARCHAR(500),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

#### 2. 一对多（1:N）
一个用户可以有多个订单。

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT,  -- 外键指向 users
    amount DECIMAL(10, 2),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

#### 3. 多对多（M:N）
一个用户可以有多个角色，一个角色可以分配给多个用户。

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE roles (
    id INT PRIMARY KEY,
    name VARCHAR(50)  -- admin, editor, viewer
);

-- 中间表
CREATE TABLE user_roles (
    user_id INT,
    role_id INT,
    PRIMARY KEY (user_id, role_id),  -- 联合主键
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (role_id) REFERENCES roles(id)
);
```

## 数据库设计三范式

### 第一范式（1NF）：字段原子性
每个字段不可再分。

```sql
-- ❌ 违反 1NF
CREATE TABLE users (
    id INT,
    name VARCHAR(100),
    phones VARCHAR(500)  -- "138xxx,139xxx,137xxx" 逗号分隔
);

-- ✅ 符合 1NF
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE user_phones (
    id INT PRIMARY KEY,
    user_id INT,
    phone VARCHAR(20),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 第二范式（2NF）：消除部分依赖
非主键字段必须完全依赖于主键。

```sql
-- ❌ 违反 2NF（订单项表）
CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    product_name VARCHAR(100),  -- 只依赖 product_id，不依赖 order_id
    quantity INT,
    PRIMARY KEY (order_id, product_id)
);

-- ✅ 符合 2NF
CREATE TABLE products (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);
```

### 第三范式（3NF）：消除传递依赖
非主键字段不能依赖于另一个非主键字段。

```sql
-- ❌ 违反 3NF
CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT,
    user_name VARCHAR(100),  -- 通过 user_id 可以查到，冗余
    user_email VARCHAR(255)  -- 冗余
);

-- ✅ 符合 3NF
CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
-- user_name, user_email 通过 JOIN 查询
```

### 何时打破范式？

有时为了**查询性能**，会适度冗余（反范式）：

```sql
-- 订单表存储下单时的商品名和价格
-- 因为商品可能会改名、改价，但订单需要记录当时的信息
CREATE TABLE order_items (
    id INT PRIMARY KEY,
    order_id INT,
    product_id INT,
    product_name VARCHAR(100),    -- 冗余，但必要
    product_price DECIMAL(10, 2), -- 冗余，但必要
    quantity INT
);
```

## 实战：设计一个博客系统

### 需求分析
- 用户可以发布文章
- 文章可以有多个标签
- 用户可以评论文章
- 用户可以点赞文章

### ER 图

```
┌─────────┐       ┌──────────┐       ┌─────────┐
│  users  │───1:N─│  posts   │───M:N─│  tags   │
└─────────┘       └──────────┘       └─────────┘
                       │
                       │ 1:N
                       ▼
                  ┌──────────┐
                  │ comments │
                  └──────────┘
                       
                  ┌──────────┐
                  │  likes   │ (users ─ posts 多对多)
                  └──────────┘
```

### 表结构

```sql
-- 用户表
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    avatar_url VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- 文章表
CREATE TABLE posts (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    status ENUM('draft', 'published', 'archived') DEFAULT 'draft',
    view_count INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id),
    INDEX idx_status (status),
    INDEX idx_created_at (created_at)
);

-- 标签表
CREATE TABLE tags (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 文章-标签关联表
CREATE TABLE post_tags (
    post_id INT,
    tag_id INT,
    PRIMARY KEY (post_id, tag_id),
    FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE
);

-- 评论表
CREATE TABLE comments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    post_id INT NOT NULL,
    user_id INT NOT NULL,
    content TEXT NOT NULL,
    parent_id INT DEFAULT NULL,  -- 支持回复评论
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (parent_id) REFERENCES comments(id) ON DELETE CASCADE,
    INDEX idx_post_id (post_id)
);

-- 点赞表
CREATE TABLE likes (
    user_id INT,
    post_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, post_id),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE
);
```

### 常见查询

```sql
-- 获取文章详情（包含作者信息和点赞数）
SELECT 
    p.*,
    u.username,
    u.avatar_url,
    (SELECT COUNT(*) FROM likes WHERE post_id = p.id) AS like_count
FROM posts p
JOIN users u ON p.user_id = u.id
WHERE p.id = 1;

-- 获取文章的所有标签
SELECT t.name
FROM tags t
JOIN post_tags pt ON t.id = pt.tag_id
WHERE pt.post_id = 1;

-- 获取用户的文章列表（分页）
SELECT p.*, 
    (SELECT COUNT(*) FROM comments WHERE post_id = p.id) AS comment_count
FROM posts p
WHERE p.user_id = 1 AND p.status = 'published'
ORDER BY p.created_at DESC
LIMIT 10 OFFSET 0;

-- 检查用户是否点赞了某篇文章
SELECT EXISTS(
    SELECT 1 FROM likes WHERE user_id = 1 AND post_id = 1
) AS has_liked;
```

## 设计原则总结

1. **先理解业务**，再设计表
2. **遵循范式**，但不要死板
3. **主键用自增 INT 或 UUID**
4. **外键要加索引**
5. **时间戳字段：created_at、updated_at**
6. **软删除优于硬删除**（加 deleted_at 字段）
7. **枚举用 ENUM 或独立字典表**

## 本章小结

- 理解一对一、一对多、多对多关系
- 三范式是指导原则，但可以适度冗余
- 实际设计要结合业务场景
- 外键和索引要设计好

## 练习

1. 设计一个电商系统的数据库：用户、商品、购物车、订单
2. 画出 ER 图
3. 写出建表 SQL
4. 思考：库存扣减如何保证不超卖？

---

下一章：[ORM：用代码操作数据库](./06-orm.md)
