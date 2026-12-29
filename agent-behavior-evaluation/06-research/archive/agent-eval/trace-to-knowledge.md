# Trace-to-Knowledge：從 Agent 執行經驗到可驗證的組織知識

**提案定位：** 把 agent trace 轉成有證據、可治理、能被其他 agent 重用，並能以後續任務結果驗證價值的知識資產。  
**目標使用者：** 維護 DeepAgents、Langfuse 及多個內部 agent 的開發團隊。  
**重要邊界：** Trace-to-Knowledge 負責從執行經驗整理和管理知識，不負責自動修改 agent harness 或部署變更；外部 Controlled Evolution Loop 可消費這些知識及其驗證結果。

## 1. 核心提案

一般 observability 系統回答「發生了什麼」；向量資料庫回答「哪些文字看起來相關」。Trace-to-Knowledge 要回答的是：

> **在什麼任務與條件下，哪種做法有效或失敗？證據在哪裡？後續 agent 何時應該使用這項經驗？它是否真的改善結果？**

我們不把所有 trace 摘要後存進 memory。系統從 trace 中抽出候選 lesson，保留來源和適用範圍，經 verifier 或人工覆核後，才升格成能被 agent 使用的知識物件。每次知識被取用後，再記錄其任務結果、成本和副作用，形成可量測的知識生命週期。

### 為什麼這可能形成護城河

- 原始 traces 是高容量、低整理度的執行紀錄，對下一個 agent 不一定可直接使用。
- 真正難複製的資產是企業自己的「任務條件—錯誤模式—有效解法—適用範圍—驗證結果」連結。
- 有效知識可跨多個 agent、模型和 harness 重用；其累積效果隨使用量增加，而不是只改善一個 prompt。
- 每個知識物件都有 evidence 和 outcome，便能知道哪些知識有效、過時或有害，形成競爭者不容易取得的企業經驗資料。

**護城河假說：** 若知識能提高跨 agent 任務成功率、降低重複失敗，且使用範圍能從實際結果中持續校正，則經驗圖譜的價值會隨 agent 數量與執行量成長。這是假說，需要用跨 agent 遷移和重複失敗率驗證，不能只以知識庫規模證明。

## 2. 目前技術與證據

### 2.1 經驗可以轉成不同層級的記憶與技能

