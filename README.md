# better-coding-plan

> 持續研究全球各地 **AI coding plan（編程訂閱方案）** 的性價比、額度、限制與跨國差異，找出「更划算」的訂閱組合。

[各地方案](docs/by-country/) · [價格快照](research/official-prices/) · [用量案例](docs/analysis/recommendations.md)

## 專案簡介

這是一個持續更新的研究型 repo，而不是單一可安裝的應用程式。它把 AI 編碼訂閱的資料分成三層：

1. **官方價格快照**：用 `curl` 直接抓官方定價頁，不消耗 LLM token。
2. **網路研究原始資料**：用 felo 搜尋新方案、地區價格、額度規則與使用者回報。
3. **人工整理後的文件**：按國家、跨國比較、實際訂閱建議分層整理，方便快速決策。

比較方案前，先記錄同一週期內的使用率、額度耗盡次數與重設時間，再評估哪些訂閱值得保留。請將帳戶識別碼、帳單、登入資訊和原始用量紀錄留在本機。

## 功能亮點

- **跨國比較**：整理美國、中國、日本、韓國、印度、歐洲、台灣、東南亞、澳洲、巴西等市場。
- **官方價格快照**：`research/official-prices/YYYY-MM-DD.json` 保存每日官方頁面抽取結果，並與前一天比較。
- **每日輪換查詢**：`scripts/queries.txt` 維護查詢池，`daily_collect.sh` 依日期輪換取一小批，降低重複與 felo 限流風險。
- **原始資料可追溯**：`research/raw/` 保存 felo 回傳 JSON，整理後結論可回查來源。
- **實際用量導向**：`docs/analysis/recommendations.md` 對照 dashboard 中的真實使用率，而非只看官方宣稱額度。

## 推薦重點（2026-09）

| 類型 | 首選 | 理由 |
|------|------|------|
| 🏆 全球高 CP 入門 | **OpenCode Go $10** | 6x API 值、18+ 模型 |
| 🏆 綜合最划算 | **Mistral Le Chat Pro $14.99** | 6x 額度 + $15 API 積分 |
| 🏆 印度特價 | **Cursor Start ₹649** | 全球唯一印度特價 |
| 🏆 重度最划算 | **Cursor Ultra $200 / Copilot Max $100** | 2x 值 + 無限補全 |
| 🏆 DIY 最省 | **DeepSeek + Cline/Aider** | 按量極低單價 |
| ⚠️ 已失去優勢 | **GLM Coding Plan** | 2026-08 大漲 261% |

詳細建議見 [docs/analysis/recommendations.md](docs/analysis/recommendations.md)。

## 同樣的 39 美元，先看計費單位

