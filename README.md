# Forever QR

A free, 100% static, client-side QR code generator that runs entirely in your browser. No accounts, no subscriptions, no tracking, no expiring links, and no third-party requests at all: the QR engine ships inside the page, so a Wi-Fi password or a phone number never leaves your device.

**Live Demo:** [arielshaphir.github.io/Forever-QR](https://arielshaphir.github.io/Forever-QR/)

## Screenshots

| Desktop | Mobile |
| :---: | :---: |
| ![Forever QR Desktop](./Forever%20QR%20Desktop.PNG) | ![Forever QR Mobile](./Forever%20QR%20Mobile.jpg) |

## Why I Built This

At the NEWTECH expo, while I was working at Enercon Technologies, the QR codes marketing had paid for started pointing early in the day to a shoe chain in Germany instead of our site and products. Knowing that static QR codes can be generated for free and last forever, I wanted to build a clean, modern, zero-friction tool anyone can use without worrying about paywalls or broken redirects.

## Features

- **100% Static QR Codes:** Your data is encoded directly into the QR matrix. Once generated, the code cannot expire or be redirected.
- **Client-Side Only:** All QR generation and image exports happen locally in your browser with no backend server. The page makes no network requests: the QR engine is embedded, and a Content-Security-Policy meta tag blocks anything outbound.
- **10 Content Types:**
  - Website URL (with validation)
  - Plain text
  - Wi-Fi (WPA/WPA2/WPA3, WEP, Open, and hidden networks)
  - vCard 3.0 contact card (structured `N:` and `FN:` lines)
  - WhatsApp (with automatic country code and leading-zero normalization)
  - Email (`mailto:` with optional subject)
  - SMS (`smsto:` with message)
  - Phone number
  - Location (geo coordinates)
  - Calendar event (title, start, end, location)
- **Print-Ready Exports:** PNG, JPEG, WebP, vector SVG and a single-page PDF, at 256, 512, 1024, 2048 or 4096 px. Optional transparent background (PNG, WebP, SVG keep the alpha; JPEG and PDF flatten it onto the code's own background colour so a light-on-dark design still scans), and an optional caption frame drawn onto the raster exports and wrapped around the SVG. Every export keeps a quiet zone of at least four modules, computed from the module count rather than a fixed percentage.
- **Customization & Readability:**
  - Module shapes (`square`, `rounded`, `extra-rounded`, `dots`, `classy-rounded`), corner frames (`square`, `extra-rounded`, `circle`), corner centres (`square`, `circle`), a separate corner colour, and a linear or radial gradient body colour
  - Five style presets (Classic, Ocean, Midnight, Candy, Forest)
  - Built-in WCAG contrast checking against the worst of the active colours: an unreadable combination blocks the download, and a light-on-dark or light-on-transparent combination warns you to test-scan first
  - Optional center logo, either an upload (PNG / JPEG / WebP, size-checked from the file header before decoding) or one of ten built-in icons drawn from inline SVG. Adding a logo locks error correction to Level H.
- **Link API for AI Agents and Scripts:** A URL can build and render a complete code with no clicks. Parameters go in the URL fragment, so they are never sent to a server or written to an access log. A requested download still needs a click: the page outlines that format, explains that the link asked for it, and never saves a file on its own. The page also names what the link is carrying and offers a button that removes the fragment from the address bar.
- **Responsive Design:** Built to work cleanly on both phone and desktop.

## Link API

Append parameters after `#`, not `?`. The fragment is never sent in a request, so a password or a phone number in a link is not exposed to any server or access log. That keeps it off servers; it does not make the link a safe place for a password. The fragment stays in the address bar, in this browser's history, in bookmarks and in any synced or shared tab, and it is captured by a screenshot. The page names what the link is carrying and offers a button that removes the fragment from the address bar once the code is made. Values are URI-encoded; a literal `#` inside a value (a colour) is written `%23`. Free-text values are used exactly as given, leading and trailing spaces included.

```
https://arielshaphir.github.io/Forever-QR/#type=wifi&ssid=Office&pass=secret&auth=WPA&shape=rounded&grad=linear&g1=%230f172a&g2=%230369a1
```

| Parameter | Meaning |
| :--- | :--- |
| `type` | `url` \| `text` \| `wifi` \| `vcard` \| `whatsapp` \| `email` \| `sms` \| `phone` \| `geo` \| `event` |
| `url`, `text` | Content for `type=url` and `type=text` |
| `ssid`, `pass`, `auth`, `hidden` | Wi-Fi name, password, `WPA` (default) or `nopass`, and `1` for a hidden network |
| `name`, `phone`, `email` | vCard fields; `phone` is also used by the WhatsApp and phone types, `email` by the email type |
| `cc`, `to`, `subject`, `msg` | WhatsApp country code; email, SMS or phone target; email subject; SMS message |
| `lat`, `lng` | Location for `type=geo` |
| `title`, `start`, `end`, `loc` | Calendar event fields, dates as `YYYY-MM-DDTHH:MM` |
| `shape`, `frame`, `center` | `square` \| `rounded` \| `extra-rounded` \| `dots` \| `classy-rounded`; `square` \| `extra-rounded` \| `dot`; `square` \| `dot` |
| `fg`, `bg`, `eye`, `grad`, `g1`, `g2` | Colours as `#rrggbb`; `eye` also accepts `same`; `grad` is `linear`, `radial` or `off` |
| `preset` | `classic` \| `ocean` \| `midnight` \| `candy` \| `forest` |
| `caption`, `size`, `transparent`, `format` | Caption text; export size 256–4096; `1` for a transparent background; `png`, `jpeg`, `webp`, `svg` or `pdf` to offer that download as a button (it never downloads automatically) |

The same contract is published as machine-readable `forever-qr-api` and `forever-qr-api-example` meta tags in the page head.

## Tech Stack

- Vanilla HTML, CSS, and JavaScript (zero build step, one file)
- [`qr-code-styling`](https://github.com/kozakdenys/qr-code-styling) (MIT License) for Canvas and SVG rendering, embedded in the page
- Icon glyphs from [Tabler Icons](https://tabler-icons.io) (MIT License), inlined as SVG paths
- Deployed as static assets on **GitHub Pages**

## Privacy & Transparency

Because this is a purely client-side application, you can inspect the full source code directly in your browser using View Source or DevTools. No QR payloads (such as Wi-Fi passwords or contact details) are ever sent to a backend server, and the link API keeps its parameters in the URL fragment so they never appear in a request. Fragment links stay in browser history, in bookmarks and in synced or shared tabs, and a screenshot captures them, so they should be handled like the secrets they may contain: a link is a way to deliver a code, not a safe place to store a password. There is no analytics, no cookie, and no third-party request anywhere in the page.

## License

Released under the [MIT License](LICENSE).
