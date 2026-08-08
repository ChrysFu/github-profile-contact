<a id="readme-top"></a>

# GitHub Profile Contact

A dependency-free static contact page with bilingual copy and a WeChat QR code.

[![Live page](https://img.shields.io/badge/Live-GitHub%20Pages-0969DA?style=flat&logo=github)](https://chrysfu.github.io/github-profile-contact/)
[![HTML](https://img.shields.io/badge/HTML-Static-E34F26?style=flat&logo=html5&logoColor=white)](index.html)
[![License](https://img.shields.io/badge/License-MIT-15803D?style=flat)](LICENSE)

<div align="right"><a href="#简体中文">简体中文</a> | <a href="#english">English</a></div>

<details>
<summary>目录 / Table of Contents</summary>

- [简体中文](#简体中文)
- [English](#english)

</details>

<a id="简体中文"></a>

## 简体中文

### 项目简介

这是一个只有 HTML、CSS 和图片资源的静态联系页面。页面提供中英文联系说明和微信二维码，不使用 JavaScript、Node.js、数据库、后端服务或第三方运行依赖。

在线页面：[https://chrysfu.github.io/github-profile-contact/](https://chrysfu.github.io/github-profile-contact/)

### 本地使用

克隆仓库：

```bash
git clone https://github.com/ChrysFu/github-profile-contact.git
cd github-profile-contact
```

可以直接用浏览器打开 `index.html`。如果浏览器或安全策略要求通过 HTTP 访问，可使用 Python 标准库启动本地服务器：

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

然后打开 [http://127.0.0.1:8000/](http://127.0.0.1:8000/)。项目没有安装、依赖下载或构建步骤。

### 项目结构

```text
github-profile-contact/
├── .nojekyll
├── index.html
└── assets/
    └── wechat-qrcode.jpg
```

### 自定义联系信息

复用页面时，请同时替换以下内容：

1. `assets/wechat-qrcode.jpg` 中的二维码。
2. `index.html` 中的标题、说明文字和图片替代文本。
3. 必要时调整 `<meta name="description">`。

> [!IMPORTANT]
> 二维码属于个人联系信息。公开部署前请确认图片和页面文字适合公开访问。

### GitHub Pages 部署

当前仓库使用 `main` 分支根目录部署 GitHub Pages，并启用 HTTPS。其他用户 Fork 后可在仓库的 **Settings > Pages** 中选择 **Deploy from a branch**，再选择 `main` 和 `/ (root)`。`.nojekyll` 会让静态文件保持原样发布。

### 验证

启动本地服务器后，确认页面标题、二维码和手机尺寸布局正常，并检查开发者工具中没有资源 404。由于项目是纯静态页面，不需要 Release 安装包；GitHub 的源码 ZIP/TAR.GZ 下载即可完整使用。

### 许可证

页面代码和文档采用 [MIT License](LICENSE)。`assets/wechat-qrcode.jpg` 不在 MIT 授权范围内，具体说明见 [Asset Notice](ASSET-NOTICE.md)。其他由使用者替换的个人内容，应由对应权利人确认授权范围。

<p align="right"><a href="#readme-top">返回顶部</a></p>

<a id="english"></a>

## English

### Overview

This is a static contact page made only from HTML, CSS, and an image asset. It provides bilingual contact guidance and a WeChat QR code without JavaScript, Node.js, a database, a backend service, or third-party runtime dependencies.

Live page: [https://chrysfu.github.io/github-profile-contact/](https://chrysfu.github.io/github-profile-contact/)

### Local use

Clone the repository:

```bash
git clone https://github.com/ChrysFu/github-profile-contact.git
cd github-profile-contact
```

Open `index.html` directly in a browser. If the browser or security policy requires HTTP, start a local server with the Python standard library:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open [http://127.0.0.1:8000/](http://127.0.0.1:8000/). The project has no installation, dependency-download, or build step.

### Project structure

```text
github-profile-contact/
├── .nojekyll
├── index.html
└── assets/
    └── wechat-qrcode.jpg
```

### Customize the contact details

When reusing the page, replace all of the following:

1. The QR code in `assets/wechat-qrcode.jpg`.
2. The heading, guidance text, and image alternative text in `index.html`.
3. The `<meta name="description">` value when appropriate.

> [!IMPORTANT]
> A QR code is personal contact information. Confirm that the image and page copy are suitable for public access before deployment.

### GitHub Pages deployment

The current repository deploys GitHub Pages from the root of the `main` branch with HTTPS enabled. After forking, another user can open **Settings > Pages**, select **Deploy from a branch**, and choose `main` with `/ (root)`. `.nojekyll` keeps the static files unchanged during publication.

### Validation

After starting the local server, confirm that the page title, QR code, and mobile layout render correctly, and that developer tools show no resource 404 errors. This is a static page and does not require a Release installer; GitHub source ZIP/TAR.GZ downloads contain everything required.

### License

The page code and documentation are licensed under the [MIT License](LICENSE). `assets/wechat-qrcode.jpg` is excluded from the MIT grant; see the [Asset Notice](ASSET-NOTICE.md). Other user-supplied personal content remains subject to authorization from its respective rights holder.

<p align="right"><a href="#readme-top">Back to top</a></p>
