# 三個提交管道與 KLIP 0.1 的契約核對

2026-12-28 執行，對應[研究計畫](../04-plan/README.md)第 1 步。這次只核對契約，沒有執行 E001，也不證明 Lesson 有用。

**結論**　KLIP 0.1 能承載三個管道的主要內容，但目前沒有一個管道能直接接入。KP 樣本可原樣收件，但它是為單一範例手寫的轉換，KP 自己的經驗還沒有提交程式。Auto-Tuning 樣本要由人補上適用條件、限制、政策與來源後才能收件。Evaluation 的結果應走評估而非 Lesson，參考程式還沒有這個入口。E001 開跑前要先處理下方四個阻擋項目。2026-12-29 已在實驗副本補上並[通過 E001](../05-experiments/001-lifecycle.md#結果2026-12-29)，KP 本身尚未修改。

## 樣本

| 管道 | 樣本 | 真實或模擬 | 限制 |
| --- | --- | --- | --- |
| KP | [Harness² 轉換實驗的 `ledger-1`](https://github.com/sylcjl/kp/blob/f0c42d9a0ca32df492515e045956fa2c2c0fb224/docs/90-research/experiments/harness2-conversion/results/converted/ledger-1/submission.json) | 程式真的執行，任務與修改規則是固定範例 | 原始經驗來自 Harness²，KP 只是轉換與轉送。沒有找到 KP 自己的專家經驗樣本 |
| Auto-Tuning | SDK [`7dfa735`](https://github.com/oachan/agent-auto-tuning-sdk/tree/7dfa735b012e635997aeb18ce83c5731ef6e288a) 內建帳務範例，以 Harness² 執行後用 `lesson export` 匯出的第一筆 | 同上 | editor 是寫死的規則。WikiSkill 的匯出未測 |
| Agent Evaluation | SDK [PR 2](https://github.com/oachan/agent-behavior-evaluation-sdk/pull/2)（`30e2aea`，2026-12-29 已合併）執行 E002 的逐條判定 | **模擬資料**，八個人工案例 | 任務是連結轉換，不是帳務。格式仍在首輪，之後可能調整 |

三份樣本都不能當作真實成效證據。

## 欄位對照

「有」代表樣本直接提供。「可推得」代表轉接程式能從原生產物算出。「缺」代表必須由人或伺服器補上。

| 契約要求 | KLIP 欄位 | KP `ledger-1` | Auto-Tuning 匯出 | Evaluation 判定 |
| --- | --- | --- | --- | --- |
| **內容** | | | | |
| 命題與建議 | `statement`、`recommendation` | 有 | 有，來自 `cue` 與 `lesson` | 缺。只有判定與理由，屬於 Finding |
| 適用條件 | `applicability` | 有，人工編寫 | **缺**。`cue` 是自然語言，不能直接當條件 | 缺 |
| 已知例外 | `limitations` | 有，人工編寫 | **缺** | 缺 |
| 用途 | `consumption` | 有，`optimizer_input` | **缺**。依策略應固定為 `optimizer_input` | 缺 |
| 修改對象 | `targets`、`artifact_refs` | 有，附 Harness 版本 | 可推得。匯出只有候選 ID，版本雜湊在執行紀錄 | 不適用 |
| **來源** | | | | |
| 來源系統與方法版本 | `origin.producer_id`、`origin.method` | 有 | 有引擎與版本，缺 `producer_id` | 可推得。有規則版本，缺評估器版本 |
| 原生物件 ID | `lesson_id`、`revision_id` | 有 | 部分。ID 為 `harness2:<任務>:<模式>`，不同實驗會重複，須加上實驗 ID。沒有修訂版本 | 不適用 |
| 原始執行參照 | `evidence_refs` | 有，9 份 | 有，4 次執行。路徑是相對路徑，不是 URI | 有步驟與快照 ID。只看產出的規則只有文字位置 |
| 快照摘要 | `evidence_refs[].version` | 有 | 可推得，須在執行目錄還在時計算 | 有 `snapshot_id` |
| 來源參照 | `source_refs` | 有 | **缺** | 缺 |
| 提交事件 ID | `submission_id` | 有 | 可推得 | 可推得 |
| 時間 | `created_at` | 有 | 可推得，原生紀錄有 `selected_at` | 缺 |
| 轉送方與衍生鏈 | 沒有對應欄位 | 只寫在回執的 `publisher_id` | 不適用 | 不適用 |
| **權限** | | | | |
| Workspace、App | 伺服器端的 `target` | 實驗用假值 | **缺**，須由 KP 依執行身分指定 | **缺**，同左 |
| 使用政策 | `policy_ref` | 實驗用假值 | **缺** | **缺** |
| **評估** | | | | |
| 判定 | `Assessment.result` | 有，`supports` | 有驗證集結果，但不在 Lesson 匯出內 | 有，對應方式見下方 |
| 使用回報 | `UsageEvent` | 只有未送出的範本 | 部分。能分辨引用、只提供與無法追溯，但缺採用關係的 ID | 不適用 |

**Evaluation 判定的對應**　`pass` 對應 `supports`，`fail` 對應 `refutes`，`insufficient_evidence` 對應 `inconclusive`。前提是該次執行確實使用了指定的 LessonRevision，否則判定只能說明任務結果，不能支持或反駁任何 Lesson。`not_applicable` 沒有對應值，不應送出。

## 實際送入參考程式的結果

使用 KP `f0c42d9` 的 `reference_runtime`。Auto-Tuning 樣本由人補齊缺少的欄位後送入。伺服器端的執行紀錄與授權為測試用設定。

| 操作 | 結果 | 判讀 |
| --- | --- | --- |
| 送入 KP 樣本，再原樣重送 | 收件，重送沿用原回執 | 符合契約 |
| 同一提交 ID，內容不同 | 拒絕 | 符合契約。只有拒絕，沒有隔離待查的紀錄 |
| 送入補齊後的 Auto-Tuning 樣本 | 收件 | 格式足夠，缺的是來源資料 |
| KP 原樣轉送，保留原提交者 | 沿用原回執 | 不會重複計算，但沒有留下 KP 轉送過的紀錄 |
| KP 換成自己的身分轉送，證據 URI 不變 | **收成第二個候選** | 兩者沒有關聯。可用證據 URI 查出，但程式不會提醒 |
| KP 換身分並重編證據 URI | **收成第三個候選** | 只剩內容雜湊相同 |
| 唯一證據是一份政策文件 | **收件，建立 Lesson** | 證據沒有類型，無法分辨文件與實際執行 |
| 完全沒有證據 | 拒絕 | 符合契約 |
| Evaluation 對已收件的版本提交報告 | **拒絕** | 報告對象必須在同一批提交內 |
| Evaluation 提交零條 Lesson | 收件，結果為 `no_lessons` | 判定內容沒有欄位可放 |
| `derived_from` 指向不存在的版本 | **收件** | 撤回時無法可靠追查衍生版本 |
| 提交方自選政策，或授權被拒 | 拒絕 | 符合契約 |
| 第二個 Workspace 的 App，指定相同 Project | 拒絕供應 | 符合契約 |
| 同一個 App，Project 標籤不同 | 拒絕供應 | 比策略嚴格。策略只把 Project 當業務分組 |

內容雜湊不能單獨用來去重。KP 樣本的 9 份證據只有 5 種雜湊，因為不同執行會產生相同的答案檔。去重要以原始執行 ID 為準。

## 缺口清單

「契約」代表 KLIP 沒有定義或沒有寫進 schema。「實作」代表提案已有設計，但參考程式沒做。「接入」代表提交管道要補資料。

### 阻擋 E001

| 編號 | 缺口 | 類型 | 影響的步驟 | 建議 |
| --- | --- | --- | --- | --- |
| G1 | 證據不分類型，只有文件也能建立 Lesson | 契約 | 前置驗收 | 證據標明為執行、實務紀錄或文件。沒有前兩者就不建立 LessonRevision |
| G2 | 轉送方沒有欄位，換身分轉送會變成新候選。KLIP 文字要求保留原始執行，schema 沒有對應欄位 | 契約 | 步驟 1、2 | 證據帶原始執行 ID，收件時比對並提示重複。轉送時保留原提交者，另記轉送方 |
| G3 | 評估無法附加到既有版本。提案有 `POST /v1/assessments`，收件程式沒有實作 | 實作 | 步驟 3 | E001 先補一個只收 Assessment 的入口，檢查固定版本與評估者權限 |
| G4 | 收件狀態只存在記憶體。KP 另有 [SQLite 版模組](https://github.com/sylcjl/kp/tree/f0c42d9a0ca32df492515e045956fa2c2c0fb224/docs/90-research/experiments/klip-minimal)，其[驗證紀錄](https://github.com/sylcjl/kp/blob/f0c42d9a0ca32df492515e045956fa2c2c0fb224/docs/90-research/experiments/klip-minimal/README.md)包含新程序重新讀取，這次沒有重跑。它只接受自己的固定範例，實測 KP 與 Auto-Tuning 兩份樣本都遭拒絕 | 實作 | 重啟後重查 | 比較「擴充 SQLite 版」與「替參考程式加儲存」，選工作量較小者 |

### 可先用測試資料繞過，正式接入前要補

| 編號 | 缺口 | 類型 | 建議 |
| --- | --- | --- | --- |
| G5 | Auto-Tuning 匯出缺適用條件、限制、來源與政策，ID 與路徑不能直接使用 | 接入 | 條件與限制由審閱者填寫。來源、時間、雜湊與 Harness 版本由 SDK 匯出時帶上 |
| G6 | 只看產出的判定沒有可固定版本的證據 | 接入 | Evaluation 對產出檔案也記錄雜湊。樣本 32 項判定中有 21 項屬於這種情況 |
| G7 | 缺少證據而無法判定時，若沒有任何步驟參照，Assessment 會因證據為空而被拒 | 契約 | 改附被評估的執行快照，缺少的資料寫在評估紀錄 |
| G8 | 沒有建議的 Finding 無處可放 | 契約 | 留在 Evaluation，有候選或既有版本時才提交，不必擴充 KLIP |
| G9 | 提案的 API 清單沒有讓來源方通知撤權的入口 | 契約 | E001 步驟 6 先由測試程式直接改變授權。正式接入前定義通知方式 |
| G10 | 採用關係沒有期限或複核日，無法表達「老」的階段 | 契約 | 先由政策管理，E001 不測 |
| G11 | 衍生關係不檢查對象是否存在 | 實作 | 收件時檢查。E001 步驟 6 依賴這項關係 |
| G12 | Project 標籤改變會使既有採用失效 | 契約 | 確認這是 KP 的刻意設計，還是應只比對 Workspace 與 App |

## 對 E001 的影響

- **帳務範例可以沿用。** KP 與 Auto-Tuning 的樣本都是帳務淨額，可作為步驟 1、2 的輸入。
- **Evaluation 要另做帳務案例。** 步驟 3 需要淨額正例與只計收入的排除案例，連結轉換的樣本不能替代。須標明為模擬資料。
- **已符合的行為可當作基準。** 重送、內容衝突、政策檢查與跨 Workspace 隔離在這次的單項測試都符合預期。E001 仍須在完整流程中重測。
- **KP 是外部儲存庫。** G1 至 G4 與 G7、G9 至 G12 涉及 KP 的契約或程式，須與 KP 維護者確認由誰修改。E001 可先在實驗副本補上，結果再回饋給 KP。

## 重跑方式

- **KP**　直接讀取上表的固定版本。
- **Auto-Tuning**　依 SDK README 的快速開始，引擎改為 `harness2`，再執行 `agent-tune lesson export`。離線執行，不呼叫模型。每次的執行 ID 不同。
- **Evaluation**　在 PR 2 的版本執行 `cd examples && uv run python -m e002.run --json <檔案>`。
- **收件測試**　Python 3.12、`jsonschema` 與 `referencing`。用樣本組成 `ProducerSubmission`，送入 `ProducerInbox.ingest`、`validate_record` 與 `resolve`。

[研究索引](README.md) · [研究計畫](../04-plan/README.md) · [E001](../05-experiments/001-lifecycle.md)
