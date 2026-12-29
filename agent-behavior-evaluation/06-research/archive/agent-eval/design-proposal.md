# DeepAgents × Langfuse Agent Eval 設計提案

**版本：** 初稿  
**日期：** 2026-12-08  
**目標讀者：** 使用 LangChain DeepAgents 與 Langfuse 建置、維護 agent 的開發者

## 1. 提案摘要

本提案規劃一套面向 DeepAgents 與 Langfuse 使用者的 agent evaluation loop，協助開發者從真實執行 trace 找出 harness 問題、建立可重複執行的 benchmark，並持續將線上資料整理成可用的評估資料。

整體以三項能力組成：

1. **Harness Diagnostics｜Harness 診斷**：定位失敗步驟與責任元件，附上證據及修改方向。
2. **Benchmark Studio｜基準集建置**：從任務、覆核案例和 trace 建立版本化 benchmark，重跑並比較不同設定。
3. **Production Data Loop｜線上資料閉環**：收集線上 trace、篩選與標註，將確認後的案例回饋到 benchmark。

核心循環：

```text
線上與離線執行 → Harness 診斷 → 案例覆核與整理 → Benchmark 重跑
        ↑                                          ↓
        └────────────── 修正並觀察線上表現 ←────────┘
```

目標不只是產生一個總分，而是讓每個結果都能追溯到執行證據、標籤來源、agent/harness 版本與資料集版本，讓開發者知道要改什麼，也能驗證修改是否真的改善品質。

## 2. 使用者與問題

### 主要使用者

- 使用 DeepAgents 建置單代理或多代理應用的開發者。
- 透過 Langfuse 檢視 agent traces、執行標註與實驗的團隊。
- 維護 prompt、工具、middleware、subagents、狀態管理與執行政策的工程師。

### 待解決問題

- Agent 任務失敗時，總分無法說明錯誤出在哪個步驟或 harness 元件。
- 線上 trace 多數沒有人工標籤，難以分辨已知成功、已知失敗與尚未判定案例。
- 真實線上案例尚未穩定轉成版本化、可重跑、可用於回歸的資料集。
- 不同模型、prompt、工具或 harness 版本的結果缺少一致的對照方式。

## 3. 設計原則

1. **Trajectory 優先**：同時評估最終結果和達成結果的執行過程。
2. **證據優先**：診斷須連回 trace step、工具輸出或可驗證的環境結果。
3. **標籤來源明確**：區分程式驗證、人工標註、使用者回饋與 judge 推定。
4. **不把未知當錯誤**：未標註資料先列為未判定或候選，不自動當成正確標籤。
5. **可重現與可比較**：保留資料、agent、harness、prompt、模型與評估器版本。
6. **框架與資料可攜**：以標準 trace 欄位和可匯出的資料格式降低平台綁定。
7. **人機協作**：自動化負責篩選與建議；重要或不確定標籤由人覆核。

## 4. 參考架構

```text
DeepAgents 應用
  └─ Langfuse Callback / OpenTelemetry instrumentation
       └─ Trace：agent、模型、工具、subagent、輸入輸出、時間與版本
            ├─ Harness Diagnostics
            │    ├─ 確定性 validators
            │    ├─ trajectory 分析與 judge
            │    └─ 失敗歸因、證據與修正建議
            ├─ Benchmark Studio
            │    ├─ 案例匯入、整理、版本化
            │    ├─ evaluator 與實驗設定
            │    └─ 執行、比較與回歸報告
            └─ Production Data Loop
                 ├─ 線上抽樣、篩選與隱私處理
                 ├─ 自動標籤建議與人工覆核
                 └─ 確認案例回饋至 benchmark
```

Langfuse 的 DeepAgents 整合可作為 trace 入口，供檢視 agent 規劃、工具呼叫、subagent 互動、token 用量與延遲。評估設計建立在可觀測 trace 之上，並補足診斷、benchmark 管理和資料回饋閉環。

