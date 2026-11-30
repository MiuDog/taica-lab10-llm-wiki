# Context Engineering（上下文工程）— LLM Wiki 與可驗證教學 HTML 簡報

本專案為 **「用 LLM Wiki 做一份教學 HTML 簡報」** 之完整實作成果。依據 Andrej Karpathy 提出的 **LLM Wiki 三層架構**與「**先討論、後生成**」原則，從 6 篇一手論文與工程實戰文獻編譯出 16 篇彼此互連的知識頁，並透過「前移檢查狀態圖（Shift-Left Verification Graph）」產出適合零基礎初學者的 14 頁互動式教學簡報。

---

## 一、LLM Wiki 主題與簡短介紹

- **主題名稱**：**Context Engineering（上下文工程）**
- **簡短介紹**：  
  進入多輪執行的 AI Agent 時代，單靠「寫好一句 Prompt（Prompt Engineering）」已經不夠；真正決定 AI 表現的關鍵，是如何動態配置與維護每次推論當下輸入視窗裡的整個資訊集合（即 **Context Engineering**）。  
  本專案依循 **LLM Wiki 三層架構**（`raw/` 唯讀來源 → `wiki/` 編譯互連知識頁 → `index.md` / `log.md` / `SCHEMA.md`），以「**先討論、後生成**」方式建立知識庫：
  1. **先討論定案**：於 [`discussion/00-discuss-before-generate.md`](./discussion/00-discuss-before-generate.md) 完成三項人機方案取捨（否決「一文一頁摘要」改採「跨文獻原子概念頁」、否決「架構先行」改採「CPU/書桌生活比喻先行」、改以結構化 JSON 綁定溯源欄位），確立零基礎受眾與先修概念依賴圖（DAG）。
  2. **Ingest 6 篇權威原始文獻**（高於至少 5 篇要求），保存英文原文關鍵引述與核心論點於 [`raw/`](./raw/)：
     - `[SRC-01]` Nelson F. Liu et al. (Stanford / UC Berkeley, TACL), *Lost in the Middle: How Language Models Use Long Contexts*
     - `[SRC-02]` Drew Breunig, *How Long Contexts Fail & How to Fix Your Context* (2025-06)
     - `[SRC-03]` Lance Martin / LangChain, *Context Engineering for Agents* (2025-07)
     - `[SRC-04]` Yichao "Peak" Ji / Manus, *Context Engineering for AI Agents: Lessons from Building Manus* (2025-07)
     - `[SRC-05]` Anthropic Engineering, *Effective Context Engineering for AI Agents* (2025-09)
     - `[SRC-06]` Andrej Karpathy, *LLM Wiki — Idea File* (2026-04)
  3. **編譯互連知識庫並產出教學簡報**：編譯出 **16 篇原子化概念頁**（83 條 `[[wikilink]]` 雙向連結、0 斷鏈、0 孤島、`index.md` 100% 同步），再以此作為唯一知識來源製作 **14 頁互動式教學 HTML 簡報**（100% 覆蓋全部 16 篇 Wiki 與 6 篇原始文獻）。

---

## 二、成果與公開瀏覽連結

- **互動式 LLM Wiki 知識庫（含雙向反向連結與三層知識圖譜）**：https://miudog.github.io/taica-lab10-llm-wiki/wiki.html
- **教學型 HTML 簡報（14 頁互動簡報＋點擊開啟 Wiki 溯源抽屜）**：https://miudog.github.io/taica-lab10-llm-wiki/slides.html
- **作品導覽入口首頁**：https://miudog.github.io/taica-lab10-llm-wiki/
- **Loop / Graph 架構圖與實測反思專頁**：https://miudog.github.io/taica-lab10-llm-wiki/workflow.html
- **GitHub Public Repository（含 `raw/`、`wiki/`、`pipeline/`、`logs/`）**：https://github.com/MiuDog/taica-lab10-llm-wiki

---

## 三、Loop / Graph 流程圖與設計說明

![LLM Wiki to HTML Slides Shift-Left Verification Graph](./docs/assets/loop-graph.jpg)

