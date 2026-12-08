# 今夜のごはんガチャ

一个纯静态、响应式的日文晚餐抽选网站，可在手机、平板和电脑浏览器中使用。普通扭蛋为 ¥500，一番赏为 ¥800；结果会以中央弹层展示，并保存当前模式与人数选择。

## 本地预览

直接双击 `index.html` 即可打开。更接近线上环境的方式是在本目录启动任意静态文件服务器。

## 连接 GitHub

先在 GitHub 新建一个空仓库，例如 `dinner-gacha-site`，不要勾选自动生成 README。然后在本目录执行：

```powershell
git remote add origin https://github.com/<你的用户名>/dinner-gacha-site.git
git branch -M main
git push -u origin main
```

首次推送后，在 GitHub 仓库的 `Settings → Pages` 中将发布来源设为 `GitHub Actions`。之后每次推送到 `main`，`.github/workflows/deploy-pages.yml` 都会自动重新发布网站。

## 主要文件

- `index.html`：网站主体，包含全部交互与响应式样式。
- `manifest.webmanifest`：手机主屏安装信息。
- `icon.svg`：站点图标。
- `.github/workflows/deploy-pages.yml`：GitHub Pages 自动部署流程。
