# 不良资产行业导航网站 - 项目规则

## 项目概述
- 名称：不良资产行业导航
- 技术栈：Vue 3 (Composition API) + Vite + 纯CSS
- 部署：Netlify
- 代码风格：无注释（除非用户要求）

## 构建命令
- 开发：`npm run dev`
- 构建：`npm run build`
- 预览：`npm run preview`

## 代码规范
- 使用 Vue 3 Composition API（setup函数）
- 组件使用 `<script>` + `<template>` + `<style scoped>` 顺序
- CSS使用纯CSS，不使用预处理器
- 不使用暗黑模式
- 不添加代码注释

## 文件结构
- `src/App.vue` - 主应用组件
- `src/components/CategorySection.vue` - 分类组件
- `src/data/navigation.js` - 导航数据源
- `src/main.js` - 应用入口
- `public/` - 静态资源
- `docs/` - 项目文档

## 数据格式
导航数据结构：
```javascript
{
  id: Number,
  name: String,
  icon: String (emoji),
  links: [{
    name: String,
    url: String,
    description: String,
    tags: [String]
  }]
}
```

## 关键约束
- Google Favicon服务：`https://www.google.com/s2/favicons?domain=${hostname}&sz=32`
- 粘性导航栏：position sticky top 0
- 回到顶部按钮：滚动超过300px显示
- 分类默认展开，可折叠
- 标签筛选支持全局和卡片内点击

## SEO要求
- HTML lang="zh-CN"
- meta description 必填
- Open Graph 标签
- 结构化数据 JSON-LD
- robots.txt 和 sitemap.xml

## 无障碍要求
- 搜索框需要 aria-label
- 按钮需要 aria-label
- 链接卡片需要完整语义
- 折叠按钮需要 aria-expanded
