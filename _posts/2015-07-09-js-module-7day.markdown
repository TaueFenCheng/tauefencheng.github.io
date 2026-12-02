---
layout:     post
title:      "JavaScript 模块化七日路线"
subtitle:   "从 Script Loader 到 ES Module"
date:       2015-07-09
author:     false
header-img: "img/post-bg-js-version.jpg"
tags:
    - 前端开发
    - JavaScript
---

JavaScript 模块化的发展可以按七个阶段理解：从代码组织与封装开始，逐步解决脚本加载、依赖管理、浏览器模块规范，再进入打包工具和语言原生模块。

## 七个阶段

1. **Module 模式**：通过函数作用域和设计模式组织代码。
2. **Script Loader**：管理脚本加载顺序与依赖。
3. **Module Loader**：把模块定义、加载和依赖解析整合起来。
4. **CommonJS**：使用同步模块规范，常见于 Node.js。
5. **AMD 与 CMD**：面向浏览器异步加载的模块方案。
6. **Browserify 与 Webpack**：将模块及依赖打包，适配浏览器运行环境。
7. **ES Module**：使用 `import` 和 `export` 的 JavaScript 原生模块标准。

## 推荐学习顺序

从 CommonJS 与浏览器脚本加载入手，比较 AMD/CMD 的依赖声明方式，再练习使用打包工具处理模块，最后学习 ES Module 的静态导入导出语法。

整理演示文稿时可使用 [Reveal.js](https://revealjs.com/) 制作网页幻灯片。
