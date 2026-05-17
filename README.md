# 咸虾米壁纸（uniapp_wallpaper）

基于 **uni-app + Vue 3 + Vite** 的多端壁纸应用，包含推荐、分类、搜索、预览、下载与评分等功能，可同时适配 H5、App 与小程序。

## 功能概览
- 首页推荐：轮播 Banner、公告、每日推荐
- 分类浏览：专题分类入口与列表页
- 壁纸预览：全屏滑动、信息弹窗、评分、下载
- 搜索：关键词搜索、热门搜索、历史记录
- 我的：下载记录、评分记录、常见问题入口
- 公告详情：富文本内容展示

## 技术栈
- **uni-app**（Vue 3）
- **Vite** 开发构建
- **uni-ui** / **uv-ui** 组件库
- **mp-html** 富文本渲染

## 目录结构
```
.
├─ pages/                 # 业务页面（推荐/分类/搜索/预览/我的/公告）
├─ components/            # 通用组件
├─ common/                # 公共样式与资源
├─ http/apis.js           # API 封装
├─ utils/request.js       # 请求与鉴权配置
├─ uni_modules/           # 组件与插件
├─ static/                # 静态资源
├─ App.vue / main.js      # 入口文件
└─ vite.config.js         # Vite 配置与代理
```

## 开发运行
1. 使用 **HBuilderX** 打开项目根目录。
2. 选择运行到 **H5 / App / 小程序**。
3. H5 开发环境代理已在 `vite.config.js` 配置（`/api` → `https://tea.qingnian8.com`）。

> 若使用命令行方式，请参考 uni-app 官方文档自行补齐依赖与启动脚本。

## 接口配置
请求基础地址与鉴权在 `utils/request.js` 中配置：
- H5：`/api/bizhi`（走 Vite 代理）
- 小程序：`https://tea.qingnian8.com/api/bizhi`
- 请求头：`access-key`