### 共用資料契約

每次 agent run 建議至少關聯以下欄位：

- 識別欄位：`project_id`、`agent_id`、`run_id`、`task_id`、`session_id`、`parent_run_id`。
- 版本欄位：`agent_version`、`harness_version`、`prompt_version`、`model`、`tool_schema_version`、`dataset_version`。
- 執行欄位：依序排列的 agent、LLM、tool、subagent、handoff、retry、錯誤與狀態轉移 spans。
- 結果欄位：最終輸出、任務是否達成、可驗證的環境狀態、延遲、token 與成本。
- 評估欄位：評估器版本、score、分類、證據引用、信心、標籤來源、審核狀態。
- 治理欄位：資料敏感度、去識別狀態、保留政策與來源 trace ID。

避免將秘密、存取 token 或不必要的個人資料放入 trace。線上資料納入長期資料集前，應依組織資料政策進行去識別、存取控管和保留期限管理。

## 5. 能力一：Harness Diagnostics｜Harness 診斷

### 目的

回答「任務是否成功、在哪裡失敗、較可能是哪個 harness 元件造成、應檢查或修改什麼」。

### 評估層次

- **任務結果**：目標是否達成；以環境狀態、測試或明確 rubric 驗證。
- **執行行為**：工具選擇、參數、呼叫順序、重試、handoff、終止條件和必要驗證。
- **Harness 品質**：prompt/instructions、工具描述與 schema、middleware、planning、subagent 設定、state handling、錯誤處理及安全限制。
- **效率與可靠性**：工具與模型呼叫數、重複操作、時間、token/cost，以及失敗後恢復能力。

### 診斷流程

1. 對任務執行 deterministic validators：工具錯誤、schema、timeout、必要步驟、最終環境狀態等。
2. 將 validator 結果和 trajectory 證據整理成診斷上下文。
3. 對需要語意判斷的項目使用 judge，依固定 rubric 輸出分類與理由。
4. 回報第一個關鍵失敗步驟、後續影響、相關 harness 元件、證據、信心和建議修改方向。
5. 低信心、高影響或新型態案例送人工覆核，覆核結果用於校準診斷器。

### 建議診斷輸出

```json
{
  "outcome": "fail",
  "failure_category": "tool_selection_or_routing",
  "critical_step_id": "span_17",
  "responsible_component": "tool description / routing instructions",
  "evidence": ["span_17", "span_18", "environment_check_2"],
  "explanation": "Agent selected a read-only tool although the task required a state change.",
  "suggested_action": "Clarify the tool's side effects and add a post-action state check.",
  "confidence": 0.82,
  "label_status": "judge_suggested"
}
```

診斷輸出是工程調查的起點，不應將 judge 推測呈現為已證實的程式根因。證據不足時應明確回報「無法判定」，並指出需要補上的 trace 或 validator。

### 初版失敗分類

- 任務理解或需求擷取錯誤
- 規劃、排序或停止條件錯誤
- 工具選擇、參數或 schema 錯誤
- 工具本身、外部服務或環境錯誤
- 觀察結果遺漏或解讀錯誤
- 狀態、記憶或上下文傳遞錯誤
- subagent 委派或整合錯誤
- 重試、超時、例外處理或恢復錯誤
- 最終結果未驗證或輸出格式不符
- 安全、權限或政策違規
- 評估器或測試環境錯誤

## 6. 能力二：Benchmark Studio｜基準集建置

### 目的

將任務和已確認案例整理成可重複執行的 benchmark，支援比較模型、prompt、工具和 harness 變更，並捕捉回歸。

### 案例來源

- 開發者撰寫的標準任務與預期結果。
- 單元、整合或端到端測試案例。
- Harness Diagnostics 發現並經覆核的失敗案例。
- Production Data Loop 收集並經確認的線上 trace。
- 邊界、對抗或高風險案例。

### Dataset item 欄位

