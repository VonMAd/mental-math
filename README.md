# Mental Math

A 100% static, single-file, zero-CDN arithmetic trainer built for speed, accuracy, and daily consistency.

**Live Site:** https://vonmad.github.io/mental-math/

## Features

- **Separated Arithmetics + Mix**: Practice **Addition (`+`)**, **Subtraction (`−`)**, **Multiplication (`×`)**, or **Division (`÷`)** individually, or choose **Mix (`+ − × ÷`)**.
- **Levels 1–4 + Custom Ranges**:
  - **Level 1 (Foundations)**: `1–20 + 1–20`, `2–9 × 2–9`
  - **Level 2 (Standard / Zetamac)**: `2–100 + 2–100`, `2–12 × 2–100`
  - **Level 3 (Advanced)**: `12–250 + 12–250`, `3–19 × 12–100`
  - **Level 4 (Master)**: `50–999 + 50–999`, `11–29 × 12–199`
  - **Custom**: Adjust any operand range manually.
- **Practice Modes**: Timed Sprint (`30s`, `60s`, `120s`, or custom), Fixed Count (`20`, `50`, `100`, or custom), and Endless Zen.
- **Input Options**: Instant auto-advance on exact match by default, optional `Enter` to submit (tracks first-try accuracy & misses), optional negative subtraction answers, and an automatic touch keypad on mobile devices.
- **Local Analytics (`localStorage`)**: Post-session per-operation speed breakdown, slowest 5 problems, one-click **Drill Weakest Op**, 84-day activity heatmap, QPM trajectory chart, personal bests, and JSON export/import.
- **Keyboard Shortcuts**: `Enter` to start from Setup, `Space` to skip (in Endless Zen or when enabled), `Esc` to quit or finish Endless Zen, `R` on Summary to replay immediately.

## Use Locally

Open `MentalMath.html` (or `index.html`, byte-for-byte identical) directly in any modern browser — no build step, server, or internet connection required.

## Sister Studios

- **Haruka (春香)** — JLPT N5 & N4 Japanese Studio: https://vonmad.github.io/Haruka/ ([repo](https://github.com/VonMAd/Haruka))
- **Harin (하린 · 夏凜)** — TOPIK I (1급–2급) Korean Studio: https://vonmad.github.io/Harin/ ([repo](https://github.com/VonMAd/Harin))

## Security & Integrity

Zero external CDNs, strict SHA-256 inline-script Content-Security-Policy (`connect-src 'none'`), anti-framing guard, prototype-pollution-safe backup parsing, and verifiable checksums. See [SECURITY.md](SECURITY.md) and [SHA256SUMS.txt](SHA256SUMS.txt).

## Host on GitHub Pages

1. Create a repository on GitHub and upload `index.html` (and `README.md`, `SECURITY.md`, `SHA256SUMS.txt`) to the `main` branch.
2. Open your repository **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select `main` / `/ (root)`, and click **Save**.
