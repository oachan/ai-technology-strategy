# Agent Auto-Tuning｜專案進度與里程碑

**2027-01-03 更新 · 優先 M3.1 經驗收集、M3.2 Lesson 提煉，並行 M2.2 真人試用。**

兩輪真實調校均保留原版。先查清楚哪一步做了什麼、改了哪些指令，以及結果能支持哪些結論。研究分成路線 C（軌跡萃取）與 D（成功、失敗及泛化），見 [SDK #12](https://github.com/oachan/agent-auto-tuning-sdk/issues/12)。

[研究意圖](../02-intent/README.md) · [決策紀錄](README.md) · [實驗紀錄](../05-experiments/README.md) · [SDK 開發計畫](https://github.com/oachan/agent-auto-tuning-sdk/blob/main/docs/plan.md) · [進行中的 Issue](https://github.com/oachan/agent-auto-tuning-sdk/issues) · [已合併 PR](https://github.com/oachan/agent-auto-tuning-sdk/pulls?q=is%3Apr+is%3Amerged)

## 現在優先看什麼

| 優先工作 | 最新證據 | 下一步與決策 |
| --- | --- | --- |
| C · 收集與提煉 | [PR #9](https://github.com/oachan/agent-auto-tuning-sdk/pull/9) 已能提供核准的經驗。兩輪結果見 [SDK PR #11](https://github.com/oachan/agent-auto-tuning-sdk/pull/11) | 從既有調校產物配對版本、差異、步驟與結果，區分執行與調校 Lesson。缺少成功樣本時另找獨立案例。 |
| D · 泛化與退化 | 第二輪驗證集 6→7，保留集 22→21，未達多對 6 題的門檻 | 以 [E004](../05-experiments/004-trajectory-lessons.md) 區分原題修復、同類新題、跨任務遷移與舊能力維持。 |
| 真人試用 | [E002](../05-experiments/002-controlled-optimization.md) 由 AI Agent 模擬，離線輪詢少了 6 次查詢 | 找首次使用者在乾淨環境接入自己的 Agent，記錄耗時、求助點與採用判斷。 |

[Issue #3](https://github.com/oachan/agent-auto-tuning-sdk/issues/3) 記錄三組一般抽測均未達 30%，兩輪另選重複失敗題。這批題不能估算一般失敗率。自動檢查門檻、後續付費實驗仍待決定。

## 北極星指標

**每百題未見任務的經驗淨增益 · 尚無實測值。** 同一預算上限下，持續更新經驗比只用起始經驗，每百題多做對幾題？先以 [E001](../05-experiments/001-lesson-transfer.md) 驗證重用，再用 [E003](../05-experiments/003-experience-compounding.md) 逐輪比較。尚未執行時不填零。

回報時並列各輪淨增益、重大退化、重犯率、達標總成本與跨任務結果。品質相當且花費下降可認列效率收益。能力提升即使增加成本也要呈現。詳見[公式與判讀](../02-intent/README.md#北極星指標)。

## 三階段交付

以下編號供 Wiki 追蹤。兩個儲存庫目前均未建立 GitHub Milestones。完成以各列列明的範圍為準，功能合併和實驗成效分開判定。

### Phase 1｜自動調校

| 里程碑 | 狀態 | 驗收條件與證據 |
| --- | --- | --- |
| M1.1 引擎整合 | 離線完成 | Harness²、WikiSkill 能經同一 CLI 跑完原生流程。見 [Issue #2](https://github.com/oachan/agent-auto-tuning-sdk/issues/2)。 |
| M1.2 受控調校 | 核心完成 | 限制預算與修改範圍，驗證集選候選，保留集驗收，未通過不得採用。見 [PR #5](https://github.com/oachan/agent-auto-tuning-sdk/pull/5)、[PR #6](https://github.com/oachan/agent-auto-tuning-sdk/pull/6)。 |
| M1.3 真實模型驗證 | 已執行，未通過 | [兩輪結果](https://github.com/oachan/ai-technology-strategy/pull/8)顯示第一輪未進保留集，第二輪未通過。兩者均保留原版，未證明調校有效。 |

### Phase 2｜SDK 產品化

| 里程碑 | 狀態 | 驗收條件與證據 |
| --- | --- | --- |
| M2.1 SDK、CLI 與 wheel | 離線完成 | 在乾淨環境安裝並重現兩套引擎的交付基準。見 [Issue #2](https://github.com/oachan/agent-auto-tuning-sdk/issues/2)。 |
| M2.2 獨立接入 | 待真人複驗 | 新使用者依文件獨立完成安裝、接入、評估並說明是否採用。作者介入的步驟需修正再測。見 [E002](../05-experiments/002-controlled-optimization.md)。 |
| M2.3 正式發布 | 待發布 | 更新版本，以發布用 wheel 在乾淨環境重跑兩套引擎，附版本、安裝來源與驗證紀錄。見 [SDK 開發計畫](https://github.com/oachan/agent-auto-tuning-sdk/blob/main/docs/plan.md)。 |

### Phase 3｜經驗複利

| 里程碑 | 狀態 | 驗收條件與證據 |
| --- | --- | --- |
| M3.1 經驗收集 | 部分完成 | 已能查詢與匯出原生 Lesson。補齊一筆有效修改和一筆退回修改的來源、差異、結果與原因。見[經驗回流](../03-architecture/README.md#經驗回流)。 |
| M3.2 Lesson 提煉 | 待案例驗收 | 用 M3.1 案例整理觸發條件、行動、反例與來源，留下審閱者採用、限縮或退回的依據。見[研究意圖](../02-intent/README.md)。 |
| M3.3 經驗重用 | 入口完成，收益待驗證 | [PR #9](https://github.com/oachan/agent-auto-tuning-sdk/pull/9) 支援切換。以 [E001](../05-experiments/001-lesson-transfer.md) 核對提供、引用、候選改變及有無經驗的成效差異。 |
| M3.4 經驗遷移 | 待驗證 | 在第二個任務家族重跑 E001，列出收益與誤用。跨 Skill 或 Agent 需另附對應結果。 |
| M3.5 多輪累積 | 實驗提案 | [E003](../05-experiments/003-experience-compounding.md) 比較無經驗、固定與累積三組，依事前門檻判讀後期收益、總成本與退化。 |

## 如何更新進度

- **工作開始時**，Codex 在母單寫明對應的里程碑、範圍與驗收情境。仍在討論的選項留在[決策紀錄](README.md)，避免把提案當成承諾。
- **交付與驗收時**，Claude Code 在 PR 附版本、測試與限制。Codex 對照驗收情境，在本頁更新日期、狀態、證據連結與下一步。Guan 決定範圍、費用與合併。
- **實驗結束時**，先在[實驗紀錄](../05-experiments/README.md)保存結果與反例，再更新本頁數值。沒有對照、證據不足或結果為負時，保留原判定與限制。若方向改變，在決策紀錄追加原因。

[返回 Auto-Tuning 首頁](../README.md)
