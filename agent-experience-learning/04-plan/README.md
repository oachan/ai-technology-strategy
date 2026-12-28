# 研究計畫與決策

Registry 由 KP 管理。首批提交管道為 KP、Auto-Tuning 與 Agent Evaluation。

1. **核對契約**　從三個提交管道各取一份樣本，對照 KLIP 欄位、原始來源身分與權限。缺少實際入口時標記模擬資料，記錄正式接入缺口。2026-12-28 已完成，見[欄位對照與缺口清單](../06-research/contract-mapping.md)。
2. **驗證管理流程**　用 [E001](../05-experiments/001-lifecycle.md) 驗證去重、反證、Workspace 隔離、App 獨立採用與撤回。優先測試 KP 參考實作，記錄需要擴充的部分，區分契約缺口與實作缺口。開跑前先處理契約核對列出的 [G1 至 G4](../06-research/contract-mapping.md#阻擋-e001)。
3. **驗證學習效果**　將核准版本交給 [Auto-Tuning E001](../../agent-auto-tuning/05-experiments/001-lesson-transfer.md) 做保留集比較。另以原生建議對照修訂版，量測提煉的額外收益。
4. **比較聚合時機**　建議用 [E003](../05-experiments/003-aggregation.md) 分別測量萃取前後聚合的收益，再選定跨輪次比較基準。
5. **驗證持續學習能力**　執行 [E002](../05-experiments/002-learning-loop.md)。先測一種方法變更，再用下一批新任務複驗。若只在舊案例進步，保留局部修訂，暫緩推廣方法。

待決事項包括各 Workspace 委派誰核准 App 採用、何種退化應立即暫停、哪些來源允許跨 Workspace 衍生。試驗先以指定審閱者、明確反例暫停及逐目標驗權執行。

## 方向決策

2026-12-24 確認以 Experience Learning 統一管理跨來源 Lesson 的生命週期。首批來源為 KP、Auto-Tuning 與 Agent Evaluation。實體部署與採用審核流程仍為提案。

2026-12-24 將持續改善自身知識品質確立為平台長期目的。生命週期管理提供可追溯的回饋資料。每輪檢討同時回答「修好了哪條經驗」與「下一批新經驗是否因此更可靠」。自動化程度隨跨輪次證據調整。

### 2026-12-25｜以 Lesson Loop 連結知識與能力

本次決策調整 12/24 的目標優先順序。Experience Learning 負責跨系統的 Lesson Loop，以持續改善任務能力為目標。共用治理保留為支援機制，暫不預設獨立平台。

採用「No Lesson Without Experience」。KP、Auto-Tuning、Evaluation 是提交管道。純規範和未經實踐的推論可協助解讀經驗，單獨使用無法證明行動結果。若 E001 無法區分提交者與原始案例，先修訂接入契約。若新任務沒有淨收益，重新檢查萃取與遷移方法，再決定是否擴大接入。

### 2026-12-25｜知識先行，Registry 歸 KP

確認 KP 是 Capability Loop 的第一步。先讓 Agent 運用既有知識展現能力，再依實際結果決定是否調校。Registry 歸 KP 的 Knowledge Loop，避免兩邊各自維護採用與撤回狀態。此決策更新 12/24 的管理分工，保留 Experience Learning 對 Lesson Loop 的研究責任。

沿用 KP 的 Workspace 隔離與 App 授權模型。Project 僅作業務分組。若 E001 隔離或撤回失敗，暫停擴大接入，優先修正 KP 契約或實作。KLIP 參考程式能否直接沿用仍待驗證。

### 2026-12-25｜兩種聚合都是核心研究問題

逐筆萃取可能丟失跨案例差異，合併建議可能抹去重要例外。保留 Experience Aggregation 與 Lesson Aggregation 兩條研究路徑。E003 的五組對照與執行順序為提案，尚未決定預設使用哪一種方法。
