# Agent Behavior Evaluation 策略 Wiki

先看要做的決定，再選評估方法。三個方向可以獨立使用，也能對同一案例交叉檢查。

| 技術方向 | 要回答的問題 | 代表方法 |
| --- | --- | --- |
| Single Trace Evaluation | 這次執行是否符合已知程序？ | AgentLTL 驗證工具呼叫規則 |
| Behavior Evaluation | 哪個步驟值得追查，有什麼證據或反例？ | AgentRx 定位失敗與分類 |
| A/B Evaluation | 更動 Skill 後，行為改在哪裡？任務表現有改善嗎？ | CTA 對齊差異，另以領域判準和受控實驗檢驗效益 |

[三種方法與原始論文](06-research/evaluation-methods.md) · [同一個案例如何套用三種方法](03-architecture/README.md)

## 從 Trace 到 Lesson

| 階段 | 核心問題 | 交付成果 |
| --- | --- | --- |
| 1. Trace 收集與標準化 | 發生了什麼？哪些資料缺漏？ | 可回查的 Trace 快照與執行情境 |
| 2. 行為評估、變因與根因分析 | 行為、產出物與任務結果是否符合領域要求？哪些變因能解釋差異？ | 評估結果、根因假設與對照證據 |
| 3. Lesson 收集與改善知識沉澱 | 哪種做法在什麼條件下有效？ | 提出有實例與反證的候選 Lesson，交給 [Lesson Loop](../agent-experience-learning/README.md) |

三階段描述資料流。三個技術方向都在第二階段。Lesson 從實際案例提煉，無須先提供一批 Lesson。

**目前進度**　聚焦 Behavior Intelligence。現有儲存足以開始研究。先讀[評估方法](06-research/README.md)與 [Lesson 聚合調查](../agent-experience-learning/06-research/lesson-aggregation.md)，第一個案例已選定為 Notion 連結轉換，下一步用[四格案例 E002](05-experiments/002-link-conversion-four-cases.md) 驗證行為和產出物能否獨立判定。E001 保留為行為檢查提案。兩項實驗都尚未執行。

| 章節 | 要回答的問題 |
| --- | --- |
| [01 研究背景](01-background/README.md) | 為什麼任務成功仍值得檢查執行過程？ |
| [02 研究意圖](02-intent/README.md) | 什麼樣的判斷值得交給開發者？ |
| [03 技術架構](03-architecture/README.md) | 如何從 Trace 追溯到根因假設與 Lesson？評估結果用什麼格式？ |
| [04 研究規劃與決策](04-plan/README.md) | 何時繼續、補資料或暫停？ |
| [05 實驗紀錄](05-experiments/README.md) | 如何驗證評估器的判斷？ |
| [06 方法調查](06-research/README.md) | 如何整合領域判準並驗證 Lesson 聚合？ |

[返回 AI 技術策略](../README.md)
