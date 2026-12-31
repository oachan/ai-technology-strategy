# E001｜累積經驗能否改善未見任務？

狀態為提案，尚未執行。對應第三階段。以 Harness² 為主要引擎，須先能載入指定版本的經驗，也能關閉載入。

**執行前檢查**　Harness² 目前每輪從空白經驗庫開始，預先放入的條目會被清除，因此核准的經驗改由 editor 的輸入載入，SDK [PR 9](https://github.com/oachan/agent-auto-tuning-sdk/pull/9) 已支援載入與關閉。執行前仍須選出正式任務，並讓所用的 editor 讀取經驗。做法見[經驗回流](../03-architecture/README.md#經驗回流)。只有人工指定且已審閱的版本能進入 C 組。

若改用 WikiSkill 擴充，目前 [WikiSkill Adapter](https://github.com/oachan/agent-auto-tuning-sdk/blob/1f0d06d4fcfac0e0e2ab9337f8c2423855519644/agent_auto_tuning/engines/wikiskill_adapter.py#L42) 會用歷史 Trace 取代首輪部分訓練執行。這會改變資料來源和成本。B、C 須採用相同的訓練執行方式，只有 C 額外載入指定版本的經驗。

| 組別 | 起點與處理 |
| --- | --- |
| A | 原始 Harness，不調校 |
| B | 同一 Harness，空白經驗庫開始調校 |
| C | 同一 Harness，載入僅由歷史資料建立的經驗庫後調校 |

B、C 固定模型、工具、調校集、任務順序和預算。確認快照不含候選程式碼或保留題答案。凍結候選後，三組使用同一保留集與評分器，逐題配對重跑。若無法單獨切換知識，記錄混雜因素並限制結論。

B−A 衡量調校收益，C−B 衡量既有經驗的額外收益。報告成功率差、改善與退化題數、波動、延遲及含建庫成本的總費用。

執行前登記任務版本、重跑次數、最低有用增益、成本上限與不可退化案例。C−B 達門檻且符合限制才擴大驗證。證據不足時保留未定結論。

執行後附版本、run_id、結果連結、反例與決策。這個對照無法判定單條 Lesson 的因果效果。
