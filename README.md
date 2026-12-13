# 个人主页

Claude 风格的个人主页：单个 HTML 文件，无框架、无外部依赖，双击即可打开。

- 线上地址：https://iiiiling.github.io/
- 深浅色跟随系统（右上角可手动切换并记住）
- 响应式，手机上也好看

## 改内容

用任何编辑器打开 `index.html`，顶部注释标了 4 处需要改的地方：

1. `<title>` 与 `<meta description>` 里的名字
2. `<section class="hero">`：名字、自我介绍、外链
3. `#now` / `#work` / `#writing` / `#about`：各区块的列表项
4. `#contact` 与 `<footer>`：邮箱与署名

配色和字体都在 CSS 顶部的 `:root`（浅色）与 `[data-theme="dark"]`（深色）里，
改一个变量全站跟着变。

## 本地预览

双击 `index.html` 即可；想用本地服务器：

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

## 发布

改完提交并推送，GitHub Pages 会在一分钟内自动更新：

```bash
git add -A
git commit -m "更新主页"
git push
```

站点由 `main` 分支根目录直接提供，没有构建步骤。
