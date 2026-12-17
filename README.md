# 董承睿的学术主页

这是一个用于 GitHub Pages 的英文个人学术主页。页面内容和交互位于 `index.html`，样式位于 `styles.css`，头像、校徽、论文配图和站点图标位于 `assets/`。网页由 HTML、CSS 和原生 JavaScript 构成，可直接从仓库根目录发布。

## 本地预览

直接在浏览器中打开 `index.html`，或在仓库根目录执行以下命令，再访问 [http://localhost:8000](http://localhost:8000)。

```sh
python3 -m http.server 8000
```

## 更新内容

- **头像**：用更高分辨率的 JPEG 替换 `assets/avatar.jpg`，并在 `index.html` 中更新图片的 `width` 和 `height`。页面会以正方形居中裁切。
- **简历**：将 PDF 保存为 `assets/cv.pdf`，然后取消首页简介下方 CV 链接的注释。
- **实习经历**：在 `#biography` 的 `.experience-list` 中复制注释模板，填写公司、团队、起止日期、导师和研究贡献。把公司标志放入 `assets/logos/`，更新图片路径和替代文字，再移除新条目的注释。
- **动态**：在 `.news-list` 顶部加入新的 `article`，同时更新 `time` 的显示文字和 `datetime`（如 `2026-12`）。
- **论文**：在 `#publications` 的 `.publication-list` 中复制一张论文卡片，填写唯一 ID、标题、作者、摘要、标签和可用链接。将配图放入 `assets/teasers/`，建议宽度不超过 1200 像素且小于 500 KB，并提供替代文字。用 `.me` 标记自己的姓名。
- **页脚**：更新 `Last updated` 后的月份和年份。
