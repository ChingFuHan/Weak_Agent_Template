# DECISIONS

## Decision Record Format
每條決策都必須包含：
- ID
- Date
- Status
- Decision
- Reason
- Impact

---

## D-001
- Date: 2026-04-23
- Status: active
- Decision:
  本 repo 中斷恢復的唯一權威狀態來源為 `STATE.md`
- Reason:
  避免多處狀態分散導致 agent 混亂
- Impact:
  所有續工邏輯都必須先讀 STATE.md

## D-002
- Date: 2026-04-23
- Status: active
- Decision:
  每輪只允許一個主任務，禁止並行多主線
- Reason:
  弱 agent 容易在多目標下失焦
- Impact:
  `CURRENT_TASK.md` 必須只有一個主任務

## D-003
- Date: 2026-04-23
- Status: active
- Decision:
  失敗嘗試必須寫入 `FAILURES.md`
- Reason:
  避免 agent 重複踩坑
- Impact:
  若執行失敗，不可只更新 STATE.md，還要同步更新 FAILURES.md

## D-004
- Date: 2026-04-23
- Status: active
- Decision:
  最終交付物只能放在 `outputs/final/`
- Reason:
  避免最終結果散落在各處
- Impact:
  中間產物放 `outputs/interim/`，最終結果集中於 `outputs/final/`

## D-005
- Date: 2026-04-23
- Status: active
- Decision:
  不可假裝完成未實際驗證的步驟
- Reason:
  弱 agent 常用語言包裝未完成工作
- Impact:
  任何未執行、未驗證、未觀察到的內容，都必須明確標記為未確認