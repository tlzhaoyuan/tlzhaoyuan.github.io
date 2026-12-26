# 个人主页（GitHub Pages）

这是一个无需构建工具的静态主页。`index.html` 是页面，`thoughts.json` 是「Thoughts」栏目的内容来源。页面界面为英文；思考内容按原文显示。发布前请检查公开内容，并按需修改 GitHub 链接。

## 本地预览

在仓库根目录运行：

```sh
python3 -m http.server 8000 --directory docs
```

然后打开 `http://localhost:8000`。由于思考内容从 JSON 加载，请使用本地服务器预览，不要直接双击 HTML。

## 发布到 GitHub Pages

1. 将 `docs/` 中的文件放进要托管主页的 GitHub 仓库。
2. 在仓库的 **Settings → Pages → Build and deployment** 中选择 **Deploy from a branch**。
3. 选择默认分支和 `/docs` 目录并保存。
4. 等待 Pages 部署完成后，从该设置页打开站点链接。

如果仓库是 `用户名.github.io`，站点会成为账号主页；普通仓库则会使用项目站点地址。发布所需的 GitHub 账号和仓库操作由你在自己的账号中完成。

## 更新个人思考

`thoughts.json` 只包含 `thoughts` 数组。第一条保存 `05_Personal/Personal_Thoughts.md` 原文，后续条目是新增短想法。更新时保留第一条原文，并在数组中增删条目。内容会作为公开网页发布，请在提交前检查。
