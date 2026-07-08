# Chongxian Chen personal website template

这是一个基于 al-folio 的个人学术主页模板，已经做了最小化定制：

- 首页使用 `assets/img/prof_pic.jpg` 作为个人照片。
- 仅填入姓名、博士生身份、学校和地点。
- 新闻、论文和博客页面保留空壳，不展示示例内容。
- 示例论文、博客、项目、书架和教学内容已从构建结果中排除。

## 本地预览

建议使用 Ruby/Bundler 按 al-folio 官方方式预览：

```bash
bundle install
bundle exec jekyll serve
```

然后打开 `http://127.0.0.1:4000`。

## 部署到 GitHub Pages

1. 将这个目录作为你的 GitHub Pages 仓库，例如 `your-github-username.github.io`。
2. 在 `_config.yml` 中把 `url` 改成你的真实地址：

```yaml
url: https://your-github-username.github.io
baseurl: ""
```

3. 推送到 GitHub 后，在仓库设置中启用 GitHub Pages。al-folio 自带的 GitHub Actions workflow 可以构建并发布站点。

## 后续添加内容

- 新闻：编辑 `_pages/news.md` 或 `_pages/news_zh.md`。
- 论文：把 BibTeX 条目加入 `_bibliography/papers.bib`，并按需恢复 `_pages/publications.md` 中的 bibliography 渲染逻辑。
- 博客：将 `_pages/blog.md` 的 `nav` 改为 `true`，并从 `_config.yml` 的 `exclude` 列表中移除 `_posts/`。