打開 [2026-10-06 的歷史價格快照](https://github.com/tboydar/better-coding-plan/blob/0d0a53016494707891186a8d1a049a635acae64d/research/official-prices/2026-10-06.json)，在 `sites.github-copilot.prices` 搜尋 `$39`。十筆擷取結果中有四筆命中，依相鄰的 `ctx` 文字可以分成兩組。

| 方案 | 計費線索 | 命中次數 |
| --- | --- | ---: |
| Copilot Pro+ | 個人方案，每月計費 | 2 |
| Copilot Enterprise | 按已授予席位逐月計費 | 2 |

同一個數字同時出現在方案說明和比較表。合併資料時，至少保留方案、幣別、週期與單位。若只依金額去重，會把個人與團隊方案混在一起。

從 [9 月 30 日](research/official-prices/2026-09-30.json) 到 [10 月 6 日](research/official-prices/2026-10-06.json) 的七份快照中，每份都抓到這四筆。這個例子可用來檢查重複擷取，當期報價仍須回到方案頁確認。

## 專案結構

```text
better-coding-plan/
├── README.md                       # 總覽（本檔）
├── docs/
│   ├── by-country/                 # 各國方案詳情（us/cn/jp/kr/in/eu/tw/others）
│   ├── comparison/global.md        # 跨國比較總表
│   └── analysis/recommendations.md # 性價比分析與實際建議
├── research/
│   ├── raw/                        # felo 原始搜尋結果 JSON
│   └── official-prices/            # 非 LLM 官方定價快照 JSON
├── scripts/
│   ├── daily_collect.sh            # 每日輪換收集 + 摘要 + commit/push
│   ├── fetch_official_prices.sh    # curl 官方定價頁並輸出快照
│   ├── queries.txt                 # 查詢池：一行一筆「查詢|slug」
│   ├── run_searches.sh             # 批次 felo 搜尋
│   └── search.sh                   # 單筆 felo 搜尋
├── updates/                        # 每日收集紀錄
└── .pi/skills/better-coding-plan/  # agent 操作說明與排程筆記
```

## 環境需求與安裝

本 repo 沒有套件安裝步驟；只需要取得 repo 並準備腳本依賴：

```bash
git clone https://github.com/tboydar/better-coding-plan.git
cd better-coding-plan
```

需求：

- macOS 環境（每日排程與 `daily_collect.sh` 的日期邏輯以 macOS/BSD `date` 為主）
- `bash`、`python3`、`curl`
- Node.js 與 `npx`（用來執行 `@willh/felo-cli`）
- `timeout` 指令（macOS 可由 coreutils 提供，例如 `brew install coreutils`）
- 若要執行 felo 搜尋：在環境變數或 `~/.zshrc` 設定 `FELO_API_KEY`

`~/.zshrc` 範例：

```bash
export FELO_API_KEY="你的-felo-api-key"
```

## 使用方式

### 1. 只抓官方價格快照（不使用 LLM）

```bash
./scripts/fetch_official_prices.sh
```

輸出：`research/official-prices/YYYY-MM-DD.json`，並在終端機顯示與前一份快照的價格差異。

### 2. 預覽每日輪換查詢

```bash
./scripts/daily_collect.sh --dry-run
./scripts/daily_collect.sh --dry-run --date 2026-10-05
```

### 3. 手動執行每日收集

```bash
./scripts/daily_collect.sh --no-push   # 收集與寫摘要，但不 commit/push
./scripts/daily_collect.sh             # 完整流程：收集 + commit + push
```

注意：完整流程會自動 `git add -A`、commit 並 push 到 `origin main`；測試時請先用 `--dry-run` 或 `--no-push`。

作者本機的 launchd 排程（`~/Library/LaunchAgents/com.eugene.better-coding-plan.plist`，不在 repo 內）設定為每日 08:30 執行。排程安裝與疑難排解見 [.pi/skills/better-coding-plan/setup.md](.pi/skills/better-coding-plan/setup.md)。

### 4. 單筆或批次深入研究

```bash
./scripts/search.sh "要搜的問題" output-slug
./scripts/run_searches.sh scripts/queries.txt
```

`scripts/queries.txt` 格式是一行一筆：

```text
自然語言查詢|ascii-slug
```

批次搜尋會消耗 felo 額度；新增查詢前，先確認 slug 不重複且主題確實需要 LLM 搜尋。

### 5. 整理研究成果

1. 把新結果整理進對應 `docs/by-country/*.md`。
2. 跨國結論更新到 `docs/comparison/global.md`。
3. 與實際訂閱/用量有關的建議更新到 `docs/analysis/recommendations.md`。
4. 在 `updates/` 保留每日收集紀錄；重大價格或方案變動再更新本 README 的重點表。

## 常見問題

### 這些價格可直接當購買依據嗎？

不行。價格、額度與方案名稱隨時可能變動，且部分資料來自搜尋摘要或使用者回報；購買前請以官方頁面與實際結帳金額為準。

### 為什麼同時有 `research/raw/` 與 `research/official-prices/`？

`official-prices` 是直接抓官方頁面的非 LLM 快照，適合追蹤標價變動；`raw` 是 felo 搜尋結果，適合補充新方案、地區差異、限制規則與無法由單一定價頁取得的上下文。

### 可以跨區訂閱其他國家的便宜方案嗎？

本 repo 只整理價格差異與風險，不保證跨區訂閱可行或合規。跨區購買可能涉及稅、匯率、支付工具、帳號條款與資料合規，需自行評估。

### 不想讓腳本自動 commit/push 怎麼辦？

使用 `./scripts/daily_collect.sh --no-push`，或先用 `--dry-run` 確認當日輪換到的查詢。

## 附註

- 所有價格隨時變動，購買前請上官網確認。
- 中國方案需人民幣支付與個人合規考量；跨國訂閱可能加稅或手續費。
- 本文件內容由官方頁面快照、felo 網路搜尋與人工整理彙整；部分來源為二手報導，價格以官方為準。
