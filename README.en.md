<div align="center">

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · **English**

<img src="docs/logo.png" alt="VirtualCircle Corebox logo" width="140" />

# VirtualCircle Corebox Tactical Simulator

**Simulate and optimize boards, import screenshots and browse game data offline in your browser.**

[![Version](https://img.shields.io/badge/version-1.6.2-blue)](#)
[![Data](https://img.shields.io/badge/balance-2026--12--31-brightgreen)](#)
[![License](https://img.shields.io/badge/code%20license-MIT-yellow)](#license-and-disclaimer)
[![Online](https://img.shields.io/badge/live-corebox.cnquake.xyz-8A2BE2)](https://corebox.cnquake.xyz)

[Open the simulator](https://corebox.cnquake.xyz) · [Page URLs and deployment](#page-urls-and-deployment) · [Quick start](#quick-start) · [Features](#features) · [Project structure](#project-structure) · [License and disclaimer](#license-and-disclaimer)

</div>

---

> [!NOTE]
> Players independently develop and maintain this unofficial tool. The VirtualCircle team has no affiliation with the project and does not endorse it. Use the results as estimates and check them against the game.

All calculations, placement searches and screenshot recognition run **locally in your browser**. The app needs no backend and **never uploads your screenshots or team data**.

## Player guide

Open **[corebox.cnquake.xyz](https://corebox.cnquake.xyz)** in your browser. No installation is required.

1. **Load your team.** Paste a game screenshot into Screenshot Import (截图导入). Check the detected board, characters, three team stats and card inventory before confirming. You can also load a similar official team from Presets and Ladder (预设与阶梯).
2. **Adjust the board.** Drag or rotate pieces in the simulator (演算终端). Use the left panel to set team stats, playstyle, buffs, debuffs, mark stacks and turn effects. Select a piece to inspect its star breakdown, stat contributions and active traits.
3. **Optimize or shop.** Choose Auto Arrange (自动搭配) to search for the most stars or the highest score in the background. Choose Add New Cards Only (只补新卡) to preserve existing placements. In Shop Recommendations (商店推荐), enter your PT budget and import a shop screenshot to compare purchases and placements.
4. **Save and share.** Export your team as a `.json` file to share it or import it again later.

## Features

| Module | What it does |
| --- | --- |
| **Simulator** | Uses `Q32.32` fixed-point arithmetic (`BigInt`) to calculate stars, overall ability, starting peak concurrent viewers and Perception unlock thresholds in real time. Preview battle effects and probabilities for all four roundtable stats. |
| **Optimization and proofs** | Runs simulated annealing and `or-tools-wasm` CP-SAT searches in Web Workers. Supports multiple objectives, global optimality proofs (`prove.ts`) and beam search for adding several cards (`insertCards`). |
| **Shop recommendations** | Ranks purchases and placements by PT budget and star or stat weights. Detects gold cards (`1000 PT`) and free cards, with manual overrides. |
| **Screenshot import (experimental)** | Uses local `tesseract.js` OCR to read boards, characters, team stats, card inventory and battle stats. Review and correct results before importing. |
| **Profiles and reference** | Browse official boards, cards, Coreboxes, traits, challenge modifiers, special tiles and 100 `CoreboxPower_Ladder_V1` teams. Search by pinyin or alias and load teams into the simulator. |

## Page URLs and deployment

Navigation supports browser history, reloads and direct links. Old bookmarks such as `/#terminal` and `/#wiki/boards` automatically switch to the corresponding paths.

| Page | Path |
| --- | --- |
| [Home](https://corebox.cnquake.xyz/) | `/` |
| [Simulator](https://corebox.cnquake.xyz/terminal/) | `/terminal/` |
| [Player profiles](https://corebox.cnquake.xyz/characters/) | `/characters/` |
| [Corebox catalog](https://corebox.cnquake.xyz/wiki/corebox/) | `/wiki/corebox/` |
| [Boards](https://corebox.cnquake.xyz/wiki/boards/) | `/wiki/boards/` |
| [Traits](https://corebox.cnquake.xyz/wiki/features/) | `/wiki/features/` |
| [Special tiles and tactics](https://corebox.cnquake.xyz/wiki/cells/) | `/wiki/cells/` |
| [Presets and ladder](https://corebox.cnquake.xyz/presets/) | `/presets/` |

Deploy the contents of `dist/` at the domain root. Preserve subdirectories and serve their `index.html` files before applying any fallback rewrite. Each page has its own title, description and canonical URL.

If you change domains, update `origin` in `src/routes.ts`, the [sitemap](public/sitemap.xml) and [robots.txt](public/robots.txt) together.

After building, run `node verify-routes.mjs` to check the pages and sitemap.

### Page loading

React generates static HTML for each of the eight routes (SSG), including headings and navigation. The browser applies the saved theme before first paint, then React takes over with `hydrateRoot`. Interactive boards, inventory and lineups load locally and require JavaScript.

## Quick start

Use Node.js 24 or later and npm. The repository includes all game data and OCR files needed to run and build the app. No parent project or initial data sync is required.

Run these commands from the repository root. In Windows PowerShell, use `npm.cmd` for `npm`. Run checks in another terminal while the dev server is running.

```bash
npm ci
npm run dev         # Default URL is http://127.0.0.1:5173
npm run typecheck
npm run build       # Writes to dist/
npm run preview     # Preview the production build
```

### Data maintenance

- `npm run sync:ocr` — Refresh the OCR worker and four runtimes from installed dependencies. The bundled English recognition model stays in place.
- `npm run rebuild:ladder` — Recalculate 100 teams from the original ladder data and current rules, overwriting `public/data/presets_bundle.json`.
- `npm run verify:unlocks` — Check unlock rules against independent board and cost snapshots.

The optional browser benchmark, shop UI test and hydration test require Playwright and Chromium.

```bash
npm install --no-save --package-lock=false playwright
npx playwright install chromium
node bench-browser.mjs
node verify-shop-browser.mjs
npm run build
node verify-hydration.mjs
```

### Common checks

```bash
node verify-buffs.mjs      # Character modifiers, marks, turn effects and icons
node verify-balance.mjs    # Balance patches
node verify-shop.mjs       # Shop recommendations
node verify-insert.mjs     # Multi-card beam search
npm run check:backend      # Engine and utility formatting
```

## Project structure

```text
virtualcircle-corebox-web/
├── LICENSE                       # MIT license for original code
├── fixtures/                     # Original ladder data and board test fixtures
├── sync-ocr.mjs                  # Refresh OCR runtimes
├── rebuild-ladder.mjs            # Rebuild ladder teams
├── index.html                    # HTML entry point and font preloads
├── package.json                  # Dependencies and npm scripts
├── vite.config.ts                # Build, preload and static asset settings
├── route-pages.ts                # Generate static HTML for each page
├── public/
│   ├── assets/
│   │   ├── corebox/              # 821 game images in WebP format and manifest.json
│   │   └── ui/                   # Branding, artwork and web fonts (25 files) and manifest.json
│   ├── data/
│   │   ├── core_bundle.json      # Boards, Coreboxes, traits, characters, skills and balance rules
│   │   ├── presets_bundle.json   # Preset index and 100 complete ladder teams
│   │   ├── chess_silhouettes.json # 24×24 card silhouettes from alpha masks
│   │   └── updates.md            # Data update notes
│   └── ocr/                      # Local tesseract.js runtime
├── src/
│   ├── App.tsx                   # Shared state, themes and view selection
│   ├── routes.ts                 # Paths, legacy links and search metadata
│   ├── PageFrame.tsx             # Shared layout for static rendering and hydration
│   ├── main.tsx                  # React hydration and data preloading
│   ├── releases.ts               # Release notes
│   ├── engine/                   # Browser-based TypeScript engine (29 modules)
│   │   ├── fp.ts                 # Q32.32 TrueSync.FP arithmetic
│   │   ├── engine.ts             # Board geometry, special tiles and fixed-point resolution
│   │   ├── balance.ts            # Balance patches and battle_state validation
│   │   ├── bounds.ts             # Conservative star bounds and per-card limits
│   │   ├── optimizer.ts          # Constructive placement and simulated annealing
│   │   ├── packing.ts            # Geometric packing with or-tools-wasm CP-SAT
│   │   ├── prove.ts              # Global optimality proofs with sequential worker reuse
│   │   ├── insertCard.ts         # Incremental search for one or more cards
│   │   ├── shop.ts               # Shop recommendations
│   │   ├── auditBoard.ts         # Independent geometry and star checks
│   │   ├── bytesDecoder.ts       # Offline VGCE and MemoryPack decoder
│   │   ├── database.ts           # In-memory database with lazy indexing
│   │   ├── service.ts            # Serialization and computation services
│   │   └── browserClient.ts      # Worker scheduling and client API
│   ├── views/                    # Home, simulator, profiles, reference and presets
│   ├── components/               # Board grid, optimization, shop and import dialogs
│   ├── utils/                    # Assets, OCR, recognition, pinyin search and formatting
│   ├── styles/                   # Theme tokens, global styles and CSS modules
│   └── types/                    # TypeScript definitions
└── verify-*.mjs                  # Standalone feature and engine checks
```

## Asset naming

Files in `public/assets/` follow this convention.

```text
/assets/<domain>/<category>/<category>_<character abbreviation or English theme>_<two-digit number>.<extension>
```

See the [game asset manifest](public/assets/corebox/manifest.json) and [UI asset manifest](public/assets/ui/manifest.json) for examples.

## Developer guide

| Change | Files to edit | How to verify |
| --- | --- | --- |
| Balance or skills | `src/engine/balance.ts` and its `BALANCE_REVISION` | `node verify-balance.mjs` and `node verify-buffs.mjs` |
| Objectives or weights | `src/engine/optimizer.ts` for scoring and search, `src/engine/service.ts` for serialization | `node verify-global.mjs` |
| Shop prices or weights | `src/engine/shopPrices.ts` and `src/engine/shop.ts` | `node verify-shop.mjs` |
| Icons or artwork | Add files to `public/assets/corebox/` or `public/assets/ui/` and update the corresponding `manifest.json` | `node verify-buffs.mjs` |
| Styles or theme colors | `src/styles/tokens.css` and `src/styles/global.css` | Run `npm run dev` and switch between Battle and Calm |
| Release notes | `src/releases.ts` for app releases and `public/data/updates.md` for data updates | Run `npm run dev` and open the update history at the top |
| Screenshot recognition | `src/utils/*Recognizer.ts` and `src/utils/charStatsOcr.ts` | Test with game screenshots in the import dialog |

- **Precision.** Use the `BigInt` fixed-point operations in `src/engine/fp.ts` for core calculations. Mixing in JavaScript floating-point arithmetic can change results.
- **Responsiveness.** Keep optimization, proofs and CP-SAT packing in `optimizer.worker.ts` and `packing.worker.ts`. Avoid synchronous optimizer calls during React rendering.

## Tech stack

- **Frontend** — React 19, TypeScript 5.7 and Vite 6
- **Computation** — BigInt Q32.32, Web Workers and `or-tools-wasm` (CP-SAT)
- **Recognition and search** — `tesseract.js` (LSTM OCR), Canvas silhouette matching and `pinyin-pro`
- **Interface** — Lucide React, custom vector icons and CSS variables for Battle and Calm themes

## License and disclaimer

- The project's original code is available under the [MIT License](LICENSE).
- See `public/or-tools-wasm-LICENSE.txt` for the Apache License 2.0 covering `or-tools-wasm`.
- Artwork, icons, character illustrations and fonts in `public/assets/` and information and numerical data collected online in `fixtures/` and `public/data/` belong to the VirtualCircle rights holders and their respective owners. **The MIT License excludes these materials.** Use them only for noncommercial study, discussion and tool demonstrations. Please open an issue to report copyright concerns so we can remove the affected material promptly.
- This unofficial community project is independent of the VirtualCircle team and has no official endorsement.
