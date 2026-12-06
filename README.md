# yyf-prog.github.io

闫奕菲（Yifei Yan）人形机器人项目与 Demo 展示主页。

## 本地预览

直接用浏览器打开 `index.html`，或在目录内运行：

```bash
python3 -m http.server 8080
```

然后访问 `http://127.0.0.1:8080`。

## 一键上线到 GitHub Pages（`https://yyf-prog.github.io`）

1. 在 GitHub（账号 `yyf-prog`）新建公开仓库，仓库名必须精确为：`yyf-prog.github.io`
2. 在本目录执行：

```bash
git init
git add .
git commit -m "Initial robotics portfolio"
git branch -M main
git remote add origin git@github.com:yyf-prog/yyf-prog.github.io.git
git push -u origin main
```

3. 约 1 分钟后即可直接访问 `https://yyf-prog.github.io`（无需额外配置，GitHub 会自动开启 Pages）。
