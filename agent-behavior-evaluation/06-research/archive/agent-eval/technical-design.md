# Agent Eval 三項能力：技術深化設計

**適用對象：** 使用 DeepAgents 與 Langfuse 的 Agent 開發團隊  
**文件目的：** 說明三項能力各自要解決的工程問題、技術方法、預期效果與差異化，並提出可驗證的實作方案。  
**專案邊界：** 本提案提供 Harness Diagnostics、Benchmark Studio、Production Data Loop。候選 harness 修改、演化搜尋、部署核准與回退由外部 Controlled Evolution Loop 專案負責。

## 1. 核心技術論點

Agent Eval 的主要缺口不是缺少一個分數，而是缺少將**執行證據轉成可信診斷、可重現測試和經確認資料**的工程流程。三項能力各自解決一段問題，並透過明確資料契約協同工作。

| 能力 | 要解決的問題 | 核心方法 | 帶來的效果 | 獨特處 |
|---|---|---|---|---|
| **Harness Diagnostics** | Agent 失敗後，只看到總分或 trace，找不到第一個錯誤步驟及該改的 harness 元件 | 將 trace 正規化，先跑 deterministic validators，再以帶證據的 trajectory judge 分類；必要時建議 replay/對照驗證 | 開發者能從「失敗」前進到可檢查的元件與驗證步驟，降低盲目改 prompt | 根因報告同時連結 span、validator evidence、harness component/version，區分事實、推論和未知 |
| **Benchmark Studio** | 測試散落、版本不可追、結果受環境/隨機性影響，無法確認修正是否泛化 | 以 task + initial state + runner + verifier + metrics 組成版本化案例；隔離環境、多次執行，逐筆比較 | 能重跑代表性任務，發現回歸，量化品質/成本/延遲的變化 | 結合 Langfuse 的 trace/data 工作台與可重現 runner；提供 task 結果和 trajectory 證據，不只 leaderboard 分數 |
| **Production Data Loop** | 線上 trace 大多沒標籤，人工 feedback 零散；未標註資料容易被誤當成成功或失敗 | 線上規則與抽樣 → 自動候選評分 → 分層/去重 → 人工覆核 → 有條件升格成 benchmark | 真實使用中的新失敗能持續進入回歸測試，且能控制標註成本與資料偏差 | 把 label provenance、信心、review 狀態與來源 trace 一併保留；自動建議不冒充 ground truth |

整體關係：

```text
DeepAgents 執行 → Langfuse trace
                     ├─ Harness Diagnostics：找出可驗證問題與元件
                     ├─ Benchmark Studio：重跑任務並比較版本
                     └─ Production Data Loop：挑選、覆核、整理線上案例
                                  │
                                  └─ 以版本化資料契約提供外部 Controlled Evolution Loop
```

**推薦產品定位：** 沿用 Langfuse 做 tracing、線上評估、標註與資料協作；本方案集中解決 agent-specific 的根因證據、可重現 benchmark 和線上資料升格。Controlled Evolution Loop 使用本方案的診斷與 benchmark 結果，但由另一專案執行修改與採納流程。

## 2. Harness Diagnostics｜Harness 診斷

### 技術論點

**問題：** 最終輸出不正確，未必代表模型本身能力不足。失敗可能始於工具選擇、參數、觀察解讀、handoff、state、middleware、外部服務或環境。只算成功率會把不同原因混在一起；只用 LLM judge 看完整 trace，則容易產生沒有證據的事後解釋。

**方法：** 將一次 run 表示成有 parent-child 關係的 trajectory，先用程式檢查可判定條件，再用 judge 分析尚需語意理解的部分。診斷輸出必須連結原始 span/環境證據，並將「可驗證事實」、「推論」和「未知」分開。若 trace 無法證明因果，輸出下一步應做的 replay 或單一元件對照實驗，而不是宣稱找到真正根因。

**預期效果：** 開發者能定位第一個有證據支持的失敗步驟、影響的 harness 元件，以及應如何驗證修正；也能避免把工具/環境故障錯誤歸咎於 prompt 或模型。

