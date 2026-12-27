# CSP1 Revision & Memorising Tool

A single-file, interactive revision tool for **CIE A-Level Computer Science (9618) Paper 1 (CSP1)**.

一个用于 **CIE A-Level 计算机科学（9618）Paper 1** 复习背诵的单文件交互工具。

> **Live demo / 在线使用**：<https://maxwell755.github.io/Computer-Science-revision/>

---

## ✨ Features / 功能

- **11 chapters · 63 sections · 363 knowledge points** — all content in original English.
  **11 个章节 · 63 个小节 · 363 个知识点**，全部为英文原文。

- **Recall-first memorising** — type your answer, then reveal the standard answer to check yourself.
  **先背再看**：先在文本框凭记忆作答，再展开标准答案对照检查。

- **Random quiz mode** — random questions, with chapter filter, "previous question" history, and "weak questions first" option.
  **随机测验**：随机抽题，支持按章节筛选、查看上一题、薄弱题优先。

- **Three marking systems** — star (favourite) ⭐, weak 🔖, and read-only 👁️ (per-question or global).
  **三套标记**：收藏 ⭐、薄弱 🔖、只读 👁️（可单题或全局）。

- **Definitions summary** — all "Define…" questions grouped by chapter, with jump navigation.
  **定义汇总**：所有 Define 类题目按章节分组，支持章节快速跳转。

- **Search answers** — real-time keyword search across all answers, with highlight.
  **答案搜索**：关键词实时匹配全部答案并高亮。

- **Content-only sections** — Logic Gates (Ch.4), Assembly Addressing Modes (Ch.6), SQL (Ch.11) as reading material.
  **内容阅读小节**：逻辑门、汇编寻址方式、SQL 等以纯阅读形式呈现，不出题。

- **Dark mode** 🌙 + smooth animations.
  **深色模式** 🌙 与流畅动效。

- **Auto-save & backup** — progress, marks and settings persist locally; one-click export/import.
  **自动保存 & 备份**：进度、标记、设置本地持久化，支持一键导出/导入。

---

## 🚀 How to use / 使用方法

Just open `index.html` in any modern browser — no build, no dependencies, no installation.

直接用任意现代浏览器打开 `index.html` 即可 —— 无需构建、无需依赖、无需安装。

Or visit the live site / 或直接访问在线版：

```
https://maxwell755.github.io/Computer-Science-revision/
```

Works on desktop, tablet and mobile.

桌面、平板、手机均可使用。

---

## 📂 Project structure / 项目结构

```
.
├── index.html                    # 主程序（单文件，含全部 CSS + JS）
├── CSP1-revision&memorising.html # 本地副本（与 index.html 内容一致）
└── README.md
```

All logic (data, styles, interactions) is embedded in the single `index.html`.

所有逻辑（数据、样式、交互）都内嵌在单个 `index.html` 中。

---

## 🔄 Update workflow / 更新流程

When the local file changes, redeploy with:

本地文件更新后，重新部署：

```bash
cd "D:/桌面/数学与计算机/computer science"

# 1. 用最新文件覆盖 index.html
cp "CSP1-revision&memorising.html" index.html

# 2. 提交
git add index.html
git commit -m "update content"

# 3. 推送（如遇 SSL 报错，前面加 GIT_SSL_NO_VERIFY=true）
git push
```

The live site updates automatically about 1 minute after pushing.

推送后约 1 分钟，在线版自动更新。

---

## 📝 Notes / 说明

- Content is based on the CIE 9618 Paper 1 syllabus and coursebook.
  内容依据 CIE 9618 Paper 1 考纲与教材整理。

- All marks and progress are stored in your browser's `localStorage` — clearing browser data will reset them.
  所有标记与进度保存在浏览器 `localStorage` 中，清除浏览器数据会重置。

- For study/personal use. 仅供学习/个人使用。
