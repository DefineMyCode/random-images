# random-images

一个基于 [Lorem Picsum](https://picsum.photos) 免费开放 API 的随机图片浏览器。前端使用 **Vue 3 + Vite + Ant Design Vue**，部署为纯静态站点。

在线演示：https://random-images.cloudzyro.app

## 技术栈

- **Vue 3**（`<script setup>`）
- **Ant Design Vue 4**：主图使用 `a-image` 组件，点击进入其内置预览（缩放 / 旋转 / 翻转）
- **Vite 6** 构建
- 无后端运行时：图片数据由浏览器直连 Picsum（其接口 `Access-Control-Allow-Origin: *`）

## 功能

- **随机浏览**：一次取 12 张，`上一张` / `下一张` 无限翻阅，越界自动补批
- **全屏预览**：点击主图进入 Ant Design Vue 内置预览，支持缩放、旋转、翻转、键盘操作
- **一键下载**：`fetch` 图片为 Blob 后另存为 `picsum-{id}.jpg`
- **一键分享**：优先 `navigator.share`，不支持时复制带 `?id=` 的深链
- **深链**：`/?id=237` 直达指定图片，切图时地址自动同步
- **主题**：深/浅两套，跟随系统并可手动切换
- **移动端适配**：`100dvh` 高度约束、safe-area 安全区、按 `devicePixelRatio` 自适应取图、横屏断点

## 目录结构

```text
index.html        Vite 入口
vite.config.js    构建与开发代理配置
src/main.js       创建应用，按需注册 Image 组件
src/App.vue       页面结构、逻辑与样式
server.js         本地静态服务器（含 /api 代理，仅本地开发使用）
```

## 本地开发

```bash
npm install
npm run dev     # Vite 开发服务器，/api 代理到 127.0.0.1:3000
npm run build   # 构建到 dist/
npm start       # 可选：用 Node 托管 dist/
```

要求 Node >= 20。

## 部署说明

Cloudzyro 以**纯静态站点**方式托管本项目：自动执行 `npm install` + `npm run build`，然后托管 `dist/`。

因此线上**不会运行 `server.js`**，前端所有数据均直接请求 Picsum，不依赖任何 `/api`。这也让静态站具备"永不休眠"的特性。

## 本地接口（server.js，可选）

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/images?count=12` | Picsum 列表代理 |
| GET | `/api/photo?id=237` | 单张图片元数据 |
| GET | `/api/download?id=237` | 图片下载代理 |
| GET | `/api/health` | 运行状态 |

## 数据来源

图片来自 [Lorem Picsum](https://picsum.photos)，原始作品托管于 [Unsplash](https://unsplash.com)。页面保留摄影师署名与原图链接。