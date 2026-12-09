# AniVPN

<img src="assets/anivpn.png" alt="AniVPN" width="88" height="88">

**管理 VPN 配置，自由选择流量的连接方式。**

[English](README.md) · [فارسی](README.fa.md) · [Русский](README.ru.md) · [简体中文](README.zh-CN.md)

[下载 Windows 版](https://github.com/pesarakloo/AniVPN/releases/latest) · [官方网站](https://anivpn.net/?lang=zh-CN) · [Chrome 应用商店](https://chromewebstore.google.com/detail/lifddnekhjaikimaajejkdbhfnifpcoo)

AniVPN 是 AniSoft 的 VPN 客户端平台。Windows 应用支持导入和管理配置与订阅、比较连接延迟，以及在系统代理和 TUN 模式之间切换。连接前，请准备服务商提供的有效配置链接或可直接访问的 HTTPS 订阅地址。

## 应用与下载

| 平台 | 发布状态 | 获取方式 |
| --- | --- | --- |
| Windows 10 和 11 **(x64)** | 独立桌面应用已发布 | [GitHub 发布页](https://github.com/pesarakloo/AniVPN/releases) · [官网下载](https://anivpn.net/?lang=zh-CN#downloads) |
| Windows 和 macOS 上的 Google Chrome | AniVPN for Chrome 扩展已发布 | [Chrome 应用商店](https://chromewebstore.google.com/detail/lifddnekhjaikimaajejkdbhfnifpcoo) · [扩展仓库](https://github.com/pesarakloo/AniVPN-for-chrome/blob/main/README.zh-CN.md) |
| Android | 即将推出 | [项目动态](https://t.me/anivpn) |
| iOS | 即将推出 | [项目动态](https://t.me/anivpn) |

### 在 Windows 上安装

1. 打开 [Windows 最新版](https://github.com/pesarakloo/AniVPN/releases/latest)，在 **Assets** 中下载 x64 安装程序（`.exe`）。[官网下载页](https://anivpn.net/?lang=zh-CN#downloads)也提供安装程序和 ZIP 压缩包。下载 ZIP 后，请先解压，再运行其中的安装程序。
2. 将安装程序的 SHA-256 校验值与对应发布页上的值进行比较。在下载文件所在目录打开 PowerShell，运行以下命令，并使用实际下载的文件名。

   ```powershell
   Get-FileHash .\AniVPN-0.1.1-Windows-x64-Setup.exe -Algorithm SHA256
   ```

3. 运行安装程序并按照提示完成安装。安装程序未进行数字签名，Windows 可能会显示有关发布者的提示。安装包内置 Xray 和 Wintun，安装时可选择创建桌面快捷方式。
4. 从「开始」菜单或桌面快捷方式打开 **AniVPN**。界面支持简体中文、英语、波斯语和俄语。

## 添加配置并连接

1. 在添加页面粘贴并导入 VLESS、VMess AEAD、Shadowsocks、Trojan 或 Hysteria2 链接，或添加服务商提供的可直接访问的 HTTPS 订阅地址。
2. 在管理页面可手动编辑配置字段、刷新订阅，也可对单个或多个配置进行 HTTPS 延迟测试。
3. 选择配置和连接模式，然后连接。结束会话时请在应用中断开连接。关闭窗口后，应用会继续在 Windows 系统托盘中运行。

| 模式 | 流量范围 | 适用场景 |
| --- | --- | --- |
| **System Proxy（系统代理）** | 使用 Windows 系统代理设置的应用流量 | 适合支持系统代理的应用。断开后，AniVPN 会恢复原有的代理设置。 |
| **TUN** | 通过 Wintun 虚拟网卡转发的流量 | 可用于转发不使用系统代理的应用流量。Windows 可能会提示授予管理员权限。 |

在分流设置中，可以让指定域名和 IP 地址的流量直接连接。连接失败时，请检查订阅是否有效，对所选配置进行延迟测试，并确认连接模式适合需要联网的应用。

## AniVPN for Chrome

扩展可在 Windows 和 macOS 上使用您的配置和订阅，为 Chrome 浏览器提供代理连接。需要 Chrome 116 或更高版本及扩展专用的本地配套程序。请从 [Chrome 应用商店](https://chromewebstore.google.com/detail/lifddnekhjaikimaajejkdbhfnifpcoo)安装扩展，再打开扩展的设置向导，按操作系统完成安装。[简体中文指南](https://github.com/pesarakloo/AniVPN-for-chrome/blob/main/README.zh-CN.md) · [扩展版本](https://github.com/pesarakloo/AniVPN-for-chrome/releases)

## Windows 版本历史

| 版本 | 更新内容 |
| --- | --- |
| [v0.1.1](release-notes/v0.1.1.md) | 修复 TUN 和粘贴问题，改进安装程序，新增手动编辑配置，固定窗口大小并更新品牌视觉 |
| [v0.1.0](release-notes/v0.1.0.md) | 首个 Windows 版本，支持系统代理、TUN、订阅管理和 HTTPS 延迟测试 |

## 帮助与致谢

查看[官网安装指南](https://anivpn.net/?lang=zh-CN#guide)，或使用[联系表单](https://anivpn.net/contact?lang=zh-CN)反馈问题。请附上 AniVPN 和 Windows 的版本、连接模式及错误信息，并妥善保管个人配置链接和订阅地址。项目动态见 [Telegram 频道 @anivpn](https://t.me/anivpn)。

由 [AniSoft](https://anisoft.ir/) 设计和开发。Windows 安装包内置 [Xray-core](https://github.com/XTLS/Xray-core) 和 [Wintun](https://www.wintun.net/)。
