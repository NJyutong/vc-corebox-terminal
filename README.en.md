<div align="center">

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · **English**

<img src="docs/logo.png" alt="VirtualCircle Corebox logo" width="140" />

# Virtual Circle Corebox Terminal

**Simulate boards, optimize lineups, recognize screenshots and browse the catalog in your browser.**

![Version 1.6.2](https://img.shields.io/badge/Version-1.6.2-blue)
![Balance update 2027.01.01](https://img.shields.io/badge/Balance%20update-2027.01.01-brightgreen)
[![Code license MITNC-1.1](https://img.shields.io/badge/Code%20license-MITNC--1.1-yellow)](LICENSE)
[![Live site corebox.cnquake.xyz](https://img.shields.io/badge/Live%20site-corebox.cnquake.xyz-8A2BE2)](https://corebox.cnquake.xyz)

[Open Terminal](https://corebox.cnquake.xyz) · [Page URLs and deployment](#page-urls-and-deployment) · [Quick start](#quick-start) · [Features](#features) · [Project structure](#project-structure) · [License and disclaimer](#license-and-disclaimer)

</div>

---

> [!NOTE]
> Players independently develop and maintain this unofficial tool. The VirtualCircle team has no affiliation with the project and does not endorse it. Use the results as estimates and check them against the game.
>
> **This release includes the Web source and project logo. The separate resource pack is not distributed.** Game artwork, icons, fonts, game text and translations, and configuration data belong to their respective rights holders. This project provides neither download links for those files nor builds containing them. Supply the OCR runtime and model separately.
>
> **Use restrictions**
>
> Do not use this project or its derivatives to decompile, disassemble or reverse engineer the VirtualCircle (虚环) game client or its assets, or to bypass the game’s technical protection measures. Do not use this project or its derivatives to extract, modify or distribute game assets without authorization, create, use or distribute cheats, or otherwise infringe the rights or legitimate interests of the game’s developers, operators or other rights holders.

Once the required resources have loaded, board editing, calculations, optimization and screenshot recognition work offline in your browser. These operations need no backend and do not upload screenshots or lineups.

Two fallback requests can use the current site’s API. If a legacy preset is missing locally, the client tries `/api/presets/`. If the browser cannot decompress Brotli, the `.bytes` decoder tries to send the filename and file contents to `/api/decode-bytes`. Neither service ships with this release.

## Player guide

Open **[corebox.cnquake.xyz](https://corebox.cnquake.xyz)** in your browser. No installation is required.

1. **Load your team.** Choose **Import** → **Screenshot Import (Experiential)** and paste a game screenshot. Check the board, characters, Will, Logic, Perception and card inventory before confirming. Alternatively, load an official ladder lineup from **Presets** and adjust it.
2. **Adjust the board.** Drag or rotate pieces in **Terminal**. On desktop, use the left panel to set team stats, playstyle, buffs, debuffs, mark stacks and turn effects. Select a piece to inspect its star breakdown, stat contributions and active traits.
3. **Optimize or shop.** Choose **Optimize** and select an objective such as **Most Stars**, **Team Power** or **Starting Viewers**. Choose **Add New Cards Only** to preserve existing placements or **Rearrange All** to move them. In **Shop Recommendations**, import a shop screenshot or select cards manually. Check **PT Balance** and **Reserve PT** before comparing costs and gains.
4. **Save and share.** Use **Save & Load** to switch between local lineups. **Export JSON** saves a `.json` file for backup or sharing. To restore it, choose **Import** → **Import Build JSON**.

## Features

| Module | What it does |
| --- | --- |
| **Terminal** | Drag or rotate pieces to recalculate stars, overall ability, starting peak concurrent viewers and Perception unlock thresholds with `Q32.32` fixed-point arithmetic (`BigInt`). Inspect star sources, probabilities for all four roundtable stats and battle effects. Import or export lineups as `.json` files. |
| **Optimize and Verify Optimality** | Web Workers can run simulated annealing and `or-tools-wasm` CP-SAT placement searches in parallel for the selected objective. A timed search returns candidates. A result is confirmed optimal only when **Verify Optimality** (`prove.ts`) proves it or the result reaches a proven bound. Add New Cards Only uses beam search (`insertCards`) for multi-card combinations. |
| **Shop Recommendations** | Spendable PT is your balance minus your reserve, with a minimum of zero. Compare purchases and placements using weighted star, stat and trait gains. The scanner recognizes gold cards (`1000 PT`) and free cards. You can switch between free and regular prices manually. |
| **Screenshot Import (Experiential)** | Grid detection, portrait matching and card silhouettes identify the board, team and inventory. Local `tesseract.js` OCR reads character and battle stats. Review and correct the results before importing. |
| **Characters, Wiki and Presets** | Browse official boards, cards, Coreboxes, traits, challenge modifiers, special tiles and 100 `CoreboxPower_Ladder_V1` teams. Search by pinyin or alias and load teams into Terminal. |
| **Balance Match** | Enter players, boards, cards and shop offers to compare different starting lineups. |

## Page URLs and deployment

Navigation supports browser history, reloads and direct links. Old bookmarks such as `/#terminal` and `/#wiki/boards` automatically switch to the corresponding paths.

**Wiki** has four tabs. **Corebox** lists cards, **Boards** shows official boards, **Features** lists traits and **Cells** covers special tiles and tactics.

| Page | Path |
| --- | --- |
| [Home](https://corebox.cnquake.xyz/) | `/` |
| [Terminal](https://corebox.cnquake.xyz/terminal/) | `/terminal/` |
| [Characters](https://corebox.cnquake.xyz/characters/) | `/characters/` |
| [Corebox](https://corebox.cnquake.xyz/wiki/corebox/) | `/wiki/corebox/` |
| [Boards](https://corebox.cnquake.xyz/wiki/boards/) | `/wiki/boards/` |
| [Features](https://corebox.cnquake.xyz/wiki/features/) | `/wiki/features/` |
| [Cells](https://corebox.cnquake.xyz/wiki/cells/) | `/wiki/cells/` |
| [Presets](https://corebox.cnquake.xyz/presets/) | `/presets/` |

A full build places game data, artwork, fonts and OCR files in `dist/`. Before hosting the site, check your resource permissions, the site URL in `src/routes.ts`, and the sitemap and crawler rules in `public/`.

The deployment and route checks below apply to a full build. Without the resource pack, the home page shows setup instructions only.

Deploy the contents of `dist/` at the domain root. Preserve subdirectories and serve their `index.html` files before applying any fallback rewrite. Each page has its own title, description and canonical URL.

On Cloudflare Pages, `public/_headers` makes browsers and the CDN revalidate HTML before reuse so old pages do not reference replaced scripts. On other static hosts, revalidate HTML and allow long-lived caching for JS and CSS with hashed filenames.

If you change domains, update `origin` in `src/routes.ts`, the [sitemap](public/sitemap.xml) and [robots.txt](public/robots.txt) together.

After building, run `node verify-routes.mjs` to check the pages and sitemap.

### Page loading

With the resource pack installed, React generates static HTML for each of the eight routes (SSG), including headings and navigation. The browser applies the saved theme before first paint, then React takes over with `hydrateRoot`. Interactive boards, inventory and lineups load locally and require JavaScript.

## Quick start

Use Node.js 24 or later and npm.

Without local resources, the development page displays setup instructions. You can still compile the app and build a preview with `npm run build`. Simulation and screenshot recognition require the resource pack. The preparation script creates empty dictionaries and an icon placeholder for missing inputs. Git ignores these files.

Run the commands from the repository root. In Windows PowerShell, use `npm.cmd` if needed. After starting the development server, run checks and builds in another terminal or press Ctrl+C to stop the server first.

```bash
npm ci

# Optional. Import authorized local resources or skip this step for the source preview
npm run resources -- ../web-resources

npm run dev         # Default URL is http://127.0.0.1:5173

npm run typecheck

npm run build       # Writes to dist/

npm run preview     # Preview the production build
```

### Local resources

Keep authorized resources outside the repository. The command above assumes a sibling directory named `web-resources`. Stop the development server before updating resources.

Importing copies files into Git-ignored paths and overwrites matching local files. Import again after updating the pack. Use only trusted packs because they contain OCR code that runs in your browser. During a build, `sync-roster.mjs` updates character data in the local copy only.

### Data maintenance

Import the matching resource pack before rebuilding the ladder or running unlock and simulation checks. The `sync:ocr` command only needs the installed npm dependencies.

- `npm run sync:ocr` — Refresh the OCR worker and four runtimes from installed dependencies. This leaves the local English recognition model untouched.
- `npm run rebuild:ladder` — Recalculate 100 teams from the original ladder data and current rules, overwriting `public/data/presets_bundle.json`.
- `npm run verify:unlocks` — Check unlock rules against independent board and cost snapshots.

The browser benchmark, shop UI test and hydration test use Playwright and Chromium. A normal `npm ci` installs Playwright. Run the first command below only if Playwright is missing.

```bash
# npm install --no-save --package-lock=false playwright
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
node verify-shop.mjs       # Shop Recommendations
node verify-insert.mjs     # Multi-card beam search
npm run check:backend      # Engine and utility formatting
```

## Project structure

The tree shows the main directories and files in the release. The ZIP includes empty `public/assets/`, `public/data/` and `public/ocr/` directories. Git does not track empty directories, so they may be absent from a clone.

```text
web-open-source/
├── LICENSE                       # MITNC-1.1 license for original code
├── docs/
│   └── logo.png
├── resources.mjs                 # Import local resources
├── sync-ocr.mjs                  # Refresh OCR runtimes
├── rebuild-ladder.mjs            # Rebuild ladder teams
├── .gitignore
├── README.md
├── README.zh-TW.md
├── README.en.md
├── package-lock.json
├── tsconfig.json
├── index.html                    # HTML entry point and font preloads
├── package.json                  # Dependencies and npm scripts
├── vite.config.ts                # Build, preload and static asset settings
├── route-pages.ts                # Generate static HTML for each page
├── public/
│   ├── assets/                        # Game artwork and fonts omitted for copyright reasons
│   ├── data/                          # Game data omitted for copyright reasons
│   ├── ocr/                           # Supply the OCR runtime and model separately
│   ├── _headers
│   ├── or-tools-wasm-LICENSE.txt
│   ├── robots.txt
│   ├── sitemap.xml
│   └── terminal-logo.png
├── src/
│   ├── App.tsx                   # Shared state, themes and view selection
│   ├── routes.ts                 # Paths, legacy links and search metadata
│   ├── PageFrame.tsx             # Shared layout for static rendering and hydration
│   ├── main.tsx                  # React hydration and data preloading
│   ├── releases.ts               # Release notes
│   ├── engine/                   # Browser-based TypeScript engine (29 modules)
│   │   ├── fp.ts                 # Q32.32 TrueSync.FP arithmetic
│   │   ├── engine.ts             # Check placement and special tiles, then resolve traits and stars until stable
│   │   ├── balance.ts            # Balance patches and battle_state validation
│   │   ├── bounds.ts             # Conservative star bounds and per-card limits
│   │   ├── optimizer.ts          # Constructive placement and simulated annealing
│   │   ├── packing.ts            # Geometric packing with or-tools-wasm CP-SAT
│   │   ├── prove.ts              # Global optimality proofs with sequential worker reuse
│   │   ├── insertCard.ts         # Incremental search for one or more cards
│   │   ├── shop.ts               # Shop Recommendations
│   │   ├── auditBoard.ts         # Independent geometry and star checks
│   │   ├── bytesDecoder.ts       # Offline VGCE and MemoryPack decoder
│   │   ├── database.ts           # In-memory database with lazy indexing
│   │   ├── service.ts            # Serialization and computation services
│   │   └── browserClient.ts      # Worker scheduling and client API
│   ├── views/                    # Home, Terminal, Characters, Wiki and Presets
│   ├── components/               # Board grid, optimization, shop and import dialogs
│   ├── utils/                    # Assets, OCR, recognition, pinyin search and formatting
│   ├── styles/                   # Theme tokens, global styles and CSS modules
│   └── types/                    # TypeScript definitions
└── verify-*.mjs                  # Standalone feature and engine checks
```

## Asset naming

Store local images and fonts under `public/assets/`. Use `prefix_subject_NN.extension` with lowercase letters and digits for the prefix and subject. Use two digits for the number.

| Directory | Prefix | Subject |
| --- | --- | --- |
| `corebox/idol/` | `idol_` | Character abbreviation, such as `xt` for XingTong |
| `corebox/piece/` | `piece_` | Primary card tag, such as `block` |
| `ui/brand/` | `brand_` | Purpose, such as `logo` |
| `ui/graphics/` | `gfx_` | Graphic motif, such as `orbit` |
| `ui/fonts/` | `font_` | One identifier per font family |

Other categories under `corebox/` also use the directory name as the prefix. All images under `corebox/` use WebP.

**Portrait example.** `idol_xt_03.webp` is XingTong’s Combat portrait. Slots `01` and `02` hold the regular and large Casual portraits. Slots `03` and `04` hold the regular and large Combat portraits. Keep the filename when replacing an image.

**Adding or renaming files.** Update the corresponding entry in `corebox/manifest.json` or `ui/manifest.json`. Paths start with `/assets/`, as in `/assets/corebox/idol/idol_xt_03.webp`. For renamed fonts, also check `src/styles/tokens.css` and `index.html`.

## Developer guide

To change simulation rules, extend features or adjust the interface, use the table below to find the relevant source files and see how to verify your changes.

| Change | Files to edit | How to verify |
| --- | --- | --- |
| Balance or skills | `src/engine/balance.ts` and its `BALANCE_REVISION` | `node verify-balance.mjs` and `node verify-buffs.mjs` |
| Objectives or weights | `src/engine/optimizer.ts` for scoring and search, `src/engine/service.ts` for serialization | `node verify-global.mjs` |
| Shop prices or weights | `src/engine/shopPrices.ts` and `src/engine/shop.ts` | `node verify-shop.mjs` |
| Icons or artwork | Add files to `public/assets/corebox/` or `public/assets/ui/` and update the corresponding `manifest.json` | `node verify-buffs.mjs` |
| Styles or theme colors | `src/styles/tokens.css` and `src/styles/global.css` | Run `npm run dev` and switch between Dark and Light |
| Release notes | `src/releases.ts` for app releases and `public/data/updates.md` for data updates | Run `npm run dev` and open **Updates** in the top bar |
| Screenshot recognition | `src/utils/*Recognizer.ts` and `src/utils/charStatsOcr.ts` | Test game screenshots in **Screenshot Import (Experiential)** |

> **Implementation notes**
> - **Precision.** Use the `BigInt` fixed-point operations in `src/engine/fp.ts` for core calculations. Mixing in JavaScript floating-point arithmetic can change results.
> - **Responsiveness.** Keep optimization, proofs and CP-SAT packing in `optimizer.worker.ts` and `packing.worker.ts`. Avoid synchronous optimizer calls during React rendering.

## Tech stack

- **Frontend** — React 19, TypeScript `^5.7.2` (locked to 5.9.3) and Vite 6
- **Computation** — BigInt Q32.32, Web Workers and `or-tools-wasm` (CP-SAT)
- **Recognition and search** — `tesseract.js` (LSTM OCR), Canvas silhouette matching and `pinyin-pro`
- **Interface** — Lucide React, custom vector icons and CSS variables for Dark and Light themes

## License and disclaimer

Copyright (c) 2026–2027 NJyutong

The original Web code is available under [MITNC-1.1](LICENSE) ([MIT + No Capture](https://github.com/the-shop/mitnc/tree/v1.1)). The license permits commercial use, modification and redistribution by parties who are not excluded under its terms. See [LICENSE](LICENSE) for the full conditions.

The project logo is included with the source and remains the copyright of its creator. The code license does not cover game assets or third-party software. Dependencies retain their own licenses. See `package-lock.json` for versions and the [OR-Tools license](public/or-tools-wasm-LICENSE.txt) for its terms.

This repository provides no game client, asset extraction tools or download links for private resources.

**Unofficial project.** Players developed this tool independently. The project is unaffiliated with the developers, publishers and operators of VirtualCircle. None of these parties has partnered with, authorized or endorsed the project.

**Simulation results.** Calculations, lineup recommendations and simulations are estimates. Game updates, input data and screenshot recognition errors can affect results. Refer to the game and official announcements for current mechanics and values.

**Use at your own risk.** Follow applicable laws, the game’s user agreement and the terms set by relevant rights holders. To the extent permitted by law, the authors and contributors accept no liability for losses arising from a user’s misuse, unauthorized modification or redistribution, or violation of those requirements.

**Rights concerns.** If you believe this project infringes your rights, contact the maintainers through GitHub Issues in this repository. Identify the affected file or page, describe the concern and provide evidence of your rights that is safe to share publicly. Do not post identity documents or other sensitive information. The maintainers will review the report and take appropriate action promptly after verification.
