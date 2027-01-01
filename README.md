# Forever QR

[![License: MIT](https://img.shields.io/badge/license-MIT-0f172a?style=flat-square&logo=opensourceinitiative&logoColor=white)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/deployed-GitHub%20Pages-14a5e8?style=flat-square&logo=githubpages&logoColor=white)](https://arielshaphir.github.io/Forever-QR/)
[![Client-side only](https://img.shields.io/badge/100%25-client--side-13b7a6?style=flat-square&logo=javascript&logoColor=white)](#privacy--transparency)

A free, 100% static, client-side QR code generator that runs entirely in your browser. No accounts, no subscriptions, no tracking, and no expiring links.

**Live Demo:** [arielshaphir.github.io/Forever-QR](https://arielshaphir.github.io/Forever-QR/)

## Screenshots


| Desktop | Mobile |
| :---: | :---: |
| ![Forever QR Desktop](./Forever%20QR%20Desktop.PNG) | <img src="./Forever%20QR%20Mobile.jpg" width="220" alt="Forever QR Mobile" /> |

## Why I Built This

At the NEWTECH expo, while I was working at Enercon Technologies, the QR codes marketing had paid for started pointing early in the day to a shoe chain in Germany instead of our site and products. Knowing that static QR codes can be generated for free and last forever, I wanted to build a clean, modern, zero-friction tool anyone can use without worrying about paywalls or broken redirects.

## Features

- **100% Static QR Codes:** Your data is encoded directly into the QR matrix. Once generated, the code cannot expire or be redirected.
- **Client-Side Only:** All QR generation and image exports happen locally in your browser with no backend server.
- **5 Supported Content Types:**
  - Website URL (with validation)
  - Wi-Fi (WPA/WPA2/WPA3, WEP, Open, and hidden networks)
  - vCard (Contact card with proper formatting)
  - WhatsApp (with automatic country code and leading-zero normalization)
  - Email (`mailto:` with optional subject and body)
- **Print-Ready Exports:** Download high-resolution PNG (1024px) or vector SVG files.
- **Customization & Readability:**
  - Five module styles (`square`, `rounded`, `extra-rounded`, `dots`, `classy-rounded`)
  - Corner frame (square, extra rounded, circle) and corner center (square, circle) styles, plus an optional separate corner color
  - Solid body color or a linear/radial gradient, with WCAG contrast checking on every color in use
  - Optional center logo upload, or one of ten built-in generic icons (Tabler Icons, MIT; no brand marks); either one locks error correction to Level H for scannability
- **Responsive Design:** Built to work cleanly on both phone and desktop.

## Tech Stack

- Vanilla HTML, CSS, and JavaScript (zero build step)
- [`qr-code-styling`](https://github.com/kozakdenys/qr-code-styling) (MIT License) for Canvas and SVG rendering
- Deployed as static assets on **GitHub Pages**

## Privacy & Transparency

Because this is a purely client-side application, you can inspect the full source code directly in your browser using View Source or DevTools. No QR payloads (such as Wi-Fi passwords or contact details) are ever sent to a backend server.

## License

Released under the [MIT License](LICENSE).
