# 《种山种水》隐私政策

**公开链接：** https://stockholm754-source.github.io/crazy-farmer-privacy/

- 适用游戏：《种山种水》（Zhong Shan Zhong Shui）Android 版、Windows 桌面版、网页版
- 开发者 / 运营者：stockholm
- 联系邮箱：2586659439@qq.com
- 更新 / 生效日期：2026-12-25
- 版本：v1.2

本仓库只做一件事：用 GitHub Pages 托管 `index.html`，为 TapTap 开发者后台的「隐私政策链接」提供一个长期可访问的 HTTPS 地址。

## 修订记录

- **v1.2（2026-12-25）**：配合游戏由《疯狂农场》更名为《种山种水》，同步更新页面标题、品牌名、正文中的游戏名称、政策版本及更新/生效日期。数据处理事实、运营主体与联系方式未变。
- v1.1（2026-12-24）：将名称统一为 TapTap 页面名《疯狂农场》。
- v1.0（2026-12-24）：首版。

## 内容依据

- 《种山种水》是纯单机游戏，无账号、无后端、无广告、无统计、无推送、无支付。
- Android APK（1.1.3）的 `AndroidManifest.xml` 不声明任何系统权限；游戏只从安装包内读取资源。
- Windows 桌面外壳拒绝所有系统权限请求；游戏只从本地 `hearthfield://game/` 读取资源。
- 游戏进度和设置只写入本地存储；导出 / 导入由玩家主动触发，在本机完成。
- 游戏内 `src/privacy-policy.ts` 的正文与本仓库 `index.html` 的 `article.policy-card` 保持同步，由本地修订稿的 `generate-game-module.mjs` 生成。

## 维护

- 页面正文只有 `index.html`，纯静态：无外部字体、脚本、图片；仅含一个调用浏览器打印的内联按钮脚本。
- 更新政策时，同时修改 `index.html` 中的版本、更新日期、生效日期和游戏内嵌正文，再发布到 `main`，GitHub Pages 会在 1–2 分钟内自动重建。
- 如果游戏以后增加联网、账号、统计、广告、支付等任何功能，或接入 SDK / 权限，必须先把本政策和游戏内协议改成与实际情况一致，再提交 TapTap 审核。

## 部署

1. GitHub 仓库：`stockholm754-source/crazy-farmer-privacy`（Public）
2. Pages：`main` 分支根目录，legacy 构建
3. 入口：`index.html`；`.nojekyll` 关闭 Jekyll 处理
