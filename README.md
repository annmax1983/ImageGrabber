# Image Grabber

[English](README.md) | [中文](languages/README_zh.md) | [Español](languages/README_es.md) | [Deutsch](languages/README_de.md) | [日本語](languages/README_ja.md) | [Français](languages/README_fr.md)

**Image Grabber** is a free image downloader extension for Chrome, Edge & Firefox that scans any webpage and batch-downloads its images in one click.

> Chrome · Edge · Firefox · Manifest V3 · No tracking · Side Panel on Chrome/Edge, popup on Firefox

---

## Features

### Free Features

| Feature | Description |
|---------|-------------|
| 🔍 **Smart Image Detection** | Scans `<img>` (including `data-src` / lazy-load attributes), `srcset` (picks the largest candidate), CSS `background-image` (inline, `::before` and `::after`), `<video poster>`, `<source srcset>`, SVG `<image>`, and images inside **iframes** and **open shadow roots** |
| 💎 **Original-Image Detection** | Finds higher-resolution originals exposed in the page (lazy-load `data-*` attributes, parent image links, `<picture>` / `srcset` candidates) and probes their real dimensions before use; falls back to the displayed image when no larger original is verified. Can be disabled with the **Original** toggle |
| 🤖 **Auto Collect** | Continuously collects images as the page loads (MutationObserver + idle callback) |
| 🔃 **Auto Scroll** | Optional **Scroll** toggle (in Settings): before scanning, steps down the page (and each iframe) so lazy-loaded images load, then scans. Stops when the page stops growing, after 40 steps or 60 seconds, or as soon as you scroll, swipe or press a paging key. Off by default |
| 📋 **Grid & List View** | Switch between thumbnail grid and compact table view |
| 🔎 **Filter & Sort** | Filter by minimum width/height and image type; sort by width, height or file name |
| 🖱️ **Right-Click Entry** | Right-click the page → **Grab images on this page** to open the panel and scan the current tab right away — no need to find the toolbar icon first |
| 🖼️ **Lightbox Preview** | Full-size preview with keyboard navigation (← → Esc), download and copy-URL actions |
| 🔗 **Copy URLs** | Copy the selected image URLs (or all filtered ones) to the clipboard |
| 📥 **Batch Download (10 max per batch)** | Each image is fetched inside the extension page with the page's cookies and `Referer`, then handed to the browser's download engine as a blob — images behind hotlink protection or login sessions save as the real file, not a 403 page. Keep the panel open until the batch finishes |
| 📦 **ZIP Download** | Packs the current batch into a single `.zip` and saves it as one file — handy for galleries, using the same hotlink-safe fetching as a normal batch. Very large batches are split into numbered parts automatically (300 files or 300 MB per part). Free, within the 10-image batch limit |
| 📊 **Download Result Report** | When a batch finishes, a toast reports how many files succeeded and how many failed |
| 💾 **Persistent State** | Image lists and your "removed" marks survive page reloads and background restarts |
| 🔄 **SPA Support** | Detects real navigations and `pushState` / `replaceState` / `popstate`; the previous page's images are cleared and the new view is re-scanned automatically |

### Pro Features (License Required)

| Feature | Description |
|---------|-------------|
| ⭐ **Unlimited Selection** | No 10-image limit — select and download as many as you want |
| 🎯 **Manual Pick** | Click exact elements on a page to grab their image (in the side panel / detached tab) |
| 🔬 **pHash Deduplication** | Perceptual hash detects duplicate/similar images even when their URLs differ, and keeps the highest-resolution image in each group |
| 🔄 **Format Conversion** | Convert on download to JPG, PNG or WebP. GIF, SVG, AVIF and other source formats are kept as-is instead of being lossy re-encoded |
| 🗜️ **Image Compression** | Adjust quality and max width to reduce file size. With **Original** format and no resizing, the original bytes are downloaded untouched |
| 🏷️ **Filename Templates** | Name downloads from tokens such as `{name}`, `{index}`, `{date}`, `{domain}`, `{width}`, `{height}` and `{ext}` |
| 📄 **Metadata Export** | Export selected/filtered images as CSV or JSON, including file name, URL, source domain, dimensions and format |
| 🚀 **Advanced Download Pipeline** | One-click pipeline: pHash dedup (when enabled) → convert/resize (only when a format or max width is set) → download |

