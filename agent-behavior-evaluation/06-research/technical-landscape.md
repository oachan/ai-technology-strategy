# 技術選擇與原始文件對照

2026-12-24 整理。以下五份前期研究寫於 2026-12-08 至 12-10，2026-12-30 原樣封存於 [archive/agent-eval](archive/agent-eval/)，僅供查考，不再更新。目前判斷以本表連到的文件為準。原提案中的產業比較及成效數字未重新驗證，僅採用可檢驗的設計。

| 原始文件 | 沿用內容 | 調整或暫緩 |
| --- | --- | --- |
| [design-proposal.md](archive/agent-eval/design-proposal.md) | [線上選樣與覆核](production-data-loop.md)、[案例建置](benchmark-design.md) | Deep Agents 是首個情境，跨框架共用 Canonical Trace |
| [technical-design.md](archive/agent-eval/technical-design.md) | [定位證據與反證](harness-diagnostics.md)、領域驗證 | 正規化交給現有 SDK，評估器不重建原始 Trace |
| [evolution-research.md](archive/agent-eval/evolution-research.md) | [候選比較與跨專案驗收](../../agent-auto-tuning/06-research/README.md) | 先驗證價值，避免將外部成效直接套用於內部任務 |
| [context-utility-measurement.md](archive/agent-eval/context-utility-measurement.md) | [單項與組合消融](context-utility-measurement.md) | 先確認效用再投資自動選取 |
| [trace-to-knowledge.md](archive/agent-eval/trace-to-knowledge.md) | [候選、反例與生命週期](../../agent-experience-learning/06-research/trace-to-knowledge.md) | 沿用 Experience Learning 的登錄方案評估，不另建 Registry |

## 選型條件

先用現有快照、可重置的測試資料及獨立評分器驗證交叉案例。若多任務重跑、預算與評分器管理成為瓶頸，再比較 [Inspect AI](https://inspect.aisi.org.uk/multiple-scorers.html) 和現有執行方式的維護成本。需要容器隔離或隱藏驗證環境時才評估 Harbor。選型未定案。

[返回研究索引](README.md)
