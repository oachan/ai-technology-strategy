# Agent Experience Learning

**Experience Learning 是跨系統的研究主題，目標是讓每一輪實踐都能改善未來的任務能力。** Lesson Loop 連結 Knowledge Loop 與 Capability Loop。KP 在 Knowledge Loop 內負責 Lesson Registry，Experience Learning 研究如何從實踐中提煉、遷移與驗證 Lesson。

**第一輪從知識開始。** KP 先供應已授權的知識，Agent 即可在現有模型與 Harness 下展現能力。例如，Agent 依淨額規範正確處理退款。這次執行提供第一份經驗，後續再看哪些判斷能重用、哪些缺口需要 Auto-Tuning。

**No Lesson Without Experience。** 每條 Lesson 都必須追溯到人或 Agent 實際做過的事與觀察到的結果。經驗提供候選依據，後續驗證決定建議適用在哪裡。

## Lesson Loop 如何運作

1. **Experience**　記錄執行、實驗或調校的情境、行動和結果。
2. **Lesson**　反思成功與失敗，提煉可供下次嘗試的建議，標明已知例外。
3. **Knowledge**　經驗證與整合後，將建議、適用邊界和證據交給 Knowledge Loop 維護。
4. **再次實踐**　Agent 或 Auto-Tuning 應用所學。Evaluation 將新結果連回使用的版本，支持、修訂或撤回原建議。這次實踐也成為下一輪 Experience。

**兩個聚合問題**　[Experience Aggregation](06-research/lesson-aggregation.md) 比較多次實踐，找出單次反思可能漏掉的條件。Lesson Aggregation 比較已萃取的建議，決定哪些能合併、哪些應保留分歧。兩者能否提升任務能力，交由 [E003](05-experiments/003-aggregation.md) 驗證。

目前處於管理流程驗證階段。[契約核對](06-research/contract-mapping.md)已完成，三個管道都還不能直接接入。[E001](05-experiments/001-lifecycle.md#結果2026-12-29) 已在實驗副本通過，證明補上五項缺口後，能保留原始經驗並正確撤回。KP 的參考實作尚未納入這些補強。下一步依[開發規格](07-development/README.md)接續。Auto-Tuning 已能載入指定版本的經驗。長期要驗證累積的經驗能否讓新任務做得更好，或降低達到相同表現的總成本。

| 章節 | 閱讀重點 |
| --- | --- |
| [01 背景](01-background/README.md) | 既有設計和重疊之處 |
| [02 意圖](02-intent/README.md) | 能力改善與可能推翻假設的證據 |
| [03 架構](03-architecture/README.md) | 元件分工、資料流、生命週期、權限與失敗處理 |
| [04 計畫](04-plan/README.md) | 實作順序與待決事項 |
| [05 實驗](05-experiments/README.md) | E001 驗證管理流程，E003 比較聚合方法，E002 驗證跨輪次學習 |
| [06 方法調查](06-research/README.md) | 如何形成、聚合及驗證 Lesson？三個管道還缺什麼？ |
| [07 開發](07-development/README.md) | 六個工作項目的介面、順序與驗收條件 |

[返回策略首頁](../README.md)
