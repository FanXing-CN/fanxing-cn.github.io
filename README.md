# 繁星的个人网站

[访问主页](https://fanxing-cn.github.io/) · [新建文章](https://github.com/FanXing-CN/fanxing-cn.github.io/new/main/_posts)

## 写文章

1. 在 GitHub 打开 `_posts`，选择 **Add file → Create new file**。文件名用实际发布日期和短标题，例如 `2026-12-16-first-note.md`，同一天的文件名不要重复。
2. 复制下面的内容，修改标题、标签和正文。标题必填，标签可省略，第一段默认用作摘要。

```markdown
---
title: "第一篇笔记"
tags: [编程]
---

这里写第一段。

## 小标题

这里继续写正文。
```

3. 提交到 `main`，等待 GitHub Pages 构建完成。首页显示最新三篇，博客按日期倒序排列。修改已有文章时直接编辑对应的 `.md`，不改文件名就能保留文章链接。

图片可放到 `assets/`，在文章中写 `![图片说明](/assets/example.png)`。仅想暂存时在顶部两条 `---` 之间加入 `published: false`；注意公开仓库里的草稿仍然可见。

## 维护项目和预览

- 编辑 `_data/projects.yml` 可调整精选项目及顺序。`name` 与 GitHub 仓库名一致，`icon` 可用 `copy`、`terminal` 或 `coffee`。其他公开仓库和星标数在每次构建时从 GitHub 元数据读取，不是实时刷新。
- GitHub Pages 发布源为 `main` 分支根目录，在线写文章无需安装工具。本地预览需要 Ruby 与 Bundler（Windows 使用带 Devkit 的 RubyInstaller），依次运行 `bundle install`、`bundle exec jekyll serve`，访问 `http://localhost:4000/`。
