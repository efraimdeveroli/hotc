# hOTC Design System (`DESIGN.md`)

**Brand Name:** `hOTC` (always lowercase `h` + uppercase `OTC`, echoing `hSOL`)  
**Aesthetic Direction:** **Tactile Retro Hardware Desk** — vintage workstation ergonomics meets institutional Solana OTC trading & Helius Privacy Rings.

---

## 1. Logo System

Files live in `brand/`:
- `logo-mark.svg` — Primary standalone Retro Hardware Desk emblem (beveled warm-beige CRT terminal + glowing Helius vermilion Privacy Ring + orange Execute key).
- `logo-lockup-dark.svg` — Horizontal lockup for Obsidian dark surfaces (`#0A0706`).
- `logo-lockup-light.svg` — Horizontal lockup for Warm Bone light surfaces (`#F6F0EA`).
- `favicon.svg` — Simplified 32×32 high-contrast icon legible down to 16×16.

**Lockup Rules:**
- Always render the `h` in Helius Orange (`#E84125`) and `OTC` in primary ink (`#F6F0EA` on dark, `#0A0706` on light).
- Minimum clearspace around the mark = 25% of mark width.

---

## 2. Color Tokens

| Token | Hex | Role |
|---|---|---|
| `--bg-obsidian` | `#0A0706` | Primary page canvas |
| `--bg-surface` | `#130E0C` | Elevated card / panel base |
| `--bg-surface-2` | `#1C1512` | Interactive hover / input fill |
| `--bg-crt` | `#111315` | Recessed terminal / chart / ticker glass |
| `--border-subtle` | `#2B201B` | Standard hairline border |
| `--border-strong` | `#423129` | Active / focused border |
| `--helius-orange` | `#E84125` | Primary CTA, Privacy Ring, active tab, `h` accent |
| `--helius-glow` | `#FF7A55` | Top bevel highlight, hover peak, phosphor core |
| `--helius-ember` | `#9C2814` | Primary button bottom bevel shadow |
| `--hardware-light` | `#FFFFFF` | Hardware top bevel highlight |
| `--hardware-bone` | `#ECEAE8` | Tactile hardware button / chassis surface |
| `--hardware-mid` | `#C9C4C0` | Recessed CRT bezel |
| `--hardware-shadow` | `#9E9893` | Hardware bottom bevel shadow |
| `--ink-primary` | `#F6F0EA` | Primary text on dark (16.8:1 contrast) |
| `--ink-secondary` | `#C4B9B0` | Secondary copy (9.7:1 contrast) |
| `--ink-muted` | `#8F847B` | Metadata / captions (5.1:1 WCAG AA pass) |
| `--status-live` | `#22C55E` | Active round / connected wallet LED |

---

## 3. Typography Hierarchy

- **Hero & Section Display:** `Pixelify Sans` (or crisp geometric display with pixel-stepped accents) — **strictly reserved for `<h1>` (44–64px) and `<h2>` (28–36px)** so it stays iconic instead of noisy.
- **UI & Body:** `Plus Jakarta Sans` / `Inter` / `Commissioner` — clean, high-legibility geometric sans for navigation, forms, buttons, and paragraphs (`15–16px`, `line-height: 1.55`).
- **Terminal & Financial Data:** `JetBrains Mono` / `IBM Plex Mono` (`font-variant-numeric: tabular-nums`) — for prices, market caps, CAs, fee splits, and CRT screen readouts (replacing hard-to-read tiny `VT323`).

---

## 4. Stylized Flat Controls (Locked: Terminal Hairline), Surfaces & Motion

- **Terminal Hairline Buttons (No 3D Bevels)**:
  - **Primary**: Flat `#E84125` fill, `#0A0706` bold uppercase monospace label, `1px solid #E84125`, hover `#FF6B42`.
  - **Secondary**: Flat `#140F0D` fill, `#F6F0EA` uppercase monospace label wrapped in terminal brackets (`[ LABEL ]`), `1px solid #3D2E27`, hover border `#E84125` + text `#FF7A55`.
- **CRT Glass Modules**: Live tickers, privacy-ring demos, and charts sit inside clean flat hardware frames (`1px solid #352822`) framing `--bg-crt` dark glass with subtle vermilion radial glow.
- **Motion**: Crisp mechanical detent easing (`120ms` press, `180ms` state transitions, smooth orbital rotation for the Privacy Ring). Always honor `prefers-reduced-motion`.
