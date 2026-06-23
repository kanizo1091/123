# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **cutting sticker (カッティングステッカー) quote system** — a self-contained HTML widget designed to be embedded in a WordPress "Custom HTML" block. The widget generates PDF quotes and supports both desktop and mobile (iPhone/Android) users.

## File Roles

| File | Purpose |
|------|---------|
| `cutting-sticker-quote-fixed.html` | **Primary deliverable** — the full, production-ready widget with iPhone PDF fix applied |
| `cutting-sticker-quote.html` | Original widget (reference only, pre-fix) |
| `pdf-fix-patch.js` | Standalone JS patch showing the three functions added for mobile PDF support |
| `iPhone対応PDF修正手順.md` | Step-by-step manual for applying the patch to any future base HTML |

## Architecture

The widget is a **single HTML file** delivered entirely via an `<iframe srcdoc="...">` pattern:

- The outer file contains only a `<div>` + `<iframe>` and a `postMessage` listener that auto-resizes the iframe height.
- All application logic lives inside the `srcdoc` attribute (HTML-entity-escaped).
- There is no build system, no package manager, and no server-side component.

### Key dependencies (loaded from CDN)

- **Tailwind CSS** (`cdn.tailwindcss.com`) — utility styling
- **html2canvas** v1.4.1 — renders the quote DOM to a canvas for PDF export
- **jsPDF** v2.5.1 — converts the canvas to a downloadable PDF
- **Google Fonts** — Noto Sans JP and several display/decorative fonts

### Mobile vs Desktop quote flow

```
generateAndShowQuote()
  ├── isMobile = isMobileDevice()   // UA + screen-width check
  ├── mobile → showQuoteInModal()   // in-page modal + "📥 PDFダウンロード" button
  │               └── downloadQuoteAsPDF()  // html2canvas → jsPDF → pdf.save()
  └── desktop → window.open()       // new window + window.print() button
                  └── popup blocked → falls back to showQuoteInModal()
```

### iframe sandbox attribute

The fixed version adds `allow-downloads` to the sandbox list — this is required for `pdf.save()` to trigger a file download inside the iframe on Chrome/Edge:

```html
sandbox="allow-scripts allow-forms allow-same-origin allow-top-navigation
         allow-popups allow-modals allow-popups-to-escape-sandbox allow-downloads"
```

## How to Test

No build step required. Open the HTML file directly in a browser:

```bash
# Desktop
open cutting-sticker-quote-fixed.html

# Simulate mobile in DevTools → toggle device toolbar (Cmd+Shift+M in Chrome)
```

Browser console checks after loading:

```javascript
console.log('isMobile:', isMobileDevice());       // true on mobile UA
console.log('html2canvas:', typeof html2canvas);  // "function"
console.log('jsPDF:', typeof window.jspdf);       // "object"
```

## Deployment

Paste the entire contents of `cutting-sticker-quote-fixed.html` into a WordPress **Custom HTML** block. The file is self-contained — no additional files need to be uploaded.

## Applying the PDF Fix to a New Base File

If you receive an updated base widget and need to re-apply the iPhone fix, follow `iPhone対応PDF修正手順.md`. The three changes are:

1. Add `html2canvas` and `jsPDF` CDN `<script>` tags in `<head>` (with SRI hashes).
2. Add `allow-downloads` to the iframe `sandbox` attribute.
3. Replace `generateAndShowQuote()` with the version in `pdf-fix-patch.js` (which includes `isMobileDevice()`, `downloadQuoteAsPDF()`, and `showQuoteInModal()`).

## Known Constraints

- iOS 11 and earlier: not fully supported.
- Android 4.x and earlier: not supported.
- CORS: logo (`kyoto-sticker.jp/wp-content/.../logo-1.png`) and seal (`/img/inkan.png`) images must be CORS-accessible for html2canvas to render them; if they are blocked, the PDF will have missing images.
- PDF generation time: ~3–5 s on iPhone, ~1–2 s on desktop.
- Increasing `scale` in `html2canvas` (default: 2) improves quality but increases memory use and generation time.
