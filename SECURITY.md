# Security Policy — Mental Math

## Zero-Malware & Defense-in-Depth Architecture

**Mental Math** is a 100% static, single-file, zero-CDN web application designed to run locally in your browser or on GitHub Pages with minimal attack surface:

- **Zero Server / Zero Database / Zero Third-Party Scripts:** No backend server, no external JS/CSS/font CDNs, no npm supply-chain dependencies, no analytics, no ad trackers, and no cookies.
- **Strict SHA-256 Content-Security-Policy (CSP):**
  - `default-src 'none'` with an exact cryptographic script hash (`script-src 'sha256-97Odr2D40jKcjfPULv0ZdsZ5Aggk0FGDSNEmPy0UQao='`) that blocks all injected inline scripts, `eval()`, `new Function()`, inline `on*=` attributes, and external script loads.
  - `connect-src 'none'`, `object-src 'none'`, `child-src 'none'`, `frame-src 'none'`, `base-uri 'none'`, `form-action 'none'`, `worker-src 'none'`, `manifest-src 'none'`, and `upgrade-insecure-requests`.
- **Clickjacking & Framing Defense:** Runtime `enforceFrameSafety()` hides and clears the DOM if framed by any untrusted external origin.
- **Safe Backup Import & Anti-XSS:**
  - Prototype-pollution-proof `safeJsonParse()` (strips `__proto__`, `constructor`, `prototype`) with a strict **256 KB** (`262,144` bytes) ceiling enforced before reading imported `.json` files or parsing stored state.
  - Strict allowlisted schema sanitization and numeric clamping on all imported `.json` backups and stored drill history (`SafeStore` wraps `localStorage` with an isolated in-memory fallback).
  - Zero `innerHTML` / `outerHTML` / `insertAdjacentHTML` DOM sinks; all UI rendering uses `textContent` and explicit DOM element creation.
  - Runtime `Object.freeze()` on static arithmetic, level, and storage configuration tables.
- **Static Sister Studio Links:** Header and footer navigation include plain `<a rel="noopener noreferrer">` links to sister apps [Haruka](https://vonmad.github.io/Haruka/) and [Harin](https://vonmad.github.io/Harin/), with zero programmatic cross-origin fetches (`connect-src 'none'`).
- **Verified Malware-Free Static Audit:** Verified `0` `eval`/`new Function`/`document.write`/`innerHTML`/`WebSocket`/`XMLHttpRequest`/`sendBeacon`/`fetch` sinks, `0` inline `on*=` handlers, `0` external URLs (outside the standard SVG XML namespace `http://www.w3.org/2000/svg`), `0` Trojan-Source Bidi or invisible zero-width characters, and `0` embedded secrets.

## Verify File Integrity (SHA-256 Checksums)

You can cryptographically verify that your local `MentalMath.html` or `index.html` matches the official unmodified build:

| File | SHA-256 |
| --- | --- |
| `MentalMath.html` | `d2f394bdfb2045fa9e111f3653542acf423e21c34b4b3a0190e9c347ff271ec9` |
| `index.html` | `d2f394bdfb2045fa9e111f3653542acf423e21c34b4b3a0190e9c347ff271ec9` |
| Inline `<script>` CSP Digest | `sha256-97Odr2D40jKcjfPULv0ZdsZ5Aggk0FGDSNEmPy0UQao=` |

**Windows (PowerShell):**
```powershell
Get-FileHash MentalMath.html -Algorithm SHA256
```

**macOS / Linux:**
```bash
sha256sum -c SHA256SUMS.txt
```

## Recommended GitHub Repository Protections (Maintainer Checklist)
1. Keep **Enforce HTTPS** enabled under **Settings → Pages** for `https://vonmad.github.io/mental-math/`.
2. Enable **Two-Factor Authentication (2FA)** on the GitHub maintainer account.
3. Enable a **Branch Ruleset / Protection Rule** on `main` (restrict force pushes & deletions) and **Secret Scanning / Push Protection** under **Settings → Code security**.

## Reporting a Vulnerability
If you discover a security concern, please open a private security advisory under the **Security** tab at https://github.com/VonMAd/mental-math/security.
