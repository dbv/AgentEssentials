# AgentEssentials

软件开发与 AI Agent 学习笔记（18 个知识域，整理自 5,800+ 条技术字幕），以 GitHub Pages 网页方式阅读。

- 在线阅读：`https://dbv.github.io/AgentEssentials/`
- 笔记源文件：[`markdown/`](markdown/)，入口为 [`00_总览与学习路线.md`](markdown/00_总览与学习路线.md)

## 站点特性

基于 [Docsify](https://docsify.js.org)，无需构建：侧边栏分组导航、全文搜索、上一篇/下一篇、代码复制、阅读进度条、回到顶部、表格横向滚动、手机与打印适配。

## 本地预览

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署

推送到 `main` 后，`.github/workflows/pages.yml` 自动发布。首次使用需在仓库 **Settings → Pages → Source** 选择 **GitHub Actions**。

## 新增笔记

在 `markdown/` 添加 `.md` 文件，并在 `markdown/_sidebar.md` 中加入链接即可。
