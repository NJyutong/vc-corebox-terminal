<div align="center">

[简体中文](README.md) · **繁體中文** · [English](README.en.md)

<img src="docs/logo.png" alt="芯盒系統戰術演算終端 Logo" width="140" />

# 虛環（VirtualCircle）芯盒系統戰術演算終端

**純瀏覽器端離線執行的芯盒模擬、自動排布最佳化、截圖辨識與圖鑑工具**

[![Version](https://img.shields.io/badge/version-1.6.2-blue)](#)
[![Data](https://img.shields.io/badge/balance-2026--12--31-brightgreen)](#)
[![License](https://img.shields.io/badge/code%20license-MIT-yellow)](#開源授權條款與免責聲明)
[![Online](https://img.shields.io/badge/live-corebox.cnquake.xyz-8A2BE2)](https://corebox.cnquake.xyz)

[線上體驗](https://corebox.cnquake.xyz) · [頁面網址與部署](#頁面網址與部署) · [快速開始](#快速開始) · [核心功能](#核心功能) · [專案結構](#專案結構) · [開源授權條款與免責聲明](#開源授權條款與免責聲明)

</div>

---

> [!NOTE]
> **非官方社群工具聲明**：本專案由玩家社群獨立開發維護，與《虛環》官方無隸屬、合作或背書關係。所有演算結果僅供參考，請以遊戲內實際效果為準。

所有數值結算、幾何排布搜尋與截圖辨識均在**本機瀏覽器內完成**，不依賴任何後端伺服器，**不會上傳你的截圖或陣容資料**。

## 給玩家：怎麼使用

直接開啟 **[corebox.cnquake.xyz](https://corebox.cnquake.xyz)**（無需安裝，打開即用），常用流程如下：

1. **匯入目前進度**（任選一種）
   - 點「截圖匯入」貼上遊戲截圖，自動辨識棋盤、角色、三維與心得卡庫存，核對無誤後確認匯入。
   - 也可以在「預設與階梯」裡選一套接近的官方階梯陣容一鍵載入再微調。
2. **模擬與微調**
   - 在「演算終端」直接拖曳或旋轉棋子，左側可設定隊伍三維、流派、戰鬥狀態（增益/減益、標記層數、回合效果）。
   - 點選任意棋子即可查看星數來源明細、數值貢獻和啟用的特性。
3. **自動算最佳 / 推薦買卡**
   - 點「自動搭配」讓終端在背景為你尋找最高星數或最高收益的擺法；已有擺盤只想補卡時選「只補新卡」。
   - 打開「商店推薦」填入目前 PT 預算並匯入商店截圖，即可查看最劃算的購買與插卡方案。
4. **儲存與分享**
   - 隨時匯出陣容 `.json` 檔案備份或分享給朋友，下次再匯入即可恢復。

## 核心功能

| 模組 | 說明 |
| --- | --- |
| **演算終端** | 基於 `Q32.32`（`BigInt`）定點數引擎即時結算總星數、綜合能力、開局最大同接與感知開鎖門檻；支援拖曳擺盤、旋轉、星數來源明細、圓桌四維機率、戰鬥狀態預覽及陣容 `.json` 匯入匯出。 |
| **自動搭配與全域證明** | 在獨立 Web Worker 中結合 **模擬退火（Simulated Annealing）** 與 **`or-tools-wasm` CP-SAT** 並行搜尋；支援多目標函式、嚴格全域最佳證明（`prove.ts`）與多卡「只補新卡」束搜尋（`insertCards`）。 |
| **商店買卡推薦** | 按目前 PT 預算與星級/屬性權重推薦購買及插卡方案，支援金卡 `1000 PT` 與免費卡掃描辨識及手動切換。 |
| **截圖匯入（實驗性）** | 基於本機 `tesseract.js` OCR 辨識棋盤配置、隊伍角色與三維、心得卡庫存及戰鬥面板屬性，支援人工校對。 |
| **選手檔案與資料圖鑑** | 涵蓋官方棋盤、心得卡/芯盒、特性、挑戰詞條、特殊格與 100 套 `CoreboxPower_Ladder_V1` 強度階梯陣容，支援拼音/別名模糊搜尋與一鍵匯入演算終端。 |

## 頁面網址與部署

站內導覽使用瀏覽器歷程記錄，支援上一頁、下一頁和重新整理。舊書籤如 `/#terminal` 和 `/#wiki/boards` 會自動切換到對應路徑。

| 頁面 | 路徑 |
| --- | --- |
| [首頁](https://corebox.cnquake.xyz/) | `/` |
| [演算終端](https://corebox.cnquake.xyz/terminal/) | `/terminal/` |
| [選手檔案](https://corebox.cnquake.xyz/characters/) | `/characters/` |
| [芯盒圖鑑](https://corebox.cnquake.xyz/wiki/corebox/) | `/wiki/corebox/` |
| [棋盤圖鑑](https://corebox.cnquake.xyz/wiki/boards/) | `/wiki/boards/` |
| [特性庫](https://corebox.cnquake.xyz/wiki/features/) | `/wiki/features/` |
| [特殊格與策略](https://corebox.cnquake.xyz/wiki/cells/) | `/wiki/cells/` |
| [預設與階梯](https://corebox.cnquake.xyz/presets/) | `/presets/` |

將 `dist/` 的全部內容部署到網域根目錄，保留子目錄並啟用目錄預設檔案 `index.html`。每個頁面都有獨立的標題、摘要和標準網址。請讓伺服器優先傳回對應目錄的 HTML，避免將所有請求重寫到首頁。

若更換網域，請同步修改 `src/routes.ts` 中的 `origin`、[網站地圖](public/sitemap.xml) 和 [爬蟲規則](public/robots.txt)。

建置後執行 `node verify-routes.mjs` 檢查頁面和網站地圖。

### 頁面載入

建置時，React 會為 8 個路徑分別產生包含標題與導覽的靜態 HTML（SSG）。瀏覽器會在首次繪製前讀取已儲存的主題，再透過 `hydrateRoot` 接管頁面。棋盤、庫存與陣容在瀏覽器中載入，需要啟用 JavaScript。

## 快速開始

建議使用 Node.js 24 或更新版本及 npm。儲存庫已包含執行所需的遊戲資料和 OCR 檔案，開發與建置無需上層目錄或額外的資料同步。

在儲存庫根目錄執行（Windows PowerShell 請使用 `npm.cmd`）：

```bash
# 1. 安裝相依套件
npm ci

# 2. 啟動本機開發伺服器（預設 http://127.0.0.1:5173）
npm run dev

# 3. 型別檢查
npm run typecheck

# 4. 正式版建置（輸出至 dist/）
npm run build

# 5. 本機預覽正式版建置
npm run preview
```

### 資料維護

- `npm run sync:ocr` — 從已安裝的相依套件更新 OCR 背景工作執行緒和四個執行階段檔案，保留儲存庫中的英文辨識模型。
- `npm run rebuild:ladder` — 使用原始階梯資料和目前規則重新計算 100 套陣容，覆寫 `public/data/presets_bundle.json`。
- `npm run verify:unlocks` — 比對獨立的棋盤和消耗資料，驗證解鎖規則。

僅執行瀏覽器效能測試、商店介面測試或頁面重新整理測試時才需安裝 Playwright 和 Chromium。

```bash
npm install --no-save --package-lock=false playwright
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

```text
virtualcircle-corebox-web/
├── LICENSE                       # MIT 授權條款（原創程式碼）
├── fixtures/                     # 階梯原始資料與棋盤驗證樣本
├── sync-ocr.mjs                  # 同步 OCR 執行環境
├── rebuild-ladder.mjs            # 重建階梯陣容
├── index.html                    # 入口 HTML（含字型預載入）
├── package.json                  # 相依套件與 npm 指令碼
├── vite.config.ts                # Vite 建置、預載入與靜態資源分發設定
├── route-pages.ts                # 產生各頁面的靜態 HTML
├── public/
│   ├── assets/
│   │   ├── corebox/              # 統一命名的遊戲內視覺資源（821 個 WebP）與 manifest.json
│   │   └── ui/                   # 介面品牌、裝飾圖與 Web 字型（25 個檔案）與 manifest.json
│   ├── data/
│   │   ├── core_bundle.json      # 棋盤、芯盒、特性、角色、技能與平衡規則資料包
│   │   ├── presets_bundle.json   # 預設索引與 100 套階梯完整陣容
│   │   ├── chess_silhouettes.json # 心得卡 24×24 Alpha 剪影範本
│   │   └── updates.md            # 資料更新公告正文
│   └── ocr/                      # tesseract.js 本機 OCR 執行時資源
├── src/
│   ├── App.tsx                   # 全域狀態、主題切換與檢視切換
│   ├── routes.ts                 # 頁面路徑、舊連結相容性與搜尋摘要
│   ├── PageFrame.tsx             # 預先轉譯與瀏覽器共用的頁面架構
│   ├── main.tsx                  # React 接管與資料預載
│   ├── releases.ts               # 前端版本更新日誌
│   ├── engine/                   # 純瀏覽器端 TypeScript 演算引擎（29 個模組）
│   │   ├── fp.ts                 # Q32.32 TrueSync.FP 定點數運算
│   │   ├── engine.ts             # 核心模擬管線（幾何圖、特殊格、不動點結算）
│   │   ├── balance.ts            # 平衡規則補丁與 battle_state 驗證
│   │   ├── bounds.ts             # 星數保守上界與單卡上界
│   │   ├── optimizer.ts          # 構造式排布與模擬退火最佳化器
│   │   ├── packing.ts            # or-tools-wasm CP-SAT 幾何排布
│   │   ├── prove.ts              # 串行重用 Worker 的全域最佳證明排程器
│   │   ├── insertCard.ts         # 增量單卡/多卡插卡搜尋
│   │   ├── shop.ts               # 商店買卡推薦
│   │   ├── auditBoard.ts         # 獨立幾何與星數流水複核
│   │   ├── bytesDecoder.ts       # VGCE / MemoryPack 離線解碼器
│   │   ├── database.ts           # 惰性索引記憶體資料庫
│   │   ├── service.ts            # 統一序列化與計算服務層
│   │   └── browserClient.ts      # Worker 排程與前端呼叫門面
│   ├── views/                    # 首頁 / 演算終端 / 選手檔案 / 資料圖鑑 / 預設與階梯
│   ├── components/               # 棋盤網格、最佳化對話框、買卡推薦、截圖匯入等元件
│   ├── utils/                    # 資源解析、OCR、辨識、拼音搜尋與格式化工具
│   ├── styles/                   # 雙主題 Design Tokens 與全域/模組樣式
│   └── types/                    # TypeScript 型別契約
└── verify-*.mjs                  # 獨立功能與引擎驗證指令碼
```

## 靜態資源命名規範

`public/assets/` 下的全部靜態資源已統一按以下規則命名：

```text
/assets/<資源域>/<分類>/<分類>_<角色縮寫或英文主題>_<兩位序號>.<副檔名>
```

命名範例見[遊戲資源清單](public/assets/corebox/manifest.json)和[介面資源清單](public/assets/ui/manifest.json)。

## 給開發者：二次開發指南

如果你想 Fork 本專案、修改規則或二次開發介面，通常只需要改下面幾個位置：

| 常見需求 | 去哪裡改 | 改完後怎麼驗證 |
| --- | --- | --- |
| **調整平衡性數值 / 技能規則** | `src/engine/balance.ts`（更新規則後同步 `BALANCE_REVISION`） | `node verify-balance.mjs`、`node verify-buffs.mjs` |
| **新增/調整最佳化目標或權重** | `src/engine/optimizer.ts`（搜尋與評分）、`src/engine/service.ts`（結果序列化） | `node verify-global.mjs` |
| **修改商店定價或推薦權重** | `src/engine/shopPrices.ts`、`src/engine/shop.ts` | `node verify-shop.mjs` |
| **替換或新增靜態圖示/立繪** | 按上述命名規範放入 `public/assets/corebox/` 或 `public/assets/ui/` 並更新對應 `manifest.json` | `node verify-buffs.mjs` |
| **修改頁面樣式或雙主題配色** | `src/styles/tokens.css`（變數）、`src/styles/global.css` | `npm run dev` 切換「戰鬥 / 平靜」主題檢查 |
| **修改更新日誌對話框** | `src/releases.ts`（前端版本）、`public/data/updates.md`（資料公告） | `npm run dev` 打開頂部更新記錄對話框 |
| **修改截圖辨識 / OCR 邏輯** | `src/utils/*Recognizer.ts`、`src/utils/charStatsOcr.ts` | 在「截圖匯入」對話框用實機截圖測試 |

> **關鍵設計約定**
> - **數值精度**：引擎內部一律使用 `BigInt` 定點數（`FP`，見 `src/engine/fp.ts`），不要混用普通 JS 浮點直接參與核心結算。
> - **主執行緒流暢度**：耗時運算（最佳化、全域證明、CP-SAT 排布）均執行在 `optimizer.worker.ts` / `packing.worker.ts` 中，不要在 React 元件繪製函式裡直接同步呼叫 `optimizer.ts`。

## 技術架構

- **前端框架**：React 19 · TypeScript 5.7 · Vite 6
- **計算與求解**：BigInt Q32.32 定點引擎 · Web Worker · `or-tools-wasm`（CP-SAT）
- **辨識與搜尋**：`tesseract.js`（LSTM OCR）· Canvas 剪影比對 · `pinyin-pro`
- **圖示與UI**：Lucide React · 原創向量 UI 圖示 · 雙主題 CSS 變數（戰鬥 / 平靜）

## 開源授權條款與免責聲明

- **原創程式碼授權條款**：本專案原創程式碼採用 [MIT License](LICENSE) 開源。
- **第三方許可**：
  - `public/or-tools-wasm-LICENSE.txt`（Apache License 2.0）
- **遊戲資源與資料說明**：`public/assets/` 中的美術素材、圖示、立繪、字型，以及 `fixtures/` 和 `public/data/` 中從網路取得的相關資訊與數值資料，版權均歸《虛環》官方及對應版權方所有，**不包含在 MIT 授權範圍內**，僅限非商業學習、交流與工具展示用途。如有版權問題請透過 Issue 聯絡，我們將及時移除。
- **非官方聲明**：本專案為玩家社群開發的非官方開源工具，與《虛環》官方無隸屬或背書關係。