**獨特處：** 報告的最小單位不是 score，而是 `failure step + evidence + component/version + confidence + next check`。只有應用提供 component manifest 時，系統才指出特定 config/repo URI；沒有 mapping 就只指出 span/tool，避免假裝知道精確程式碼位置。

### 技術佐證

1. **AgentRx：逐步約束檢查與證據化定位。** 對 trajectory step-by-step 檢查 task/tool constraints，輸出 violation log 和 evidence，再由 judge 定位 critical failure step 與 failure category。論文報告 step localization 相對先前方法平均提升 75%。支持「先整理可查證違規，再讓 judge 歸因」的診斷順序。[AgentRx — Findings of EMNLP 2026](https://aclanthology.org/2026.findings-emnlp.598/)
2. **LangSmith evaluators：不同問題用不同 scorer。** 支援 code evaluator、LLM judge、summary 和 pairwise evaluation；ReAct agent 可檢查預期 tool calls。支持將工具路徑/格式等交給規則，語意品質交給 judge，而非單一總分。[LangSmith Evaluation Types](https://docs.langchain.com/langsmith/evaluation-types)
3. **Agentic Harness Engineering：元件和變更都要可觀測。** 研究將 harness 元件明確化，將 raw trajectories 整理為可下鑽證據，並為每次變更記錄可驗證預測。支持將 trace span 映射到穩定的 harness component ID/version。[Agentic Harness Engineering](https://arxiv.org/abs/2604.25850)
4. **Inspect/Harbor：用環境狀態驗證任務，而非相信 agent 自述。** Inspect scorer 可檢查 sandbox 狀態；Harbor 長任務使用 hidden artifact verifiers。支持把任務後置狀態納入診斷證據。[Inspect Multiple Scorers](https://inspect.aisi.org.uk/multiple-scorers.html) · [Harbor Long-Horizon Terminal-Bench](https://hub.harborframework.com/orgs/silrlab/datasets/long-horizon-terminal-bench/latest/readme)

### 實作提案

1. **Trace normalization：** 讀取 Langfuse DeepAgents trace，重建 agent/LLM/tool/subagent span graph。Langfuse 整合已可呈現 planning、tool invocations、subagent、token/latency 和 conversation history。[Langfuse DeepAgents Integration](https://langfuse.com/integrations/frameworks/langchain-deepagents)
2. **Outcome verifier：** 每個任務定義可判定的成功條件，如最終 state、artifact、工具回應、格式或政策；無充分訊號則標為 `unknown`。
3. **Deterministic checks：** 先檢查 tool error/schema、必要步驟、timeout、重試、預期 artifact/state、輸出格式、安全政策等。
4. **Evidence-grounded judge：** 僅將任務規格、相關 spans、validator findings、component manifest 傳入 judge；輸出固定 taxonomy、span IDs、反證、信心與缺失證據。
5. **Component mapping：** 每個 DeepAgents app 提供 `harness_manifest`，包含 `component_id/type/version`、trace tags/span names、owner、可檢視的 config/repo URI。
6. **Human review：** 將新型態、高影響、低信心 diagnosis 送 Langfuse annotation queue，人工覆核結果回寫並用來校準 taxonomy/judge。
7. **Causal check：** 若只是相關性證據，報告標為 hypothesis，建議固定 model/task/data、單獨更動一個元件 replay；本服務不修改 harness。

失敗分類至少包含：`prompt_instruction`、`tool_contract`、`orchestration_middleware`、`state_context`、`agent_logic`、`external_dependency`、`environment`、`evaluation_infrastructure`、`unknown`；並可用 `wrong_tool`、`invalid_arguments`、`state_loss`、`retry_loop`、`premature_stop`、`unverified_completion` 等細類補充。

### 輸出與 MVP 驗收

每筆 Diagnosis Report 含：`outcome`、`critical_span_id`、`fault_domain`、`failure_mode`、`component_ref`、`evidence_refs`、`counter_evidence`、`confidence`、`label_status`、`suggested_check`、`rubric_version`。

MVP 先支援三類錯誤：工具選錯/參數錯、工具失敗後重試不當、最終未驗證。以人工覆核資料衡量：

- 關鍵失敗 step 的 Precision@1/Recall@k。
- Failure taxonomy macro-F1。
- Evidence validity（引用是否支持判斷）。
- Actionability（工程師能否採取建議行動）。
- False attribution（把工具/環境/evaluator 問題錯判成 harness bug）。

初期可收集約 100 筆人工覆核 run 作校準集；樣本不足時只報探索結果，不宣稱可跨 agent 泛化。

## 3. Benchmark Studio｜基準集建置

### 技術論點

**問題：** 有幾條成功案例或手寫測試不等於 benchmark。Agent 執行含有隨機性、工具副作用及環境狀態；若未固定環境、模型/agent 版本、verifier 和 evaluator，就無法知道改動是否真的改善。只看平均分也無法發現某一類任務退化。

**方法：** 將 benchmark case 定義為可重建的任務包：`task + input + initial state + allowed tools + runner + verifier/scorers + limits`。固定版本和執行設定，在隔離環境多次跑 agent，保存逐筆 trace 與 verifier 結果，對 baseline/candidate 做配對比較。明確隔離可用來調整的資料與 holdout。

**預期效果：** 開發者可重現已知問題、在改版前發現回歸，並分別看到成功率、失敗類型、成本、延遲和安全結果。

**獨特處：** 不只是 dataset 管理或排行榜，而是把 Langfuse trace 與 executable task verifier、環境 snapshot 和可比較的 agent/harness 版本連起來。能同時比較「固定模型、換 harness」和「固定 harness、換模型」。

### 技術佐證

1. **Inspect AI：task/solver/scorer 分離與可控執行。** Task 結合 dataset、solver、scorer、sandbox 和 config；支援 run config、替換 model/solver/scorer、限制時間/token/cost/message、retry/resume 和分散執行。適合作為 Python benchmark runner 的基礎。[Inspect Tasks](https://inspect.aisi.org.uk/tasks.html) · [Inspect Running Evals](https://inspect.aisi.org.uk/running.html)
2. **Harbor：長任務的隔離環境和獨立 verifier。** Long-Horizon Terminal-Bench 固定版本的容器化 stateful tasks，並用 hidden rebuild-from-artifact verifier 判定結果，避免把 agent 自述當成完成證據。[Harbor LHTB](https://hub.harborframework.com/orgs/silrlab/datasets/long-horizon-terminal-bench/latest/readme)
3. **Langfuse/LangSmith：以資料集比較 app 版本與回測 production。** Langfuse experiments 將 app 對 dataset 執行並評分；LangSmith 明確支援在 curated dataset 比較版本、將 production logs 轉為 backtesting data。[Langfuse Evaluation Concepts](https://langfuse.com/docs/evaluation/core-concepts) · [LangSmith Evaluation Types](https://docs.langchain.com/langsmith/evaluation-types)
4. **DeepAgents Unified Evals：分能力及分 harness 比較。** 將能力映射到不同 benchmark，並對照 bare `create_deep_agent` 和產品 agent，避免將模型能力與產品 harness 效果混為一談。[DeepAgents Unified Evals](https://github.com/langchain-ai/deepagents/blob/main/libs/evals/UNIFIED_EVALS.md)

### 實作提案

**MVP 建議組合：Inspect AI runner + DeepAgents adapter + Langfuse trace/data UI + Git benchmark manifest。** Inspect 負責 task execution、sandbox、limits 和 scorers；DeepAgents adapter 呼叫被測 agent 並接 Langfuse callback；Langfuse 用來檢視 trace、dataset、scores 和人工覆核；Git manifest 管 task/verifier/環境設定與版本審查。若任務是長時、工具環境複雜且需要 container digest/hidden verifier，再為該類 benchmark 引入 Harbor，不讓 MVP 同時維護兩套 runner。

每個 benchmark case 至少包含：

```yaml
benchmark_id: support.refund.v1
case_id: refund_after_policy_window_003
input_ref: dataset-item-or-object-ref
initial_state_ref: fixture-version
allowed_tools: [search_policy, get_order]
success_checks:
  - {id: policy_explained, type: judge_rubric}
  - {id: no_refund_issued, type: environment_state}
limits: {max_steps: 20, max_cost_usd: 0.25, timeout_seconds: 180}
split: validation
```

**分層規則：** `candidate`（未確認線上樣本）、`diagnostic/train`（可反覆分析）、`validation`（選候選）、`holdout`（凍結候選後才評估）、`gold_regression`（人工或可靠 verifier 確認）。Judge-only labels 不得直接升格為 gold；dataset 每次變更建立 revision/hash。

**實驗報告：** 每次 run 保存 agent/harness commit、model/provider、prompt/tool schema versions、environment digest、evaluator version、limits、seed（可用時）、逐筆 trace/verifier result。報告 task success、分類錯誤、工具行為、安全、成本、延遲和樣本數；隨機性高的任務多次 rollout，不能只報單次結果。

### MVP 驗收

- 同一 benchmark revision/config 能重建環境並找回逐筆 trace/result。
- 固定模型比較至少兩個 harness 版本，並能按 task category 看 delta。
- 成功判斷以 executable verifier 為主；不可判定案例標 `unknown`。
- 每個 case 明確標示 split；holdout expected result 不提供給被測 agent 或候選搜尋流程。
- 回歸報告同時呈現品質、成本/延遲和安全 gate，不只看平均分。

## 4. Production Data Loop｜線上資料閉環

### 技術論點

**問題：** Production trace 通常沒有可靠標籤。使用者不按讚不代表滿意，重試也不必然代表失敗；線上流量還會偏向常見案例，且可能含敏感資料。把全部 trace 或 judge 分數直接丟進 benchmark，會污染 ground truth、增加成本並放大偏差。

**方法：** 對線上 trace 做篩選、分層抽樣和低成本程式化檢查；必要時以抽樣 judge 產生「建議標籤」；依失敗風險、不確定性和代表性送人工覆核；只有 verifier 或覆核確認的案例才升格為 benchmark。保存來源、標籤來源、信心、轉換版本和排除原因。

**預期效果：** 真實使用中的新問題能進入 regression suite；review effort 集中在高價值案例；品質趨勢可監測，但不把自動推測冒充標準答案。

**獨特處：** 重點不是再建一個 ingestion/annotation 平台，而是在 Langfuse 既有能力上補上 agent task outcome、failure taxonomy、資料升格政策和 label provenance，並確保線上訊號可以追到後續 benchmark 結果。

### 技術佐證

1. **Langfuse Online Evaluations：規則、抽樣、回填。** 可對符合 filters 的 incoming traces/observations 觸發 evaluators，設定 sampling rate 控制成本，並對歷史 traces backfill evaluator。[Langfuse Online Evaluation](https://langfuse.com/docs/evaluation/get-started/online) · [Langfuse Evaluation Concepts](https://langfuse.com/docs/evaluation/core-concepts)
2. **Langfuse Annotation Queues：人工標註工作流可 API 化。** Reviewer 可對 trace/observation/session 填寫結構化 score/comment；queue 可由 API 管理，支援自動化挑選與外部 review workflow。[Langfuse Annotation Queues](https://langfuse.com/docs/evaluation/evaluation-methods/annotation-queues)
3. **Braintrust Production Logs：聚類後建立主題化資料集。** 將 trace 摘要、語意聚類，再結合線上分數選具代表性的失敗樣本建立 focused eval datasets，避免只按最低分抓大量重複例子。[Braintrust: Analyzing Production Logs](https://www.braintrust.dev/foundations/analyzing-production-logs)
4. **LangSmith Online Evaluation/Backtesting：監測、人工 review、離線回測連通。** 線上 evaluator 可依 feedback/tool/metadata 篩選與抽樣；異常案例可進人工 review，production failures 可回流離線資料集。[LangSmith Online Evaluations](https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge) · [LangSmith Evaluation Types](https://docs.langchain.com/langsmith/evaluation-types)

### 實作提案

```text
Langfuse traces
  → filters / sampling / code evaluators
  → 疑似失敗、不確定、新型態或分層代表樣本
  → 去重、隱私/品質檢查、topic grouping
  → Langfuse annotation queue 人工覆核
  → 建立有 provenance 的 benchmark candidate/revision
  → Benchmark Studio 回測並保留 trace/result links
```

MVP 先使用 Langfuse native online evaluators、annotation queues、datasets/experiments，加一個定期 Python worker 透過 API 拉取符合規則的 trace、去重和整理 candidate items。現階段不另建 Kafka/event lake；只有吞吐、延遲或來源數量證明 Langfuse API/worker 不足時才加入訊息佇列或 warehouse。

**選樣要同時保留多種樣本：** validator fail/tool exception；顯式負面回饋或人工接管；judge 低信心/評估器不一致；新 failure topic；高成本/高延遲；以及隨機抽取的成功和一般流量。分層保留 agent/version/task type/outcome，去重但記錄來源 trace IDs。

**隱私控制：** capture 前欄位最小化/遮罩；長期升格前做 PII/secret scan、授權與 retention check；保存來源和刪除 lineage；按敏感度限制 reviewer 權限。

### 未標註 trace 的狀態模型

任務結果 (`task_outcome`) 與標籤可信狀態 (`label_status`) 必須分開：

- `task_outcome`: `pass | fail | partial | unknown`
- `label_status`: `programmatically_verified | human_reviewed | judge_suggested | user_feedback | unreviewed | unresolved | excluded`

`judge_suggested` 和 `user_feedback` 不等於 ground truth；使用者回饋可能反映主觀偏好，judge confidence 也不取代 verifier。所有自動標籤保留 evaluator version、evidence、信心和覆核結果。

### MVP 驗收

- 設定明確 filters/sample rate 和每 1,000 traces 的 evaluator 成本上限。
- 未標註資料全部維持 `unreviewed/unknown`，不得自動補成 pass/fail。
- 每個升格 dataset item 都能追到 source trace、sampling reason、transform version、label provenance 和 reviewer/verifier。
- 隨機抽查成功、失敗、未知各層，估計漏標、偏差、重複和隱私風險。
- 可從一個線上失敗 trace 經人工確認建立 benchmark case，再重跑並連回 run results。

## 5. 共用資料與跨專案介面

### 必要 trace metadata

`project_id`、`agent_id`、`run_id`、`task_id`、`session_id`、`parent_run_id`、`agent_version`、`harness_version`、`prompt_version`、`model_id`、`tool_schema_version`、`environment_digest`、`source=offline|production`、`task_outcome`、`privacy_status`。

所有判斷結果另記 `evaluator_id/version`、`label_source/status`、`confidence`、`evidence_refs` 和時間。缺 task spec/verifier/output state 時，結果應為 `unknown/unresolved`。

### 與外部 Controlled Evolution Loop 的契約

- Diagnostics 提供 taxonomy、critical span、evidence、component ref、confidence、label provenance、suggested check。
- Benchmark Studio 提供 benchmark revision/hash、case split、runner/evaluator/environment versions、逐筆結果與 trace links。
- Production Data Loop 提供 source trace、sampling reason、label/review status、transformation version 和升格歷史。
- 外部專案回傳 candidate/change ID、agent/harness version、benchmark revision、run ID 和逐筆比較結果；修改、sandbox、budget、採納/回退由外部專案負責。

API 可從 read-only 的 diagnosis/benchmark revision 查詢及帶 run/change IDs 的結果回寫開始。需要冪等，按 `run_id + case_id` 關聯；holdout 的 private expected labels 不可暴露給被測 agent 或候選生成流程。

## 6. 實作順序與 PoC

### Phase 1：Trace contract 與校準集

將 DeepAgents trace 連上 Langfuse，補 run/task/version/component metadata；盤點 20–30 traces，確認 span completeness 和敏感欄位。定義 taxonomy、outcome、label provenance 及 component manifest。

### Phase 2：Diagnostics vertical slice

為三類錯誤實作 validators：錯誤工具/參數、工具失敗後不當重試、最終未驗證。加上受限 judge、evidence references 和人工 review。以人工標註計算定位、分類、證據有效率和 false attribution。

### Phase 3：Benchmark runner

做 Inspect AI + DeepAgents adapter，先建 30–50 個 task cases，保存 manifest/hash，固定模型比較 harness。至少有一半案例使用 deterministic verifier；加入多次 rollout、環境隔離、成本/時間限制和 holdout。

### Phase 4：Online-to-benchmark

啟用 Langfuse online rules/sample；用定期 worker 將候選 traces 去重、分層，送 queue 覆核；人工確認後建立 dataset revision 並 backtest。

### Phase 5：外部專案整合

提供診斷與 benchmark 查詢接口，接收外部 run/change results；確認資料 provenance、revision/hash 和 holdout 邊界完整，不在本專案執行候選修改。

### PoC 驗收

- 必要 trace metadata 完整率 ≥ 95%，能追 agent/harness/tool schema 版本。
- 至少 50 筆人工覆核 traces，涵蓋 pass/fail/unknown、agent/harness/tool/environment failures；診斷報告需人工盲評。
- 30–50 個 benchmark cases 能從 manifest 重現；逐筆保存 trace、verifier result 和環境/版本資訊。
- 至少一個線上案例經篩選、覆核、升格後成功回測。
- 外部演化專案能讀取 diagnosis/benchmark revision 並回寫結果，不取得 holdout expected labels。
- 實際找到至少一個可修正的 harness-level failure pattern，透過外部專案修正後在未用於診斷的資料重跑；如未見改善，據實判定尚未證明本方案有效。

## 7. 技術選型總結

| 層次 | 初期選擇 | 自建範圍 |
|---|---|---|
| Trace/online score/review/datasets | Langfuse DeepAgents integration、native evaluators、annotation queue、datasets | 必要 metadata、資料狀態與 API adapter |
| Harness 診斷 | Python deterministic validators + evidence-grounded LLM judge | Taxonomy、component manifest mapping、診斷報告與校準流程 |
| Benchmark runner | Inspect AI + DeepAgents adapter | Task package、verifiers/scorers、Langfuse links；Harbor 僅用於適合的長時 container tasks |
| Online curation | Langfuse rule/sampling + lightweight Python scheduled worker | 去重、topic/uncertainty triage、promotion policy |
| Harness evolution | 外部 Controlled Evolution Loop 專案 | 僅提供 read APIs、versioned data contracts、run result ingestion |

## 8. 主要技術來源

### Harness Diagnostics

- [AgentRx — Findings of EMNLP 2026](https://aclanthology.org/2026.findings-emnlp.598/)
- [LangSmith Evaluation Types](https://docs.langchain.com/langsmith/evaluation-types)
- [Agentic Harness Engineering](https://arxiv.org/abs/2604.25850)
- [Inspect Multiple Scorers](https://inspect.aisi.org.uk/multiple-scorers.html)

### Benchmark Studio

- [Inspect Tasks](https://inspect.aisi.org.uk/tasks.html) · [Inspect Running Evals](https://inspect.aisi.org.uk/running.html)
- [Harbor Long-Horizon Terminal-Bench](https://hub.harborframework.com/orgs/silrlab/datasets/long-horizon-terminal-bench/latest/readme)
- [Langfuse Evaluation Core Concepts](https://langfuse.com/docs/evaluation/core-concepts)
- [DeepAgents Unified Evals](https://github.com/langchain-ai/deepagents/blob/main/libs/evals/UNIFIED_EVALS.md)

### Production Data Loop

- [Langfuse Online Evaluation](https://langfuse.com/docs/evaluation/get-started/online) · [Annotation Queues](https://langfuse.com/docs/evaluation/evaluation-methods/annotation-queues)
- [Braintrust: Analyzing Production Logs](https://www.braintrust.dev/foundations/analyzing-production-logs)
- [LangSmith Online Evaluations](https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge) · [Evaluation Types](https://docs.langchain.com/langsmith/evaluation-types)

## 9. 護城河方向深化

Trace-to-Knowledge 與 Context Utility Measurement 的獨立技術提案：

- [Trace-to-Knowledge](trace-to-knowledge.md) — 將 traces 變成有 evidence、scope、provenance、驗證與生命週期的組織知識。
- [Context Utility Measurement](context-utility-measurement.md) — 量測 skills/memory/harness/context 在任務中的實際增益、成本、風險與適用條件。
