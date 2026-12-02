# PEOS Labs 网站

首版为静态研究门户，采用原生 HTML/CSS，无构建依赖、运行时脚本、第三方字体或统计服务。

## 发布

将本目录文件提交到 `peos-labs/peos-labs.github.io` 的默认分支，在 Settings → Pages 中选择 Deploy from a branch、默认分支和 `/ (root)`。`.nojekyll` 禁用 Jekyll 处理。

## 内容依据与维护

研究仓库 `peos-labs/peos` 的 `v0.1.0` 标签是本版内容来源。网站仅维护摘要与导航，规范全文由固定版本的 GitHub 文档及 Markdown 原文链接提供，不另存副本。发布新版本时应先审阅摘要，再更新链接及版本状态。网页摘要不是规范正文，不能代替完整规范进行符合性判断。

研究文档中的引用材料仅作为背景案例，不代表 PEOS 已经得到系统性实践验证。原创研究内容采用 CC BY 4.0，第三方资料遵循其各自权利及许可。

## 本地预览

直接打开 `index.html`，或在当前目录执行 `python -m http.server 8000` 并访问 `http://localhost:8000`。