---

## Free vs Pro

| | Free | Pro |
|---|:---:|:---:|
| Image scanning & browsing | ✅ Unlimited | ✅ Unlimited |
| Copy image URLs | ✅ | ✅ |
| Manual Pick | — | ✅ |
| Filename templates | — | ✅ |
| CSV / JSON metadata export | — | ✅ |
| Batch download limit | 10 images per batch | Unlimited |
| Basic download (original format) | ✅ | ✅ |
| ZIP of the current batch | ✅ | ✅ |
| Hotlink / login-protected downloads | ✅ | ✅ |
| pHash deduplication | — | ✅ |
| Format conversion (to JPG / PNG / WebP) | — | ✅ |
| Image compression | — | ✅ |
| Advanced Download pipeline | — | ✅ |

---

## Preview

<p align="center">
  <img src="screenshots/01-sidepanel.png" alt="Image Grabber Icon" >
</p>

---

## Supported Browsers

| Browser | Status | UI |
|---------|--------|----|
| Google Chrome | ✅ Fully supported | Side Panel (popup fallback) |
| Microsoft Edge | ✅ Fully supported | Side Panel (popup fallback) |
| Mozilla Firefox | ✅ Fully supported — Manifest V3, Firefox 140+ (desktop) | Popup |
| Other Chromium-based browsers | ✅ Supported | Popup fallback |

> **Firefox note:** Firefox has no `sidePanel` API, so the extension opens as a **toolbar popup** instead of a side panel — that popup carries the whole working UI (grid/list browsing, filters, selection, downloads and settings) and can also open as a detached tab for larger batches. **🎯 Manual Pick** is available in the detached tab (not in the popup itself). The `sidePanel` permission is not declared in the Firefox build. Keep the popup or tab open while a batch downloads, because downloads are fetched from that page.

---

## UI Surfaces

| Surface | How it opens | What it offers |
|---------|--------------|----------------|
| **Side Panel** | Click the toolbar icon (Chrome / Edge only) | Full UI, including the ⚙️ Settings panel where the license key is entered, plus 🎯 **Manual Pick** (Pro) |
| **Popup** | Click the toolbar icon on Firefox (no side-panel API), or on Chromium browsers without side-panel support | Grid/list browsing, filters, selection, downloads and the licence key entry (🎯 Manual Pick is not in the popup) |
| **Detached tab** | Opens automatically as a fallback when neither the side panel nor the popup can be used | Grid browsing, filters, selection, downloads and 🎯 Manual Pick (Pro) |

---

## Installation

