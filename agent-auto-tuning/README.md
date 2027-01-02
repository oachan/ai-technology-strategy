# Agent Auto-Tuning 策略 Wiki

**[查看專案進度與 11 個里程碑](04-plan/roadmap.md)** · [研究決策](04-plan/README.md) · [實驗證據](05-experiments/README.md)

**目前優先研究**　[路線 C 與 D](05-experiments/004-trajectory-lessons.md) 從 Agent 執行與調校軌跡提煉 Lesson，檢驗成功、失敗與配對經驗能否改善新任務。詳見 [SDK #12](https://github.com/oachan/agent-auto-tuning-sdk/issues/12)。

**長期目標是經驗複利。** 今天調整一個 Skill 時，保留哪些做法有效、哪些失敗，以及適用條件。明天調整另一個 Skill 時，檢查這些經驗能否讓 Agent 完成更多任務、少犯同樣的錯，或用更少資源達到同等品質。

**[北極星指標](02-intent/README.md#北極星指標)｜每百題未見任務的經驗淨增益。** 在相同預算上限下，持續累積經驗比固定使用起始經驗，平均每百題多做對幾題？同時報告重大退化與達標成本。目前尚無實測值。

三階段依序涵蓋自主調校、SDK 產品化與經驗複利。各階段可並行蒐集證據，驗收條件與最新狀態統一維護在[專案進度](04-plan/roadmap.md)。

| 章節 | 要回答的問題 |
| --- | --- |
| [01 研究背景](01-background/README.md) | 研究從哪裡開始？現有 MVP 已驗證哪些能力？ |
| [02 研究意圖](02-intent/README.md) | 這一輪要驗證什麼？哪些工作先暫緩？ |
| [03 技術架構](03-architecture/README.md) | 控制層、引擎、editor 與評估器如何分工？哪些已定案、哪些待決？ |
| [04 研究規劃與決策](04-plan/README.md) | 下一步要取得哪些證據？什麼條件下調整方向？ |
| [05 實驗紀錄](05-experiments/README.md) | 如何驗收 SDK 易用性、調校成效與經驗重用？ |
| [06 方法調查](06-research/README.md) | 候選修改如何獨立驗收？ |

[返回 AI 技術策略](../README.md)
