<div align="center">

[简体中文](README.md) · **繁體中文** · [English](README.en.md)

<img src="docs/logo.png" alt="芯盒系統戰術演算終端 Logo" width="140" />

# 虛環（VirtualCircle）芯盒系統戰術演算終端

**在瀏覽器中模擬棋盤配置、最佳化陣容、辨識截圖及查閱圖鑑**

![版本 1.6.2](https://img.shields.io/badge/%E7%89%88%E6%9C%AC-1.6.2-blue)
![平衡性更新 2027.01.01](https://img.shields.io/badge/%E5%B9%B3%E8%A1%A1%E6%80%A7%E6%9B%B4%E6%96%B0-2027.01.01-brightgreen)
[![程式碼授權 MITNC-1.1](https://img.shields.io/badge/%E7%A8%8B%E5%BC%8F%E7%A2%BC%E6%8E%88%E6%AC%8A-MITNC--1.1-yellow)](LICENSE)
[![線上網址 corebox.cnquake.xyz](https://img.shields.io/badge/%E7%B7%9A%E4%B8%8A%E7%B6%B2%E5%9D%80-corebox.cnquake.xyz-8A2BE2)](https://corebox.cnquake.xyz)

[線上體驗](https://corebox.cnquake.xyz) · [頁面網址與部署](#頁面網址與部署) · [快速開始](#快速開始) · [核心功能](#核心功能) · [專案結構](#專案結構) · [授權條款與免責聲明](#授權條款與免責聲明)

</div>

---

> [!NOTE]
> **非官方社群工具聲明**：本專案由玩家社群獨立開發維護，與《虛環》官方無隸屬、合作或背書關係。所有演算結果僅供參考，請以遊戲內實際效果為準。
>
> **發行版包含 Web 原始碼與專案 Logo，不散布獨立資源包。** 遊戲立繪、圖示、字型、遊戲文字及譯文、設定資料等檔案的著作權歸各權利人所有。本專案不提供這些檔案的下載連結，也不散布含有這些檔案的建置成品。OCR 執行環境與模型需另行準備。
>
> **使用限制**　禁止利用本專案或其衍生版本對《虛環》遊戲用戶端及其資源進行反編譯、反組譯、逆向工程，或規避遊戲的技術保護措施。禁止利用本專案或其衍生版本擅自擷取、竄改或散布遊戲資源，製作、使用或散布外掛，或從事其他侵害《虛環》開發者、營運方及其他相關權利人合法權益的行為。

資源載入後，棋盤配置、數值計算、搭配搜尋及截圖辨識都可在瀏覽器中離線完成，無需另設後端。這些操作不會上傳截圖或陣容資料。

舊版預設與 `.bytes` 檔案有兩種例外。本機找不到預設時，用戶端會嘗試向同一網站的 `/api/presets/` 查詢。瀏覽器不支援 Brotli 解壓縮時，解碼介面會嘗試將檔名和內容傳送至 `/api/decode-bytes`。原始碼包未包含這兩項服務。

## 給玩家：怎麼使用

用瀏覽器開啟 [corebox.cnquake.xyz](https://corebox.cnquake.xyz) 即可使用，無須安裝。

1. **匯入目前進度**（任選一種）
   - 在「匯入」中選擇「匯入螢幕擷取畫面（實驗性）」，貼上遊戲截圖。核對棋盤、選手、三維（意志、邏輯、感知）和心得卡庫存後確認匯入。
   - 也可以從「預設與階梯」載入一套接近目前隊伍的官方階梯陣容，再調整選手和卡片。
2. **模擬與微調**
   - 在「演算終端」拖曳或旋轉棋子。桌面版可在左欄設定隊伍三維、流派和戰鬥狀態，包括增益、減益、標記層數與回合效果。
   - 點選任意棋子即可查看星數來源明細、數值貢獻和啟用的特性。
3. **計算搭配與買卡推薦**
   - 點選「計算搭配」，選擇「總星數最高」「綜合能力最高」或「開局同接最高」等目標。想保留目前配置就選「只補新卡」，允許移動現有棋子就選「全盤重排」。
   - 開啟「買卡推薦」，匯入商店截圖或手動選卡。核對「餘額 PT」和「預留 PT」後，比較各方案的花費與插卡效益。
4. **儲存與分享**
   - 用「儲存/存檔」在瀏覽器中儲存及切換搭配，或點選「匯出 JSON」備份、分享陣容。還原時選擇「匯入」→「匯入配置 JSON」，開啟儲存的 `.json` 檔案。

## 核心功能

| 模組 | 說明 |
| --- | --- |
| **演算終端** | 拖曳或旋轉棋子後，終端以 `BigInt` 實作的 `Q32.32` 定點運算即時計算總星數、綜合能力、開局最大同接與感知開格門檻。可查看星數來源、圓桌四維機率和戰鬥狀態，支援匯入、匯出陣容 `.json` 檔案。 |
| **計算搭配與全局驗證** | Web Worker 依選定目標搜尋，可並行執行模擬退火（Simulated Annealing）和 `or-tools-wasm` CP-SAT 排布。限時搜尋會傳回目前找到的方案，只有通過全局驗證（`prove.ts`）或達到可證明的上限時才能確認最佳解。「只補新卡」以束搜尋（`insertCards`）嘗試多卡組合。 |
| **買卡推薦** | 可用預算為 PT 餘額扣除預留金額，最低為 0。依星數、屬性與特性等權重比較購卡及插卡效益。支援辨識金卡（`1000 PT`）和免費卡，也可手動切換免費與原價。 |
| **匯入螢幕擷取畫面（實驗性）** | 透過網格定位、頭像和剪影比對辨識棋盤配置、隊員與心得卡庫存，以本機 `tesseract.js` OCR 讀取三維及戰鬥面板數值。匯入前可手動校正。 |
| **選手檔案、資料圖鑑與預設** | 涵蓋官方棋盤、心得卡/芯盒、特性、挑戰詞條、特殊格與 100 套 `CoreboxPower_Ladder_V1` 強度階梯陣容，支援拼音/別名模糊搜尋與一鍵匯入演算終端。 |
| **天平賽** | 輸入隊員、棋盤、心得卡和商店價格，比較不同上場組合的演算結果。 |

## 頁面網址與部署

站內導覽使用瀏覽器歷程記錄，支援上一頁、下一頁和重新整理。舊書籤如 `/#terminal` 和 `/#wiki/boards` 會自動切換到對應路徑。

「資料圖鑑」下有四個分頁，分別是「芯盒圖鑑」「官方棋盤」「特性庫」和「特殊格與策略」。

| 頁面 | 路徑 |
| --- | --- |
| [首頁](https://corebox.cnquake.xyz/) | `/` |
| [演算終端](https://corebox.cnquake.xyz/terminal/) | `/terminal/` |
| [選手檔案](https://corebox.cnquake.xyz/characters/) | `/characters/` |
| [芯盒圖鑑](https://corebox.cnquake.xyz/wiki/corebox/) | `/wiki/corebox/` |
| [官方棋盤](https://corebox.cnquake.xyz/wiki/boards/) | `/wiki/boards/` |
| [特性庫](https://corebox.cnquake.xyz/wiki/features/) | `/wiki/features/` |
| [特殊格與策略](https://corebox.cnquake.xyz/wiki/cells/) | `/wiki/cells/` |
| [預設與階梯](https://corebox.cnquake.xyz/presets/) | `/presets/` |

完整建置後，`dist/` 會包含遊戲資料、美術素材、字型與 OCR 檔案。自行部署前，請確認資源授權、`src/routes.ts` 的網站網址，以及 `public/` 中的網站地圖和爬蟲規則。

以下部署與路由驗證步驟適用於已匯入完整資源的建置版本。未匯入資源時，首頁只顯示設定說明。

將 `dist/` 的全部內容部署到網域根目錄，保留子目錄並啟用目錄預設檔案 `index.html`。每個頁面都有獨立的標題、摘要和標準網址。請讓伺服器優先傳回對應目錄的 HTML，避免將所有請求重寫到首頁。

在 Cloudflare Pages 上，`public/_headers` 要求瀏覽器與 CDN 在重用 HTML 前重新驗證，避免舊頁面引用已替換的指令碼。其他靜態託管服務也應為 HTML 啟用重新驗證，檔名含雜湊值的 JS 和 CSS 可以長期快取。

若更換網域，請同步修改 `src/routes.ts` 中的 `origin`、[網站地圖](public/sitemap.xml) 和 [爬蟲規則](public/robots.txt)。

建置後執行 `node verify-routes.mjs` 檢查頁面和網站地圖。

### 頁面載入

匯入完整資源後，React 會在建置時為 8 個路徑分別產生包含標題與導覽的靜態 HTML（SSG）。瀏覽器會在首次繪製前讀取已儲存的主題，再透過 `hydrateRoot` 接管頁面。棋盤、庫存與陣容在瀏覽器中載入，需要啟用 JavaScript。

## 快速開始

建議使用 Node.js 24 或更新版本及 npm。

若未匯入本機資源包，開發頁面會顯示設定說明。此時仍可用 `npm run build` 編譯程式並產生預覽頁，但無法演算或辨識截圖。準備指令會為缺少的字典和圖示建立空白檔案，Git 會忽略這些檔案。

在儲存庫根目錄執行以下指令。Windows PowerShell 可用 `npm.cmd` 取代 `npm`。啟動開發伺服器後，請另開終端機檢查及建置，或按 Ctrl+C 停止伺服器後再繼續。

```bash
# 1. 安裝相依套件
npm ci

# 選用：匯入已獲授權的本機資源，略過此步可預覽原始碼版
npm run resources -- ../web-resources

# 2. 啟動本機開發伺服器（預設 http://127.0.0.1:5173）
npm run dev

# 3. 型別檢查
npm run typecheck

# 4. 正式版建置（輸出至 dist/）
npm run build

# 5. 本機預覽正式版建置
npm run preview
```

### 本機資源

請將有權使用的資源包放在儲存庫外。上述指令假設它與儲存庫同層，目錄名稱為 `web-resources`。更新前請停止開發伺服器。

匯入指令會將資源複製到 Git 忽略的本機路徑，並覆蓋同名檔案。更新資源後請重新匯入。資源包內含在瀏覽器中執行的 OCR 程式，請只使用可信任的來源。建置時，`sync-roster.mjs` 只會更新本機副本中的角色資料。

### 資料維護

重建階梯、驗證開格及執行演算測試前，請先匯入版本相符的資源包。`sync:ocr` 只需已安裝的 npm 相依套件。

- `npm run sync:ocr` — 從已安裝的相依套件更新 OCR 背景工作執行緒和四個執行階段檔案，保留本機已有的英文辨識模型。
- `npm run rebuild:ladder` — 使用原始階梯資料和目前規則重新計算 100 套陣容，覆寫 `public/data/presets_bundle.json`。
- `npm run verify:unlocks` — 比對獨立的棋盤和消耗資料，驗證解鎖規則。

瀏覽器效能、商店介面和頁面重新整理測試會用到 Playwright 與 Chromium。`npm ci` 已安裝 Playwright，只有缺少該套件時才需執行下方第一行指令。

```bash
# npm install --no-save --package-lock=false playwright
npx playwright install chromium
node bench-browser.mjs
node verify-shop-browser.mjs
npm run build
node verify-hydration.mjs
```

### 常用驗證指令碼

```bash
# 在儲存庫根目錄執行獨立模組驗證
node verify-buffs.mjs      # 角色修正、標記、回合效果與圖示驗證
node verify-balance.mjs    # 平衡補丁驗證
node verify-shop.mjs       # 商店推薦邏輯驗證
node verify-insert.mjs     # 多卡插卡束搜尋驗證

# 程式碼格式檢查（引擎與工具模組）
npm run check:backend
```

## 專案結構

以下列出發行版的主要目錄與檔案。ZIP 中的 `public/assets/`、`public/data/` 和 `public/ocr/` 均為空目錄。Git 不追蹤空目錄，複製儲存庫後可能看不到這些目錄。

```text
web-open-source/
├── LICENSE                       # MITNC-1.1 授權條款（原創程式碼）
├── docs/
│   └── logo.png
├── resources.mjs                 # 匯入本機資源
├── sync-ocr.mjs                  # 同步 OCR 執行環境
├── rebuild-ladder.mjs            # 重建階梯陣容
├── .gitignore
├── README.md
├── README.zh-TW.md
├── README.en.md
├── package-lock.json
├── tsconfig.json
├── index.html                    # 入口 HTML（含字型預載入）
├── package.json                  # 相依套件與 npm 指令碼
├── vite.config.ts                # Vite 建置、預載入與靜態資源分發設定
├── route-pages.ts                # 產生各頁面的靜態 HTML
├── public/
│   ├── assets/                        # 遊戲圖片與字型，因著作權限制未附
│   ├── data/                          # 遊戲資料，因著作權限制未附
│   ├── ocr/                           # OCR 執行環境與模型需另行準備
│   ├── _headers
│   ├── or-tools-wasm-LICENSE.txt
│   ├── robots.txt
│   ├── sitemap.xml
│   └── terminal-logo.png
├── src/
│   ├── App.tsx                   # 全域狀態、主題切換與檢視切換
│   ├── routes.ts                 # 頁面路徑、舊連結相容性與搜尋摘要
│   ├── PageFrame.tsx             # 預先轉譯與瀏覽器共用的頁面架構
│   ├── main.tsx                  # React 接管與資料預載
│   ├── releases.ts               # 前端版本更新日誌
│   ├── engine/                   # 純瀏覽器端 TypeScript 演算引擎（29 個模組）
│   │   ├── fp.ts                 # Q32.32 TrueSync.FP 定點數運算
│   │   ├── engine.ts             # 驗證擺放位置、處理特殊格，反覆計算特性與星數直到穩定
│   │   ├── balance.ts            # 平衡規則補丁與 battle_state 驗證
│   │   ├── bounds.ts             # 估算總星數和單卡星數上限
│   │   ├── optimizer.ts          # 構造式排布與模擬退火最佳化器
│   │   ├── packing.ts            # or-tools-wasm CP-SAT 幾何排布
│   │   ├── prove.ts              # 串行重用 Worker 的全局驗證排程器
│   │   ├── insertCard.ts         # 增量單卡/多卡插卡搜尋
│   │   ├── shop.ts               # 買卡推薦
│   │   ├── auditBoard.ts         # 獨立檢查棋子位置及星數變化
│   │   ├── bytesDecoder.ts       # VGCE / MemoryPack 離線解碼器
│   │   ├── database.ts           # 惰性索引記憶體資料庫
│   │   ├── service.ts            # 處理運算請求並序列化結果
│   │   └── browserClient.ts      # 安排 Worker 工作並提供前端介面
│   ├── views/                    # 首頁 / 演算終端 / 選手檔案 / 資料圖鑑 / 預設與階梯
│   ├── components/               # 棋盤網格、最佳化對話框、買卡推薦、匯入螢幕擷取畫面等元件
│   ├── utils/                    # 資源解析、OCR、辨識、拼音搜尋與格式化工具
│   ├── styles/                   # 雙主題 Design Tokens 與全域/模組樣式
│   └── types/                    # TypeScript 型別定義
└── verify-*.mjs                  # 獨立功能與引擎驗證指令碼
```

## 靜態資源命名規範

本機資源包的圖片與字型放在 `public/assets/` 下。檔名採用 `前綴_主題_序號.副檔名`，前綴和主題只用小寫英文字母與數字，序號用兩位數字。

| 資源目錄 | 檔名前綴 | 主題選法 |
| --- | --- | --- |
| `corebox/idol/` | `idol_` | 角色縮寫，如星瞳用 `xt` |
| `corebox/piece/` | `piece_` | 心得卡主標籤，如格擋用 `block` |
| `ui/brand/` | `brand_` | 標誌用途，如 `logo` |
| `ui/graphics/` | `gfx_` | 圖形內容，如軌道用 `orbit` |
| `ui/fonts/` | `font_` | 同一字型家族共用一個代號 |

其他 `corebox/` 分類也用目錄名稱作為前綴，圖片統一使用 WebP 格式。

**以角色頭像為例**，`idol_xt_03.webp` 是星瞳的「武 · 賽場」頭像。`01` 和 `02` 對應「文 · 日常」的一般頭像和大圖，`03` 和 `04` 對應「武 · 賽場」的一般頭像和大圖。替換原圖時沿用原檔名。

**新增或重新命名時**，更新對應的 `corebox/manifest.json` 或 `ui/manifest.json`。清單中的路徑從 `/assets/` 開始，例如 `/assets/corebox/idol/idol_xt_03.webp`。字型檔改名後也要檢查 `src/styles/tokens.css` 和 `index.html`。

## 給開發者：二次開發指南

如果你想修改演算規則、擴充功能或調整介面，可以查閱下表，找出相關原始碼與驗證方式。

| 常見需求 | 去哪裡改 | 改完後怎麼驗證 |
| --- | --- | --- |
| **調整平衡性數值 / 技能規則** | `src/engine/balance.ts`（更新規則後同步 `BALANCE_REVISION`） | `node verify-balance.mjs`、`node verify-buffs.mjs` |
| **新增/調整最佳化目標或權重** | `src/engine/optimizer.ts`（搜尋與評分）、`src/engine/service.ts`（結果序列化） | `node verify-global.mjs` |
| **修改商店定價或推薦權重** | `src/engine/shopPrices.ts`、`src/engine/shop.ts` | `node verify-shop.mjs` |
| **替換或新增靜態圖示/立繪** | 按上述命名規範放入 `public/assets/corebox/` 或 `public/assets/ui/` 並更新對應 `manifest.json` | `node verify-buffs.mjs` |
| **修改頁面樣式或雙主題配色** | `src/styles/tokens.css`（變數）、`src/styles/global.css` | `npm run dev` 切換「賽場 / 日常」主題檢查 |
| **修改更新日誌對話框** | `src/releases.ts`（前端版本）、`public/data/updates.md`（資料公告） | `npm run dev` 開啟頂端的「更新紀錄」 |
| **修改截圖辨識 / OCR 邏輯** | `src/utils/*Recognizer.ts`、`src/utils/charStatsOcr.ts` | 在「匯入螢幕擷取畫面（實驗性）」對話框用實機截圖測試 |

> **實作注意事項**
> - **數值精度**：引擎內部一律使用 `BigInt` 定點數（`FP`，見 `src/engine/fp.ts`），不要混用普通 JS 浮點直接參與核心結算。
> - **背景運算**：耗時運算（最佳化、全局驗證、CP-SAT 排布）均執行在 `optimizer.worker.ts` / `packing.worker.ts` 中，不要在 React 元件的渲染函式裡直接同步呼叫 `optimizer.ts`。

## 技術架構

- **前端框架**：React 19 · TypeScript `^5.7.2`（鎖定版本 5.9.3） · Vite 6
- **計算與求解**：BigInt Q32.32 定點引擎 · Web Worker · `or-tools-wasm`（CP-SAT）
- **辨識與搜尋**：`tesseract.js`（LSTM OCR）· Canvas 剪影比對 · `pinyin-pro`
- **圖示與介面**：Lucide React · 原創向量 UI 圖示 · 雙主題 CSS 變數（賽場 / 日常）

## 授權條款與免責聲明

Copyright (c) 2026–2027 NJyutong

原創 Web 程式碼依 [MITNC-1.1](LICENSE)（[MIT + No Capture](https://github.com/the-shop/mitnc/tree/v1.1)）公開。未被條款排除的使用者可依授權進行商業使用、修改及再散布。詳細條件以 [LICENSE](LICENSE) 為準。

專案 Logo 隨原始碼提供，著作權歸原作者所有。遊戲資源及第三方軟體不在本專案的程式碼授權範圍內。相依套件版本見 `package-lock.json`，各套件沿用各自的授權。參閱 [OR-Tools 授權條款](public/or-tools-wasm-LICENSE.txt)。

本儲存庫不提供遊戲用戶端、資源擷取工具或私人資源下載連結。

**非官方聲明**　本專案由玩家獨立開發，與《虛環》的開發商、發行商及營運商無隸屬或合作關係，亦未獲上述各方的官方授權或背書。

**演算結果**　數值計算、陣容推薦及模擬結果僅供參考。遊戲版本、輸入資料及截圖辨識誤差都可能影響結果，請以遊戲內實際表現及官方公告為準。

**使用風險**　請遵守適用法令、遊戲使用者協議及相關權利人的授權條件。在法律允許的範圍內，專案作者及貢獻者不對因使用者不當使用、擅自修改或散布、違反上述規定而造成的損失負責。

**權利申訴**　如您認為本專案侵害您的合法權益，請透過本儲存庫的 GitHub Issues 聯絡維護者，註明涉及的檔案路徑或頁面、具體問題及可公開的權利證明。請勿在公開留言中提供身分證件或其他敏感資訊。維護者查證後會儘速採取必要措施。
