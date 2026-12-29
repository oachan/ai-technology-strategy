# Context Utility Measurement：量測每項 Context 是否真的有用

**提案定位：** 評估 agent 在特定任務、模型、harness 和 context 組合下，哪些 skills、memories、工具說明、政策或資料真正改善結果，以及改善是否值得其 token、延遲、成本和風險。  
**目標使用者：** 使用 DeepAgents、Langfuse，並為多個 agents 配置 skills/memory/harness 的團隊。  
**專案邊界：** 本能力量測和輸出 context utility profiles。Context 選擇/組合器可由本產品或外部 context composer 使用；harness 修改及自動採納由外部 Controlled Evolution Loop 專案負責。

## 1. 核心提案

目前多數系統能看到「取回了什麼」，但不能可靠回答「它有沒有幫助」。語意相關、被放進 prompt、被 agent 引用，都不表示 context 對最終任務有正效用。

> **Context Utility Measurement 要把 context item/bundle 的價值定義成：在特定任務條件下，相較於合理的反事實組合，它對任務結果帶來多少增益，以及付出多少成本或風險。**

這會讓 context engineering 從手工挑資料，變成一種有實驗、有貢獻歸因、有成本效益的工程能力。它是 Trace-to-Knowledge 的使用後回饋：Trace-to-Knowledge 提供候選知識；Utility Measurement 驗證它何時有用；量測結果再用於知識排序、context composition 和知識淘汰。

## 2. 需要分開的四種問題

| 層次 | 問題 | 例子/指標 | 是否足以證明有效 |
|---|---|---|---|
| **Availability** | 應有的 context 是否存在/可讀？ | skill package 完整率、權限可讀 | 否 |
| **Retrieval quality** | 是否找回相關、正確、未過期的項目？ | recall@k、precision@k、staleness、coverage | 否 |
| **Use / attribution** | context 是否被實際用到或影響決策？ | 使用引用、工具/行為是否遵循指引、span-level attribution | 不足；自述引用不是可靠因果證據 |
| **Outcome utility** | 在此任務中加入它是否改善結果，值得其代價？ | paired outcome delta、cost/latency/risk、negative effect | 是主要產品目標 |

常見的 RAG context precision/recall 能評量 retrieval 結果和答案需求的匹配，但不直接衡量 context 是否使 agent 的實際任務結果改善。[RAGAS Context Metrics](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/)

## 3. 近期技術證據與設計含義

### 3.1 Skill 效果依任務而異，存在負效用

