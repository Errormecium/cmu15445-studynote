# CMU 15-445 笔记

Carnegie Mellon University 15-445/645 Database Systems 课程中文整理。

## 目录结构

- `docs/`：Markdown 正文与图片，每讲按 `##` 小标题拆成多个页面
- `mkdocs.yml`：站点与导航配置
- `.github/workflows/deploy.yml`：推送到 `main` 后自动构建并部署到 GitHub Pages

## 本地预览

```bash
pip install -r requirements.txt
mkdocs serve
```

打开 <http://localhost:8000>。

## 部署

1. 在 GitHub 新建公开仓库（例如 `cmu15445-notes`）。
2. 把本目录内容推送到仓库的 `main` 分支。
3. 仓库 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。
4. 等待 Actions 跑完后访问 `https://<用户名>.github.io/<仓库名>/`。

## 版权说明

本站内容基于 CMU 15-445/645 课程资料整理，仅供学习交流；原课程版权归 Carnegie Mellon University 及原作者所有。原课程官网：<https://15445.courses.cs.cmu.edu/>
