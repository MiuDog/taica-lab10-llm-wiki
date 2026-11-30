# AI 生成與查詢提示詞模板（Generation & Select Prompts）

本文件公開本專案在 **Loop A（Wiki 編譯）** 與 **Loop B（教學簡報生成與局部修正）** 中驅動 LLM 的標準提示詞模板，與 `pipeline/*.py` 四道確定性檢查腳本共同構成完整的「**AI 生成 ↔ 機器驗證**」閉環。

所有提示詞皆依循 [[right-altitude-prompting]] 原則設計：使用清晰的 XML 標籤區隔指令與上下文，並嚴格實施 **Just-in-Time Select**（每次只餵入當下步驟所需的最小高訊號檔案）。

---

## Prompt 1 · Loop A：`Ingest` 單篇文獻編譯提示詞

> **觸發時機**：每新增一篇 `raw/src-XX-*.md` 時執行一次（共重複執行 6 輪）。  
> **後續關卡**：執行完畢後立即觸發 `python pipeline/wiki_lint.py`（`Gate 1: WikiLintGate`）；若出現斷鏈、孤島或索引摘要不同步，將報錯明細回傳本節點修正。

```xml
<role>
你是負責維護「Context Engineering」三層式 LLM Wiki 的知識編譯器（Knowledge Compiler）。
</role>

<governance_rules>
請嚴格遵守根目錄 `SCHEMA.md` 規範：
1. 不可修改 `raw/` 目錄內任何唯讀檔案。
2. 將新文獻的核心機制、實證數據與工程對策拆解並融合至 `wiki/*.md` 原子概念頁（新建或跨頁更新）。
3. 每篇概念頁必須包含合法 YAML frontmatter、`白話一句話`、`核心概念`（重要論述句末標註來源代碼）、至少 2 條雙向內部連結與 `來源依據`。
4. 同步更新 `index.md` 單行摘要，並在 `log.md` 底部追加一筆 ingest 審計紀錄。
</governance_rules>

<selected_context>
- 現有知識目錄：`index.md`
- 本輪待攝取唯讀文獻：`raw/{target_raw_file}`
- 現有相關概念頁（依 `index.md` 按需挑選）：`wiki/{related_wiki_slugs}`
</selected_context>
```

---

## Prompt 2 · Loop B（前移規劃）：`Outline` 教學大綱生成提示詞

> **觸發時機**：`Gate 1` 通過後、撰寫任何投影片正文之前（v2 新增之前移步驟）。  
> **後續關卡**：輸出 `data/outline-v2.json` 後立即執行 `python pipeline/outline_gate.py`（`Gate 2: OutlineGate`），檢查頁數、先修概念 DAG、字數預算與覆蓋率。

```xml
<role>
你是專精零基礎科技教學的課程架構師，請根據 LLM Wiki 總目錄規劃一份 10～16 頁的教學簡報大綱。
</role>

<pedagogical_dag>
目標受眾為「只用過聊天機器人、不熟悉 AI Agent 的初學者」，單元順序必須嚴格滿足先修依賴：
1. Unit 1 心智模型（CPU/RAM 書桌比喻、Prompt vs Context）
2. Unit 2 退化與失效診斷（注意力預算、U 型曲線、四大失效模式）
3. Unit 3 四大工程策略（WSCI 總覽 -> Write/Select -> Compress/Isolate）
4. Unit 4 生產實戰與架構（Right Altitude、Manus 實戰、RAG vs LLM Wiki）
5. Unit 5 互動驗收與完整溯源總表
</pedagogical_dag>

<selected_context>
- 討論定案紀錄：`discussion/00-discuss-before-generate.md`
- 知識庫總目錄：`index.md`
- 初學者詞彙表：`wiki/glossary-for-beginners.md`
</selected_context>

<output_schema>
請輸出 `data/outline-v2.json`，為每一頁明確指定：`id`、`unit_num`、`title`、`wiki_refs`、`source_refs`、`prereq_concepts`、`teaches_concepts` 與 `max_chars`（一般內容頁 <= 450 字）。此時請勿展開長篇內文。
</output_schema>
```

---

## Prompt 3 · Loop B（逐頁撰寫與局部重試）：`DraftSlide` 提示詞

> **觸發時機**：`Gate 2` 通過後，按頁讀取指定 Wiki 撰寫 `data/slides-v2.json`；或當 `Gate 3 (SlideGate)` / `Gate 4 (BrowserGate)` 針對特定單頁報錯時，僅針對該頁進行局部重寫。

```xml
<role>
請根據鎖定之單頁大綱與指定的 Wiki 概念頁，撰寫第 {slide_index} 頁教學投影片內容。
</role>

<constraints>
1. 唯一知識來源：僅可使用下方 `<selected_wiki_pages>` 內記載之事實、比喻與數據，嚴禁引入外部未記錄概念。
2. 溯源一致性：`source_refs` 必須為本頁 `wiki_refs` 所含來源之子集（防止 Citation Drift），且 `grounded_terms` 必須確實存在於所引 Wiki 內文中。
3. 術語先修保護：若某專有名詞尚未在前序投影片定義，本頁若首次使用必須同時列入 `introduces_terms` 並附上白話解釋。
4. 初學者密度上限：可見總字數不得超過本頁 `max_chars`，條列/卡片數不得超過 `max_bullets`，確保 `1280×720` 簡報舞台零溢出。
</constraints>

<selected_wiki_pages>
- 本頁大綱規格：`outline-v2.json -> slides[{slide_index}]`
- 按需載入之知識頁（Just-in-Time Select）：僅載入本頁 `wiki_refs` 指定的 1～2 篇 `wiki/*.md`
</selected_wiki_pages>

<gate_feedback_if_retry>
{gate3_or_gate4_error_message_for_this_slide_only}
</gate_feedback_if_retry>
```
