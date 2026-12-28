# Agent Auto-Tuning 策略 Wiki

**協作分工**　Codex 建立與維護 GitHub 母單，負責技術設計、實驗規劃及合併後驗收與結案。Claude Code 負責 SDK 開發、測試、打包、使用文件及 PR 建立、自審與修正。Guan 確認派工與合併。交接依 SDK 儲存庫的 `AGENTS.md` 與 `dual-agent-workflow` 執行。

讓 Agent 能自動調校，讓其他開發者能透過 SDK 使用這項能力，再把每輪調校中值得重用的經驗帶回後續任務。

| 階段 | 目前進度 | 下一份證據 |
| --- | --- | --- |
| 1. 跑通自動調校 | Harness²、WikiSkill 已完成本機範例驗收，人工決定採用。後續以 Harness² 為主，WikiSkill 為額外擴充 | [技術架構](03-architecture/README.md)已定案。收集真實失敗案例並選出任務後，進行[真實任務的受控對照](06-research/README.md) |
| 2. 讓開發者能獨立使用 SDK | 0.1.1 完成獨立 Agent 試用與離線驗證 | [E002 開發者試用](05-experiments/002-controlled-optimization.md) |
| 3. 讓調校經驗提升後續能力 | 已能查詢與匯出原生 Lesson，跨輪收益待驗證 | [E001 經驗遷移](05-experiments/001-lesson-transfer.md) |

**第二階段已交付本機試用包。** 離線輪詢案例在維持結果正確的條件下少了 6 次查詢。真人使用體驗與實際業務改善仍待實地試用。

| 章節 | 要回答的問題 |
| --- | --- |
| [01 研究背景](01-background/README.md) | 研究從哪裡開始？現有 MVP 已驗證哪些能力？ |
| [02 研究意圖](02-intent/README.md) | 這一輪要驗證什麼？哪些工作先暫緩？ |
| [03 技術架構](03-architecture/README.md) | 控制層、引擎、editor 與評估器如何分工？哪些已定案、哪些待決？ |
| [04 研究規劃與決策](04-plan/README.md) | 下一步要取得哪些證據？什麼條件下調整方向？ |
| [05 實驗紀錄](05-experiments/README.md) | 如何驗收 SDK 易用性、調校成效與經驗重用？ |
| [06 方法調查](06-research/README.md) | 候選修改如何獨立驗收？ |

[返回 AI 技術策略](../README.md)
