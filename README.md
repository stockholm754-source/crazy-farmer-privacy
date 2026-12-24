# 《疯狂农民》隐私政策

**公开链接：** https://stockholm754-source.github.io/crazy-farmer-privacy/

- 适用游戏：《疯狂农民》（Crazy Farmer）Android 版、Windows 桌面版、网页版
- 开发者 / 运营者：stockholm
- 联系邮箱：2586659439@qq.com
- 生效日期：2026-12-24
- 版本：v1.0

本仓库只做一件事：用 GitHub Pages 托管 `index.html`，为 TapTap 开发者后台的「隐私政策链接」提供一个长期可访问的 HTTPS 地址。

## 内容依据

- 《疯狂农民》是纯单机游戏，无账号、无后端、无广告、无统计、无推送、无支付。
- Android APK（v1.1.1）的 `AndroidManifest.xml` 不声明任何系统权限；`aapt2 dump permissions` 只输出包名。
- Windows 桌面外壳拒绝所有系统权限请求；游戏只从本地 `hearthfield://game/` 读取资源。
- 源码中的 `fetch()` 只读取安装包内的本地音频；游戏进度和设置只写入本地 `localStorage`。
- 存档导出 / 导入由玩家主动触发，使用系统文件选择器，全程在本机完成。

## 维护

- 页面正文只有 `index.html`，纯静态：无外部字体、脚本、图片；仅含一个调用浏览器打印的内联按钮脚本。
- 更新政策时，同时修改 `index.html` 中的版本、更新日期和生效日期，推送到 `main`，GitHub Pages 会在 1–2 分钟内自动重建。
- 如果游戏以后增加联网、账号、统计、广告、支付等任何功能，或接入 SDK / 权限，必须先把本政策和游戏内协议改成与实际情况一致，再提交 TapTap 审核。

## 部署

1. GitHub 仓库：`stockholm754-source/crazy-farmer-privacy`（Public）
2. Pages：`main` 分支根目录，legacy 构建
3. 入口：`index.html`；`.nojekyll` 关闭 Jekyll 处理
4. 线上验证（2026-12-24）：HTTP 200；桌面 1440×1000、手机 390×844 均无横向溢出、无控制台报错，页面不加载外部字体 / 脚本 / 图片。
5. 本地 `qa/` 保存验证脚本、报告与截图。
