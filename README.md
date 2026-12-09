# AniVPN

<img src="assets/anivpn.png" alt="AniVPN" width="88" height="88">

**Manage your VPN profiles and choose how your traffic connects.**

[English](README.md) · [فارسی](README.fa.md) · [Русский](README.ru.md) · [简体中文](README.zh-CN.md)

[Download for Windows](https://github.com/pesarakloo/AniVPN/releases/latest) · [Official website](https://anivpn.net/) · [Chrome Web Store](https://chromewebstore.google.com/detail/lifddnekhjaikimaajejkdbhfnifpcoo)

AniVPN is AniSoft’s VPN client platform. The desktop app lets you import and manage your own profiles and subscriptions, compare connection latency, and choose between the Windows system proxy and a TUN connection. You’ll need a working profile link or direct HTTPS subscription from your provider.

## Apps and downloads

| Platform | Availability | Where to get it |
| --- | --- | --- |
| Windows 10 and 11 **(x64)** | Available as a standalone desktop app | [GitHub Releases](https://github.com/pesarakloo/AniVPN/releases) · [Website downloads](https://anivpn.net/#downloads) |
| Google Chrome on Windows and macOS | Available as AniVPN for Chrome | [Chrome Web Store](https://chromewebstore.google.com/detail/lifddnekhjaikimaajejkdbhfnifpcoo) · [Extension repository](https://github.com/pesarakloo/AniVPN-for-chrome#readme) |
| Android | Coming soon | [Product updates](https://t.me/anivpn) |
| iOS | Coming soon | [Product updates](https://t.me/anivpn) |

### Install on Windows

1. Open the [latest Windows release](https://github.com/pesarakloo/AniVPN/releases/latest) and download the Windows x64 `.exe` under **Assets**. The official site also offers the [installer and a ZIP download](https://anivpn.net/#downloads). If you select ZIP, extract it and run the enclosed installer.
2. Compare the installer’s SHA-256 with the value on its release page. In PowerShell, run the command below from the download folder, using the filename you downloaded.

   ```powershell
   Get-FileHash .\AniVPN-0.1.1-Windows-x64-Setup.exe -Algorithm SHA256
   ```

3. Run the installer and follow its prompts. Windows may show a publisher warning for the unsigned installer. The setup includes Xray and Wintun and offers a desktop shortcut.
4. Open **AniVPN** from the Start menu or the desktop shortcut. The interface supports English, Persian, Russian, and Simplified Chinese.

## Add a profile and connect

1. Open **Add**. Paste a VLESS, VMess AEAD, Shadowsocks, Trojan, or Hysteria2 link and add it, or enter your provider’s direct HTTPS subscription URL.
2. Open **Manage** to edit a profile’s fields manually, refresh a subscription, or run HTTPS latency tests on one profile or a batch.
3. Select a profile and the connection mode, then choose **Connect**. Use **Disconnect** to end the connection. Closing the window keeps the app running in the Windows notification area.

| Mode | Traffic it handles | When to choose it |
| --- | --- | --- |
| **System Proxy** | Applications that follow Windows proxy settings | Start here for apps that use the system proxy. AniVPN restores the previous proxy settings on disconnect. |
| **TUN** | Traffic routed through the Wintun virtual adapter | Use when you want to route an app that does not use the system proxy. Windows may ask for administrator approval. |

Use the split-tunneling settings to send selected domains and IP addresses directly. If a connection fails, check that your subscription is current, run a latency test on the selected profile, and confirm the connection mode suits the affected application.

## AniVPN for Chrome

The extension connects your Chrome browser on Windows or macOS using profiles and subscriptions. It supports Chrome 116 or later and uses its own local companion app. Install from the [Chrome Web Store](https://chromewebstore.google.com/detail/lifddnekhjaikimaajejkdbhfnifpcoo), then open **Setup** in the extension and follow the instructions for your operating system. The separate extension repository has a [step-by-step guide](https://github.com/pesarakloo/AniVPN-for-chrome#installation) and [extension releases](https://github.com/pesarakloo/AniVPN-for-chrome/releases).

## Windows release history

| Version | Changes |
| --- | --- |
| [v0.1.1](release-notes/v0.1.1.md) | TUN fixes, a revised installer, manual profile editing, clipboard fixes, a fixed-size window, and updated branding |
| [v0.1.0](release-notes/v0.1.0.md) | Initial Windows app with System Proxy, TUN, subscriptions, and HTTPS latency tests |

## Help and credits

Visit the [official setup guide](https://anivpn.net/#guide) or use the [contact form](https://anivpn.net/contact). For connection issues, include your AniVPN and Windows versions, the connection mode, and the error message. Keep profile links and subscription URLs private. See [@anivpn on Telegram](https://t.me/anivpn) for product updates.

Designed and developed by [AniSoft](https://anisoft.ir/). The Windows installer includes [Xray-core](https://github.com/XTLS/Xray-core) and [Wintun](https://www.wintun.net/).
