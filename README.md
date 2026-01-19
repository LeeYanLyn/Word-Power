# 🚀 Word Power Made Easy - 交互式记忆系统

[![GitHub Pages](https://img.shields.io/badge/Live-Demo-brightgreen.svg)](https://你的用户名.github.io/你的仓库名/)
![Platform](https://img.shields.io/badge/Platform-Web-blue.svg)
![Theme](https://img.shields.io/badge/Theme-Morandi-lightgrey)

这是一个基于 Norman Lewis 经典著作 *《Word Power Made Easy》* 开发的 Web 交互式背词系统。它旨在通过**精读 (Ideas)**、**闪卡 (Flashcards)** 和 **即时自测 (Quiz)** 的科学闭环，帮助用户高效掌握高级核心词汇。

## 🌟 核心功能

-   **📖 沉浸式精读 (Ideas Section)**: 包含《Word Power Made Easy》原书的英语原义与中文对照，并整合了浏览器原生 **TTS (语音朗读)**。
-   **🃏 记忆闪卡 (Flashcards)**: 正面单词，背面中文翻译，支持平滑翻转，适合快速复习。
-   **📝 交互式自测 (Interactive Quiz)**: 自动生成 20 道测试题，支持即时判题。
-   **📓 智能错题本 (Review System)**: 在测试中答错的单词会自动收集至此，支持持久化存储。
-   **🔥 学习打卡系统**: 利用 `localStorage` 记录连续学习天数，量化学习进度。
-   **🌓 莫兰迪色系夜间模式**: 针对暗光环境优化的护眼配色方案。

## 🛠️ 技术实现

-   **Frontend**: 纯原生 HTML5, CSS3 (Flexbox/Grid), JavaScript (ES6+)。
-   **Storage**: 使用浏览器 `localStorage` 进行本地数据持久化，无需后端数据库。
-   **Voice**: 调用 Web Speech API 实现原生语音合成。
-   **Deployment**: 托管于 GitHub Pages。

## 📸 预览

*(此处可以上传一张截图或 GIF 放在这里，更有说服力)*

## 🚀 如何使用

1.  **访问地址**: 点击[顶部的 [Live Demo] ](https://leeyanlyn.github.io/Word-Power/)链接即可开始学习。
2.  **打卡**: 每天访问一次，系统将自动累计你的连续学习天数。
3.  **模式切换**: 点击右上角的 🌓 按钮可切换浅色/夜间模式。
4.  **复习**: 所有的错题都会保存在“错题本”标签页中，直到你手动点击清空。

## 📂 项目结构

```text
├── index.html      # 包含所有逻辑、样式和词库的单文件 Web App
└── README.md       # 项目说明文档