每個案例應包含：輸入/初始狀態、任務目標、成功條件、必要限制、可用工具與環境設定、預期結果或評分 rubric、來源 trace、標籤來源與狀態、敏感度、建立時間及版本。

### Benchmark 執行和比較

- 固定 dataset、環境、評估器與執行政策，明確記錄允許變更的模型或 harness 變因。
- 支援同一批案例比較不同模型、prompt、tool schema、middleware 或 agent 版本。
- 報告整體成功率之外，也呈現失敗分類、關鍵步驟、執行有效率、成本與信心區間/樣本數。
- 對高變異任務支援多次執行，保留每次 trajectory，避免單次結果代表全部表現。
- 設定通過門檻與回歸規則，並保留 benchmark 版本及執行紀錄。

### 資料集分層

- **Gold**：人工確認或可由 deterministic validator 明確驗證；用於核心回歸。
- **Reviewed**：人工覆核、標籤完整；用於主要 benchmark 和診斷校準。
- **Candidate**：自動篩選或 judge 建議，等待覆核；不作為高可信度標準答案。
- **Holdout**：限制修改者直接調整的保留集，用於檢查是否過度擬合已知案例。

資料升格需保留來源和審核紀錄；修訂標籤時建立新版本，不覆寫歷史評估依據。

## 7. 能力三：Production Data Loop｜線上資料閉環

### 目的

把 Langfuse 中的線上 agent 執行轉成經過治理、可以供診斷、benchmark 和後續改進使用的資料。

### 資料流程

```text
Langfuse trace
  → 依 agent、環境、錯誤、成本、延遲、使用者回饋等條件篩選/抽樣
  → 敏感資料處理與資料品質檢查
  → deterministic checks 與 judge 標籤建議
  → 依信心、影響與新穎度排序
  → Langfuse annotation queue / 人工覆核
  → 標籤確認與資料集升格
  → Benchmark 執行、回歸比較與趨勢監控
```

### 未標註資料狀態

- `unreviewed`：尚未評估或標註。
- `auto_suggested`：有自動標籤建議，尚未確認。
- `human_reviewed`：人工覆核完成。
- `programmatically_verified`：由明確 validator 證實。
- `unresolved`：證據不足或結果無法判斷。
- `excluded`：因資料品質、隱私或任務範圍而排除，記錄原因。

不得單憑「沒有標籤」推定成功或失敗。自動判斷要記錄來源、評估器版本、時間、信心和證據；人工修正保留原始自動建議以供校準。

### 選樣策略

可依下列訊號挑選 trace 進一步分析：

- validator 判定失敗、工具錯誤、timeout、異常重試或任務中斷。
- 使用者明確回饋、重新提出同一需求、放棄流程等產品訊號。
- judge 低信心、不同 evaluator 意見不一致或疑似新失敗類別。
- 高成本/高延遲但完成、成功與失敗案例的分層抽樣。
- 近期 agent/harness 版本或工具 schema 變更後的樣本。

不能只挑失敗案例；保留一定比例的成功和一般流量樣本，才可估計實際品質與避免資料偏差。

## 8. 評估可信度與品質管理

- 對分類標籤保存清楚定義、正反例和適用範圍。
- 以人工覆核樣本衡量 judge 與人工的一致性，並按錯誤類別檢查偏差。
- 記錄 evaluator prompt/model/version；修改 evaluator 時重跑校準集。
- 對不能可靠自動評估的任務，使用盲測人工覆核或明確標記「無法判定」。
- 分開追蹤任務成功率、trajectory 遵循度、工具正確性、安全性、成本和延遲，避免單一總分掩蓋風險。
- 定期檢查資料集重複、標籤衝突、過時預期結果及 train/eval/holdout 洩漏。

## 9. 分階段導入

### Phase 1：Trace 與任務結果標準化

選定少量代表性的 DeepAgents 應用，確認 Langfuse trace 能關聯完整 run、agent/harness 版本、工具呼叫和可驗證的任務結果。定義第一版共用 trace 欄位與隱私規則。

