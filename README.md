<div align="center">

# ⚡ WARP XSParvin | MASQUE Generator

**Cloudflare WARP · MASQUE · Xray · Multi-client configuration generator**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open_Generator-22c55e?style=for-the-badge&logo=githubpages)](https://xsparvin.github.io/warp-xsparvin/)
[![Telegram](https://img.shields.io/badge/Telegram-xsfilterrnet-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/xsfilterrnet)
[![GitHub](https://img.shields.io/badge/GitHub-xsparvin-181717?style=for-the-badge&logo=github)](https://github.com/xsparvin)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Workers-F38020?style=flat-square&logo=cloudflare)
![HTML](https://img.shields.io/badge/HTML-JavaScript-E34F26?style=flat-square&logo=html5)

[English](#english) · [فارسی](#persian)

</div>

---

<a id="english"></a>
## 🇬🇧 English

### Overview

WARP XSParvin is a browser-based configuration generator for Cloudflare WARP MASQUE, forked from [DarknessShade/Masque-Generator](https://github.com/DarknessShade/Masque-Generator). It provides a single-page interface for generating client-specific configurations without installing a separate generator.

MASQUE enables tunneling using HTTP-based protocols. This project prepares configuration files and links; it is not a VPN server and does not guarantee connectivity on every network.

**[🚀 Launch the generator](https://xsparvin.github.io/warp-xsparvin/)**

### Features

- Dark and light themes with saved preference.
- WARP key retrieval through multiple external APIs, automatic fallback and manual JSON import.
- HTTP/2 and HTTP/3 transport options where supported by the selected client.
- Configurable endpoints, ports, SNI, DNS, IPv4/IPv6 and node names.
- Generate up to 10 configurations; client-specific routing and advanced options.
- Copy, download and browser file sharing.
- Karing deep-link import and experimental Cloudflare Worker-assisted import for Hiddify and Clash.
- Responsive single-page interface hosted on GitHub Pages.

### Client compatibility

| Client | Output / import method |
| --- | --- |
| v2rayN, OneXray, PattN | Xray JSON; file import |
| v2rayNG, Happ, PattNG | Xray JSON; file import |
| Streisand | JSON; file import |
| Shadowrocket | MASQUE URI; copy/import |
| MahsaNG | MASQUE URI or JSON |
| Karing | `ulink://` deep link |
| V2Box | MASQUE URI |
| Hiddify | JSON; experimental temporary-link import |
| Throne | sing-box JSON; file import |
| Clash / Mihomo | YAML; experimental temporary-link import |

Output generation does not guarantee that every app version supports MASQUE or accepts the generated format. Direct import is not verified end-to-end. Other clients use copy, share or download as available.

### Quick start

1. Open the [generator](https://xsparvin.github.io/warp-xsparvin/).
2. Select **Generate new key**, or import valid WARP registration JSON manually.
3. Select your OS and client, then configure transport and endpoint settings.
4. Generate the configuration and use **Direct Import**, **Import / Share**, **Copy** or **Download** as available.
5. Open your client and test the connection. If automatic import fails, use manual import.

### Architecture and self-hosting

```mermaid
flowchart LR
    A[GitHub Pages] --> B[Browser generator]
    B --> C[External WARP key APIs]
    B --> D[Local config output]
    D --> E[Copy / Download / Share]
    D --> F[Optional Worker import]
    F --> G[Cloudflare KV]
    F --> H[Compatible client]
```

For static hosting, place `index.html` in the root of your repository and enable GitHub Pages from `main` / `(root)`. Worker-assisted import additionally requires a deployed Worker, a KV binding named `CONFIGS`, the correct allowed site origin, and the Worker URL in the HTML. The Worker is not required for local output generation.

### Privacy, limitations and troubleshooting

- WARP registration depends on external APIs; rate limits, network errors and service outages can prevent key retrieval. Retry later or use valid registration JSON.
- Treat private keys and generated configurations as secrets. Do not commit them to GitHub or post them publicly.
- Worker-assisted import sends the configuration, including its private key, to the configured Worker after confirmation. Temporary links are designed to expire after five minutes; anyone holding a valid link can retrieve its contents. Do not share these links. Expiration is not a guarantee of immediate physical deletion.
- Some clients may require a second tap to open the app, or manual import. Temporary links are not permanent subscriptions and cannot be refreshed after expiry.
- H3 requires UDP connectivity; try H2 where available if H3 fails. Review TLS verification settings before use.
- The project is independent and is not an official Cloudflare product. No connection or availability guarantee is provided.

---

<a id="persian"></a>
## 🇮🇷 فارسی

### معرفی پروژه

**WARP XSParvin** ابزار تحت وب ساخت کانفیگ Cloudflare WARP با پروتکل MASQUE است که بر پایه پروژه متن‌باز [Masque-Generator](https://github.com/DarknessShade/Masque-Generator) توسعه داده شده است. بدون نصب ابزار جداگانه می‌توانید کانفیگ متناسب با کلاینت خود تولید کنید.

**[🚀 ورود به سایت ساخت کانفیگ](https://xsparvin.github.io/warp-xsparvin/)**

### امکانات

- رابط کاربری روشن و تاریک با ذخیره تم انتخابی.
- دریافت کلید WARP از چند API با تلاش مجدد و امکان ورود دستی JSON.
- تنظیم H2 و H3، سرور، پورت، SNI، DNS و IPv4/IPv6 متناسب با کلاینت.
- ساخت حداکثر ۱۰ کانفیگ و تنظیمات مسیریابی و گزینه‌های پیشرفته.
- کپی، دانلود و اشتراک‌گذاری فایل کانفیگ.
- ایمپورت با لینک اختصاصی Karing و ایمپورت آزمایشی Hiddify و Clash به کمک Cloudflare Worker.

### راهنمای استفاده

۱. وارد سایت شوید و کلید WARP بسازید یا JSON معتبر ثبت کلید را وارد کنید.

۲. سیستم‌عامل و کلاینت خود را انتخاب کنید و تنظیمات دلخواه را انجام دهید.

۳. پس از تولید کانفیگ، از دکمه ایمپورت، کپی یا دانلود استفاده کنید.

۴. کانفیگ را در برنامه باز کرده و اتصال را آزمایش کنید. اگر ایمپورت مستقیم کار نکرد، از روش دستی استفاده کنید.

### نکات مهم و امنیت

کلاینت‌های قابل انتخاب در جدول انگلیسی بالا معرفی شده‌اند. پشتیبانی از خروجی یک برنامه به معنی تضمین اتصال یا ایمپورت مستقیم در تمام نسخه‌های آن نیست.

ساخت کلید به APIهای خارجی وابسته است و ممکن است با محدودیت درخواست یا قطعی مواجه شود. کلید خصوصی را منتشر نکنید. در ایمپورت مبتنی بر Worker، پس از تأیید کاربر، کانفیگ شامل کلید خصوصی به Worker ارسال می‌شود و لینک موقت با اعتبار طراحی‌شده پنج دقیقه ایجاد می‌شود. هر فرد دارای لینک معتبر می‌تواند کانفیگ را دریافت کند؛ این لینک برای اشتراک دائمی مناسب نیست.

---

## 🙏 Credits | تشکر و قدردانی

Special thanks to **[DarknessShade](https://github.com/DarknessShade)**, the original creator of **[Masque-Generator](https://github.com/DarknessShade/Masque-Generator)**, for sharing the original project with the open-source community. This fork builds upon that work; original authorship and license notices are retained.

با تشکر ویژه از **DarknessShade**، سازنده اصلی پروژه، بابت انتشار سورس و فراهم کردن امکان توسعه آن. این مخزن یک فورک توسعه‌یافته است و اعتبار ساخت پروژه اولیه متعلق به سازنده اصلی است.

Fork maintained by [XSParvin](https://github.com/xsparvin). Feedback and contributions are welcome through the repository's available contribution channels.

## 📜 License

MIT — see [LICENSE](LICENSE). Keep the original copyright and license notices when redistributing the project.

<div align="center">

[🌐 Live website](https://xsparvin.github.io/warp-xsparvin/) · [Telegram](https://t.me/xsfilterrnet) · [GitHub](https://github.com/xsparvin)

</div>
