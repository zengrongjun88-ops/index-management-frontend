# 大数据指标管理系统 - 前端应用

企业级数据指标管理系统的前端应用，提供完整的指标生命周期管理功能。

## 技术栈

- **React 19.2.0** - 前端框架
- **TypeScript 5.9.3** - 类型系统
- **Vite 7.2.4** - 构建工具
- **Ant Design 5.29.3** - UI组件库
- **React Router 6.30.3** - 路由管理
- **Axios 1.13.2** - HTTP客户端
- **ECharts 6.0.0** - 数据可视化

## 快速开始

### 环境要求

- Node.js >= 18.0.0
- npm >= 9.0.0

### 安装依赖

```bash
npm install
```

### 开发环境运行

```bash
npm run dev
```

访问: http://localhost:5173

### 生产构建

```bash
npm run build
```

构建产物位于 `dist/` 目录

### 预览构建结果

```bash
npm run preview
```

## 配置说明

### 环境变量

复制 `.env.example` 为 `.env.local` 并修改配置:

```env
VITE_API_BASE_URL=http://your-backend-api.com/api
```

### 后端API连接

开发环境下，前端会通过Vite代理将 `/api` 请求转发到 `http://localhost:8080`。

生产环境需要在 `.env.production` 中配置实际的后端API地址。

## 项目结构

```
src/
├── api/              # API接口定义
├── assets/           # 静态资源
├── components/       # 通用组件
│   └── Layout/       # 布局组件
├── pages/            # 页面组件
│   ├── Dashboard/    # 仪表板
│   ├── Business/     # 业务分类管理
│   ├── DataSource/   # 数据源管理
│   └── Metrics/      # 指标管理
├── routes/           # 路由配置
├── styles/           # 全局样式
├── types/            # TypeScript类型
├── utils/            # 工具函数
├── App.tsx
└── main.tsx
```

## 核心功能

### 1. 仪表板
- 系统数据概览
- 统计图表展示

### 2. 业务分类管理
- 业务板块管理
- 数据域管理
- 业务过程管理

### 3. 数据源管理
- 数据源CRUD
- 连接测试
- 元数据同步与查询

### 4. 指标管理
- 原子指标管理（含状态流转）
- 派生指标管理（含计算公式）

## 开发指南

### 代码规范

```bash
# ESLint检查
npm run lint

# 自动修复
npm run lint:fix

# 类型检查
npm run type-check
```

### API接口

所有API接口统一定义在 `src/api/` 目录下，使用统一的请求封装。

响应格式:
```typescript
{
  code: number;
  message: string;
  data: any;
  timestamp?: number;
}
```

## 部署指南

详见 [DEPLOYMENT.md](./DEPLOYMENT.md)

## 测试指南

详见 [TESTING.md](./TESTING.md)

## 浏览器支持

- Chrome >= 90
- Edge >= 90
- Firefox >= 88
- Safari >= 14

## 相关链接

- [后端项目](https://github.com/zengrongjun88-ops/index-management-system)
- [API文档](http://localhost:8080/api/doc.html)
- [功能演示](./docs/demo.html)

## 许可证

MIT

## 联系方式

如有问题，请提交Issue或联系开发团队。
