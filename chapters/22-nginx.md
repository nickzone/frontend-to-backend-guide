# 第二十二章：Nginx —— 反向代理与负载均衡

## Nginx 是什么？

Nginx 是高性能的 Web 服务器，常用于：
- **反向代理**：接收请求，转发给后端
- **负载均衡**：分发流量到多个后端实例
- **静态文件服务**：高效提供静态资源
- **SSL 终结**：处理 HTTPS

## 安装

```bash
# Ubuntu
sudo apt install nginx

# macOS
brew install nginx

# Docker
docker run -d -p 80:80 nginx
```

## 基础配置

```nginx
# /etc/nginx/nginx.conf
user nginx;
worker_processes auto;

events {
    worker_connections 1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;
    
    sendfile        on;
    keepalive_timeout  65;
    
    # Gzip 压缩
    gzip on;
    gzip_types text/plain application/json application/javascript text/css;
    
    include /etc/nginx/conf.d/*.conf;
}
```

## 反向代理

```nginx
# /etc/nginx/conf.d/api.conf
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

## 负载均衡

```nginx
upstream backend {
    # 轮询（默认）
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003;
    
    # 权重
    # server 127.0.0.1:3001 weight=3;
    # server 127.0.0.1:3002 weight=1;
    
    # IP Hash（会话保持）
    # ip_hash;
    
    # 最少连接
    # least_conn;
}

server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://backend;
    }
}
```

## HTTPS 配置（Let's Encrypt）

```bash
# 安装 Certbot
sudo apt install certbot python3-certbot-nginx

# 获取证书
sudo certbot --nginx -d example.com -d www.example.com

# 自动续期
sudo certbot renew --dry-run
```

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers off;

    location / {
        proxy_pass http://localhost:3000;
    }
}

# HTTP 重定向到 HTTPS
server {
    listen 80;
    server_name example.com;
    return 301 https://$host$request_uri;
}
```

## 静态文件 + API 代理

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/html;

    # 静态文件
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API 代理
    location /api/ {
        proxy_pass http://localhost:3000/;
    }

    # 静态资源缓存
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

## 常用命令

```bash
nginx -t              # 测试配置
nginx -s reload       # 重载配置
nginx -s stop         # 停止
systemctl status nginx
```

## Docker 中使用 Nginx

```yaml
# docker-compose.yml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./certs:/etc/nginx/certs:ro
    depends_on:
      - app
```

## 本章小结

- Nginx 是必学的 Web 服务器
- 反向代理隐藏后端、统一入口
- 负载均衡分发流量
- Let's Encrypt 免费 HTTPS 证书

---

下一章：[监控与告警](./23-monitoring.md)