SkillsBench 在測試中報告 curated skills 平均提高通過率，但不同領域增益差異很大，也有一部分任務在加入 skills 後退步；skill 效益不能由「有載入」推定。[SkillsBench](https://arxiv.org/abs/2602.12670)

更接近真實使用方式的 skill study 指出，當 agent 必須從大型 library 搜尋並適配較通用 skills 時，增益會變弱；skill retrieval/refinement 也需要單獨評估。[How Well Do Agentic Skills Work in the Wild](https://arxiv.org/abs/2604.04323)

**設計含義：** 每項 skill 的效用要依 task cohort、agent/harness、model 和其他 context 條件估計；全域平均值會掩蓋「只對少數任務有用」或「在特定任務有害」。

### 3.2 記憶價值是 task-conditioned，不宜給每筆記憶單一固定重要度

近期 task-conditioned memory utility 研究以同一 reader、相同 filler context，配對比較「有／沒有某筆 memory」的回答，並把生成、儲存、檢索和曝光成本一起記錄。該研究明確限定於單次 factual recall：同一 memory 對 answer-bearing task 比 matched controls 有較大效用；在所測 software/scientific coding 任務上則沒有量到相同效果。作者也發現單筆 memory-task 標籤會隨 reader/位置改變。[What Is This Memory Useful For?](https://arxiv.org/abs/2611.03930)

EvoMemBench 也指出不同任務適合不同記憶形式，長 context baseline 在部分場景仍具競爭力，沒有一種記憶系統能一體適用。[EvoMemBench](https://arxiv.org/abs/2605.18421)

**設計含義：** Utility 是條件式估計值，不是永久標籤；要記錄模型、context position、task、環境和 benchmark 版本，並定期重測。

### 3.3 Context attribution 可用干預測量，但計算成本是核心限制

ACL 2026 的 Context Attribution 研究討論以遮罩/擾動 context item 觀察輸出改變，並將片段歸因視為 combinatorial multi-armed bandit 問題，以減少 exhaustive perturbation 所需的模型呼叫。[Context Attribution with Multi-Armed Bandit Optimization](https://aclanthology.org/2026.findings-acl.565.pdf)

**設計含義：** 因果效用要透過反事實或干預實驗估計；不能只看「成功 run 裡載入過哪些 context」。對大 context bundle，需用分層抽樣、pairwise/factorial experiment 或 bandit 選擇值得測的組合，控制評估成本。

## 4. 定義：Context Utility Profile

每個 context item/bundle 不應只存一個 utility scalar，而應依條件儲存估計分布：

```text
context item/bundle
 × task cohort
 × agent / harness version
 × model family/version
 × tool/environment state
 → outcome lift, cost, latency, risk, confidence, sample size
```

對 context item `c` 和任務特徵 `x`，可用配對差異定義 outcome effect：

```text
ΔQ(c | x, B) = E[Q | x, base_context B + c]
              − E[Q | x, base_context B]
```

其中 `B` 是其餘固定的基礎 context，`Q` 是 task-specific quality/reward。再分開報告：

- 成功率/品質增益 `ΔQ`
- token 與生成成本 `ΔC_tokens`, `ΔC_money`
- latency 增量 `ΔT`
- 風險變化 `ΔR`（例如錯誤工具呼叫、安全違規、過期政策）
- 效果不確定性、樣本數和測量可靠度

若產品需要單一排序值，可使用可調權重的 net utility 作排序輔助：

```text
NetUtility = ΔQ − λc·ΔC_money − λt·ΔT − λr·ΔR
```

但安全、權限與必要政策應設硬性條件，不能用較高成功率抵銷違規風險；也要保留各維度原始值，避免權重改動後無法重算。

**關鍵限制：** 單一 item 的效用取決於其他 context。兩個 skills 可能互補或衝突，故測量 API 必須支援 item 與 bundle；不應將一次 paired delta 當成跨任務、跨模型的普遍因果事實。

## 5. 測量方法：從便宜訊號到可信效用

### Level A：免費/低成本的診斷訊號

- 有無被 retrieve、送進模型、在哪個位置、佔多少 token。
- context 的任務相關性、正確性、版本有效性和權限狀態。
- agent 是否引用/遵循該項指引；使用/引用只是診斷訊號，不是因果結論。

### Level B：離線 paired evaluation

對固定 task、state、model、prompt、其餘 context 和 verifier，建立配對：

1. baseline context `B`
2. `B + c`（加入單一 item）
3. 必要時 `B + c'`（替換或競爭候選）
4. bundle ablation（移除 item 或小組合）

保持其他條件一致，以 deterministic verifier、task-specific rubric 或人工雙盲評分結果計算增益。stochastic tasks 要重複 rollout，報 confidence interval，不只比單次分數。

### Level C：Bundle 與互動效應

- 用 pairwise/factorial design 找出互補、重複或衝突的 context items。
- 當候選數量很大時，先用 bandit/代理模型選高資訊量候選試驗，再以獨立 benchmark 確認。
- 每個 bundle 結果保存 item versions；不得將 bundle 的效果錯歸因於其中每個 item。

### Level D：受控線上驗證

對低風險流量做分層 A/B 或 shadow replay；高風險 policy、financial write 或安全 context 不做無監督探索。生產線上的實驗需記錄 assignment、fallback、user cohort 和 outcome；人工 feedback 與 operational state 可作輔助結果來源。

## 6. 實作架構

```text
Context sources
  ├─ system / harness instructions
  ├─ skills and procedures
  ├─ memory / lessons from Trace-to-Knowledge
  ├─ tool descriptions and MCP metadata
  └─ retrieved documents / runtime facts
          ↓
Context assembler emits item IDs + versions + token positions
          ↓
DeepAgents run + Langfuse trace + task verifier / user feedback
          ↓
Utility evaluator
  ├─ retrieval/use diagnostics
  ├─ paired replay / ablation experiment
  └─ cost, latency, safety and uncertainty ledger
          ↓
Context Utility Profile per item/bundle and task cohort
          ↓
Context composer / external evolution project consumes profiles
```

### 6.1 必要的執行記錄

每個 run 記錄：`context_item_ids/versions`、每項 tokens、排序與位置、是否必載/可選、來源、檢索原因、task cohort、agent/harness/model version、tool/environment state、outcome verifier、cost、latency、risk findings。只記 prompt hash 而不保留 item-level composition，無法做可靠歸因。

### 6.2 Utility record schema

```json
{
  "context_item_id": "skill.payment.retry.v2",
  "context_item_version": "2.1.0",
  "task_cohort": "external_write.timeout",
  "agent_id": "support-agent",
  "model_version": "model-snapshot-...",
  "experiment": {
    "design": "paired_ablation",
    "baseline_run_ids": ["..."],
    "treatment_run_ids": ["..."],
    "benchmark_revision": "payments-safety-v4"
  },
  "effect": {
    "task_success_delta": 0.08,
    "safety_violation_delta": -0.12,
    "token_delta": 165,
    "latency_delta_ms": 210
  },
  "confidence_interval": [0.01, 0.15],
  "sample_size": 120,
  "status": "measured",
  "evidence_refs": ["trace-id", "verifier-id"]
}
```

### 6.3 整合既有系統

- **Langfuse：** 保存 DeepAgents spans、scores、datasets/experiments、context item IDs/versions；不要只把 context 當大段 input 字串。
- **Benchmark runner：** 使用前案提案的 Inspect AI + DeepAgents adapter 跑 paired benchmark；獨立 verifier 檢查任務成敗。
- **Context registry：** MVP 可用 Postgres metadata/版本表 + object store/Git skill packages；先以 relational references 管 item/bundle/experiment，不需一開始就架大型 graph DB。
- **Analysis worker：** Python job 統計 item/bundle 的條件式效用、cost/confidence，產生 profiles 和報告。
- **External composer/evolution project：** 讀取 utility profiles 來選 context 或提出組合變更；回寫候選組合和 run IDs，保持責任邊界。

## 7. 護城河發展提案：Outcome-backed Context Compiler

### 大膽方向

從「能搜尋記憶/技能」升級成 **Outcome-backed Context Compiler**：對每項候選 context，系統知道它在什麼任務、agent、模型、工具版本及 bundle 下曾帶來什麼效果，composer 依任務條件和預算挑選經驗證的最小充分 context。

核心差異不是又一個 RAG reranker，而是有一張持續更新的「context exposure → usage evidence → task outcome → marginal utility」資料表。對新的 context 組合先探索小樣本，通過 holdout 後再推薦；無效、過期或帶來退化的 context 降權/隔離。

### 複利來源

1. 每次新 run 帶來 item exposure 和 outcome evidence。
2. paired benchmark 將相關性訊號轉成更可靠的 utility estimates。
3. 效用模型提高 context routing 和 token allocation 的準確度。
4. 更好的 context selection 提高成功率、降低成本/延遲。
5. 新 outcomes 反過來校準 Trace-to-Knowledge 的 lesson/skill 品質。

這形成「內容知識」和「何時使用知識」兩種資產。其他平台可複製 skill package，但難以複製企業內對哪些 task/agent/version/context 組合有效的長期效果資料。

## 8. MVP 與驗證方式

### MVP 範圍

- 選 1 個 agent、1 個 task family、10–30 個 context items（skills/lessons/tool guidance）。
- 加上 item-level trace metadata、token/位置和版本記錄。
- 對可驗證任務建立 paired baseline vs item/bundle benchmark；先測單項，再測少量高價值組合。
- 對低風險 production cohort 做受控抽樣；不對安全/高副作用 context 做在線探索。
- 產生按 task cohort 的 utility profiles，由人工/外部 composer 使用，不先完全自動移除 context。

### 指標

- **Marginal task lift：** 加入 item/bundle 對成功率、品質或完成狀態的 paired delta。
- **Negative utility rate：** 導致品質下降、安全風險、錯誤工具行為的比例。
- **Utility per token/cost：** 每 1k tokens 或每美元帶來的增益；保留不同任務 cohort。
- **Retrieval-to-use gap：** 找到、載入、實際被採用及產生增益的比例。
- **Estimate reliability：** 重跑一致性、信賴區間、跨 reader/model 的穩定度。
- **Composition benefit：** context compiler 在固定 token budget 下與 baseline/reranker-only 的品質、成本和風險比較。
- **Transferability：** utility profile 換 model/harness/agent 後保留多少效果。

### 成敗判定

至少找到一種常見 context item，在指定 task cohort 上有可重現的正效用；也要找到一個負效用或冗餘 item，證明量測能避免盲目塞入 context。進一步驗證 utility profile 能在未參與測量的案例上協助選擇，並改善固定 token/cost 預算下的 task outcome。若只提高 retrieval precision、但沒有提升任務品質或降低成本，就不能宣稱 Context Utility Measurement 已產生業務價值。

## 9. 風險與研究限制

- **模型隨機性：** 使用配對執行、多次 rollout、同 session/control conditions；記錄模型版本和位置效應。
- **反事實不完美：** ablation 會改變上下文長度和位置；用 matched filler 控制 token/position，並報告設計限制。
- **context interactions：** 單項 attribution 不能代表 bundle；保留 bundle-level estimates，避免錯誤歸因。
- **線上 A/B 風險：** 只在低風險流量探索；安全政策做 hard constraints，採 shadow/離線 replay 優先。
- **過度最佳化：** 為 utility estimation 留獨立 holdout；不可用同一批 task 同時挑 context 和宣稱最終成效。
- **研究外推：** 近期 memory utility 結果主要來自特定 factual recall 設定；不能直接推論到所有長程、多工具 agent。必須用自身 task environments 驗證。

## 10. 技術參考

- [SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks](https://arxiv.org/abs/2602.12670)
- [How Well Do Agentic Skills Work in the Wild](https://arxiv.org/abs/2604.04323)
- [What Is This Memory Useful For? Measuring Task-Conditioned Utility](https://arxiv.org/abs/2611.03930)
- [EvoMemBench: Benchmarking Agent Memory from a Self-Evolving Perspective](https://arxiv.org/abs/2605.18421)
- [Context Attribution with Multi-Armed Bandit Optimization](https://aclanthology.org/2026.findings-acl.565.pdf)
- [RAGAS Metrics](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/)
- [Langfuse DeepAgents Integration](https://langfuse.com/integrations/frameworks/langchain-deepagents)
- [Inspect AI Tasks](https://inspect.aisi.org.uk/tasks.html)
- [Trace-to-Knowledge proposal](trace-to-knowledge.md)

---

**核心主張：** 不問「這個 context 看起來相關嗎？」，而問「在什麼條件下，加入它比合理的替代方案更能完成任務？值不值得它的成本與風險？」
