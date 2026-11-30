# hOTC — Private OTC Launchpad on Helius Privacy Rings

Frontend redesign and brand system for **hOTC** (a play on `hSOL`), a private over-the-counter launchpad on Solana powered by **Helius Privacy Rings**.

## Highlights

- **Brand & Logo Kit (`brand/`)**:
  - `logo-mark.svg` — Retro Hardware Desk emblem with Helius Privacy Ring CRT display
  - `logo-lockup-dark.svg` & `logo-lockup-light.svg` — Horizontal lockups for dark & light surfaces
  - `favicon.svg` — High-contrast 32×32 icon legible down to 16×16
  - `DESIGN.md` — Locked Helius color tokens, typography rules, and flat **Terminal Hairline** control spec
- **Multi-Page Frontend (`index.html`)**:
  - **Home** — Interactive 60fps 3D-orbit Privacy Ring canvas around the flat Retro Hardware Workstation, live markets, bespoke hardware schematics, animated Creator Fee Bus circuit + live volume simulator, and CRT decryption scramble demo
  - **Explore** — Live markets directory with search, sort, reward-asset filter chips, and protocol telemetry ribbon
  - **Launcher** — Structured 3-step `pump.fun` private coin launcher with real-time Explore card preview
  - **Rewards** — Private Helius Ring vault with blurred preview when disconnected and simulated redeem/withdraw flow when connected
  - **Desks** — 3D-tilt Desk NFT pass, labeled stock rotation pills, and vault collection
  - **Coin Detail** — Interactive hover-scrub price chart (`1H / 6H / 24H`) with price/time axes, bonding curve progress, and holder breakdown
  - **Docs & Terms** — Searchable documentation with Public Explorer vs. Private Vault comparison table, fee split table, and active TOC navigation

## Running Locally

`index.html` is completely self-contained (with embedded optimized WebP token logos). Open it directly in any browser or serve it with:

```bash
npx serve .
```
