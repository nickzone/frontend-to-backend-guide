# 第九章：RESTful API 设计

## REST 原则

- 资源用 URL 表示：`/api/users`
- HTTP 方法表示操作：GET/POST/PUT/DELETE
- 无状态：每个请求包含所有必要信息

## URL 设计

```
GET    /api/users          # 列表
GET    /api/users/1        # 详情
POST   /api/users          # 创建
PUT    /api/users/1        # 全量更新
PATCH  /api/users/1        # 部分更新
DELETE /api/users/1        # 删除

# 子资源
GET    /api/users/1/posts  # 用户的文章
POST   /api/users/1/posts  # 创建用户的文章

# 查询参数
GET    /api/users?page=1&limit=10&sort=-createdAt
```

## 响应格式

```json
{
  "success": true,
  "data": { ... },
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 100
  }
}
```

## 状态码选择

| 场景 | 状态码 |
|------|--------|
| 成功 | 200 OK |
| 创建成功 | 201 Created |
| 删除成功 | 204 No Content |
| 参数错误 | 400 Bad Request |
| 未认证 | 401 Unauthorized |
| 无权限 | 403 Forbidden |
| 不存在 | 404 Not Found |
| 冲突 | 409 Conflict |
| 服务器错误 | 500 Internal Server Error |

---

下一章：[认证与授权](./10-auth.md)