- **Anthropic 的 agent memory 實務：** 將經驗保存為跨 session 可讀的 context，並透過整理流程把部分經驗轉成長期記憶。重點是只有一部分經驗值得長期保留。[The Components of Agent Memory](https://www.anthropic.com/research/components-of-agent-memory)
- **MemSkill：** 將 memory extraction、consolidation、pruning 等程序視為可選擇和改進的 memory skills，而非固定的一套抽取規則。[MemSkill](https://arxiv.org/abs/2602.02474)
- **MSCE / From Memory to Skills：** 將 experience 分成有根據的 step traces、可重用的 procedural policies 和環境知識，支持 trace 不應只以原始對話形式被檢索。[From Memory to Skills](https://aclanthology.org/2026.findings-emnlp.1637/)

**對提案的啟示：** 保留 trace 作 evidence；對未來執行有用的程序整理成 skill；穩定的環境或規則知識另外儲存，避免將不同用途塞進同一種記憶格式。

### 2.2 技能有價值，但生成、選擇及套用都需要驗證

SkillsBench 在 86 個任務、11 個領域測試 skills，報告 curated skills 平均提高通過率 16.2 個百分點，但 84 個可比任務中有 16 個加入 skills 後下降；模型自行生成的 skills 平均沒有改善。結果說明效果依任務和 skill 品質而變，不能把「抽到 lesson」直接等於「得到有效知識」。[SkillsBench](https://arxiv.org/abs/2602.12670)

另一項真實 skill 使用研究指出，當 agent 必須從大型、雜訊較多的 skill library 自行搜尋時，技能效益會下降；query-specific refinement 可在相關且品質尚可的 skill 上恢復部分效益。[How Well Do Agentic Skills Work in the Wild](https://arxiv.org/abs/2604.04323)

**對提案的啟示：** 每項知識必須附適用條件，並經 benchmark 驗證檢查是否改善或傷害特定任務；知識檢索也須量測，不可只看語意相似度。

### 2.3 記憶沒有通用最佳形式，必須依工作負載選擇

EvoMemBench 比較不同記憶方法後發現，長 context baseline 在不少設定仍有競爭力；knowledge-oriented 和 execution-oriented 任務適合的記憶形式不同，也沒有一種記憶方法在所有情境都最好。[EvoMemBench](https://arxiv.org/abs/2605.18421)

**對提案的啟示：** Trace-to-Knowledge 不應預設全部知識都要變成向量文件或 skill。要根據知識用途選擇 episode、規則、程序、環境模型或可執行 verifier。

## 3. 技術設計：Evidence-backed Knowledge Lifecycle

```text
Langfuse trace + task outcome + user/expert feedback
   → 事件正規化與隱私處理
   → 失敗/成功模式與重複案例聚類
   → 產生候選知識物件（保留原始證據）
   → verifier / 對照任務 / 專家覆核
   → 版本化、發布、設有效範圍和權限
   → 依 Context Utility Profile 提供給 agent
   → 記錄知識實際被載入、採用、忽略及其後續結果
   → 確認、更新、限制、撤銷或淘汰知識
```

### 3.1 知識物件分類

| 類型 | 內容 | 典型用途 |
|---|---|---|
| **Episode** | 一次任務的情境、關鍵步驟、結果和 evidence refs | 相似任務檢索、diagnosis、debug |
| **Lesson** | 從多個 episode 推導出的「條件 → 有效做法/失敗風險」 | 對特定類型任務提供提醒或決策依據 |
| **Procedure / Skill** | 可執行或可遵循的步驟、工具使用方法、成功條件 | 讓 agent 在之後任務重用程序能力 |
| **Environment / Domain Fact** | 工具、資料 schema、流程政策、狀態轉換等事實 | 解釋目前環境及限制 |
| **Verifier / Test** | 能檢查一個 lesson 或 procedure 是否成立的可執行檢查 | 防止 knowledge 只靠文字判斷而未驗證 |
| **Anti-pattern** | 特定條件下應避免的行為、觸發條件和反例 | 預防重複失敗、安全限制 |

這些不是互斥格式；一個 lesson 可引用 episodes、連結一個 skill，並被一個 verifier 覆蓋。

### 3.2 Knowledge object schema

```yaml
knowledge_id: tool_retry_after_timeout.v1
kind: lesson # episode | lesson | procedure | fact | verifier | anti_pattern
statement: "A timeout does not prove the external write failed; check state before retrying."
when_to_use:
  task_types: [external_write]
  conditions: [tool_timeout, idempotency_unknown]
when_not_to_use:
  conditions: [tool_is_idempotent, verified_no_write]
recommended_action: "Read current state before retry; use idempotency key when supported."
evidence:
  source_trace_ids: [trace-a, trace-b]
  supporting_span_ids: [span-17, span-51]
  counterexample_refs: [trace-c]
validation:
  status: reviewed
  benchmark_revision: retry-safety-v3
  observed_effect: {task_success_delta: 0.08, duplicate_write_delta: -0.21}
provenance:
  source: trace_cluster
  extractor_version: lesson-extractor-0.4
  reviewer: team/tooling
scope:
  agents: [support-agent]
  harness_versions: [2.x]
  tool_schema_versions: [payments-v4]
confidence: 0.86
lifecycle:
  status: active
  created_at: "..."
  review_after: "..."
  supersedes: null
```

### 3.3 從 trace 形成知識的程序

1. **選取可學習的 run：** 任務結果可判定、具有完整關鍵 spans；無 label 的 trace 可做候選發現，但不可直接當成正/負 ground truth。
2. **先分類證據，再寫 lesson：** 以 validator、環境 state、user feedback 和人工標註為 evidence。LLM 用於聚類/草擬 lesson，不可自行創造缺失的原因或通則。
3. **要求多樣本支持：** 通用 lesson 通常要有多個獨立 episode 支持，並搜尋反例；單一案例的觀察保留為 episode 或低信心候選。
4. **編譯成可使用形式：** 將確認的 lesson 編成檢索條目、skill、工具規則或 verifier；每種知識保留到來源 episode 的連結。
5. **獨立驗證：** 用未參與 lesson 抽取的案例測試增益與退化；若涉及高風險副作用，使用 deterministic safety checks 和人工核准。
6. **生命週期管理：** 新證據可提升/降低信心、限制適用範圍、標記衝突、supersede 舊知識或到期；不直接靜默覆寫。
7. **使用後追蹤：** 每次注入記錄 knowledge IDs、曝光位置、採用跡象和 task outcome，提供給 Context Utility Measurement 計算效用。

### 3.4 Provenance、安全與治理

- 將「對話中看見的文字」視為未驗證輸入，不直接提升成政策或長期事實。
- 知識記錄來源身份、信任級別、租戶/專案權限、審核狀態、保留期限和刪除 lineage。
- 外部使用者輸入、被 prompt injection 污染的 trace 和工具輸出可提出候選，但不可直接發布高權限 skill 或政策。
- 以簽章/版本 hash 固定已發布 skill；載入時檢查適用 agent、tool schema 和有效狀態。
- 支援反例、互斥條件和有效期，處理政策更新及 knowledge conflicts。

## 4. 護城河發展提案：企業 Agent Experience Fabric

### 第一階段：Knowledge Ledger

為單一 agent 應用建立 evidence-backed lesson ledger：從 Langfuse traces 找重複錯誤，產生候選 lesson，專家覆核後連到 benchmark/regression case。先解決「同一個錯誤反覆發生，團隊每次重新 debug」的痛點。

### 第二階段：Verified Skill Registry

把多個已驗證 lessons 組成版本化 skills。每個 skill 有適用任務、依賴工具/權限、測試、成功/退化統計、維護者與過期狀態。讓開發者跨 DeepAgents 專案分享能力，而不分享未經審核的原始對話。

### 第三階段：Cross-Agent Experience Graph

建立任務、錯誤、工具、harness 元件、知識、skill、benchmark、結果的關聯圖。使用圖譜回答：「這個新 agent 遇到的問題，組織其他 agent 是否曾遇到？哪項 lesson 在相似條件下有效？證據和副作用為何？」

### 大膽方向：Experience Dividend

將知識庫變成可量化的 agent 經驗資產表：每個 lesson/skill 都呈現被哪些 agent 使用、覆蓋哪些任務、成功率增益、節省的模型成本、避免的人工介入和已知退化。企業可依 evidence 決定投資哪種能力，而非只看知識文件或技能數量。

**可能形成的壁壘：** 企業特定的 traces、人工判斷、任務結果、skill 效果和跨 agent 遷移資料有使用情境與權限限制，無法由公開模型或通用 skill library 重建。這比封閉的知識檔案格式更有持續價值；格式可開放，效果資料與組織經驗仍可由企業控制。

## 5. MVP 與實際驗證

### MVP 範圍

- 選一個使用 Langfuse 的 DeepAgents 應用和 2–3 個重複失敗類別。
- 收集已標註成功/失敗及 unknown 的代表性 traces，建立 episode 對照集。
- 做候選 lesson extraction、證據引用、反例檢索和人工核准。
- 將 5–10 個已確認 lessons 編成限定 scope 的 skill/context card。
- 對比「不注入」、「載入候選知識」、「載入確認知識」的 paired benchmark 結果。
- 將每筆知識使用及其 task outcome 回寫，讓 Context Utility Measurement 能評估實際效用。

### 北極星指標與品質指標

- **Repeat-failure reduction：** 已整理 lesson 涵蓋的錯誤類別，在後續 runs 中的重複失敗率是否下降。
- **Knowledge transfer rate：** 已驗證知識被第二個 agent/harness 重用後是否仍帶來改善。
- **Lesson evidence quality：** 每項發布知識有可檢視 evidence、反例、來源 trace 和適用範圍的比例。
- **Useful knowledge rate：** 被檢索/載入後，在 Context Utility Measurement 中被驗證有正效用的知識比例。
- **Staleness / harm rate：** 過期、矛盾或造成負效用的知識比例與撤除時間。
- **Time-to-resolution：** 從新問題出現到有證據支持的可重用 lesson 的時間。

### 成敗判定

至少確認一個 lesson 能在未參與抽取的測試任務上降低相同失敗，並能安全遷移至另一個相近 agent；同時追蹤新增 token、錯誤套用和過期風險。若 knowledge item 只讓 prompt 變長、沒有可測量的下游效果，就不算成功沉澱。

## 6. 主要風險與修正

| 風險 | 設計回應 |
|---|---|
| LLM 從單次 trace 過度歸納 | 單例留在 episode 層；lesson 需要多案例/反例與審核 |
| 錯誤或惡意資料污染長期知識 | Provenance、權限、trusted source、review gate、撤回和 audit |
| 舊知識與新政策衝突 | 版本、scope、有效期限、supersedes/contradiction links |
| 知識越多反而傷害任務 | 每個知識物件評估 task-conditioned utility；可不載入、降權、淘汰 |
| 跨 agent 分享造成權限洩漏 | Tenant/project scopes、secret/PII scanning、不可跨權限檢索 |
| 把知識庫規模誤認成護城河 | 用有效知識覆蓋、重複失敗下降、遷移效果與 ROI 作證 |

## 7. 技術參考

- [Anthropic — The Components of Agent Memory](https://www.anthropic.com/research/components-of-agent-memory)
- [MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents](https://arxiv.org/abs/2602.02474)
- [From Memory to Skills: Evidence-Grounded Governance for Long-Horizon LLM Agents](https://aclanthology.org/2026.findings-emnlp.1637/)
- [SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks](https://arxiv.org/abs/2602.12670)
- [How Well Do Agentic Skills Work in the Wild](https://arxiv.org/abs/2604.04323)
- [EvoMemBench: Benchmarking Agent Memory from a Self-Evolving Perspective](https://arxiv.org/abs/2605.18421)
- [Dynamic Agent Skills: A Lifecycle Survey and Taxonomy](https://arxiv.org/abs/2607.10113)
- [OpenAI — Build an Agent Improvement Loop with Traces, Evals, and Codex](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop)

---

**核心主張：** 我們不累積更多 agent 對話，而是把可驗證的執行經驗轉成有範圍、有生命週期、有使用效果證據的組織能力。
