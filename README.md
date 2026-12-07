<div align="center">

<img src="public/favicon.svg" width="88" height="88" alt="alfaVIN logo" />

# alfaVIN

**Alfa Romeo VIN decoder: type a VIN and get the car's full factory build sheet.**

Engine, transmission, colours, assembly plant, packages, options and original MSRP, read from the official window sticker.

[![Live demo](https://img.shields.io/badge/live%20demo-try%20it-c8102e?style=for-the-badge)](https://gtsulaia09.github.io/alfaVIN/)

![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-f7df1e?logo=javascript&logoColor=black)
![Hono](https://img.shields.io/badge/Hono-API-e36002?logo=hono&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-f38020?logo=cloudflare&logoColor=white)
![PDF.js](https://img.shields.io/badge/PDF.js-parsing-1a1a1a)

[Features](#-features) · [How it works](#-how-it-works) · [Quick start](#-quick-start) · [Project layout](#-project-layout)

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🔍 Decode
- **Modern US-market Alfa Romeo VINs** (Giulia, Stelvio, Tonale)
- **Vehicle specs:** model year, model and trim, engine, transmission
- **Build details:** exterior and interior colours, upholstery, assembly plant, engine and gearbox origin
- **Pricing:** base price, every package and option with its price, destination charge, total MSRP

</td>
<td width="50%" valign="top">

### 🧾 Report
- Equipment grouped by category: performance, safety, interior, exterior
- Warranty terms as printed on the sticker
- Dark, glassy interface that works on phones and desktops
- SEO-ready: meta tags, `robots.txt`, `sitemap.xml`, privacy and terms pages

</td>
</tr>
</table>

---

## ⚙️ How it works

```text
 Browser ──► GET /api/vin/:vin ──► Cloudflare Worker (Hono)
                                     │
                                     ├─► downloads the official window-sticker PDF
                                     ├─► extracts the text with PDF.js
                                     ├─► parses specs, packages, options and prices
                                     └─► returns JSON (cached for 24 h)
```

The **GitHub Pages demo** is static, so it cannot fetch the sticker PDF from another site. It shows one clearly labelled sample report for any VIN instead (`public/demo.js`). Live decoding runs on the Worker.

---

## 🚀 Quick start

> **Requires** Node.js 18+ and a free Cloudflare account (only for deploying).

```bash
git clone https://github.com/gtsulaia09/alfaVIN.git
cd alfaVIN
npm install
npm run dev        # wrangler dev → http://localhost:8787
```

| Command | What it does |
|---|---|
| `npm run dev` | Run the Worker and the site locally |
| `npm run deploy` | Deploy to Cloudflare Workers |

Every push to `main` also republishes the static demo through `.github/workflows/pages.yml`.

---

## 🗂 Project layout

```text
alfaVIN/
├── src/
│   ├── index.js         Hono Worker: /api/vin/:vin and static files
│   └── pdfParser.js     Window-sticker text → structured report
├── public/
│   ├── index.html       Single-page app
│   ├── app.js           Search, rendering and report UI
│   ├── demo.js          Sample report for the static Pages demo
│   ├── styles.css       Design system
│   └── responsive.css   Mobile layout
└── wrangler.toml        Cloudflare Worker config
```

---

## ⚖️ Disclaimer

alfaVIN is an independent tool. It is **not affiliated with, authorized or endorsed by Stellantis N.V. or Alfa Romeo**. Brand names and trademarks belong to their owners. Data is provided as is, for information only.

<div align="center">
<br/>
<sub>Made for Alfisti 🍀</sub>
</div>
