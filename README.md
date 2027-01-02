<div align="center">

**简体中文** · [繁體中文](README.zh-TW.md) · [English](README.en.md)

<img src="docs/logo.png" alt="芯盒系统战术演算终端 Logo" width="140" />

# 虚环（VirtualCircle）芯盒系统战术演算终端

**在浏览器中模拟摆盘、优化阵容、识别截图和查阅图鉴**

![版本 1.6.2](https://img.shields.io/badge/%E7%89%88%E6%9C%AC-1.6.2-blue)
![平衡性更新 2027.01.01](https://img.shields.io/badge/%E5%B9%B3%E8%A1%A1%E6%80%A7%E6%9B%B4%E6%96%B0-2027.01.01-brightgreen)
[![代码许可 MITNC-1.1](https://img.shields.io/badge/%E4%BB%A3%E7%A0%81%E8%AE%B8%E5%8F%AF-MITNC--1.1-yellow)](LICENSE)
[![在线地址 corebox.cnquake.xyz](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E5%9C%B0%E5%9D%80-corebox.cnquake.xyz-8A2BE2)](https://corebox.cnquake.xyz)

[在线体验](https://corebox.cnquake.xyz) · [页面地址与部署](#页面地址与部署) · [快速开始](#快速开始) · [核心功能](#核心功能) · [项目结构](#项目结构) · [许可与免责声明](#许可与免责声明)

</div>

---

> [!NOTE]
> **非官方社区工具声明**：本项目由玩家社区独立开发维护，与《虚环》官方无隶属、合作或背书关系。所有演算结果仅供参考，请以游戏内实际效果为准。
>
> **发布版包含 Web 源码和项目 Logo，不分发独立资源包。** 游戏立绘、图标、字体、游戏文本及译文、配置数据等文件的著作权归各自权利人所有。项目不提供这些文件的下载链接，也不分发包含这些文件的构建产物。OCR 运行库和模型需另行准备。
>
> **使用限制**　禁止利用本项目或其衍生版本对《虚环》游戏客户端及其资源进行反编译、反汇编、逆向工程，或绕过游戏的技术保护措施。禁止利用本项目或其衍生版本擅自提取、篡改或传播游戏资源，制作、使用或传播外挂，或实施其他侵害《虚环》开发者、运营方及其他相关权利人合法权益的行为。

资源加载完成后，摆盘、数值计算、搭配搜索和截图识别都可以在浏览器中离线完成，无需另设后端。这些操作不会上传截图或阵容数据。

旧版预设和 `.bytes` 文件有两种例外。本地找不到预设时，客户端会尝试向同站点的 `/api/presets/` 查询。浏览器不支持 Brotli 解压时，解码接口会尝试将文件名和内容发送到 `/api/decode-bytes`。源码包不含这两个服务。

## 给玩家：怎么使用

在浏览器中打开 [corebox.cnquake.xyz](https://corebox.cnquake.xyz) 即可使用，无需安装。

1. **导入当前进度**（任选一种）
   - 在「导入」中选择「截图导入（实验性）」，粘贴游戏截图。核对棋盘、选手、三维（意志、逻辑、感知）和心得卡库存后确认导入。
   - 也可以从「预设与阶梯」载入一套接近当前队伍的官方阶梯阵容，再调整选手和卡片。
2. **模拟与微调**
   - 在「演算终端」拖动或旋转棋子。桌面版可在左栏设置队伍三维、流派和战斗状态，包括增益、减益、标记层数和回合效果。
   - 点选任意棋子即可查看星数来源明细、数值贡献和激活的特性。
3. **计算搭配与买卡推荐**
   - 点「计算搭配」，选择「总星数最高」「综合能力最高」或「开局同接最高」等目标。想保留现有摆盘就选「只补新卡」，允许移动已有棋子就选「全盘重排」。
   - 打开「买卡推荐」，导入商店截图或手动选卡。核对「余额 PT」和「预留 PT」后，比较各方案的花费与插卡收益。
4. **保存与分享**
   - 用「保存/存档」在浏览器中保存和切换搭配，或点「导出 JSON」备份、分享阵容。恢复时选择「导入」→「导入配置 JSON」，打开保存的 `.json` 文件。

## 核心功能

| 模块 | 说明 |
| --- | --- |
| **演算终端** | 拖动或旋转棋子后，终端用 `BigInt` 实现的 `Q32.32` 定点运算实时计算总星数、综合能力、开局最大同接和感知开格门槛。可查看星数来源、圆桌四维概率和战斗状态，支持导入、导出阵容 `.json` 文件。 |
| **计算搭配与全局验证** | Web Worker 按所选目标搜索，可并行运行模拟退火（Simulated Annealing）和 `or-tools-wasm` CP-SAT 排布。限时搜索返回当前找到的方案，只有通过全局验证（`prove.ts`）或达到可证明的上限时才能确认最优。「只补新卡」用束搜索（`insertCards`）尝试多卡组合。 |
| **买卡推荐** | 可用预算为 PT 余额减去预留金额，最低为 0。按星数、属性和特性等权重比较买卡及插卡收益。支持识别金卡（`1000 PT`）和免费卡，也可手动切换免费与原价。 |
| **截图导入（实验性）** | 通过网格定位、头像和剪影匹配识别棋盘布局、队员和心得卡库存，用本地 `tesseract.js` OCR 读取三维和战斗面板数值。导入前可手动校正。 |
| **选手档案、资料图鉴与预设** | 涵盖官方棋盘、心得卡/芯盒、特性、挑战词条、特殊格与 100 套 `CoreboxPower_Ladder_V1` 强度阶梯阵容，支持拼音/别名模糊检索与一键导入演算终端。 |
| **天平赛** | 录入队员、棋盘、心得卡和商店报价，比较不同上场组合的演算结果。 |

## 页面地址与部署

站内导航使用浏览器历史记录，支持前进、后退和刷新。旧书签如 `/#terminal` 和 `/#wiki/boards` 会自动切换到对应路径。

「资料图鉴」下有四个标签页，分别是「芯盒图鉴」「官方棋盘」「特性库」和「特殊格与策略」。

| 页面 | 路径 |
| --- | --- |
| [首页](https://corebox.cnquake.xyz/) | `/` |
| [演算终端](https://corebox.cnquake.xyz/terminal/) | `/terminal/` |
| [选手档案](https://corebox.cnquake.xyz/characters/) | `/characters/` |
| [芯盒图鉴](https://corebox.cnquake.xyz/wiki/corebox/) | `/wiki/corebox/` |
| [官方棋盘](https://corebox.cnquake.xyz/wiki/boards/) | `/wiki/boards/` |
| [特性库](https://corebox.cnquake.xyz/wiki/features/) | `/wiki/features/` |
| [特殊格与策略](https://corebox.cnquake.xyz/wiki/cells/) | `/wiki/cells/` |
| [预设与阶梯](https://corebox.cnquake.xyz/presets/) | `/presets/` |

`dist/` 是站点构建产物。接入资源后，该目录包含游戏数据、美术素材、字体和 OCR 文件。若自行部署，请先核对资源授权、`src/routes.ts` 的站点地址以及 `public/` 中的站点地图和爬虫规则。

以下部署和路由校验步骤适用于已接入完整资源的构建。未导入资源时，首页只显示接入说明。

将 `dist/` 的全部内容部署到域名根目录，保留子目录并启用目录默认文件 `index.html`。每个页面都有独立的标题、摘要和规范网址。请让服务器优先返回对应目录的 HTML，避免把所有请求重写到首页。

在 Cloudflare Pages 上，`public/_headers` 要求浏览器和 CDN 在复用 HTML 前重新验证，避免旧页面引用已替换的脚本。其他静态托管服务也应为 HTML 启用重新验证，文件名带哈希的 JS 和 CSS 可以长期缓存。

如更换域名，请同步修改 `src/routes.ts` 中的 `origin`、[站点地图](public/sitemap.xml) 和 [爬虫规则](public/robots.txt)。

构建后运行 `node verify-routes.mjs` 检查页面和站点地图。

### 页面加载

接入完整资源后，React 在构建时为 8 个路径分别生成包含标题和导航的静态 HTML（SSG）。浏览器在首次绘制前读取已保存的主题，随后通过 `hydrateRoot` 接管页面。棋盘、库存和阵容在浏览器内加载，需要启用 JavaScript。

## 快速开始

建议使用 Node.js 24 或更新版本及 npm。

未提供本地资源包时，开发页面显示接入说明。此时仍可用 `npm run build` 编译应用代码并生成预览页，但无法演算或识别截图。准备脚本会在缺失时创建空字典和空图标，这些文件已由 Git 忽略。

在仓库根目录运行以下命令。Windows PowerShell 可用 `npm.cmd` 代替 `npm`。启动开发服务器后，另开终端执行检查和构建，或按 Ctrl+C 停止服务器再继续。

```bash
# 1. 安装依赖
npm ci

# 可选：导入已获授权的本地资源，跳过此步可预览源码版
npm run resources -- ../web-resources

# 2. 启动本地开发服务器（默认 http://127.0.0.1:5173）
npm run dev

# 3. 类型检查
npm run typecheck

# 4. 生产构建（输出至 dist/）
npm run build

# 5. 本地预览生产构建
npm run preview
```

### 本地资源

请将有权使用的资源包放在仓库外。上面的命令假设它与仓库同级，目录名为 `web-resources`。更新前请停止开发服务器。

导入命令会把资源复制到 Git 忽略的本地路径，覆盖同名文件。资源更新后需重新导入。资源包包含在浏览器中执行的 OCR 代码，请只使用可信来源。构建时，`sync-roster.mjs` 只更新本地副本中的角色数据。

### 数据维护

重建阶梯、校验开格和运行演算测试前，请先导入匹配版本的资源包。`sync:ocr` 只需已安装的 npm 依赖。

- `npm run sync:ocr` — 从已安装的依赖更新 OCR 工作线程和四个运行时文件，保留本地已有的英文识别模型。
- `npm run rebuild:ladder` — 使用原始阶梯数据和当前规则重算 100 套阵容，覆盖 `public/data/presets_bundle.json`。
- `npm run verify:unlocks` — 对照独立的棋盘和消耗数据校验解锁规则。

浏览器性能、商店界面和页面刷新测试使用 Playwright 与 Chromium。`npm ci` 已安装 Playwright，只有缺少该依赖时才需执行下面的第一条命令。

```bash
# npm install --no-save --package-lock=false playwright
npx playwright install chromium
node bench-browser.mjs
node verify-shop-browser.mjs
npm run build
node verify-hydration.mjs
```

### 常用校验脚本

```bash
# 在仓库根目录运行独立模块校验
node verify-buffs.mjs      # 角色修正、标记、回合效果与图标校验
node verify-balance.mjs    # 平衡补丁校验
node verify-shop.mjs       # 商店推荐逻辑校验
node verify-insert.mjs     # 多卡插卡束搜索校验

# 代码格式检查（引擎与工具模块）
npm run check:backend
```

## 项目结构

以下列出发布版的主要目录和文件。ZIP 中的 `public/assets/`、`public/data/` 和 `public/ocr/` 均为空目录。Git 不跟踪空目录，克隆仓库后可能看不到它们。

```text
web-open-source/
├── LICENSE                       # MITNC-1.1 许可证（原创代码）
├── docs/
│   └── logo.png
├── resources.mjs                 # 导入本地资源
├── sync-ocr.mjs                  # 同步 OCR 运行时
├── rebuild-ladder.mjs            # 重建阶梯阵容
├── .gitignore
├── README.md
├── README.zh-TW.md
├── README.en.md
├── package-lock.json
├── tsconfig.json
├── index.html                    # 入口 HTML（含字体预加载）
├── package.json                  # 依赖与 npm 脚本
├── vite.config.ts                # Vite 构建、预加载与静态资源分发配置
├── route-pages.ts                # 生成各页面的静态 HTML
├── public/
│   ├── assets/                        # 游戏图片和字体，因版权限制未附带
│   ├── data/                          # 游戏数据，因版权限制未附带
│   ├── ocr/                           # OCR 运行库和模型需另行准备
│   ├── _headers
│   ├── or-tools-wasm-LICENSE.txt
│   ├── robots.txt
│   ├── sitemap.xml
│   └── terminal-logo.png
├── src/
│   ├── App.tsx                   # 全局状态、主题切换与视图调度
│   ├── routes.ts                 # 页面路径、旧链接兼容与搜索摘要
│   ├── PageFrame.tsx             # 预渲染与浏览器共用的页面框架
│   ├── main.tsx                  # React 接管与数据预加载
│   ├── releases.ts               # 前端版本更新日志
│   ├── engine/                   # 纯浏览器端 TypeScript 演算引擎（29 个模块）
│   │   ├── fp.ts                 # Q32.32 TrueSync.FP 定点数运算
│   │   ├── engine.ts             # 校验摆放位置、处理特殊格，反复计算特性和星数直到稳定
│   │   ├── balance.ts            # 平衡规则补丁与 battle_state 校验
│   │   ├── bounds.ts             # 估算总星数和单卡星数上限
│   │   ├── optimizer.ts          # 构造式排布与模拟退火优化器
│   │   ├── packing.ts            # or-tools-wasm CP-SAT 几何排布
│   │   ├── prove.ts              # 串行复用 Worker 的全局最优证明调度器
│   │   ├── insertCard.ts         # 增量单卡/多卡插卡搜索
│   │   ├── shop.ts               # 买卡推荐
│   │   ├── auditBoard.ts         # 独立复核棋子位置和星数变化
│   │   ├── bytesDecoder.ts       # VGCE / MemoryPack 离线解码器
│   │   ├── database.ts           # 惰性索引内存数据库
│   │   ├── service.ts            # 处理计算请求并序列化结果
│   │   └── browserClient.ts      # 调度 Worker 并提供前端接口
│   ├── views/                    # 首页 / 演算终端 / 选手档案 / 资料图鉴 / 预设与阶梯
│   ├── components/               # 棋盘网格、优化弹窗、买卡推荐、截图导入等组件
│   ├── utils/                    # 资源解析、OCR、识别、拼音搜索与格式化工具
│   ├── styles/                   # 双主题 Design Tokens 与全局/模块样式
│   └── types/                    # TypeScript 类型定义
└── verify-*.mjs                  # 独立功能与引擎校验脚本
```

## 静态资源命名规范

本地资源包里的图片和字体放在 `public/assets/` 下。文件名采用 `前缀_主题_序号.扩展名`，前缀和主题只用小写英文字母与数字，序号用两位数字。

| 资源目录 | 文件前缀 | 主题怎么选 |
| --- | --- | --- |
| `corebox/idol/` | `idol_` | 角色缩写，如星瞳用 `xt` |
| `corebox/piece/` | `piece_` | 心得卡主标签，如格挡用 `block` |
| `ui/brand/` | `brand_` | 标识用途，如 `logo` |
| `ui/graphics/` | `gfx_` | 图形内容，如轨道用 `orbit` |
| `ui/fonts/` | `font_` | 同一字族共用一个代号 |

其他 `corebox/` 分类也用目录名作前缀，图片统一用 WebP 格式。

**以角色头像为例**，`idol_xt_03.webp` 是星瞳的「武 · 赛场」头像。`01` 和 `02` 对应「文 · 日常」的普通头像和大图，`03` 和 `04` 对应「武 · 赛场」的普通头像和大图。替换原图时沿用原文件名。

**新增或改名时**，更新对应的 `corebox/manifest.json` 或 `ui/manifest.json`。清单中的路径从 `/assets/` 开始，例如 `/assets/corebox/idol/idol_xt_03.webp`。字体改名后还要检查 `src/styles/tokens.css` 和 `index.html`。

## 给开发者：二次开发指南

修改规则、扩展功能或调整界面时，可按下表查找对应文件和验证方法。

| 常见需求 | 去哪里改 | 改完后怎么验证 |
| --- | --- | --- |
| **调整平衡性数值 / 技能规则** | `src/engine/balance.ts`（更新规则后同步 `BALANCE_REVISION`） | `node verify-balance.mjs`、`node verify-buffs.mjs` |
| **新增/调整优化目标或权重** | `src/engine/optimizer.ts`（搜索与评分）、`src/engine/service.ts`（结果序列化） | `node verify-global.mjs` |
| **修改商店定价或推荐权重** | `src/engine/shopPrices.ts`、`src/engine/shop.ts` | `node verify-shop.mjs` |
| **替换或新增静态图标/立绘** | 按上述命名规范放入 `public/assets/corebox/` 或 `public/assets/ui/` 并更新对应 `manifest.json` | `node verify-buffs.mjs` |
| **修改页面样式或双主题配色** | `src/styles/tokens.css`（变量）、`src/styles/global.css` | `npm run dev` 切换「赛场 / 日常」主题检查 |
| **修改更新日志弹窗** | `src/releases.ts`（前端版本）、`public/data/updates.md`（数据公告） | `npm run dev` 打开顶部的「更新记录」 |
| **修改截图识别 / OCR 逻辑** | `src/utils/*Recognizer.ts`、`src/utils/charStatsOcr.ts` | 在「截图导入（实验性）」弹窗用实机截图测试 |

> **实现注意事项**
> - **数值精度**：引擎内部一律使用 `BigInt` 定点数（`FP`，见 `src/engine/fp.ts`），不要混用普通 JS 浮点直接参与核心结算。
> - **后台计算**：重计算（优化、全局验证、CP-SAT 排布）均运行在 `optimizer.worker.ts` / `packing.worker.ts` 中，不要在 React 组件渲染函数里直接同步调用 `optimizer.ts`。

## 技术栈

- **前端框架**：React 19 · TypeScript `^5.7.2`（锁定版本 5.9.3） · Vite 6
- **计算与求解**：BigInt Q32.32 定点引擎 · Web Worker · `or-tools-wasm`（CP-SAT）
- **识别与检索**：`tesseract.js`（LSTM OCR）· Canvas 剪影匹配 · `pinyin-pro`
- **图标与界面**：Lucide React · 原创矢量 UI 图标 · 双主题 CSS 变量（赛场 / 日常）

## 许可与免责声明

Copyright (c) 2026–2027 NJyutong

原创 Web 代码按 [MITNC-1.1](LICENSE)（[MIT + No Capture](https://github.com/the-shop/mitnc/tree/v1.1)）公开源码。未被条款排除的使用者可按许可进行商业使用、修改和再分发。具体条件以 [LICENSE](LICENSE) 为准。

项目 Logo 随源码提供，著作权归原作者所有。游戏资源和第三方软件不在本项目的代码许可范围内。依赖版本见 `package-lock.json`，各依赖沿用各自的许可。参见 [OR-Tools 许可](public/or-tools-wasm-LICENSE.txt)。

本仓库不提供游戏客户端、资源提取工具或私有资源下载地址。

**非官方声明**　本项目由玩家独立开发，与《虚环》的开发商、发行商及运营方无隶属或合作关系，未获上述各方的官方授权或背书。

**演算结果**　数值计算、阵容推荐和模拟结果仅供参考。游戏版本、输入数据和截图识别误差都可能影响结果，请以游戏内实际表现及官方公告为准。

**使用风险**　请遵守适用法律法规、游戏用户协议及相关权利人的授权条件。在法律允许的范围内，项目作者及贡献者不对因使用者不当使用、擅自修改或分发、违反上述规定而造成的损失承担责任。

**权利反馈**　如您认为本项目侵犯了您的合法权益，请通过本仓库的 GitHub Issues 联系维护者，注明涉及的文件路径或页面、具体问题及可公开的权属证明。请勿在公开留言中提交身份证件或其他敏感信息。维护者将在核实后及时采取必要措施。
