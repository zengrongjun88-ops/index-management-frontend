# 部署指南

## 环境准备

### 开发环境
- Node.js 18+
- npm 9+

### 生产环境
- Nginx / Apache
- 或使用静态托管服务（Vercel、Netlify等）

## 构建部署

### 方式1: 传统服务器部署

#### 1. 构建生产版本
```bash
npm run build:prod
```

#### 2. 配置后端API地址

修改 `.env.production`:
```env
VITE_API_BASE_URL=https://api.your-domain.com/api
```

#### 3. 上传构建产物

将 `dist/` 目录上传到服务器。

#### 4. Nginx配置示例

```nginx
server {
    listen 80;
    server_name your-domain.com;

    root /var/www/index-management-frontend/dist;
    index index.html;

    # SPA路由支持
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API代理（可选，如果前后端同域）
    location /api {
        proxy_pass http://backend-server:8080/api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # 静态资源缓存
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

#### 5. 重启Nginx
```bash
sudo nginx -t
sudo systemctl restart nginx
```

### 方式2: Docker部署

#### Dockerfile
```dockerfile
# 构建阶段
FROM node:18-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build:prod

# 生产阶段
FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

#### 构建镜像
```bash
docker build -t index-management-frontend:latest .
```

#### 运行容器
```bash
docker run -d \
  -p 80:80 \
  --name frontend \
  index-management-frontend:latest
```

### 方式3: 云平台部署

#### Vercel（推荐）
1. 推送代码到GitHub
2. 在Vercel中导入项目
3. 配置环境变量 `VITE_API_BASE_URL`
4. 自动部署

#### Netlify
1. 推送代码到GitHub
2. 在Netlify中导入项目
3. 构建命令: `npm run build`
4. 发布目录: `dist`

## 环境变量配置

### 必需环境变量

| 变量名 | 说明 | 示例 |
|--------|------|------|
| VITE_API_BASE_URL | 后端API地址 | https://api.example.com/api |

### 可选环境变量

| 变量名 | 说明 | 默认值 |
|--------|------|--------|
| VITE_APP_TITLE | 应用标题 | 大数据指标管理系统 |
| VITE_APP_PORT | 开发端口 | 5173 |

## 性能优化

### 1. 代码分割
已在 `vite.config.ts` 中配置 `manualChunks`

### 2. 静态资源CDN
将 `dist/assets/` 上传到CDN，修改资源引用路径

### 3. Gzip压缩
```nginx
gzip on;
gzip_types text/plain text/css application/json application/javascript;
gzip_min_length 1000;
```

### 4. HTTP/2
```nginx
listen 443 ssl http2;
```

## 监控与日志

### 前端错误监控
集成Sentry等监控服务（需额外配置）

### Nginx访问日志
```nginx
access_log /var/log/nginx/frontend-access.log;
error_log /var/log/nginx/frontend-error.log;
```

## 回滚策略

### 保留历史版本
```bash
cp -r dist dist-v1.0.0-$(date +%Y%m%d)
```

### 快速回滚
```bash
rm -rf dist
cp -r dist-v1.0.0-backup dist
```

## 常见问题

### 1. 页面刷新404
配置Nginx的 `try_files` 支持SPA路由

### 2. API跨域问题
- 后端配置CORS
- 或使用Nginx反向代理

### 3. 静态资源加载失败
检查 `vite.config.ts` 中的 `base` 配置

## 更新日志

详见 [CHANGELOG.md](./CHANGELOG.md)
