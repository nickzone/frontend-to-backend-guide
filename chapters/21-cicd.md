# 第二十一章：CI/CD —— 自动化部署

## 什么是 CI/CD？

- **CI（持续集成）**：代码提交后自动测试、构建
- **CD（持续部署/交付）**：测试通过后自动部署

```
代码提交 → 自动测试 → 自动构建 → 自动部署
```

## GitHub Actions 入门

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test
      
      - name: Run lint
        run: npm run lint

  build:
    needs: test
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Build Docker image
        run: docker build -t myapp:${{ github.sha }} .
      
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      
      - name: Push image
        run: |
          docker tag myapp:${{ github.sha }} username/myapp:latest
          docker push username/myapp:latest
```

## 自动部署到服务器

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
      - name: Deploy to server
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd /app/myapp
            docker-compose pull
            docker-compose up -d
            docker image prune -f
```

## 环境变量管理

```yaml
# 在 GitHub 仓库设置中添加 Secrets
DOCKER_USERNAME: xxx
DOCKER_PASSWORD: xxx
SERVER_HOST: 1.2.3.4
SERVER_USER: root
SSH_PRIVATE_KEY: |
  -----BEGIN RSA PRIVATE KEY-----
  ...
  -----END RSA PRIVATE KEY-----
```

## 完整的 CI/CD 流程

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  IMAGE_NAME: myapp
  REGISTRY: ghcr.io

jobs:
  # 1. 代码检查
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check

  # 2. 单元测试
  test:
    runs-on: ubuntu-latest
    services:
      mysql:
        image: mysql:8
        env:
          MYSQL_ROOT_PASSWORD: test
          MYSQL_DATABASE: test
        ports:
          - 3306:3306
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npm test
        env:
          DATABASE_URL: mysql://root:test@localhost:3306/test

  # 3. 构建镜像
  build:
    needs: [lint, test]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: ${{ env.REGISTRY }}/${{ github.repository }}:latest

  # 4. 部署
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Deploy
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: deploy
          key: ${{ secrets.DEPLOY_KEY }}
          script: |
            cd /app
            docker-compose pull
            docker-compose up -d --remove-orphans
```

## 蓝绿部署 / 滚动更新

### 简单的滚动更新

```yaml
# docker-compose.yml
services:
  app:
    image: myapp:latest
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
```

## 本章小结

- CI/CD 实现自动化测试和部署
- GitHub Actions 是最简单的入门选择
- 使用 Secrets 管理敏感信息
- 生产环境要有测试 → 构建 → 部署的完整流程

---

下一章：[Nginx：反向代理与负载均衡](./22-nginx.md)
