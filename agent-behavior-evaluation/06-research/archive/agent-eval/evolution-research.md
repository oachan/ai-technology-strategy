# Agent Evolution、Loop Engineering 與 Auto-tuning 市場調查

**調查日期：** 2026-12-08  
**適用範圍：** DeepAgents + Langfuse 使用者；驗證 `Harness Diagnostics`、`Benchmark Studio`、`Production Data Loop` 三項設計是否值得投入，以及需要如何修正。  
**證據類型：** 官方產品文件、開源框架文件、研究論文與可重現的技術報告。研究結果是方法可行性的證據，不等同於對所有企業工作負載的成效保證。

## 結論摘要

市場與研究趨勢支持我們正在規劃的三項能力。**Controlled Evolution Loop 由另一個專案負責，本提案不重複設計或實作演化執行器。** 我們的責任是提供可靠的診斷結果、版本化 benchmark、經覆核的線上資料，以及清楚的 API/資料契約，讓外部演化專案能取得證據、提出候選變更並回傳實驗結果。

因此建議維持三個面向使用者的產品能力名稱，並定義它們與外部 Controlled Evolution Loop 的整合契約：

- **Harness Diagnostics** 找出何處、為何失敗，提供證據與變更假設。
- **Benchmark Studio** 管理可重現任務、訓練/調整案例、驗證集與 holdout。
- **Production Data Loop** 從真實使用中收集和整理新案例。
- **Controlled Evolution Loop** 由另一個專案提供；本提案定義三項能力與該專案之間的資料、版本與結果整合契約。

**判斷：** 值得發展，尤其能服務使用 Langfuse 的 DeepAgents 團隊；差異化不應放在再造通用 traces、scores 或 prompt optimizer，而應放在「trace → harness 元件級診斷 → 可追溯修改假設 → benchmark 驗證 → 線上資料回流」這段整合及治理能力。

## 五個以上的外部觀點與設計含義

### 觀點一：產業方法已由「看 trace/打分」移向「trace → eval → 修改 → 再驗證」

OpenAI 的 Agent Improvement Loop 範例從真實 traces、人工與模型回饋建立可重跑的 Promptfoo eval，再提出 harness 變更交由 coding agent 實作。這與我們的三項能力高度吻合，也支持以 harness 而非僅 prompt 作為改善對象。[OpenAI Cookbook：Build an Agent Improvement Loop](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop)

**對提案的支持：** Diagnostics 需要把失敗轉成原因與可操作建議；Benchmark 需要把問題固化為 regression case；線上 trace 需要成為新 eval 的來源。

**對整合的要求：** Diagnostics 必須輸出可供外部演化專案消費的結構化根因、證據、信心及變更假設；Benchmark Studio 必須提供版本化案例、執行設定與逐筆評估結果；Production Data Loop 必須提供來源、標籤狀態及資料品質資訊。候選修改與執行/採納/回退由外部演化專案負責。

### 觀點二：Harness 本身是可演化的多元件系統，不只是 prompt

