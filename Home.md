# 兴隆沟村乡村振兴平台 · 项目 Wiki

兴隆沟村乡村振兴平台包含两个部分，部署在同一个 CloudBase 环境的静态托管中：

| 模块 | 代码目录 | 说明 | 在线地址 |
| --- | --- | --- | --- |
| 官方网站 | `web/` | 对外展示的 SEO 静态官网（内容驱动：改 `content/site.json` 即可） | [官网](https://bigfish-2026-d4gixfnab6e09d0f2-1253692163.tcloudbaseapp.com/9e3840e6-7054-452d-b9f5-5462917056e2/) |
| 数字工作台 | `dashboard/` | 内部业务系统（Vue 3 单页应用，手机号短信登录，多角色工作台） | [工作台](https://bigfish-2026-d4gixfnab6e09d0f2-1253692163.tcloudbaseapp.com/app/) |

## 业务闭环

农户生产（农户工作台）→ 入库 / 代理发布（入库员工作台）→ 预约使用（消费者工作台）→ 核查审计（审计工作台）

## 技术栈

- **官网**：Node.js 构建脚本（无前端框架），读取内容 JSON 生成静态 HTML 及 SEO 配套文件（sitemap、robots、JSON-LD）
- **工作台**：Vue 3 + Vite + vue-router（hash 模式）+ CloudBase JS SDK，按角色分区懒加载
- **后端**：腾讯云 CloudBase —— 短信验证码登录、云函数 `roles-admin`（角色授权）、PostgreSQL（`user_roles` 表）

## 文档导航

- [快速开始](快速开始) —— 本地开发环境搭建与运行
- [部署指南](部署指南) —— 一键构建部署到线上
- [角色与权限](角色与权限) —— 五个工作台的角色模型与授权管理
