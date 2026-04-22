# FILE_MAP

## Important Files
- `README.md`：專案總覽
- `AGENT.md`：agent 工作規範
- `CURRENT_TASK.md`：本輪唯一任務
- `STATE.md`：目前狀態與下一步
- `DECISIONS.md`：已定案事項
- `FAILURES.md`：失敗紀錄
- `FINAL_RULES.md`：交付規則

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
1. CURRENT_TASK.md
2. STATE.md
3. DECISIONS.md
4. FILE_MAP.md
5. 相關程式檔