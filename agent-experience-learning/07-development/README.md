# 開發規格

狀態為提案，2026-12-29。這份規格供 Claude 直接依序開發，設計理由見[技術架構](../03-architecture/README.md)。安裝與測試指令寫在各 SDK，這裡只定義要做什麼、介面與驗收條件。

## 開發順序

| 編號 | 工作 | 位置 | 需要等 KP | 前置 |
| --- | --- | --- | --- | --- |
| [W1](#w1載入指定版本的經驗) | 載入指定版本的經驗，也能關閉 | Auto-Tuning SDK | 否 | 無 |
| [W2](#w2匯出可審閱的候選草稿) | 匯出可審閱的候選草稿 | Auto-Tuning SDK | 否 | 無 |
| [W3](#w3從審閱結果產生核准經驗與提交檔) | 從審閱結果產生核准經驗與提交檔 | Auto-Tuning SDK | 否 | W1、W2 |
| [W4](#w4把判定轉成-assessment) | 把判定轉成 Assessment | Evaluation SDK | 否 | 無 |
| [W5](#w5kp-補上收件與保存缺口) | KP 補上收件與保存缺口 | KP | 是 | KP 維護者同意 |
| [W6](#w6三方串接驗收) | 三方串接驗收 | 待決 | 是 | W2 至 W5 |

**先做 W1。** 它讓學習效果的對照實驗可以執行，也不受 KP 時程影響。W1 至 W3 完成後，就能用人工核准的檔案走完「產生、審閱、再使用」一輪。每個編號各開一個 PR。

各項以 Auto-Tuning SDK [`378741c`](https://github.com/oachan/agent-auto-tuning-sdk/tree/378741ce4732ee46f9757d071389bf148410003b)、Evaluation SDK `4b989ee` 與 KP [`f0c42d9`](https://github.com/sylcjl/kp/tree/f0c42d9a0ca32df492515e045956fa2c2c0fb224) 為基準。開工前先比對最新版本，介面有變就先更新本文。

## 共同規則

- 遇到缺少的資料就列出來，不填預設值，也不由模型補寫。
- 格式帶版本號。讀到不認得的版本或欄位就拒絕。
- 匯出內容不含本機路徑、帳號或憑證。敏感 Trace 只留雜湊與參照。
- 每項拒絕都有明確理由。測試要核對理由，不能只核對有沒有失敗。E001 曾因此誤判通過。
- KP 沒有附授權條款，不把 KP 的程式碼或 schema 複製進其他 repo。需要驗證格式時，由使用者指定 KP 目錄。

## W1｜載入指定版本的經驗

狀態為待合併。2026-12-29 已在 SDK [PR 9](https://github.com/oachan/agent-auto-tuning-sdk/pull/9) 實作，兩套引擎的離線測試通過。驗收第 6 項須在 macOS 驗證，尚未執行。

**目的**　讓 [Auto-Tuning E001](../../agent-auto-tuning/05-experiments/001-lesson-transfer.md) 的 B、C 兩組只差在有沒有載入經驗。

**設定**　設定檔新增選填欄位 `approved_lessons`，值為經驗檔路徑。省略代表關閉。

**經驗檔格式** `approved-lessons/0.1`

```json
{
  "format": "approved-lessons/0.1",
  "purpose": "optimizer_input",
  "lessons": [
    {
      "lesson_id": "urn:example:lesson:signed-ledger",
      "revision_id": "urn:example:lesson:signed-ledger:1",
      "statement": "帳務同時包含收入與退款時，只加總正數會高估淨額。",
      "recommendation": "計算淨額時納入正負金額。",
      "applicability": "任務要求計算淨額，且金額以正負號表示方向。",
      "limitations": ["任務只要求計算收入時不適用。"],
      "evidence_task_ids": ["ledger-history-1"],
      "approval": {
        "approved_by": "reviewer-1",
        "approved_at": "2026-12-29T00:00:00Z",
        "expires_at": null,
        "binding_id": null
      }
    }
  ]
}
```

`binding_id` 在 KP 接入前為 `null`。`approved_by` 使用角色代號，不寫 email。

**執行前拒絕**

| 情況 | 理由 |
| --- | --- |
| 版本不認得、有未定義欄位、清單為空 | 避免誤以為已載入。要關閉就省略設定 |
| `purpose` 不是 `optimizer_input` | 用途不同要重新審閱 |
| 缺少適用條件、限制、證據任務或核准資料 | 尚未完成審閱 |
| 同一 `lesson_id` 出現兩個版本，或 `revision_id` 重複 | 無法判斷使用哪一版 |
| 已過 `expires_at` | 需要複核 |
| `evidence_task_ids` 與驗證集或保留集重疊 | 會洩漏答案 |
| 經驗檔放在 `project` 內 | 執行任務的 Agent 會讀到 |
| 搭配 `history_only` | 這個模式只產生草稿，不會用到經驗 |

任務 ID 比對只能擋下相同 ID。換了 ID 的相同題目仍要由審閱者檢查。

**交給 editor 的內容**　新增 `approved_lessons` 欄位，只含 `revision_id`、`statement`、`recommendation`、`applicability`、`limitations`。不提供證據任務與核准資料。

| 引擎 | 提供 | 不提供 |
| --- | --- | --- |
| Harness² | 帶有 `harvest` 的修改呼叫 | 選擇候選與反思 |
| WikiSkill | `proposer` | `maintainer`，避免寫進原生 Wiki |

editor 引用時回傳 `approved_lesson_refs`，內容為 `revision_id`。這個欄位與原生的 `lesson_refs`、`pattern_refs` 分開。

**紀錄**　執行目錄保存 `approved-lessons.json` 快照。`report.json` 新增 `approved_lessons`，包含 `mode`（`off` 或 `loaded`）、檔案雜湊、版本清單，以及每個版本被提供與被引用的次數。引用未提供的版本時另列為無效引用，不計入使用。`status` 顯示同一份摘要。

**驗收**

1. 未設定時，editor 收到的 JSON 與修改前的版本相同，既有測試全部通過。
2. 設定後，兩套引擎的修改呼叫都收到指定版本，選擇、反思與 `maintainer` 都沒有收到。測試須包含 `k` 大於 1，確實觸發選擇呼叫。
3. 原生經驗庫與 Wiki 不含載入的檔案。
4. 上表每種拒絕情況各有測試，拒絕時沒有啟動引擎。
5. 執行中修改原始經驗檔，不影響該輪使用的內容。
6. 指定 `readable_paths` 的執行仍然讀不到驗證集與保留集。
7. 內建帳務範例可離線執行 B、C 兩組，報告能看出差別只有經驗。

**不做**　自動挑選經驗、向 KP 查詢、判斷哪一條造成改善。

## W2｜匯出可審閱的候選草稿

**目的**　補上 G5，讓審閱者只需填寫程式推不出來的部分。

**介面**　`agent-tune lesson export` 新增選項，輸出 `lesson-draft/0.1`。原本的輸出保持不變。

| 欄位 | 來源 |
| --- | --- |
| `lesson_id` | 引擎、實驗 ID 與原生 ID。跨實驗不重複 |
| `draft_sha256` | 建議、證據與來源的雜湊。重複匯出結果相同 |
| `statement`、`recommendation` | Harness² 用 `cue` 與 `lesson`，WikiSkill 用名稱與內容。都標為待確認 |
| `origin` | 引擎與固定版本、實驗 ID |
| `created_at` | Harness² 的 `selected_at`。查不到就標為缺少 |
| `evidence[]` | 執行 ID、任務 ID、狀態、`execution.json` 雜湊、Trace 雜湊、Harness 版本 |
| `case_count` | 不同任務的數量，不是執行次數 |
| `informed_by` | 該輪以 W1 載入的版本清單 |
| `consumption` | 固定為 `optimizer_input` |
| `needs_review[]` | 適用條件、限制、來源參照、使用政策，以及其他缺少的欄位 |

參照使用不含本機資訊的 URI。`edits` 含候選修改內容，不放入草稿。

**驗收**

1. 兩套引擎的匯出都通過格式檢查。
2. 同一實驗匯出兩次，內容完全相同。兩個實驗的同一任務有不同 `lesson_id`。
3. 證據檔案改變或遺失時，匯出失敗並指出哪一份。
4. 沒有任何成功執行的證據時，不產生草稿。
5. 載入過經驗的實驗，`informed_by` 完整列出版本。
6. 輸出掃描不到絕對路徑。

## W3｜從審閱結果產生核准經驗與提交檔

**目的**　同一份審閱結果，現在可以交給 W1 使用，日後可以提交 KP，不必重填。

**輸入**　W2 草稿加上審閱檔。審閱檔記錄草稿雜湊、確認後的命題與建議、適用條件、限制、來源參照、政策、決定（核准、退回）、理由、審閱者代號與時間。

**輸出**

1. 核准時產生 W1 可以讀取的經驗檔。`evidence_task_ids` 從草稿帶入，審閱者不能刪減。
2. 選擇性產生 KLIP `ProducerSubmission`。需要結構化的適用條件，格式依 KP 的 context profile。缺少時只產生第 1 項，並說明原因。目標 Workspace 與 App 由 KP 指定，不寫進提交檔。

**驗收**

1. 草稿雜湊不符、決定不是核准，或仍有 `needs_review` 欄位未填時，不產生經驗檔。
2. 退回的理由有保存，可以查詢。
3. 提交檔通過使用者指定的 KP 版本驗證，並由參考程式收件。
4. 修改建議、適用條件或限制後，`revision_id` 必須不同。
5. W2、W3、W1 可用內建範例離線串接一次。

## W4｜把判定轉成 Assessment

**目的**　讓 Evaluation 支持或反駁指定版本，同時補上 G6 與 G7。

**介面**　新增轉換函式，輸入為一次執行的 `RuleResult` 清單、`revision_id`、評估目標與環境、評估者版本、使用證據，輸出 KLIP `Assessment` 或「不送出」。

- 結果採用既有的 `overall`。`pass` 為 `supports`，`fail` 為 `refutes`，`insufficient_evidence` 為 `inconclusive`，`not_applicable` 不送出。
- 使用證據必須指出該次執行確實使用了 `revision_id`。只有「已提供」不足以支持或反駁，轉為 `inconclusive`。
- 判定產出檔案時附檔案雜湊與執行 ID。
- 證據不足時附上被評估的執行快照，缺少的項目保留在評估紀錄。
- 逐條判定的完整報告作為證據，不塞進 Assessment。

**Auto-Tuning 的結果不能直接轉換。** 保留集比較評估的是候選 Harness，而且一次載入多條經驗。要支持某一條，須另做只移除該條的對照。

**驗收**　四種判定各一例，加上「沒有使用證據」「使用了另一版本」「多次執行混在一起」三個反例。產生的 Assessment 通過使用者指定的 KP 版本驗證。

## W5｜KP 補上收件與保存缺口

由 KP 維護者決定做法。這裡只列需要的行為，E001 的實驗層可作為參考，不是要求照抄。

| 缺口 | 需要的行為 | 驗收 |
| --- | --- | --- |
| G1 | 證據標明執行、實務紀錄、文件或模型陳述。沒有前兩者不建立 Lesson | E001 前置驗收 |
| G2 | 證據帶原始執行 ID，另有欄位記錄轉送方 | E001 步驟 1、2 |
| G3 | 可對既有版本提交 Assessment，並檢查評估者身分 | E001 步驟 3 |
| G4 | 收件、評估、採用與撤回都能持久保存，寫入失敗整筆復原 | E001 重啟後重查 |
| G11 | 收件時確認衍生來源存在，撤回時一併追查 | E001 步驟 6 |

另外需要確認可信執行紀錄的登記身分、G9 的撤權通知與 G12 的 Project 比對規則。

## W6｜三方串接驗收

用 E001 的六步重跑，但改用實際轉接程式與 KP 補強後的版本，不再使用實驗層。

1. 68 項檢查全部重跑，越權供應為零。
2. 增加虛構執行紀錄的反例。沒有可信登記的紀錄必須拒絕。
3. 增加兩個程序同時更新同一採用關係的測試。只能有一個成功。
4. 增加 KP 無法連線的測試。使用端不得使用過期封包，任務仍可在沒有 Lesson 的情況下執行。

任何一項越權供應都停止接入。通過後只代表管理流程可用，學習效果仍由對照實驗判斷。

## 完成後能回答什麼

| 完成 | 可以開始 | 仍不能宣稱 |
| --- | --- | --- |
| W1 | 用人工整理的歷史經驗做 A、B、C 流程試跑 | 經驗有用。還需要選出正式任務並登記門檻 |
| W1 至 W3 | 完整走一輪「產生、審閱、再使用」 | 可以跨 App 供應 |
| W4 | 對固定版本累積支持與反駁證據 | 單條經驗的因果效果 |
| W6 | 在指定 Workspace 小範圍接入 | 適用於所有來源與企業環境 |

[技術架構](../03-architecture/README.md) · [研究計畫](../04-plan/README.md) · [返回主題](../README.md)