**完成條件：** 開發者可由一次評估結果追到完整 trace，並能區分 agent 執行失敗、任務失敗和評估資料不足。

### Phase 2：Harness Diagnostics MVP

先支援少量高價值 deterministic validators、初版失敗分類、關鍵步驟定位和診斷輸出；加入人工覆核入口。

**完成條件：** 對代表性失敗案例，報告能指向實際 trace 證據，並區分已驗證原因與 judge 建議。

### Phase 3：Benchmark Studio MVP

支援從手寫任務與覆核 trace 建立 Candidate/Reviewed/Gold 資料集，並能比較兩個 agent/harness 版本。

**完成條件：** 固定資料和設定可重跑；結果可看整體與分類指標，並保留版本和每筆案例結果。

### Phase 4：Production Data Loop

接入 Langfuse 線上資料，設定抽樣、敏感資料處理、標籤建議、annotation queue 和升格流程。

**完成條件：** 線上 trace 可追溯至來源；未覆核和已確認資料狀態清楚；確認案例可進 benchmark 重跑。

### Phase 5：持續改進與規模化

增加跨 agent 專案管理、成本/品質趨勢、通知、批次診斷、資料集治理和團隊權限；讓開發者選擇自動化程度與覆核規則。

## 10. 成效指標

### Harness Diagnostics

- 關鍵失敗步驟定位率與人工一致性。
- 責任元件分類準確度及信心校準。
- 從 trace 到可採取修正方向的平均時間。
- 誤將 evaluator/環境問題歸咎於 agent/harness 的比例。

### Benchmark Studio

- benchmark 重跑成功率與執行可重現性。
- 新增回歸案例數、發現回歸的比例及修正後驗證率。
- 各 benchmark 類別的覆蓋度、案例更新率與標籤品質。
- 比較結果所需時間及每次執行成本。

### Production Data Loop

- 線上 trace 到可用、已覆核案例的轉換率。
- 自動標籤覆核通過率及人工修正率。
- 從失敗出現到加入 benchmark 的時間。
- 成功/失敗/未判定樣本代表性、隱私檢查與重複率。

## 11. 主要風險與處理方式

| 風險 | 處理方式 |
|---|---|
| Judge 對根因過度自信 | 輸出證據、信心和標籤來源；低信心送人工覆核 |
| Trace 缺少環境最終狀態 | 為任務定義可驗證結果，補上 validator 或環境檢查事件 |
| 只收集失敗案例造成偏差 | 保留成功與一般流量分層抽樣，監控樣本分布 |
| Benchmark 被針對性過度擬合 | 保留 holdout 集、輪替案例並記錄資料集版本 |
| 多個 agent 框架欄位不一致 | 定義共用資料契約，允許 framework-specific metadata 擴充 |
| 線上資料含敏感資訊 | 在進入長期資料集前執行最小化、去識別、權限與保留政策 |
| Langfuse trace ingestion 行為變更 | 以目前支援的 OpenTelemetry/SDK 路徑整合，固定並定期檢視版本 |

## 12. 建議的 MVP 範圍

第一版聚焦一條完整閉環，不追求大量 evaluator：

1. 以 Langfuse DeepAgents trace 為輸入，保留 run 與版本資訊。
2. 支援任務成功條件、工具錯誤、schema/格式檢查等少量 deterministic validators。
3. 對失敗案例產生 step、類別、證據、信心和建議修改方向。
4. 支援人工覆核並保存標籤來源與狀態。
5. 將覆核案例加入版本化 benchmark，重跑並比較修正前後結果。
6. 從線上 trace 抽樣產生 Candidate 案例，驗證端到端資料閉環。

MVP 的驗收重點是：開發者能從一筆失敗的線上或離線執行，沿著 trace 找到失敗證據，確認或修正診斷，將案例納入 benchmark，並用重跑結果驗證修正是否改善表現。

