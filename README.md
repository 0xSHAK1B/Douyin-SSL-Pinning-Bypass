<div align="center">

<img src="assets/banner_douyin.svg" alt="Douyin SSL Pinning Bypass for Android — intercept and decrypt the private HTTPS API" width="100%">

<br>

### Intercept, capture & reverse-engineer Douyin's HTTPS traffic on Android — no root · 2026

<br>

[![Download APK](https://img.shields.io/badge/⬇_DOWNLOAD_APK-38bdf8?style=for-the-badge&logo=android&logoColor=white)](../../releases/latest)
[![Telegram](https://img.shields.io/badge/Chat_on_Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MUH4MM4DSH4KIB)

![Android](https://img.shields.io/badge/Android_10--15+-3DDC84?style=flat-square&logo=android&logoColor=white)
![ARM64](https://img.shields.io/badge/arm64--v8a-blue?style=flat-square)
![armeabi](https://img.shields.io/badge/armeabi--v7a-blue?style=flat-square)
![Root](https://img.shields.io/badge/Root-Not_Required-brightgreen?style=flat-square)
![No Frida](https://img.shields.io/badge/No_Frida_·_No_Hooks-success?style=flat-square)

🔓 Pinning defeated&nbsp;&nbsp;·&nbsp;&nbsp;🧬 x-argus / x-gorgon&nbsp;&nbsp;·&nbsp;&nbsp;🎬 Video CDN&nbsp;&nbsp;·&nbsp;&nbsp;⚙️ 32-bit + 64-bit

<img width="1131" height="650" alt="image" src="https://github.com/user-attachments/assets/cfcb6984-6db1-4d5c-b0b3-f996e6f66ff1" />


_Live capture — Douyin Android API intercepted in cleartext on a modern Android version._

</div>

> [!TIP]
> **Download the patched APK** from the **[Releases](../../releases/latest)** section — or message me on **[Telegram](https://t.me/MUH4MM4DSH4KIB)** for the newest build or another version.

---

# Douyin SSL Pinning Bypass for Android

## ✨ Why This Build

| | |
|:--|:--|
| ⚙️ **Dual-ABI — 32-bit *and* 64-bit** | Patches **`arm64-v8a` AND `armeabi-v7a`** — most bypasses are 64-bit only |
| 🧬 **Signing headers in the clear** | `x-argus`, `x-gorgon`, `x-ladon`, `x-khronos` visible unencrypted |
| 🧩 **Clean static patch** | Verifier bytes patched in the app's own libraries — **no root, no Frida**, nothing hooking at runtime |
| 📱 **No root** | Runs on stock devices — no system changes, no Magisk |


---

## 📦 Build

| App | Package | Version | ABIs |
|:----|:--------|:-------:|:----:|
| **Douyin / 抖音** | `com.ss.android.ugc.aweme` | `41.8.0` | `arm64-v8a` · `armeabi-v7a` |

---

## 🎯 What You Can Capture

Full visibility into ByteDance's private API surface:

| Surface | Exposed in cleartext |
|:--------|:---------------------|
| 🔐 **Login & auth** | passport / send-code / OTP, session tokens, account endpoints |
| 🧬 **Signing headers** | `x-argus`, `x-gorgon`, `x-ladon`, `x-khronos` encryption parameters |
| 🛡️ **Device & risk** | device registration, device-token signing, integrity payloads |
| 🎯 **Recommend feed (推荐)** | the API requests behind the For-You algorithm |
| 🎬 **Video delivery** | CDN URLs, quality negotiation (Cronet/TTNet), caching |
| 🔍 **Search & discovery** | search queries, hashtag/topic lookups, trending endpoints |
| ⬆️ **Upload pipeline** | video upload, metadata submission, processing callbacks |
| 📡 **Live (直播)** | webcast config, stream-key delivery, gift & chat endpoints |
| 🛒 **E-commerce (抖音电商)** | product listings, cart, checkout, pay flows |
| 📊 **Analytics & telemetry** | session tracking, device telemetry, A/B assignments |

---

## ⚙️ Requirements

**Android 10–15+** on an ARM device (`arm64-v8a` or `armeabi-v7a` — virtually all phones and tablets), plus a MITM proxy — [Burp Suite](https://portswigger.net/burp), [mitmproxy](https://mitmproxy.org/), [Reqable](https://reqable.com), or [ProxyPin](https://github.com/wanghongenpin/proxypin).

> [!NOTE]
> **No root required** — install the patched APK and go (rooted devices work too). On emulators (Nox / LDPlayer / MEmu / BlueStacks), enable **ARM translation** — this APK ships ARM native libraries, so x86/x86_64 emulators need the translation layer. If Douyin crashes on launch, enable ARM translation and reinstall.

---

## 🚀 Setup

1. **Uninstall** the official Douyin app *(signatures conflict)*.
2. **Download** the patched APK from [Releases](../../releases/latest) and **install** it.
3. **Trust your proxy CA** — **Settings → Security → Encryption & credentials → Install a certificate → CA certificate**.
4. **Set the Wi-Fi proxy** — **Settings → Wi-Fi → (network) → Proxy → Manual** → your PC's IP and port.
5. **Launch Douyin** — browse, search, or go live, and watch decrypted HTTPS stream into your proxy in real time.

> [!WARNING]
> Install the proxy CA **before** first launch — or **force-stop and relaunch** after installing it — otherwise traffic won't appear.

---

<div align="center">

## 💼 Need a Custom Bypass?

**Custom SSL pinning bypass · private-API mapping · automated patching scripts · full reverse-engineering** — for any Android or iOS app.

[![Request Custom Work](https://img.shields.io/badge/Message_me_on_Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MUH4MM4DSH4KIB)

</div>

> [!IMPORTANT]
> Custom work is for apps **you own or are explicitly authorized to test**. I don't take work aimed at defeating another company's fraud, payment or hardware-attestation protections for unauthorized use.

---

> [!NOTE]
> **Disclaimer** — For educational and security-research purposes only. Not affiliated with, endorsed by, or connected to Douyin or ByteDance. All trademarks belong to their respective owners. Only analyze traffic on accounts and devices you own or are authorized to test. Provided "as is", without warranty of any kind.

---

## 🔗 Related Projects

| App | Platform | Repository |
|-----|----------|------------|
| TikTok | Android | [TikTok SSL Pinning Bypass](https://github.com/0xSHAK1B/TIKTOK-SSL-Pinning-Bypass) |
| Facebook | Android | [Facebook SSL Pinning Bypass](https://github.com/0xSHAK1B/Facebook-SSL-Pinning-Bypass) |
| Instagram | Android | [Instagram SSL Pinning Bypass](https://github.com/0xSHAK1B/Instagram-SSL-Pinning-Bypass) |
| Threads | Android | [Threads SSL Pinning Bypass](https://github.com/0xSHAK1B/Threads-SSL-Pinning-Bypass) |
| Meta Business Suite | Android | [Meta Business Suite SSL Pinning Bypass](https://github.com/0xSHAK1B/Meta-Business-Suite-SSL-Pinning-Bypass) |
| Messenger | Android | [Messenger SSL Pinning Bypass](https://github.com/0xSHAK1B/Messenger-SSL-Pinning-Bypass) |
| X (Twitter) | Android | [Twitter SSL Pinning Bypass](https://github.com/0xSHAK1B/Twitter-SSL-Pinning-Bypass) |

---

<div align="center">

## 💖 Support This Project

If this saved you time or helped your research, please **⭐ star the repo** — it helps others find it and keeps the builds coming.

| Currency | Address |
|:---------|:--------|
| **BTC** | `131NaAJooX2XYq5QUFmKsTuLQXcGNayYPJ` |
| **ETH** | `0xea9a566a5123c3a1b8d60f8bdd845835716668f0` |
| **USDT (TRC-20)** | `THssAZhUQEEsw15211rAaRLGRjSWXMX4PW` |

<br>

**📬 Newest builds · support · custom work**

[![Telegram](https://img.shields.io/badge/@MUH4MM4DSH4KIB-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MUH4MM4DSH4KIB)

⭐ **Star the repo if it helped your research!**

</div>
