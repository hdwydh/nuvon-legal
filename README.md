# Nuvon Legal · GitHub Pages

Nuvon 的隐私政策与支持页，纯静态 HTML + CSS，无构建、无后端、无统计脚本。
中文与 English 在同一页，顶部可跳转到对应语言段落。

## 地址

站点托管为 GitHub Pages 项目站点：

| 页面 | 地址 |
| --- | --- |
| 首页 | `https://hdwydh.github.io/nuvon-legal/` |
| 隐私政策 | `https://hdwydh.github.io/nuvon-legal/privacy/` |
| 支持 | `https://hdwydh.github.io/nuvon-legal/support/` |

> 仓库 `hdwydh/nuvon-legal` 已创建，本目录内容已上传到 `main`。
> GitHub Pages 尚待仓库维护者在 **Settings → Pages** 启用；配置完成前这些 URL 还不会生效。

## 文件

```text
legal-site/
├── index.html           # 入口
├── privacy/index.html   # 隐私政策（中文 / English）
├── support/index.html   # 支持与 FAQ（中文 / English）
├── assets/style.css     # 共用样式（Nuvon 深色 + 品牌紫）
├── assets/icon.png      # App 图标（由 doc/branding 的主图标缩放）
└── .nojekyll            # 关闭 Jekyll 处理
```

隐私政策与支持页的可发布文案以本目录的 HTML 为准；
App Store 文案与提审信息在 [`doc/release/app-store-metadata.json`](../doc/release/app-store-metadata.json)。

## 本地预览

```bash
cd legal-site
python3 -m http.server 8765

# 浏览器打开
# http://127.0.0.1:8765/
# http://127.0.0.1:8765/privacy/
# http://127.0.0.1:8765/support/
```

## 更新站点内容

以后修改隐私政策或支持页后，重新上传到已有仓库：

```bash
git clone git@github.com:hdwydh/nuvon-legal.git /tmp/nuvon-legal
cp -R legal-site/. /tmp/nuvon-legal/
cd /tmp/nuvon-legal
git add -A
git commit -m "Add Nuvon privacy policy and support pages"
git push origin main
```

## 启用 GitHub Pages

在仓库 **Settings → Pages**：Build and deployment → Source 选 **Deploy from a branch**，
Branch 选 `main` / `/(root)`，保存并等待部署。

部署后直接访问两个 URL，确认 HTTPS、手机宽度排版与 `mailto:` 链接正常。
再把这两个 URL 填到：

- App Store Connect → App 信息 → Privacy Policy URL / Support URL
- App Store Connect → TestFlight → Test Information → Privacy Policy URL
- `doc/release/app-store-metadata.json` / `app-store-connect-fill-sheet.md` 中的地址；
  App 内「设置 → 关于」的隐私政策 / 支持与反馈入口代码已经写好，URL 生效后即可使用。

## 说明

- 支持邮箱：`hdwydh@outlook.com`，来自仓库 Git 配置与同账号 App 的支持页。
- 页面不包含任何 App 用户数据；这里是公开的静态文案，不存放 App 源码、证书或密钥。
- 隐私政策生效日期与支持页更新日期为 `2026-12-19`。
- 基于当前 1.0.0 代码状态撰写：无账号、无广告、无第三方分析 SDK、无服务器；
  StoreKit 商店入口当前隐藏；本地通知与实时活动为可选项；备份 JSON 由用户主动导出。