### 1. 資訊如何被取得、整理、檢查與生成？
1. **取得與先討論（Discuss + Raw）**：透過 `discussion/` 完成方案取捨、鎖定零基礎受眾，將 6 篇唯讀文獻存入 `raw/`。
2. **整理編譯（Loop A: Ingest 迴圈）**：依 `SCHEMA.md` 與 [`pipeline/prompts.md`](./pipeline/prompts.md) 提示詞模板，將原始文獻重組為 16 篇概念頁（含白話一句話與行內 `[SRC-XX]`），同步更新 `index.md` 與 `log.md`，並執行 **`Gate 1: WikiLintGate`** 驗證無斷鏈、無孤島與來源一致。
3. **大綱前移檢查（Gate 2: OutlineGate）**：在撰寫簡報內文前，先產出 `data/outline-v2.json` 鎖定「先修概念順序 DAG（先教 CPU/書桌比喻 → 再教中間迷失與四大失效 → 再教 WSCI 四招 → 最後教實戰與 LLM Wiki）」與單頁字數上限。
4. **逐頁挑選生成與雙重檢查（Loop B: Draft → Gate 3 → Gate 4）**：
   - 撰寫每一頁時僅按需載入（Just-in-Time Select）該頁綁定的 1～2 篇 Wiki 知識頁。
   - **`Gate 3: SlideGate`** 逐頁查核來源標註是否漂移（Citation Drift）、核心術語是否確實存在於對應 Wiki、是否未先定義就拋出專有名詞，以及初學者閱讀密度是否超載。
   - **`Gate 4: BrowserVisualGate`** 由 `build_site.py` 編譯靜態網站後，啟動真實 Chromium 瀏覽器於 `1280×720` 與 `390×844` 逐頁實測零裁切溢出與互動元件運作。

### 2. 哪些步驟會重複執行？哪些地方需要檢查或重新生成？為什麼這樣設計？
- **重複執行的步驟**：
  - **Ingest 編譯迴圈**：對 `SRC-01`～`SRC-06` 重複執行 6 輪「讀 Raw → 跨頁寫入 Wiki → 同步 `index.md` 與 `log.md` → 執行 `WikiLint`」。
  - **單頁局部重寫迴圈**：任一張投影片在 `Gate 3` 或 `Gate 4` 未通過時，僅將錯誤訊息回傳重寫該單頁，不影響其他已通過頁面。
- **為什麼這樣設計？**  
  這套管線本身就是 **Context Engineering** 的實踐：用 `index.md` 做精準 **Select**、用獨立檔案與大綱做 **Write**、用四支獨立驗證腳本做 **Isolate**，避免一次把所有原始文章塞進單一長對話而引發 **Context Rot**、順序混亂與幻覺漂移。

---

## 四、一次實際執行的結果與檢查紀錄

實際執行兩輪完整管線之機器審計紀錄保存於 [`logs/`](./logs/) 目錄：

| 執行輪次 | Gate 1 (WikiLint) | Gate 2 (OutlineGate) | Gate 3 (SlideGate) | Gate 4 (BrowserGate) | 總結果 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Run #1 (`v1` 初版線性流程)** | PASS (0 錯) | 未啟用 (v1 缺失) | **FAIL (5 項缺陷)** | **FAIL (1 項溢出)** | **FAIL (共 6 項問題)** |
| **Run #2 (`v2` 前移檢查狀態圖)** | **PASS (0 錯)** | **PASS (0 錯)** | **PASS (0 錯)** | **PASS (0 錯)** | **ALL PASS (0 問題)** |

- **Run #1 (`v1`) 實際抓到的 6 項問題**（詳見 [`logs/run-01-v1-audit.md`](./logs/run-01-v1-audit.md)）：
  1. `G3-JARGON-ORDER` (`slide-1`, `slide-2`)：初學者尚未學過定義前，第 1～2 頁就提前出現 `LLM Wiki`、`Compaction`、`KV-Cache` 三個未解釋術語（共 3 項）。
  2. `G3-BEGINNER-DENSITY` (`slide-3`)：單頁塞入 790 字與 7 個要點，超過 420 字 / 5 要點初學者負荷上限。
  3. `G3-SOURCE-CONSISTENCY` (`slide-4`)：發生 **Citation Drift**（標註了 `[SRC-04]`，但該頁綁定的 `context-failure-modes` 僅含 `SRC-02` 與 `SRC-05`）。
  4. `B4-SLIDES-1280X720` (`S3`)：Playwright 實機於 `1280×720` 偵測到第 3 頁 `.slide-body` 垂直溢出（`body 542px > client 415px`）。
