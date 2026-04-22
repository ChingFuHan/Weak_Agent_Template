# FILE_MAP

## Important Files
- `README.md`：專案總覽
- `AGENT.md`：agent 工作規範
- `CURRENT_TASK.md`：本輪唯一任務
- `STATE.md`：目前狀態與下一步
- `DECISIONS.md`：已定案事項
- `FAILURES.md`：失敗紀錄
- `FINAL_RULES.md`：交付規則

## Recovery & Verification Files
- `CONTEXT_CHECKPOINT.md`：中斷恢復檔（記錄部分成果）
- `DEPENDENCIES.md`：依賴前置檢查
- `TEST_HARNESS.md`：交付前完整驗證
- `ROLLBACK.md`：失敗回滾方案

## Key Directories
- `src/`：主要實作
- `scripts/`：執行腳本
- `configs/`：設定檔
- `outputs/interim/`：中間輸出
- `outputs/final/`：最終交付
- `logs/`：執行日誌

## Entry Points
- `scripts/main.py`：主入口
- `scripts/check.py`：檢查工具
- `src/...`：核心模組

## Read Priority
若時間有限，請依序先讀：
1. CURRENT_TASK.md （了解這輪要做什麼）
2. STATE.md （了解目前進度與下一步）
3. DECISIONS.md （了解已定案事項）
4. FILE_MAP.md （找到相關檔案位置）

## On Re-activation (中斷恢復)
若本輪被中斷過，再加上：
5. CONTEXT_CHECKPOINT.md （了解上次進度）
6. ROLLBACK.md （判斷是否需要回滾）
7. DEPENDENCIES.md （檢查依賴是否齊全）
8. 相關程式檔