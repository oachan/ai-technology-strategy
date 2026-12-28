# 01 研究背景

假設兩個 Agent 最後都交付正確報表，也都用相同參數查了三次工作狀態。其中一個依約等待非同步工作完成，另一個在工作完成後仍重查兩次。只看最終答案或呼叫次數，開發者很難決定該修改哪個 Harness。

## 已有證據

- 截至 2026-12-24，[Trace Normalization SDK 的資料模型](https://github.com/oachan/agent-trace-normalization-sdk/blob/ac89aafe5ad83e486b3f389e9e259cdf78824b3d/src/agent_trace_normalization/schema.py) 可表示工具名稱、參數、結果、執行狀態與資料涵蓋度。部分欄位可缺漏，判讀前需逐筆確認。
- [Harness Agent Evaluation SDK](https://app.notion.com/p/3e93fec3cd3781fc9e01d2b6abff5150) 提出從執行軌跡產生可追溯的評估訊號。[Verifier Validity](https://app.notion.com/p/42d3fec3cd378149b3a9f4d731c7ad51) 指出判定可能受環境狀態與監測缺口影響。兩份資料提供研究動機，尚未證明評估器的準確度。

## 從行為差異到改善經驗

即使確認有兩次多餘查詢，仍可能是工具沒有清楚回傳終止狀態，或 Harness 沒有定義停止條件。兩種原因需要不同修改。若直接把「不可重複查詢」存為 Lesson，後續 Agent 可能過早停止合法輪詢。[Auto-Tuning 的責任邊界](../../agent-auto-tuning/03-architecture/README.md) 也區分經驗可用、實際引用及產生改善三種證據。

## 目前推論

相同呼叫可能有不同目的。若工具契約允許輪詢，結果又未記錄工作狀態，評估器應指出缺少的證據。這項限制會影響下游的 [Auto-Tuning](../../agent-auto-tuning/README.md)，誤報可能讓候選版本移除必要的重試。

[返回 Agent Behavior Evaluation](../README.md)
