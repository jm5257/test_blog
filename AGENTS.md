# AGENTS.md

## 项目概览
- **类型**：纯静态 HTML 博客页面
- **用途**：课堂点名系统 Java Web 课程设计项目的展示博客
- **技术栈**：纯 HTML + CSS + 原生 JS（无框架、无构建工具）
- **初始化方式**：`coze init --template native-static`

## 构建与运行
- 无需构建步骤，直接通过 Python HTTP Server 提供静态文件
- 开发预览：`coze dev`
- 生产运行：`coze start`

## 项目结构
```
index.html          # 博客主页面（唯一页面）
styles/main.css     # 手写样式表
DESIGN.md           # 设计规范
AGENTS.md           # 本文件
.coze               # 项目运行配置
```

## 代码规范
- 纯静态，不依赖任何 JS 框架或 CSS 框架
- CSS 类名用语义化英文，不使用 BEM 命名
- 所有样式集中在 styles/main.css，不内联样式
- HTML 结构清晰，用注释标注各区块

## 修改指南
- 修改博客内容：编辑 index.html 中的对应区块
- 修改样式：编辑 styles/main.css
- 替换截图/视频：找到 index.html 中的 `.media-placeholder` 块，替换为 `<img>` 或 `<video>` 标签
- 修改团队成员：编辑 index.html 中"团队成员及负责模块"表格的 `<tbody>` 内容
