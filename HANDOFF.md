# HANDOFF

## Current Situation
- 本輪正在處理的任務：
  [填寫]
- 目前階段：
  [填寫]
- 最後成功完成：
  [填寫]
- 目前卡點：
  [填寫]

## Must Read First
新接手者必讀：
1. CURRENT_TASK.md
2. STATE.md
3. DECISIONS.md
4. FAILURES.md

## What Has Been Confirmed
- [事實 1]
- [事實 2]

## What Has Failed
- [失敗 1]
- [失敗 2]

## Safe Next Action
- [填寫唯一下一步]

## Unsafe Actions
- 不要重跑全部
- 不要改已定案規則
- 不要忽略 FAILURES.md
- 不要自行腦補缺失檔案內容

## Key Files to Check on Handoff
1. **CONTEXT_CHECKPOINT.md** — 上次中斷時的上下文快照
2. **DEPENDENCIES.md** — 所有必要依賴是否已安裝
3. **ROLLBACK.md** — 上一步是否需要回滾
4. **TEST_HARNESS.md** — 交付前的驗證清單

## Handoff Validation
新接手者必須檢查：
- [ ] 上次中斷時的部分成果是否完整（查 outputs/interim/）
- [ ] 所有依賴是否就緒（執行 DEPENDENCIES.md 的檢查）
- [ ] 是否需要回滾上一步（查 ROLLBACK.md）
- [ ] 現在的 Next Action 是否清晰（查 STATE.md 的 Detailed Next Action）