# 个人学术主页（GitHub Pages）启动包

这是一个简洁的英文个人学术主页模板，采用 Jekyll + GitHub Pages，使用 GitHub Actions 自动部署。

## 1. 创建 GitHub 仓库

1. 登录 GitHub。
2. 点击 New repository。
3. 仓库名称必须是 `你的GitHub用户名.github.io`，例如 `yiyangli.github.io`。
4. 选择 Public，创建仓库。

## 2. 上传本启动包中的文件

将压缩包解压，把其中所有文件和文件夹上传到新仓库的根目录（不要把整个外层文件夹再套一层）。
提交到 `main` 分支。

## 3. 修改网站配置

编辑 `_config.yml`：
- `title` 改成你希望展示的英文姓名
- `description` 改成你的研究方向
- `url` 改成 `https://你的GitHub用户名.github.io`

然后编辑：
- `index.md`：个人简介、研究方向、教育背景、邮箱
- `publications.md`：正式发表论文及 DOI
- `research.md`：研究主题
- `cv.md`：简历内容及 PDF 链接

请勿公开未获准公开的数据、审稿意见、未发表论文全文或个人隐私信息。

## 4. 开启 GitHub Pages

进入仓库 Settings → Pages，在 Build and deployment 的 Source 中选择 **GitHub Actions**。

随后进入 Actions 标签页，等待 `Deploy Jekyll site to GitHub Pages` 工作流完成。成功后网站地址为：

`https://你的GitHub用户名.github.io`

首次部署可能需要几分钟。

## 5. 后续更新

直接在 GitHub 网页端编辑 Markdown 文件并 Commit changes，Actions 会自动重新部署。

## 6. 域名

目前先使用免费的 `username.github.io` 地址。以后购买域名时，再在仓库 Settings → Pages 中配置 Custom domain，并按 GitHub 指引设置 DNS。

## 目录结构

```text
.
├── .github/workflows/pages.yml
├── _config.yml
├── _layouts/default.html
├── assets/css/style.css
├── index.md
├── publications.md
├── research.md
├── cv.md
└── README_CN.md
```
