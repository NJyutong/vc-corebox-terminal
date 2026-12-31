<div align="center">

<img src="docs/logo.png" alt="芯盒系统战术演算终端 Logo" width="140" />

# 虚环（VirtualCircle）芯盒系统战术演算终端

**纯浏览器端离线运行的芯盒模拟、自动排布优化、截图识别与图鉴工具**

[![Version](https://img.shields.io/badge/version-1.6.2-blue)](#)
[![Data](https://img.shields.io/badge/balance-2026--12--31-brightgreen)](#)
[![License](https://img.shields.io/badge/code%20license-MIT-yellow)](#开源协议与免责声明)
[![Online](https://img.shields.io/badge/live-corebox.cnquake.xyz-8A2BE2)](https://corebox.cnquake.xyz)

[在线体验](https://corebox.cnquake.xyz) · [快速开始](#快速开始) · [核心功能](#核心功能) · [项目结构](#项目结构) · [开源协议与免责声明](#开源协议与免责声明)

</div>

---

> [!NOTE]
> **非官方社区工具声明**：本项目由玩家社区独立开发维护，与《虚环》官方无隶属、合作或背书关系。所有演算结果仅供参考，请以游戏内实际效果为准。

所有数值结算、几何排布搜索与截图识别均在**本地浏览器内完成**，不依赖任何后端服务器，**不会上传你的截图或阵容数据**。

## 给玩家：怎么使用

直接访问在线地址 **[corebox.cnquake.xyz](https://corebox.cnquake.xyz)**（无需安装，打开即用），常用流程如下：

1. **导入当前进度**（任选一种）
   - 点「截图导入」粘贴游戏截图，自动识别棋盘、角色、三维与心得卡库存，核对无误后确认导入。
   - 也可以在「预设与阶梯」里选一套接近的官方阶梯阵容一键载入再微调。
2. **模拟与微调**
   - 在「演算终端」直接拖拽或旋转棋子，左侧可配置队伍三维、流派、战斗状态（增益/减益、标记层数、回合效果）。
   - 点选任意棋子即可查看星数来源明细、数值贡献和激活的特性。
3. **自动算最优 / 推荐买卡**
   - 点「自动搭配」让终端在后台为你寻找最高星数或最高收益的摆法；已有摆盘只想补卡时选「只补新卡」。
   - 打开「商店推荐」填入当前 PT 预算并导入商店截图，即可查看最划算的购买与插卡方案。
4. **保存与分享**
   - 随时导出阵容 `.json` 文件备份或分享给朋友，下次再导入即可恢复。

## 核心功能

| 模块 | 说明 |
| --- | --- |
| **演算终端** | 基于 `Q32.32`（`BigInt`）定点数引擎实时结算总星数、综合能力、开局最大同接与感知开锁阈值；支持拖拽摆盘、旋转、星数来源明细、圆桌四维概率、战斗状态预览及阵容 `.json` 导入导出。 |
| **自动搭配与全局证明** | 在独立 Web Worker 中结合 **模拟退火（Simulated Annealing）** 与 **`or-tools-wasm` CP-SAT** 并发搜索；支持多目标函数、严格全局最优证明（`prove.ts`）与多卡「只补新卡」束搜索（`insertCards`）。 |
| **商店买卡推荐** | 按当前 PT 预算与星级/属性权重推荐购买及插卡方案，支持金卡 `1000 PT` 与免费卡扫描识别及手动切换。 |
| **截图导入（实验性）** | 基于本地 `tesseract.js` OCR 识别棋盘布局、队伍角色与三维、心得卡库存及战斗面板属性，支持人工校对。 |
| **选手档案与资料图鉴** | 涵盖官方棋盘、心得卡/芯盒、特性、挑战词条、特殊格与 100 套 `CoreboxPower_Ladder_V1` 强度阶梯阵容，支持拼音/别名模糊检索与一键导入演算终端。 |

## 快速开始

在 `web/` 目录下执行（Windows PowerShell 请使用 `npm.cmd`）：

```bash
# 1. 安装依赖
npm install

# 2. 启动本地开发服务器（默认 http://127.0.0.1:5173）
npm run dev

# 3. 类型检查
npm run typecheck

# 4. 生产构建（输出至 web/dist/）
npm run build

# 5. 本地预览生产构建
npm run preview
```

### 常用校验脚本

```bash
# 在 web/ 目录下运行独立模块校验
node verify-buffs.mjs      # 角色修正、标记、回合效果与图标校验
node verify-balance.mjs    # 平衡补丁校验
node verify-shop.mjs       # 商店推荐逻辑校验
node verify-insert.mjs     # 多卡插卡束搜索校验

# 代码格式检查（引擎与工具模块）
npm run check:backend
```

## 项目结构

```text
web/
├── index.html                    # 入口 HTML（含字体预加载）
├── package.json                  # 依赖与 npm 脚本
├── vite.config.ts                # Vite 构建、预加载与静态资源分发配置
├── public/
│   ├── assets/
│   │   ├── corebox/              # 统一命名的游戏内视觉资源（821 个 WebP）与 manifest.json
│   │   └── ui/                   # 界面品牌、装饰图与 Web 字体（25 个文件）与 manifest.json
│   ├── data/
│   │   ├── core_bundle.json      # 棋盘、芯盒、特性、角色、技能与平衡规则数据包
│   │   ├── presets_bundle.json   # 预设索引与 100 套阶梯完整阵容
│   │   ├── chess_silhouettes.json# 心得卡 24×24 Alpha 剪影模板
│   │   └── updates.md            # 数据更新公告正文
│   └── ocr/                      # tesseract.js 本地 OCR 运行时资源
├── src/
│   ├── App.tsx                   # 全局状态、主题切换与五视图路由
│   ├── main.tsx                  # 应用挂载入口
│   ├── releases.ts               # 前端版本更新日志
│   ├── engine/                   # 纯浏览器端 TypeScript 演算引擎（29 个模块）
│   │   ├── fp.ts                 # Q32.32 TrueSync.FP 定点数运算
│   │   ├── engine.ts             # 核心模拟管线（几何图、特殊格、不动点结算）
│   │   ├── balance.ts            # 平衡规则补丁与 battle_state 校验
│   │   ├── bounds.ts             # 星数保守上界与单卡上界
│   │   ├── optimizer.ts          # 构造式排布与模拟退火优化器
│   │   ├── packing.ts            # or-tools-wasm CP-SAT 几何排布
│   │   ├── prove.ts              # 串行复用 Worker 的全局最优证明调度器
│   │   ├── insertCard.ts         # 增量单卡/多卡插卡搜索
│   │   ├── shop.ts               # 商店买卡推荐
│   │   ├── auditBoard.ts         # 独立几何与星数流水复核
│   │   ├── bytesDecoder.ts       # VGCE / MemoryPack 离线解码器
│   │   ├── database.ts           # 惰性索引内存数据库
│   │   ├── service.ts            # 统一序列化与计算服务层
│   │   └── browserClient.ts      # Worker 调度与前端调用门面
│   ├── views/                    # 首页 / 演算终端 / 选手档案 / 资料图鉴 / 预设与阶梯
│   ├── components/               # 棋盘网格、优化弹窗、买卡推荐、截图导入等组件
│   ├── utils/                    # 资源解析、OCR、识别、拼音搜索与格式化工具
│   ├── styles/                   # 双主题 Design Tokens 与全局/模块样式
│   └── types/                    # TypeScript 类型契约
└── verify-*.mjs                  # 独立功能与引擎校验脚本
```

## 静态资源命名规范

`public/assets/` 下的全部静态资源已统一按以下规则命名：

```text
/assets/<资源域>/<分类>/<分类>_<角色缩写或英文主题>_<两位序号>.<扩展名>
```

详细分类表、角色缩写、色调自动识别规则及校验命令请参见仓库根目录的 [`../ASSET_NAMING.md`](../ASSET_NAMING.md)。

## 给开发者：二次开发指南

如果你想 Fork 本项目、修改规则或二次开发界面，通常只需要改下面几个位置：

| 常见需求 | 去哪里改 | 改完后怎么验证 |
| --- | --- | --- |
| **调整平衡性数值 / 技能规则** | `src/engine/balance.ts`（更新规则后同步 `BALANCE_REVISION`） | `node verify-balance.mjs`、`node verify-buffs.mjs` |
| **新增/调整优化目标或权重** | `src/engine/optimizer.ts`（搜索与评分）、`src/engine/service.ts`（结果序列化） | `node verify-global.mjs` |
| **修改商店定价或推荐权重** | `src/engine/shopPrices.ts`、`src/engine/shop.ts` | `node verify-shop.mjs` |
| **替换或新增静态图标/立绘** | 按 `../ASSET_NAMING.md` 规范放入 `public/assets/corebox/` 或 `public/assets/ui/` 并更新对应 `manifest.json` | `node verify-buffs.mjs` |
| **修改页面样式或双主题配色** | `src/styles/tokens.css`（变量）、`src/styles/global.css` | `npm run dev` 切换「战斗 / 平静」主题检查 |
| **修改更新日志弹窗** | `src/releases.ts`（前端版本）、`public/data/updates.md`（数据公告） | `npm run dev` 打开顶部更新记录弹窗 |
| **修改截图识别 / OCR 逻辑** | `src/utils/*Recognizer.ts`、`src/utils/charStatsOcr.ts` | 在「截图导入」弹窗用实机截图测试 |

> **关键设计约定**
> - **数值精度**：引擎内部一律使用 `BigInt` 定点数（`FP`，见 `src/engine/fp.ts`），不要混用普通 JS 浮点直接参与核心结算。
> - **主线程流畅度**：重计算（优化、全局证明、CP-SAT 排布）均运行在 `optimizer.worker.ts` / `packing.worker.ts` 中，不要在 React 组件渲染函数里直接同步调用 `optimizer.ts`。
> - **部署方式**：执行 `npm run build` 后将 `web/dist/` 目录直接托管到任意静态服务（GitHub Pages、Cloudflare Pages、Vercel、Nginx）即可运行。

## 技术栈

- **前端框架**：React 19 · TypeScript 5.7 · Vite 6
- **计算与求解**：BigInt Q32.32 定点引擎 · Web Worker · `or-tools-wasm`（CP-SAT）
- **识别与检索**：`tesseract.js`（LSTM OCR）· Canvas 剪影匹配 · `pinyin-pro`
- **图标与UI**：Lucide React · 原创矢量 UI 图标 · 双主题 CSS 变量（战斗 / 平静）

## 开源协议与免责声明

- **原创代码协议**：本项目原创代码采用 **MIT License** 开源。
- **第三方许可**：
  - `public/or-tools-wasm-LICENSE.txt`（Apache License 2.0）
- **游戏资源与数据说明**：`public/assets/` 中的美术素材、图标、立绘、字体，以及 `public/data/` 中从互联网取得的相关信息与数值数据，版权均归《虚环》官方及对应版权方所有，**不包含在 MIT 协议授权范围内**，仅限非商业学习、交流与工具展示用途。如有版权问题请通过 Issue 联系，我们将及时移除。
- **非官方声明**：本项目为玩家社区开发的非官方开源工具，与《虚环》官方无隶属或背书关系。