| Store | Link |
|---|---|
| Chrome Web Store | [Install for Chrome](https://chromewebstore.google.com/detail/chahehfnmhgnekhnnlmnganffejjaocc) |
| Microsoft Edge Add-ons | [Install for Edge](https://microsoftedge.microsoft.com/addons/detail/peiilcogdklfmnlioikcmdkgmnlpobke) |
| Firefox Add-ons (AMO) | [Install for Firefox](https://addons.mozilla.org/firefox/addon/vkt-image-grabber/) |

> Install only from the official stores above — avoid third-party download sites.

---

## Usage

1. **Browse any webpage** — The content script collects images from the current page
2. **Open the panel** — Click the Image Grabber icon (side panel on Chrome / Edge, popup on Firefox), or right-click the page → **Grab images on this page**
3. **Enable Auto** — Toggle "Auto" to continuously collect images as the page loads
4. **Or click Scan** — Manually trigger a one-time full-page scan. With **Scroll** enabled, the page first scrolls down so lazy-loaded images load, then scans
5. **Filter** — Set minimum width/height, select image type, choose sort order
6. **Switch views** — Toggle between grid (▦) and list (☰) layout
7. **Select** — Click images to select (up to 10 for free users)
8. **Preview** — Click any image to open the lightbox
9. **Copy** — Use the copy button to put selected image URLs on the clipboard
10. **Download** — Click ⬇️ for a basic download, the ZIP button to save the batch as an archive, or ⭐ for Advanced Download (premium). Large ZIP batches are split into numbered parts automatically. A toast reports how many files were downloaded and how many failed. Downloads are fetched by the panel page, so keep the panel, popup or tab open until the batch finishes

### Advanced Download (Pro)

1. Get your license key at [annmax1983.com](https://annmax1983.com/checkout?plugin=imagegrabber)
2. Open Settings (⚙️ gear icon) → enter your license key
3. Configure output format, quality, and deduplication options
4. Select images and click the ⭐ Advanced Download button
5. The pipeline will: deduplicate (if enabled) → convert/resize (only when you chose a format or a max width) → download

Conversion targets are limited to JPG, PNG and WebP. GIF, SVG, AVIF, BMP and other formats are downloaded in their original format (reported as downgraded if you requested conversion). Choosing **Original** with no max width downloads the source bytes without re-encoding, regardless of the quality slider.

---

## Privacy

- Required permissions: `storage`, `downloads`, `declarativeNetRequest` and `contextMenus` — plus `sidePanel` on Chrome and Edge only (Firefox has no side-panel API, so that permission is not requested there)
- `contextMenus` only adds the right-click entry; no page content is read through it
- Host permission `<all_urls>` is required to detect and download images hosted on any domain
- `declarativeNetRequest` is used only to set the `Referer` header. The rule is active while a panel displays images from a tab (so previews load on hotlink-protected sites) and during a download batch (so the saved file is the real image, not an error placeholder). It is scoped to the image domains currently on screen, and removed when the panel closes, you switch tabs, or the page navigates
- While that rule is active it applies to requests to those image domains, not only to the extension's own image fetches — a page request to the same image domain during a batch will also carry the page `Referer`. The rule is session-scoped and scoped by domain, not a persistent header rewrite
- SPA navigation is detected locally by comparing `location.href`. No navigation history is read, recorded, or sent anywhere
- Original-image detection probes candidate URLs locally with temporary image loads; those requests go directly to the image host (the same host already serving the page's images). Only dimensions are read — no image content is uploaded or stored, and the verified results stay in local storage. Disable it with the **Original** toggle
- All image processing runs **locally** in your browser — no external data uploads
- No analytics, user tracking, or remote data collection
- Image data is stored only in your browser local storage
- License validation sends your license key, a random install identifier and basic browser metadata — never your images, page content or browsing data

---

## Copyright Disclaimer

This extension only provides local image resource viewing and downloading capabilities for users' personal offline sorting and reference. All pictures, illustrations, graphic materials on web pages are protected by copyright and intellectual property laws. Users shall not use batch downloaded images for commercial production, unauthorized reprinting, secondary distribution, mass crawling and other infringing behaviors. All civil and legal liabilities arising from improper use shall be borne solely by the user.

## Crawling Reminder

Do not use this tool to batch capture image resources from websites with copyright protection, anti-crawling mechanisms or clear content usage restrictions. Please abide by the website access rules and local laws when scanning page images.

---

## Source Code Notice

> ⚠️ **This repository is for project showcase only — the full source code is not published here.** It contains the user documentation, release notes and support information for the extension.

> 📥 **Download and install only from the official browser stores:** Chrome Web Store · Microsoft Edge Add-ons · Firefox Add-ons (AMO). No offline installation package is distributed from this repository.

---

## License

Copyright © 2026 Image Grabber. All rights reserved.

This software is proprietary and closed-source. Without prior written authorization from the author, decompiling, reverse-engineering, cracking, modifying, repackaging, redistributing or reselling the program (in whole or in part) is strictly prohibited.

---

## ❤️ Support the Developer

If you find Image Grabber helpful, consider buying me a coffee!

**[👉 Click here to support](https://ko-fi.com/annmax?ref=imagegrabber)**

---

## Links

- **Official website:** https://annmax1983.com/
- **This extension:** https://annmax1983.com/extensions/imagegrabber
- **Privacy policy:** https://annmax1983.com/privacy
- **Contact:** support@annmax1983.com
- **☕ Support this project (Ko-fi):** https://ko-fi.com/annmax?ref=imagegrabber
