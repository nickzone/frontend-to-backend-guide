# 第二十章：Docker —— 容器化你的应用

## 为什么用 Docker？

> "在我机器上是好的" —— 这句话将成为历史

Docker 解决的核心问题：**环境一致性**。

## Docker 核心概念

| 概念 | 类比 | 说明 |
|------|------|------|
| **镜像（Image）** | 类 | 应用的模板，只读 |
| **容器（Container）** | 实例 | 镜像的运行态，可读写 |
| **Dockerfile** | 菜谱 | 定义如何构建镜像 |
| **仓库（Registry）** | npm | 存储和分发镜像 |

## 安装 Docker

```bash
# macOS
brew install --cask docker

# 验证
docker --version
docker run hello-world
```

## 常用命令

```bash
# 镜像
docker images                    # 列出镜像
docker pull nginx                # 拉取镜像
docker rmi nginx                 # 删除镜像
docker build -t myapp .          # 构建镜像

# 容器
docker ps                        # 运行中的容器
docker ps -a                     # 所有容器
docker run -d -p 3000:3000 myapp # 运行容器
docker stop <container_id>       # 停止
docker rm <container_id>         # 删除
docker logs <container_id>       # 查看日志
docker exec -it <container_id> sh # 进入容器
```

## 编写 Dockerfile

### Node.js 应用

```dockerfile
# Dockerfile
FROM node:20-alpine

# 设置工作目录
WORKDIR /app

# 先复制 package.json（利用缓存）
COPY package*.json ./

# 安装依赖
RUN npm ci --only=production

# 复制源代码
COPY . .

# 构建（如果需要）
RUN npm run build

# 暴露端口
EXPOSE 3000

# 启动命令
CMD ["node", "dist/index.js"]
```

### 多阶段构建（减小镜像体积）

```dockerfile
# 构建阶段
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# 生产阶段
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY --from=builder /app/dist ./dist
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

### .dockerignore

```
node_modules
dist
.git
.env
*.log
```

## Docker Compose

管理多个容器（应用 + 数据库 + Redis）。

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=mysql://root:123456@db:3306/myapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
    restart: unless-stopped

  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: "123456"
      MYSQL_DATABASE: myapp
    volumes:
      - mysql_data:/var/lib/mysql
    ports:
      - "3306:3306"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  mysql_data:
  redis_data:
```

### 常用命令

```bash
docker-compose up -d          # 启动所有服务
docker-compose down           # 停止并删除
docker-compose logs -f app    # 查看日志
docker-compose exec app sh    # 进入容器
docker-compose build          # 重新构建
```

## 生产环境最佳实践

### 1. 使用非 root 用户

```dockerfile
FROM node:20-alpine
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001
USER nodejs
WORKDIR /app
# ...
```

### 2. 健康检查

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget --quiet --tries=1 --spider http://localhost:3000/health || exit 1
```

### 3. 环境变量

```yaml
# docker-compose.yml
services:
  app:
    env_file:
      - .env.production
```

### 4. 日志

```bash
# 日志驱动
docker run --log-driver json-file --log-opt max-size=10m myapp
```

## 推送到镜像仓库

### Docker Hub

```bash
docker login
docker tag myapp:latest username/myapp:latest
docker push username/myapp:latest
```

### 阿里云容器镜像服务

```bash
docker login --username=xxx registry.cn-hangzhou.aliyuncs.com
docker tag myapp registry.cn-hangzhou.aliyuncs.com/namespace/myapp:latest
docker push registry.cn-hangzhou.aliyuncs.com/namespace/myapp:latest
```

## 本章小结

- Docker 解决「在我机器上是好的」问题
- Dockerfile 定义构建步骤
- Docker Compose 编排多个服务
- 多阶段构建减小镜像体积
- 生产环境注意安全和日志

---

下一章：[CI/CD：自动化部署](./21-cicd.md)