- **Run #2 (`v2`) 修正後驗收結果**（詳見 [`logs/run-02-v2-audit.md`](./logs/run-02-v2-audit.md)）：
  - 經 `OutlineGate` 鎖定 14 頁教學大綱並逐頁重編後，全數 4 道關卡皆 **0 錯誤通過**；`1280×720` 全 14 頁 `body 415/415`（含底部溯源列）零溢出、互動元件（書桌模擬器、U 型曲線、診斷卡、3 題小測驗、Wiki 溯源抽屜、Knowledge Graph）與 `390×844` RWD 全數正常，0 Console/JS Errors。

---

## 五、反思：哪個節點最常出錯？如何調整檢查流程？

1. **哪一個節點最常出錯？**  
   **「簡報正文生成節點（DraftSlides）」**最常出錯。在沒有前置結構約束時直接請 AI 寫投影片，最容易同時發生三種失誤：**單頁塞太多字導致 `1280×720` 畫面溢出**、**尚未解釋定義就先拋出專有名詞**、以及**把不同文獻的來源編號張冠李戴（Citation Drift）**。
2. **發現問題後，把檢查往前移到了哪一個步驟？**  
   將原本集中在最後才人工檢查的關卡，大幅往前移（**Shift-Left**）至兩個上游位置：
   - **知識庫層（`Gate 1: WikiLintGate`）**：在進入簡報階段前先確保 `wiki/` 零斷鏈、零孤島且與 `raw/` 來源一致，防止上游知識錯誤向下游擴散（避免 Context Poisoning）。
   - **生成前大綱層（`Gate 2: OutlineGate`）**：在 AI 寫下第一句投影片內文之前，就先鎖定 `outline-v2.json` 的**先修概念依賴順序（DAG）**、**單頁字數預算**與**100% 知識覆蓋率**。
3. **有沒有因此修改 Workflow / Graph？為什麼？**  
   **有**。從 v1「討論 → 一次全頁生成 → 事後發現問題整份重改」的**單向線性流程**，重構為 v2「**前置大綱攔截（OutlineGate）＋逐頁溯源檢查（SlideGate）＋實機視覺驗證（BrowserGate）＋單頁局部重試迴圈**」的**狀態圖（State Graph）**。修改後，教學順序問題在寫作前就被攔截，寫作時若單頁超標也只需局部重寫該頁，大幅降低返工成本並確保教學品質穩定。

---

## 📂 專案目錄架構與本地重現指令

```text
taica_lab10/
├── SCHEMA.md                           # Layer 3: LLM Wiki 治理規範與操作協議
├── discussion/00-discuss-before-generate.md # 先討論定案與方案取捨紀錄
├── raw/                                # Layer 1: 6 篇唯讀原始來源 (SRC-01 ~ SRC-06)
├── wiki/                               # Layer 2: 16 篇互連編譯概念頁 (83 條 [[wikilink]])
├── index.md & log.md                   # Layer 2: 知識庫主目錄與追加式操作審計日誌
├── data/                               # v1 初稿、v2 大綱與 v2 最終 14 頁簡報 JSON
├── pipeline/                           # prompts.md + 4 道驗證腳本 + 靜態網站編譯器
├── logs/                               # Run #1 與 Run #2 真實審計報告與實機截圖
└── docs/                               # GitHub Pages 公開靜態網站
```

```bash
# 重跑 Run #1 (v1 初版線性管線 — 偵測 6 項問題)
python pipeline/run_pipeline.py --mode v1

# 重跑 Run #2 (v2 前移檢查狀態圖 — 全數 4 道關卡 0 錯誤通過)
python pipeline/run_pipeline.py --mode v2
```
