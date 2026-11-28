# 豪华圣诞树 · 圣诞特别版

纯前端实现的圣诞树主题页面，附带一个零依赖的 Node 本地静态服务器，用来在电脑上直接预览效果。

## 运行

**方式一：直接打开页面**

双击 `index.html`，用浏览器打开即可。

**方式二：本地服务器预览**

```bash
node server.js
```

然后访问 http://localhost:8080/

## 目录结构

```
marry/
├─ index.html   # 页面主文件（HTML + CSS + JS 全在里面）
├─ server.js    # 本地静态服务器（Node.js，零依赖，默认端口 8080）
├─ images/      # 页面使用的图片资源
└─ .gitignore
```

## 说明

- `server.js` 中引用的是 `./Index.html`（首字母大写）。在 Windows / macOS 这类大小写不敏感的系统上可以正常工作；如果部署到 Linux 等大小写敏感的环境，需要改成 `./index.html`。
- 使用 VS Code 时，也可以配合 Live Preview / Live Server 插件直接预览页面。
- 纯静态页面，不需要构建，也没有第三方依赖。
