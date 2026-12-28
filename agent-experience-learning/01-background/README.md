# 為什麼需要共用的 Lesson 管理？

[Auto-Tuning 的原始意圖](https://github.com/oachan/agent-auto-tuning-sdk/blob/1f0d06d4fcfac0e0e2ab9337f8c2423855519644/docs/intent.md) 保留各引擎原生經驗及追溯能力。[Behavior Evaluation 第三階段](../../agent-behavior-evaluation/03-architecture/README.md) 已規劃從改善對照整理候選、驗證與停用。兩者都需要知道同一項建議在哪些條件下仍然可信。

[KP 的 KLIP 0.1 提案](https://github.com/sylcjl/kp/blob/main/docs/90-research/pages/lessons-protocol-context-composer.md) 已定義版本、評估、目標採用與使用事件。Registry 歸 KP 管理。KLIP 0.1 仍是提案，接入能力須經實驗確認。

[Harness² 轉換實驗](https://github.com/sylcjl/kp/tree/main/docs/90-research/experiments/harness2-conversion) 以固定規則產生兩筆經驗，只有一種建議。原始試驗保留兩筆候選，未執行語意合併。若 KP 再匯出同一批產物，平台必須能辨認轉送路徑，避免把同一證據重複算成獨立支持。