AutoSaddler 將 harness 改進當作離線學習問題，從失敗 traces 進行診斷、結構化 patch，再依驗證結果選擇是否採用；其論文報告在 GAIA2、SWE-Bench Pro、Terminal-Bench 2.0 相對原始 harness 分別提升 9.0、9.6、10.0 個百分點。作者的 ablation 指出深度診斷、目標式修改、考慮泛化的選擇是重要因素。[AutoSaddler 論文](https://arxiv.org/abs/2608.23041)

AHE 將 editable harness component、整理過的 execution evidence 和每次變更的可驗證預測配對；其研究把變更設計為可撤回，並在後續任務結果中驗證。[Agentic Harness Engineering](https://arxiv.org/abs/2604.25850)

**對提案的支持：** 我們把錯誤歸到 prompt、工具描述/schema、middleware、狀態管理、委派及錯誤處理，方向正確。

**設計修正：** 需要可識別、可版本化的 harness 元件清單；每個變更附上「預期改善哪類失敗」的假設、差異與回退點。初期先支援 prompt、tool schema/description、middleware 設定等受限面向，之後才擴充到任意程式碼變更。

### 觀點三：自動演化的關鍵不是產生修改，而是選出能泛化的修改

AutoSaddler 強調驗證式選擇與跨案例泛化，避免只修好觸發修改的單一 trajectory；Promptfoo 的 prompt optimization 文件明確提醒，最佳化可能對搜尋用的 eval set 過度擬合，建議使用 validation split。[Promptfoo Prompt Optimization](https://www.promptfoo.dev/docs/usage/prompt-optimization/) GEPA 以 trajectory、自然語言反思和 Pareto frontier 尋找 prompt 變體，論文報告在其六項任務中相對 GRPO 平均提升、且 rollouts 用量較少；這是有潛力的最佳化方法，但效果仍依賴評估訊號與實驗設定。[GEPA 論文](https://arxiv.org/abs/2507.19457) [DSPy GEPA 文件](https://github.com/stanfordnlp/dspy/blob/main/docs/docs/api/optimizers/GEPA/overview.md)

**對提案的支持：** Gold/Reviewed/Candidate/Holdout 分層和版本化 benchmark 是必要設計。

**設計修正：** 調參/演化不能在最終 holdout 上搜尋；需要控制執行預算、重複測試隨機性和成本。比較時除成功率外，同時看成本、延遲、安全或其他不可退化指標，採多目標/Pareto 比較而不是只追單一分數。

### 觀點四：Benchmark 應是可重現的「演化評估 harness」，還要版本化 agent 與預算

VeRO（Versioning, Rewards, and Observations）專門研究 coding agents 優化其他 agent 的能力，提出版本化 agent snapshot、預算控制、結構化執行 trace 和 benchmark/task 評估程序。其動機指出 agent 優化同時包含 deterministic code 與 stochastic LLM completion，不能只看最終分數。[VeRO 論文](https://arxiv.org/abs/2602.22480)

DeepAgents 自己的 Unified Evals 也把任務類別與 benchmark 對應，並可選擇 bare `create_deep_agent` 或產品 agent，試圖把模型能力與產品 harness 的效果分開觀察。[DeepAgents Unified Evals](https://github.com/langchain-ai/deepagents/blob/main/libs/evals/UNIFIED_EVALS.md)

**對提案的支持：** Benchmark Studio 不應只是一個案例集 UI，需要可重現 runner、環境設定、agent/harness snapshot、seed/retry、成本/時間上限和 evaluator 版本。

**設計修正：** 在 benchmark run 記錄每次 rollout 和環境，而非只保存聚合分數；至少同時提供「固定模型比較 harness」與「固定 harness 比較模型」兩種實驗模式。

### 觀點五：線上資料管線是既有產品能力；差異在如何轉成可信的離線改進案例

Langfuse 已支援在 production observation 上設定線上 evaluator/rules，將分數寫回 trace；也提供 annotation queues、scores、datasets 和 experiments。因此「線上評分、人工標註、資料集」本身不是足夠差異化的賣點。[Langfuse Online Evaluations](https://langfuse.com/docs/evaluation/get-started/online) [Langfuse Annotation Queues](https://langfuse.com/docs/evaluation/evaluation-methods/annotation-queues) [Langfuse Datasets](https://langfuse.com/docs/evaluation/experiments/datasets)

Braintrust 展示了另一種成熟流程：production logs 可做語意主題聚類與線上 scoring，再從低分且有代表性的 traces 建立特定 eval dataset。[Braintrust Production Logs](https://www.braintrust.dev/foundations/analyzing-production-logs) LangSmith 文件也把 production evaluation、異常送人工覆核、失敗案例回流 offline datasets 列為既有工作模式。[LangSmith Evaluation Types](https://docs.langchain.com/langsmith/evaluation-types)

**對提案的支持：** Production Data Loop 是必備能力，讓 eval 持續反映真實使用情境。

**設計修正：** 不要重做 Langfuse 已有的基礎 evaluator 和 annotation UI；可先用 Langfuse 做 trace/score/queue/dataset 入口，補足 agent-run 結果驗證、診斷優先排序、標籤來源/信心/覆核狀態、資料集升格政策和 harness 元件關聯。線上 judge 分數是弱標籤/監控訊號，不能直接等同 ground truth。

### 觀點六：自動最佳化已商品化，但必須用有品質的評估與人類控制

Promptfoo 提供 prompt optimization，明確要求可衡量目標、provider 和代表性 test cases，並提醒 eval 品質決定 optimizer 品質。[Promptfoo Prompt Optimization](https://www.promptfoo.dev/docs/usage/prompt-optimization/) DSPy/GEPA 提供可程式化的反思式演化 optimizer；Langfuse 提供線上/離線評估基礎。這些工具說明我們不必自研通用搜尋演算法，卻必須把企業實際 traces、harness 元件和真實成功條件接上 optimizer。

OpenAI 的 improvement loop 範例也採「分析與建議」後交由 coding agent 產生修改，再透過 eval 驗證，而不是直接讓 optimizer 在 production 自行改動。[OpenAI Agent Improvement Loop](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop)

**對提案的支持：** 受控的人機協作符合可用的實務方向。

**責任邊界：** 候選修改、diff、預測、實驗執行及採納/回退由外部演化專案負責。我們的服務提供結構化 evidence、benchmark API 和可追溯的評估結果；工程師核准仍由演化專案的工作流處理。

### 觀點七：產業現況支持閉環，但不支持無限制的自我修改

研究性 harness optimizers（AutoSaddler、AHE、VeRO）顯示自動診斷與變更選擇已成為研究方向；Langfuse、Braintrust、LangSmith 則顯示 production scoring、人工 review 和 trace-to-dataset 已形成工具能力。它們共同支持「閉環」方向，但不代表任意 agent 都能安全、穩定地自行演化，也不保證泛化到不同任務或團隊。

**設計修正：** 把演化範圍、資料切分、沙箱、執行預算、權限、人工閘門及回退列為正式產品需求，而不是後續治理補丁。以跨任務 holdout 和線上 guardrail 驗證候選更新。

## 市面方法對照

| 方法/產品 | 主要能力 | 對本提案的意義 | 成熟度與限制 |
|---|---|---|---|
| Langfuse Evaluations | Trace、線上/離線 evaluator、score、annotation queue、dataset/experiment | 提供我們可整合的 observability/eval substrate | 已可用；不等同於自動根因診斷或完整 harness 演化 |
| LangSmith online eval/backtesting | Production run 評估、異常標記、歷史 traces 回測 | 驗證線上到離線資料回流是常見工作流 | 平台能力；需建立各應用領域自己的成功標準 |
| Braintrust Topics/Loop | 線上 logs 聚類、低分樣本轉 eval、協助產生 scorer/改進建議 | 顯示 trace 整理、資料集生成和改善建議已在市場出現 | 應避免只做通用 trace-to-dataset 或通用 prompt 建議 |
| Promptfoo optimization | 對 prompt/provider 與 eval cases 搜尋候選 | 可作為 MVP optimizer 整合選項 | prompt-centric；須防止對搜尋資料過擬合 |
| DSPy GEPA | 反思式 prompt/文字演化與 Pareto 搜尋 | 可做受限變更面的候選產生器 | 成效仰賴 metric feedback；不直接解決 Langfuse traces 的治理/標註 |
| OpenAI Agent Improvement Loop/HALO | traces、feedback、eval generation、harness changes 的迭代流程 | 強力支持需有 evidence-to-change handoff | 範例/方法展示；採用時仍需企業自己的驗證與審核流程 |
| AutoSaddler/AHE/VeRO | Harness 級 patch、可觀測性、版本與預算控制 | 支持 harness 級演化不是只優化 prompt | 主要是研究證據，需自行驗證是否適用本團隊的 agent 任務 |

## 對現有設計提案的修訂建議

### 保留

- 保留 **Harness Diagnostics**、**Benchmark Studio**、**Production Data Loop** 三個主要能力名稱。
- 保留 trajectory 級診斷、標籤來源區分、Candidate/Reviewed/Gold/Holdout 等資料分層。
- 保留以 Langfuse trace 為資料入口，優先整合而非重造通用 tracing/evaluator。

### 外部整合：Controlled Evolution Loop（由另一專案提供）

```text
本提案：Production Data Loop → Harness Diagnostics → Benchmark Studio
             │                 │                 │
             └── trace/標籤 ───┴── 根因/證據 ────┴── benchmark API/results
                                      ↓
                         外部 Controlled Evolution Loop
                    （候選修改、sandbox 執行、採納/回退）
                                      ↓
                         新版本 trace/results 回流本提案
```

整合契約應讓外部演化專案能關聯：變更版本/執行 ID、觸發案例、根因假設、benchmark/holdout 版本、逐筆 trajectory/result、統計比較與最終採納狀態。本提案提供資料來源及評估介面，不負責候選更新的 patch、budget、採納或回退機制。

### 修訂 MVP 驗收條件

MVP 需追加跨專案整合驗收：外部演化專案可從本系統取得失敗 trace 的結構化診斷，讀取有版本的 benchmark，提交候選 run 的逐筆結果並關聯變更版本；本系統能呈現原版/候選版差異及資料來源。候選修改、sandbox、預算、採納或回退由外部專案驗收。本系統需確保未覆核 label 與 holdout 用途清楚標示，避免外部 optimizer 把弱標籤當 ground truth 或把 holdout 用於搜尋。

## 建議的驗證實驗（證明「對我們有用」）

先選 1 個 DeepAgents 應用、2–3 種常見失敗類別及一組具代表性的任務，與外部 Controlled Evolution Loop 專案執行至少兩輪整合迭代，設置固定 baseline、訓練/診斷案例、validation 與 holdout。比較：

1. 無診斷的人工修正 vs. 有證據診斷後的修正。
2. 只優化 prompt vs. 可改 prompt/tool schema/middleware 的 harness 元件級建議。
3. 只用手寫 benchmark vs. 加入經覆核的 production-derived cases。
4. 只看總成功率 vs. 多指標（任務成功、失敗類別、成本、延遲、安全）選擇。
5. 單次測試 vs. 多次 rollout 與 holdout 驗證。

**採用門檻應事先訂定**：診斷人工可採納率、holdout 的任務成功率改善、成本/延遲與安全不退化、benchmark 執行成本及每次修正耗時。若整合後仍不能比現行人工流程更快找到可泛化修正，或診斷多數無證據支持，應調整產品重心為 eval-data/workflow 工具；本專案不宣稱自行提供自動 agent evolution。

## 研究邊界與可信度

- GEPA/AutoSaddler/AHE/VeRO 的數字是各論文在其指定 benchmark、模型、harness 和實驗預算上的報告，不可直接外推為我們產品的預期提升。
- 「loop engineering」尚非單一標準化產品類別；本調查將其操作化為可觀測、評估、提出修改、受控驗證和回饋的工程循環。
- 市場競品功能會快速變動；正式選型前應以實際帳號/版本、API、資料匯出和費用再做一輪 PoC。
- Harness 根因分類不是天然客觀真相；要以專家覆核、可重現實驗和元件級變更結果逐步校準。

## 來源

- [OpenAI Cookbook — Build an Agent Improvement Loop with Traces, Evals, and Codex](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop)
- [AutoSaddler: Automatic Harness Optimization with Durable Updates from Agent Execution Traces](https://arxiv.org/abs/2608.23041)
- [Agentic Harness Engineering: Observability-Driven Automatic Evolution of Coding-Agent Harnesses](https://arxiv.org/abs/2604.25850)
- [VeRO: An Evaluation Harness for Agents to Optimize Agents](https://arxiv.org/abs/2602.22480)
- [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning](https://arxiv.org/abs/2507.19457)
- [DSPy GEPA documentation](https://github.com/stanfordnlp/dspy/blob/main/docs/docs/api/optimizers/GEPA/overview.md)
- [DeepAgents Unified Evals](https://github.com/langchain-ai/deepagents/blob/main/libs/evals/UNIFIED_EVALS.md)
- [Langfuse Online Evaluations](https://langfuse.com/docs/evaluation/get-started/online)
- [Langfuse Annotation Queues](https://langfuse.com/docs/evaluation/evaluation-methods/annotation-queues)
- [Langfuse Datasets and Experiments](https://langfuse.com/docs/evaluation/experiments/datasets)
- [LangSmith Evaluation Types](https://docs.langchain.com/langsmith/evaluation-types)
- [Braintrust: Analyzing Production Logs](https://www.braintrust.dev/foundations/analyzing-production-logs)
- [Promptfoo Prompt Optimization](https://www.promptfoo.dev/docs/usage/prompt-optimization/)
