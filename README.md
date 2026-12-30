# VeilPane — Blur Screen Share & Hide Sensitive Data

[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-Install%20Free-238636?style=for-the-badge)](https://chromewebstore.google.com/detail/egelkghcgjbgjmclphhlkofkmgpbfnch)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3-15181e?style=for-the-badge)](https://veilpane.github.io/veilpane/)
[![100% Local](https://img.shields.io/badge/Processing-100%25%20Local-0d0f12?style=for-the-badge)](https://veilpane.github.io/veilpane/privacy-policy.html)

**VeilPane** is a free, ultra-lightweight (~68 KB), **100% local** Chrome extension designed to blur sensitive information before you share your screen on **Zoom, Google Meet, Microsoft Teams, Loom, or OBS**.

No servers. No user accounts. No analytics. No blanket *"read all your data on all websites"* permission on install.

- **Install from Chrome Web Store:** https://chromewebstore.google.com/detail/egelkghcgjbgjmclphhlkofkmgpbfnch
- **Website:** https://veilpane.github.io/veilpane/
- **Privacy Policy:** https://veilpane.github.io/veilpane/privacy-policy.html
- **Contact:** `contact.veilpane@gmail.com`

---

## Screenshots

![VeilPane Auto-Blur on Chrome](https://veilpane.github.io/veilpane/img/screenshot-autoblur.png)

## Key Features

- **Smart Local Auto-Blur:** Detects emails (including live typing and autofill), prices & currencies (€ / $ / £ / R$ / CHF), phone numbers, IBANs (MOD-97 validated), bank cards (Luhn validated), API keys & JWT tokens, and street addresses (EN, ES, FR, DE, IT, PT).
- **Instant Panic Mode (`Alt+Shift+X`):** Hide the entire active tab with one customizable shortcut.
- **Manual Click-to-Blur & Draw Box Mode:** Click any DOM element to hide it, or drag frosted/solid boxes directly over **Chrome's native PDF viewer**, charts, and images.
- **Images & Avatars Toggle:** Blur photos, profile pictures, videos, and canvas elements on Gmail, WhatsApp Web, Slack, or LinkedIn with pure CSS.
- **Custom Local Keywords:** Blur your own names, company terms, or IDs across every website.
- **Zero-Flash Reload Protection:** Optionally keep a specific domain protected across `F5` refreshes so raw data never flashes on screen.
- **Tab Title Masking:** Replace sensitive tab titles with `"Protected Tab"`.
- **6 Native Languages:** English, Español, Português (BR), Français, Deutsch, Italiano.

## Privacy & Permissions (Least Privilege)

VeilPane runs strictly inside your browser using Manifest V3:
- `activeTab` & `scripting`: applies local blur filters only when you open VeilPane on a tab.
- `storage`: saves your local settings, custom words, and per-domain preferences on your device (`chrome.storage.local`).
- `optional_host_permissions`: requested **only for a single site** if you explicitly enable *"Keep protected on reload"* on that domain.

## Support & Feature Requests

Found a bug or want to suggest a feature (for example, 1-click site presets or keyboard shortcuts)?
Open an issue in [Issues](https://github.com/veilpane/veilpane/issues) or email `contact.veilpane@gmail.com`.

---

<!--
GITHUB REPO SETTINGS (copy into github.com/veilpane/veilpane "About" gear icon):
- Description: Free, 100% local Chrome extension to blur sensitive data on screen share (Zoom, Meet, Teams, Loom, Gmail, PDFs).
- Website: https://veilpane.github.io/veilpane/
- Topics: chrome-extension, privacy, screen-sharing, blur, manifest-v3, zoom, google-meet, local-first, redaction, pdf
-->
