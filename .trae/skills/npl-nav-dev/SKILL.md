---
name: "npl-nav-dev"
description: "不良资产导航网站开发技能。当需要修改导航数据、优化网站功能、修复bug、添加新分类或链接时调用。"
---

# 不良资产导航网站开发技能

## 项目信息
- 技术栈：Vue 3 (Composition API) + Vite + 纯CSS
- 部署：Netlify
- 数据文件：src/data/navigation.js
- 主组件：src/App.vue
- 分类组件：src/components/CategorySection.vue

## 开发规范
- 使用 Vue 3 Composition API（setup函数）
- 不使用暗黑模式
- 不添加代码注释（除非用户要求）
- CSS使用纯CSS，不使用预处理器
- 组件顺序：<script> + <template> + <style scoped>

## 数据格式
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

## 常见操作

### 添加新分类
在 navigation.js 的 navigationData 数组末尾添加新对象，id递增。

### 添加新链接
找到对应分类的 links 数组，添加新链接对象，必须包含 name、url、description、tags 四个字段。

### 修改后必须执行
1. npm run build 验证构建
2. 检查控制台无报错
3. 验证搜索、标签筛选、折叠功能正常

## 关键功能实现
- Favicon：Google服务 `https://www.google.com/s2/favicons?domain=${hostname}&sz=32`
- 粘性导航：position sticky top 0 z-index 100
- 回到顶部：scrollY > 300 显示
- 标签筛选：全局标签栏 + 卡片标签点击联动
