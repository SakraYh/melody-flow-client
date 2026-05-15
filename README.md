# MelodyFlow Client

基于 Vue 3 + TypeScript 构建的在线音乐流媒体平台用户端，提供音乐发现、播放、收藏和社交互动体验。

## 技术栈

| 类别 | 技术 |
|------|------|
| 前端框架 | Vue 3.5 (Composition API) |
| 类型支持 | TypeScript 5.6 |
| 构建工具 | Vite 6 |
| 状态管理 | Pinia 2.3 |
| UI 组件库 | Element Plus 2.9 |
| CSS 框架 | Tailwind CSS 3.4 |
| 音频播放 | ArtPlayer 5.2 |
| HTTP 客户端 | Axios |
| 路由 | Vue Router 4 |

## 功能特性

### 游客模式
- 浏览歌曲、歌手、歌单
- 全文搜索（歌曲/歌手/歌单）
- 音乐在线播放（播放/暂停/进度/音量控制）
- 深色/浅色模式切换

### 用户模式
- 邮箱验证码注册与登录
- 个人信息编辑、头像上传
- 个性化音乐推荐
- 收藏歌曲和歌单
- 歌曲/歌单评论与互动
- 歌曲下载

## 环境要求

- Node.js >= 18.12.0
- pnpm >= 7

## 快速开始

### 1. 安装依赖

```bash
pnpm install
```

### 2. 配置后端地址

```bash
# 复制环境变量模板
cp .env.development .env.development.local
```

编辑 `.env.development.local`：

```env
VITE_APP_BASE_API = 'http://localhost:8080'
```

> 请确保 MelodyFlow Server 后端服务已启动。

### 3. 启动开发服务器

```bash
pnpm dev
```

### 4. 构建生产版本

```bash
pnpm build        # 生产环境
pnpm build:test   # 测试环境
pnpm preview      # 预览构建结果
```

## 项目脚本

| 命令 | 说明 |
|------|------|
| `pnpm dev` | 启动开发服务器 |
| `pnpm build` | 构建生产版本 |
| `pnpm preview` | 预览生产构建 |
| `pnpm lint` | ESLint 代码检查 |
| `pnpm lint:fix` | ESLint 自动修复 |
| `pnpm format` | Prettier 格式化 |
| `pnpm type-check` | TypeScript 类型检查 |

## 项目结构

```
src/
├── api/            # API 接口封装
├── assets/         # 静态资源
├── components/     # 公共组件
├── layout/         # 布局组件（Header、Sidebar）
├── pages/          # 页面组件
│   ├── index/      # 首页
│   ├── library/    # 曲库
│   ├── artist/     # 歌手
│   ├── playlist/   # 歌单
│   ├── search/     # 全文搜索
│   ├── like/       # 我的喜欢
│   └── user/       # 个人中心
├── routers/        # 路由配置
├── store/          # Pinia 状态管理
└── utils/          # 工具函数
```

## 常见问题

**启动报错？**
- 确认 Node.js 和 pnpm 版本满足要求
- 检查 `pnpm install` 是否有错误
- 确认 `.env.development.local` 中后端地址配置正确

**API 无法访问？**
- 确认 MelodyFlow Server 已启动且运行正常
- 检查后端地址和端口配置是否正确
- 查看浏览器 Network 面板中的请求状态和 CORS 错误
- 检查防火墙或代理设置

**页面样式异常？**
- 清除浏览器缓存后重试
- 确认 Tailwind CSS 和 Element Plus 依赖已正确安装

## 后端依赖

本项目依赖 [MelodyFlow Server](https://github.com/your-username/melody-flow-server) 提供后端 API 支持。请先启动后端服务再运行前端。

## 许可证

MIT License

## 免责声明

本项目仅供学习和技术研究使用，请勿用于商业用途。使用本项目所产生的任何数据安全风险、版权纠纷或经济损失，项目作者不承担任何责任。
