# website 工作区索引

| 会话 | 日期 | 这个会话干了什么 |
| --- | --- | --- |
| 站点搭建：第5讲 MkDocs | 2026-12-21 | 按 `##` 拆页建 MkDocs Material 站点，配 GitHub Pages 自动部署 |

## 公共事实

- 独立 git 仓库，根目录 `D:\ame\study_else\cmu15445\website`，主分支 `main`。
- GitHub 仓库 `https://github.com/Errormecium/cmu15445-studynote`（公开）；站点地址 `https://errormecium.github.io/cmu15445-studynote/`（已写入 `mkdocs.yml` 的 `site_url`）。
- 本机 git 全局 `https.proxy=https://192.168.226.1` 不可达，`git push` 会卡住/连接重置；本仓库已在 `.git/config` 用 local 配置把 `http.proxy`、`https.proxy` 覆盖为 `http://127.0.0.1:7890`（本机 mihomo 代理，与系统代理同端口）。
- 站点用 MkDocs Material，配置 `mkdocs.yml`；`docs/` 放正文与图片，`site/` 是构建产物（已 gitignore）。
- 本地构建：`pip install -r requirements.txt` 后 `mkdocs build --strict`；CI 用 `.github/workflows/deploy.yml`（push main → build → GitHub Pages）。
- GitHub Pages 免费账号只支持公开仓库；私有仓库要用 Pages 需 GitHub Pro/Team/Enterprise（付费）。
- 后续新讲：按 `##` 拆页，图片放 `docs/lec0N/image/`，`mkdocs.yml` 的 nav 加一组，`docs/index.md` 加链接。
- 个人批注统一写成 `??? note "个人批注"`（内容缩进 4 空格，默认折叠；`???+` 默认展开），`mkdocs.yml` 已启用 `pymdownx.details`；已把正文 9 处 `>` 批注转成该写法，索引页版权说明保留引用块。
- 原课程官网 `https://15445.courses.cs.cmu.edu/`；公开前需核对课程使用许可。

## website :: 站点搭建：第5讲 MkDocs（2026-12-21）

- 源文件 `D:\ame\study_else\cmu15445\resource\material\P05_第5讲_日志结构存储_ZN.md`（正文不改）；按 8 个 `##` 拆成 5.1–5.8 八页：`docs/lec05/01-introduction.md` ~ `docs/lec05/08-others.md`。
- 页面标题 `# 5.1 Introduction` ~ `# 5.8 Others`；讲次索引 `docs/lec05/index.md`，首页 `docs/index.md`。
- 图片复制到 `docs/lec05/image/P05_第5讲_日志结构存储_ZH/`（48 个文件，正文引用 47 张）；md 内相对路径仍为 `image/P05_第5讲_日志结构存储_ZH/...`。
- 验证：`mkdocs build --strict` 退出码 0（Material 9.8.3），构建出 8 页，47 个 img src 均存在；逐段正文与原稿一致。
- 初始提交 `b6648cf`。
- 已上线 `https://errormecium.github.io/cmu15445-studynote/`（2026-12-21 Actions run 50836549851 成功）；线上核对：10 个页面全部 200、47 张图片全部 200、首页 15 个站内链接全部 200、搜索索引正常、sitemap 地址正确。
