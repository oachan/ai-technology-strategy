# AI 技術策略

[新技術討論範本](discussion-template.md) · [Wiki 協作規範](AGENTS.md)

此儲存庫統一管理各主題的技術策略。新增主題時，在根目錄建立與 `agent-auto-tuning/` 同層的資料夾，並更新下方索引。

## Agent Behavior Intelligence

**知識先行。** Knowledge Platform（KP）是 Capability Loop 的起點。Agent 先運用已授權的知識完成任務，展現現有能力。後續由實際結果判斷應補充知識、修正使用方式，或啟動調校。KP 在 Knowledge Loop 內管理 Lesson Registry。

[Evaluation](agent-behavior-evaluation/README.md) 判斷行為、產出物與任務成效，提出可追溯的診斷。[Experience Learning](agent-experience-learning/README.md) 透過 Lesson Loop 將實際經驗轉為知識，再由後續實踐驗證與修訂。[Auto-Tuning](agent-auto-tuning/README.md) 產生候選修改，再交由獨立評估驗證。三者共用執行證據。

[前期 agent-eval 研究對照](agent-behavior-evaluation/06-research/technical-landscape.md)

每個主題用一個目錄。從研究問題進入，沿著實驗證據追蹤投資決策。Notion 保留調研與原始討論，這裡維護目前判斷、證據與改變方向的理由。程式碼及操作文件留在各 SDK。

| 主題 | 目前要決定的事 | 下一份證據 |
| --- | --- | --- |
| [Agent Auto-Tuning](agent-auto-tuning/README.md) | 以 Harness² 為主、第一版不改程式碼的技術設計 | [技術架構](agent-auto-tuning/03-architecture/README.md)已定案。收集真實失敗案例並選出任務後，進行受控對照 |
| [Agent Behavior Evaluation](agent-behavior-evaluation/README.md) | 如何從 Trace 找出影響行為的變因，並累積可驗證的改善知識 | [E002 Notion 連結轉換四格案例](agent-behavior-evaluation/05-experiments/002-link-conversion-four-cases.md) |
| [Agent Experience Learning](agent-experience-learning/README.md) | 如何讓可追溯的實際經驗改善下一輪任務能力 | [E001 跨來源接入與撤回](agent-experience-learning/05-experiments/001-lifecycle.md)已在實驗副本通過。[開發規格](agent-experience-learning/07-development/README.md)已備妥，建議先讓 Auto-Tuning 能載入指定版本的經驗 |

每輪實驗結束，記錄版本、結果與限制，再更新主題計畫。只有方向改變時才更新意圖與架構。Git 保留歷史，原始 Trace、密鑰及敏感任務資料留在受控環境。
