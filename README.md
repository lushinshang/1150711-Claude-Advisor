# Claude Advisor 與 Multi-agent 深度導讀 HTML

本專案整理 Anthropic Advisor Tool、Claude Code Advisor、Managed Agents Multi-agent Sessions，以及 `Plan Big, Execute Small` Cookbook，產出一份繁體中文、可直接開啟的深度導讀 HTML。

主要成品：[`index.html`](./index.html)（線上版：https://lushinshang.github.io/1150711-Claude-Advisor/）

## 參考材料

本輪工作依據以下五份材料：

1. [ClaudeDevs：Fable 5 Advisor 模式示意](https://x.com/ClaudeDevs/status/2074606058128224365)
2. [Claude Platform：Advisor Tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool)
3. [Claude Code：使用顧問工具升級困難決策](https://code.claude.com/docs/zh-TW/advisor)
4. [Claude Platform：Multi-agent Sessions](https://platform.claude.com/docs/en/managed-agents/multi-agent)
5. [Claude Cookbook：CMA Plan Big, Execute Small](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/CMA_plan_big_execute_small.ipynb)

## 最終需求定義

文章必須同時滿足以下要求：

- 五份參考依據放在正文前方，讓讀者一開始就知道內容來源。
- 使用 Deep Guide 的敘事方法，從讀者面對的問題出發，再解釋機制、限制與選型。
- 使用繁體中文與台灣慣用語。
- 保留必要技術用語，例如 `Executor`、`Advisor`、`Coordinator`、`Worker`、`Session Thread`、`Roster`、`Response Loop` 與 `Event Stream`。
- 技術用語必須緊接白話解釋，不能假設「實作者」已熟悉 API 或 Agent 架構。
- 「實作者角度」在本專案中的定義，是想實際使用技術、但對技術名詞還不熟悉的讀者，不是熟悉 SDK 與 API Schema 的資深工程師。
- 白話說明應先交代「它像什麼、負責什麼、使用者要做什麼」，再補正式技術名稱。
- 不以大量程式碼、參數或事件名稱取代解釋。
- 技術細節需要保留，但應集中成容易略讀的對照或操作步驟，不打斷主敘事。
- 官方英文原圖必須保留，並在旁邊提供繁體中文版。
- 中文資訊圖需要桌面橫式與手機直式版本。

## 對話與需求演進

### 1. 初始需求：第二次閱讀並檢查 HTML

使用者最初要求模擬具有數十年閱讀經驗的資深閱讀者，重新閱讀五份相關材料，檢視先前透過 Antigravity CLI 產生的 HTML 是否需要補強或修改。

執行內容：

- 定位既有檔案 `claude_advisor_guide.html`。
- 閱讀五份指定來源。
- 使用 Deep Guide 與 publish-ready HTML 的檢查原則比對內容。
- 發現原稿雖掌握「高能力規劃、低成本執行」主軸，但有部分論述過度確定，且遺漏實作邊界。

第一輪校正包括：

- 移除缺乏官方依據的「10% 決策／90% 執行」通則。
- 移除「固定降低 7 倍 Advisor Token 且幾乎不影響品質」的無來源宣稱。
- 修正 Nudge 效果：Haiku 約提升 7 個百分點，Sonnet 未測得明顯改善。
- 補充 `advisor_redacted_result`、跨輪保存 `advisor_tool_result`、`pause_turn`、顧問錯誤降級與 `usage.iterations[]`。
- 說明 Claude Code 會在送出前檢查模型配對，不應一概寫成 API 必定回傳 HTTP 400。
- 將 Cookbook 的 2.5 倍成本、3 倍速度、84% 至 98% Worker Input Token 標示為單組實驗結果，而不是固定保證。
- 補充 Worker 啟動成本、任務切分粒度、摘要失真與錯誤前提等限制。
- 說明 Managed Agents 隔離的是對話 Context，不是 Sandbox 或檔案系統。
- 修正孤立 `<li>`、未轉義 `&`、手機表格溢位等 HTML 問題。

### 2. 使用者要求重新敘述與規劃

使用者提出四項新要求：

1. 既然開頭提到「把這五份材料放在一起讀」，參考依據應移到最前方。
2. 修正圖 1 Mermaid 錯誤語法並色彩化。
3. 圖 2、圖 4保留原圖，另外增加中文版。
4. 使用 Deep Guide 方法，把全文調整得更白話易懂。

當時先重新敘述需求並規劃：

- 重整來源、閱讀導覽與正文順序。
- 以問題、舊方法困境、機制、限制、選型的因果順序重寫。
- 修正並實際驗證 Mermaid。
- 下載官方原圖，製作繁體中文桌面版與手機版。
- 更新 Lightbox、響應式圖片、圖號與圖說。

### 3. 使用者下達 `exec`

收到執行指令後，直接完成規劃中的修改。

#### 3.1 來源與敘事結構

- 將「本文依據的五份材料」移到閱讀導覽與正文之前。
- 將原本偏功能清單的六段文章，改寫成以下敘事順序：
  1. 問題不只是模型夠不夠強，而是能力花在哪裡。
  2. Advisor 是在關鍵時刻請教顧問。
  3. Claude Code 如何把 Advisor 放進日常工作。
  4. Multi-agent 是把完整子任務真正分出去。
  5. 委派後會遇到哪些 Context、成本與共享環境風險。
  6. 依工作形狀選擇 Advisor、Multi-agent、強模型或不增加架構。

#### 3.2 圖 1 Mermaid

- 將 `graph TD` 重寫成可正常解析的 `flowchart TD`。
- 節點標籤改用引號包覆，避免特殊字元與換行造成解析錯誤。
- 增加四種語意配色：
  - 使用者：藍灰色。
  - 決策層：Anthropic Clay 色。
  - Worker：白底綠框。
  - 輸出：淡綠色。
- 區分「高能力決策層」與「高 Token 執行層」。
- 使用 Mermaid CLI 實際編譯成 SVG／PNG，確認語法可渲染。

#### 3.3 圖 2、圖 4中文版

官方原圖已下載到本機，避免頁面完全依賴遠端圖片：

- [`images/advisor-official.jpg`](./images/advisor-official.jpg)
- [`images/coordinator-official.png`](./images/coordinator-official.png)

新增繁體中文桌面版：

- [`images/advisor-zh-tw.png`](./images/advisor-zh-tw.png)
- [`images/coordinator-zh-tw.png`](./images/coordinator-zh-tw.png)

新增 9:16 手機直式版：

- [`images/advisor-zh-tw-mobile.png`](./images/advisor-zh-tw-mobile.png)
- [`images/coordinator-zh-tw-mobile.png`](./images/coordinator-zh-tw-mobile.png)

HTML 使用 `<picture>` 依螢幕寬度切換橫式與直式中文版。官方英文原圖保留為圖 2a、圖 4a；繁體中文版為圖 2b、圖 4b。

Lightbox 改用 `img.currentSrc`，確保手機點擊放大時載入直式圖片，而不是桌面橫圖。

### 4. 第一次「實作者角度」補強

使用者要求：

> 保留技術用語，補充實作者角度看得懂的表述。

第一次理解為「補充更多 API 實作資訊」，因此加入：

- 技術角色對照表。
- Advisor Tool Python SDK 範例。
- `max_uses`、`max_tokens`、`caching` 說明。
- `end_turn`、`pause_turn`、`tool_use` Response Loop。
- Managed Agents Coordinator／Worker 建立範例。
- Roster Snapshot、Agent Version 與部署治理。
- Session-level Event Stream、Tool Permission 路由。
- 上線前檢查清單。

這一版雖然更完整，卻把讀者門檻提高了。

### 5. 使用者修正「實作者」的真正含義

使用者明確指出：

> 保留技術用語，補充實作者角度看得懂的白話易懂表述（「實作者」表示對於技術用語不太熟悉）。所以剛剛補充得更難了。

這是本輪最重要的寫作校正。

問題原因：

- 將「實作者」錯當成已熟悉 SDK、API 與 Runtime 的工程師。
- 以更多程式碼、參數與事件名稱補充內容。
- 雖然技術上更完整，卻要求讀者先理解更多名詞才能讀懂。

最後修正方式：

- 移除兩大段 Python 程式碼範例。
- 將角色對照改成生活化角色：
  - `Executor`：主要工作者。
  - `Advisor`：被臨時請來的顧問。
  - `Coordinator`：分派工作的組長。
  - `Worker`／Subagent：接下子任務的成員。
- 將 Advisor 設定濃縮成三個問題：
  1. 主要工作者是誰？
  2. 要請誰當顧問？
  3. 單次最多問幾次？
- 將 Response Loop 改成三種人能理解的狀態：
  - 已完成（`end_turn`）。
  - 顧問仍在處理（`pause_turn`）。
  - 需要程式執行工具（`tool_use`）。
- 將 Multi-agent 建立方式改成四個動作：
  1. 定義 Worker 能做什麼。
  2. 建立 Coordinator。
  3. 把 Worker 加入可用名單。
  4. 建立 Session 開始工作。
- 將 Roster Snapshot 解釋成「建立 Coordinator 時拍下的成員名冊快照」。
- 將 Event Stream 解釋成「整個團隊共用的活動通知」。
- 將帳單說明改為「主模型與顧問是兩筆用量，不能只看最外層數字」。
- 將上線檢查改成不需先理解 API Schema 也能回答的問題。

## 文章的最終寫作原則

後續修改應遵守以下順序：

1. **先說人話**：先解釋這個角色或機制在做什麼。
2. **再給術語**：將正式名稱放在白話說明旁邊，方便讀者回頭查文件。
3. **再說動作**：告訴讀者實際需要設定、保存、觀察或判斷什麼。
4. **最後才補邊界**：必要時加入參數、事件名稱與限制，但不要搶走主敘事。

不應再次採用以下方式：

- 用程式碼片段取代概念解釋。
- 一次引入多個未解釋的 API 名稱。
- 先講 Schema、Header 或 Event Type，再期待讀者自行拼出流程。
- 因為讀者想實作，就假設讀者已熟悉技術用語。

## 目前文章涵蓋的技術重點

### Advisor Tool

- `Executor` 是主要工作模型，`Advisor` 是按需諮詢的顧問模型。
- Advisor 是 Server Tool，由 Anthropic 伺服器執行。
- 顧問讀取完整對話，但不自行使用其他工具，也不接管最終輸出。
- Fable 5／Mythos 5 可能回傳 `advisor_redacted_result`；部分模型回傳明文 `advisor_result`。
- 跨輪需保留完整 `advisor_tool_result`。
- `pause_turn` 表示顧問尚未完成，不是一般工具錯誤。
- Advisor 失敗時 Executor 通常仍可繼續，產品需設計降級行為。
- Advisor-side caching 約在同一段對話第三次呼叫時才打平。
- Nudge 對 Haiku 約提升 7 個百分點，對 Sonnet 未測得明顯改善。
- 頂層 `usage` 與 `max_tokens` 不代表 Advisor 的完整用量與限制。

### Claude Code Advisor

- 可透過 `--advisor`、`advisorModel` 或 `/advisor` 啟用。
- 顧問能力不得低於主要模型。
- Claude Code 會在送出前驗證配對。
- 功能只適用於 Anthropic API，不支援 Bedrock、Google Cloud Agent Platform 或 Microsoft Foundry。
- Claude Code 至少需 v2.1.98；Fable 5 需 v2.1.170 以上及存取權。

### Managed Agents Multi-agent

- `Coordinator` 負責拆分、分派與整合。
- `Worker`／Subagent 在獨立 Session Thread 完成完整子任務。
- Agent 之間隔離對話 Context，但共享 Sandbox、檔案系統與 Vault Credentials。
- Tools、Skills、MCP Servers 與對話歷史不會自動共享。
- Roster 最多列出 20 個唯一 Agent。
- Session 最多支援 25 個並行 Thread。
- 目前只支援一層委派。
- Worker 更新版本後，既有 Coordinator 不會自動升級 Agent Reference。
- 任務切得太碎會增加啟動與協調成本。
- 平行查核只能提高子問題的可靠度，不能自動修正錯誤的問題分解。

## 驗證紀錄

本輪已執行：

- `python3 -m html.parser claude_advisor_guide.html`
- Mermaid CLI 實際編譯圖 1。
- 檢查所有本機圖片路徑存在且檔案非空。
- 檢查桌面與手機資訊圖尺寸與內容。
- 檢查 `<picture>` 響應式來源及 Lightbox `currentSrc`。
- 檢查 HTML Tag、Entity 與表格橫向溢位處理。

限制：

- 本輪內建瀏覽器沒有可用頁籤，因此無法重新擷取整頁桌面與手機 QA 截圖。
- 專案中的 `qa_desktop.png`、`qa_mobile.png` 是既有檔案，不代表最後版本的最新截圖。

## 專案檔案

```text
.
├── README.md
├── index.html
├── images
│   ├── advisor-official.jpg
│   ├── advisor-zh-tw.png
│   ├── advisor-zh-tw-mobile.png
│   ├── advisor-zh-tw-story.png
│   ├── advisor-zh-tw-mobile-story.png
│   ├── coordinator-official.png
│   ├── coordinator-zh-tw.png
│   ├── coordinator-zh-tw-mobile.png
│   ├── coordinator-zh-tw-story.png
│   └── coordinator-zh-tw-mobile-story.png
├── qa_desktop.png
├── qa_mobile.png
└── other
    ├── download_and_transcribe.sh
    ├── instagram_reel.mp3
    └── transcript.txt
```

## 最新狀態

- 主要 HTML 已完成來源前置、Deep Guide 重寫、技術校正、圖表修復與中文版圖片整合。
- 技術用語已保留。
- 實作者說明已重新調整為「對技術用語不熟悉的讀者也能理解」的版本。
- HTML parser 驗證通過。

### 6. 第二次「資深閱讀者」複核（本輪）

重新逐句對照五份原始來源（實際重新讀取 Advisor Tool、Claude Code Advisor、Multi-agent Sessions 三份文件全文，以及 Cookbook 的 raw ipynb 內容），核對 HTML 中的每個數字與技術宣稱。

核對結果：既有內容（2.5 倍便宜、3 倍快、84%–98% Worker Input Token、Nudge 對 Haiku 提升約 7 個百分點對 Sonnet 無效、Roster 上限 20、Session 並行上限 25、`max_uses` 為單次請求而非整段對話上限、快取約第三次呼叫打平等）皆與原文一致，沒有發現錯誤宣稱。

發現兩處遺漏並補上：

- **Opus 執行者不適用 Nudge**：官方文件明確指出對 Opus 主要模型使用第二輪提醒，通過率反而略為下降；原文只提到 Haiku／Sonnet 的效果，遺漏了這個邊界。同時補上「提醒時機太早」的具體數字：若任務通常要到第 7 輪以後才卡住，卻在第 2 輪提醒，通過率約掉 3 至 4 個百分點。
- **`max_tokens` 可直接限制顧問輸出長度**：官方在一個困難推理測試（n = 40）中，把顧問工具的 `max_tokens` 設為 2048 後，平均輸出量減少約 7 倍，幾乎沒有截斷也沒有測到品質下降。先前版本因為擔心這是「無來源的固定倍數宣稱」而整段移除，但這次重新查證後確認官方文件確實有這組數字，只是需要標明是特定測試場景下的結果，不是通用保證，因此以此措辭重新補回。

### 7. 雙分頁改版：技術版 + 白話版（本輪）

需求：同一支 HTML 內做出「技術版」與「白話版」兩個分頁，技術版由 Fable 5 重新審閱修正既有內容，白話版用說書風格重新表述，圖表全部保留，過度技術的圖片改留生圖 prompt 供日後用 Codex CLI 重繪，關鍵字句要視覺化突顯。整個作業拆解方式（要幾個 subagent、誰做什麼、先後順序）也交給 Fable 5 規劃決定。

**規劃結果**：Fable 5 規劃出「Subagent A（技術版審閱修正）→ Subagent B（白話版說書改寫，含生圖 prompt 判斷）→ 主線整合 Tab UI → 可選的獨立驗收」，A、B 必須串行（白話版的事實基礎來自審閱過的技術版，不能平行寫，否則可能把之後會被修掉的宣稱寫進故事裡）。規劃並指出一個真正的技術地雷：Mermaid 用 `startOnLoad: true` 初始化，若原樣複製進 `display:none` 的分頁會渲染成 0 寬 SVG。

**執行**（全程使用 `model: fable`）：

- **Subagent A**：逐句審閱技術版，修正 10 處問題（1 處邏輯矛盾、6 處精準度與邊界條件、2 處 HTML/Mermaid 語法、ID 前綴化），標記 13 處 `key-point` 強調，輸出「知識重點清單」供白話版使用。無自我指涉字句。
- **Subagent B**：只讀 A 產出的知識重點清單（不讀原始技術版），改寫成「裝修工作室」為主場景的說書版（Executor→主力師傅、Advisor→老顧問、Coordinator→工頭、Worker→班底成員），標記 17 處 `key-point`，並附上事實對應表逐條核對故事宣稱。判斷現有兩張中文資訊圖（圖 2b、圖 4b）文字已夠白話但構圖仍偏工程圖表感，於文末 `<details class="image-prompt">` 收合區塊留下四段（兩圖 × 桌面 16:9／手機 9:16）可直接餵給圖像生成工具的重繪 prompt，配色鎖定 `#d97757`（Clay 橘）與 `#f9f7f4`（米白）。
- **主線整合**：加上 Tab 切換 UI（`.tab-switch` / `.tab-panel`，無 JS 時技術版預設可見）、`.key-point` 與 `details.image-prompt` 的 CSS、Mermaid 改為 `startOnLoad: false` 並在分頁首次啟用時才呼叫 `mermaid.run()`、`#story` hash 深連結支援。兩版各自的章節 ID 加 `tech-` / `story-` 前綴避免衝突。

**驗證**：`python3 -m html.parser` 通過；`grep` 確認全檔無重複 ID；用 Playwright 實際開瀏覽器切換兩個分頁並截圖，確認技術版與白話版的 Mermaid 圖都正常渲染（不是 0 寬）、手機版（390×844）`<picture>` 正確切換直式圖、點擊「白話版」分頁後網址列正確更新為 `#story`、直接帶 `#story` hash 進站也能正確預設開在白話版分頁。

**待辦（使用者後續自行處理）**：白話版分頁末尾的圖像生成 prompt 收合區塊裡，有圖 2b（師傅與顧問的專線電話）與圖 4b（工頭發任務卡、成員跑圖書館）各一組桌面/手機 prompt，可用 Codex CLI 生成後手動替換 `images/` 對應檔案，圖片本身若替換不影響任何 HTML 結構。

### 8. 白話版語氣與格式修正 + 修掉一個 Tab 切換的 Mermaid 渲染 bug（本輪）

使用者對白話版提出三個問題：語氣要更像台灣通用說法（原文偏大陸慣用語感）、標點一律全形、分點不要擠在同一段落。使用者也點出「用 Fable 5 還是 Sonnet 5 改」的疑問；判斷這次是「照規則修正既有文字」而非創作，改派 `model: sonnet`。

**Sonnet 5 執行結果**：

- 語氣：實際掃描沒抓到常見大陸用詞（質量、視頻、軟件等），主要問題是全文 37 處「——」破折號插入語，讀起來偏書面翻譯腔；全數改寫為逗號或分句，改得更像口說故事。
- 標點：逐行核對後原文中文標點其實已經全形，此類修正 0 處（生圖 prompt 附錄裡 `16:9`／`9:16` 比例標示維持半形，屬技術規格不是敘事標點）。
- 分點拆段：修正 3 處——「電話禮儀」第一／第二擠在同一段、收尾「四個選項」全擠在同一段、Nudge 段落 Haiku/Sonnet/Opus 三種效果擠在同一段，全部拆開。
- 執行過程中發現技術版與白話版排版不對稱（技術版「直接換強模型」與「什麼都不加」仍合併一段），請示使用者後，選擇讓技術版也拆成 4 段以保持兩版對稱。

**整合後意外抓到一個真的 bug**：合併白話版新內容並用 Playwright 重新開瀏覽器驗證時，發現直接帶 `#story` hash 進站，白話版的 Mermaid 圖不會渲染成圖表，而是顯示原始 flowchart 文字。追查後發現是 script 執行順序假設錯誤：`type="module"` 的 Mermaid 初始化 script 一定會被瀏覽器延後到 `<body>` 底部的一般 `<script>`（分頁切換邏輯）執行**之後**，跟原本設計「先切分頁、後渲染圖表」的順序假設相反，導致「目前作用中的分頁」判斷用的是舊狀態，該渲染的圖沒有渲染、不該渲染的圖在隱藏狀態下渲染失敗。修法是把「分頁啟用」與「首次渲染」的邏輯整個搬進同一支 deferred module script（`window.__activateTab`），讓 `<body>` 底部的 script 只負責綁定點擊事件、呼叫這個共用函式，徹底消除執行順序的競爭。

**驗證**：用 Playwright 開瀏覽器，分別測試「預設載入（技術版）」「直接帶 `#story` hash 進站」「點擊分頁切換」三種情境，用 `window.__mermaidRendered` 與 `querySelector('svg')` 逐一確認對應分頁的 Mermaid 圖表真的渲染成 SVG，而不是只看畫面截圖（截圖在瀏覽器快取沒清乾淨時會誤導判讀，這次也踩到 Playwright 頁面快取舊版 HTML 的坑，改用 `?v=` 加版本查詢字串強制重新載入才抓到真實狀態）。`python3 -m html.parser` 通過。

### 9. 用 Codex CLI 生成白話版場景插畫，只換白話版不動技術版（本輪）

白話版分頁末尾留了圖 2b、圖 4b 的重繪 prompt（見第 7 節）。使用者要求實際生成圖片。

執行：

- 用 `/Users/lanss/.claude/skills/md_to_html/scripts/codex_imagegen.py`（`codex exec` 呼叫內建 `image_gen` 工具）依照四段 prompt 各自生成一張，桌面 16:9、手機 9:16 各一組，共 4 張，全部一次成功（`attempts: 1`），配色與標籤都符合 prompt 要求。
- 使用者確認範圍：**只換白話版，技術版維持原圖**（兩版原本共用同一批 `images/advisor-zh-tw*.png`、`images/coordinator-zh-tw*.png`）。因此新圖改用獨立檔名存放，不覆蓋既有檔案：
  - `images/advisor-zh-tw-story.png`、`images/advisor-zh-tw-mobile-story.png`
  - `images/coordinator-zh-tw-story.png`、`images/coordinator-zh-tw-mobile-story.png`
- 只修改白話版分頁（`panel-story`）裡圖 2b、圖 4b 的 `<img src>` 與 `<picture><source srcset>`，改指向上述新檔名，並更新圖說文字與 alt；技術版分頁的圖片路徑完全沒動。
- 把「生圖 prompt 附錄」收合區塊的說明文字更新為「已套用，僅供留存與日後重繪參考」，避免讀者誤以為圖片還沒換。

**驗證**：`python3 -m html.parser` 通過；逐一核對 HTML 裡所有 `src`／`srcset` 路徑對應的檔案都存在；用 Playwright 開瀏覽器截圖確認白話版分頁顯示的是新插畫、技術版分頁的官方原圖與舊中文資訊圖沒有被換掉。

### 10. 生圖 prompt 從 HTML 移到 README（本輪）

使用者要求把第 9 節那組「圖 2b、圖 4b 故事感重繪版」的圖像生成 prompt 從 HTML 移出來，不要放在正式頁面裡，改放這份 README 保存。

已把 HTML 裡的 `<details class="image-prompt">` 收合區塊（連同對應的 CSS）整段移除，內容原樣搬到下方「圖像生成 prompt 存檔」一節。`python3 -m html.parser` 重新驗證通過。

## 圖像生成 prompt 存檔（圖 2b、圖 4b 故事感重繪版）

以下 prompt 已用於生成目前白話版分頁使用的 `images/advisor-zh-tw-story.png`、`images/advisor-zh-tw-mobile-story.png`、`images/coordinator-zh-tw-story.png`、`images/coordinator-zh-tw-mobile-story.png`。日後想調整畫風或重新生成時可直接沿用。

技術版分頁不使用這組重繪圖，仍使用原本的中文資訊圖（`images/advisor-zh-tw.png` 等）。重繪版只是氛圍替代，圖上沒有出現任何新的數字或宣稱。

### 圖 2b 重繪：師傅與顧問的專線電話

**桌面版（16:9）**：溫暖的扁平風格插畫，米白色背景（#f9f7f4），主色為陶土橘（#d97757），輔以深炭灰線條。畫面左側：一位捲起袖子的師傅站在工作檯前埋頭組裝零件，腳邊有一圈循環箭頭代表他一輪一輪地工作，檯上立牌寫繁體中文「執行者 Executor（每一輪都是他動手）」。畫面右側：一位戴眼鏡的白髮顧問坐在一盞暖橘檯燈下，只露出上半身，身旁立牌寫「顧問 Advisor（只給方向，不接手）」。兩人之間是一條老式電話線，線上掛兩個小標籤：由左至右「卡住時撥號」、由右至左「回一句策略建議」。顧問區域用陶土橘色塊與虛線邊框強調「平常不亮燈、被呼叫才出現」。構圖簡潔，留白多，無其他文字。

**手機版（9:16）**：同一風格與配色，改為直式構圖：師傅與工作檯在上半部，循環箭頭與「執行者 Executor（每一輪都是他動手）」立牌在旁；電話線改為垂直向下，兩個標籤「卡住時撥號」「回一句策略建議」分列線的左右；顧問與檯燈在下半部，立牌「顧問 Advisor（只給方向，不接手）」。所有標籤為繁體中文，字級加大以利小螢幕閱讀。

### 圖 4b 重繪：工頭發任務卡、成員跑圖書館

**桌面版（16:9）**：溫暖的扁平風格插畫，米白色背景（#f9f7f4），主色陶土橘（#d97757）。畫面左側：一位戴安全帽、拿著寫字夾板的工頭站在小講台上，身穿陶土橘背心，立牌寫繁體中文「工頭 Coordinator（拆任務、審回報、拼答案；自己不上網）」。畫面中間：三位揹著背包的年輕成員（暗示還有更多人，可在後方畫淡色剪影），每人手上接過一張橘色任務卡，卡上僅寫「一座公園、一件任務」；成員標牌寫「成員 Worker（各自的獨立工作間 Session Thread）」。畫面右側：一座高聳的書架或圖書館剪影，代表開放網路，旁邊小字「大量原始資料留在成員手上」。回程方向畫三張薄薄的摘要小卡飛回工頭手中，標籤「只交回濃縮後的發現」。整體像繪本場景而非流程圖，繁體中文標籤，無任何數字。

**手機版（9:16）**：同風格同配色，直式三段構圖：最上方是工頭與「工頭 Coordinator（拆任務、審回報、拼答案；自己不上網）」立牌；中段是三位成員接任務卡往下走，標牌「成員 Worker（各自的獨立工作間 Session Thread）」；最下方是圖書館剪影與小字「大量原始資料留在成員手上」；右側畫一條細細的回程虛線，摘要小卡沿線飛回最上方，標籤「只交回濃縮後的發現」。所有標籤為繁體中文，字級加大。

## 社群分享文案草稿

目標：短、有重點、吸睛，適合 X（Twitter）／Threads 這類貼文長度。三個版本可挑一個，或混搭。

### 版本 1：懸念開場

> 「小模型做事，大模型思考」——這句話其實只對了一半。
>
> Anthropic 最近把 Advisor Tool 跟 Multi-agent 兩套機制講清楚了：真正該花大錢的不是每一輪對話，是少數幾個真正需要判斷的關鍵時刻。
>
> 整理成一份深度導讀，還做了雙版本切換：技術用語齊全的「技術版」，跟用裝修工作室講故事的「白話版」，兩種讀法自己選。
>
> 五份官方資料為底，沒有無來源的數字。
>
> 🔗 https://lushinshang.github.io/1150711-Claude-Advisor/

### 版本 2：問題直球

> AI Agent 跑起來最貴的地方，不是最後那句答案，是前面一大段閱讀、搜尋、反覆試錯。
>
> 該怎麼分？什麼時候該找「顧問模型」問一下，什麼時候該直接把工作分給一群「子代理」？
>
> Anthropic Advisor Tool + Multi-agent 架構深度整理，繁體中文，技術版／白話說書版雙頁切換，看得懂技術名詞、也看得懂人話。
>
> 🔗 https://lushinshang.github.io/1150711-Claude-Advisor/

### 版本 3：極短版（單則貼文字數有限時用）

> 顧問模式 vs. 多代理協作，AI Agent 架構該怎麼選？
> 一份整理清楚的深度導讀，技術版＋白話版雙切換，五份官方資料為本，沒有瞎掰的數字。
> 🔗 https://lushinshang.github.io/1150711-Claude-Advisor/

### 建議標籤

`#AnthropicAI #ClaudeAI #AIAgent #多代理架構 #顧問模式`

### 線上網址

已部署到 GitHub Pages：https://lushinshang.github.io/1150711-Claude-Advisor/