## 13. 技術參考與來源

- [Langfuse：LangChain DeepAgents 整合](https://langfuse.com/integrations/frameworks/langchain-deepagents) — DeepAgents trace 的接入與可觀察內容。
- [Langfuse：Annotation Queues](https://langfuse.com/docs/evaluation/evaluation-methods/annotation-queues) — 人工標註與覆核流程。
- [Langfuse：Scores Data Model](https://langfuse.com/docs/evaluation/scores/data-model) — trace、observation、session 與 experiment 的評分資料模型。
- [Langfuse：Datasets](https://langfuse.com/docs/evaluation/experiments/datasets) — dataset 與實驗工作流程。
- [Langfuse：Public API](https://langfuse.com/docs/api-and-data-platform/features/public-api) — OpenTelemetry trace ingestion 與 API 資料存取。Langfuse 文件目前建議使用 OTLP/HTTP 路徑進行 trace ingestion。
- [DeepAgents Unified Evals](https://github.com/langchain-ai/deepagents/blob/main/libs/evals/UNIFIED_EVALS.md) — 固定 benchmark 下比較 bare DeepAgents 與產品 agent harness 的設計參考。
- [AgentRx: Diagnosing AI Agent Failures from Execution Trajectories](https://aclanthology.org/2026.findings-emnlp.598/) — 以逐步約束驗證和可稽核證據協助定位 agent trajectory 失敗的研究。

---

**提案定位：** 以 Langfuse trace 為資料入口，讓 DeepAgents 開發者能診斷 harness、建立可重跑 benchmark，並將線上執行轉化為經過覆核的 eval 資料。

## 14. 外部驗證與專案責任邊界

市場產品與研究支持 Harness Diagnostics、Benchmark Studio、Production Data Loop 作為 agent evolution 的資料與評估基礎。**Controlled Evolution Loop 由另一個專案負責，本提案不重複設計或實作演化執行器。** 本提案的責任是提供結構化診斷、版本化 benchmark、經覆核的線上資料，以及可供外部演化專案使用的 API/資料契約。

外部研究與產品案例顯示，trace-to-eval-to-change 流程、harness 元件級診斷、版本化執行與線上資料回流都有實務或研究支持；同時，GEPA/Promptfoo 的案例也顯示 auto-tuning 受限於評估訊號品質及對 eval set 過度擬合風險。因此，我們需明確標記資料標籤來源/信心、benchmark/holdout 用途和每次 run 的版本，讓外部演化專案能安全地消費及驗證結果。

### 外部整合契約

- **Harness Diagnostics 輸出：** 根因分類、關鍵 span、證據、信心、label status、相關 harness 元件及建議變更假設。
- **Benchmark Studio 輸出：** dataset/benchmark 版本、任務/環境設定、evaluator 版本、逐筆 trajectory/result 和聚合指標；明確標示 validation 與 holdout。
- **Production Data Loop 輸出：** trace source、抽樣方式、隱私處理狀態、標籤來源/信心、覆核狀態與資料集升格歷史。
- **外部演化專案回寫：** candidate/change ID、執行 ID、agent/harness 版本、所用 benchmark 版本、逐筆評估結果、最終採納狀態。由外部專案負責候選 patch、sandbox、執行預算、採納/回退及程式碼審核。

MVP 的跨專案驗收條件是：外部演化專案能從本系統取得一組失敗 trace 的結構化診斷，讀取固定版本 benchmark，提交候選 run 的逐筆結果並關聯 change ID；本系統能呈現基準與候選差異，同時保留來源、label 狀態與 holdout 隔離資訊。

詳細市場比較、七項觀點、來源及整合驗證實驗見 [Agent Evolution 市場調查](evolution-research.md)。

## 15. 三項能力的技術深化設計

三項能力的技術論點、問題/方法/效果/差異化、技術佐證與實作驗收，依一致架構整理於 [技術深化設計](technical-design.md)。
