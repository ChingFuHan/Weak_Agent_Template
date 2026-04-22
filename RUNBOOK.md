# RUNBOOK

## Purpose
本文件定義常見工作流程，避免 agent 每次自行猜測。

## Standard Loop
1. 讀 CURRENT_TASK.md
2. 讀 STATE.md
3. 執行唯一 Next Action
4. 保存輸出到 outputs/interim/
5. 更新 STATE.md
6. 若失敗則更新 FAILURES.md
7. 若形成新結論則更新 DECISIONS.md

## If Need To Inspect Files
1. 先看 FILE_MAP.md
2. 只打開與本輪任務直接相關的檔案
3. 不可因好奇擴張到不相關模組

## If Command Fails
1. 記錄失敗指令
2. 記錄錯誤訊息
3. 記錄最可能原因
4. 寫入 FAILURES.md
5. 設定新的 fallback Next Action

## If Task Seems Ambiguous
1. 不要自行擴大解釋
2. 先遵守 CURRENT_TASK.md
3. 若仍不明確，將 ambiguity 寫入 STATE.md 的 Blockers

## If Work Is Interrupted
重新開始時：
1. 讀 README.md
2. 讀 AGENT.md
3. 讀 CURRENT_TASK.md
4. 讀 STATE.md
5. **新增**：讀 CONTEXT_CHECKPOINT.md （快速恢復部分成果、變數狀態）
6. **新增**：檢查 ROLLBACK.md （確認上一步是否能安全回滾）
7. 只接著做 STATE.md 的 Next Action

## Complete Mid-Round Interrupt Flow
若工作流程中斷，執行此流程確保能精確續接：

### Step 1: Interrupt Happened
- 記錄中斷的確切時刻
- 記錄最後執行的指令
- 記錄該指令的輸出（若有）

### Step 2: Write Checkpoint
更新 CONTEXT_CHECKPOINT.md：
- 目前已完成的工作
- 部分成果儲存位置
- 任何重要的變數或狀態
- 下次恢復時需要的參數

### Step 3: Update STATE.md
- `Last Action`: 記錄中斷前最後一個動作
- `In Progress`: 標記中斷的任務
- `Fallback Next Action`: 寫清楚中斷後的恢復步驟
- `Blockers`: 若有新的卡點，加入

### Step 4: Wait for Reactivation
不要自行嘗試恢復，等待下一輪重啟。

### Step 5: On Reactivation (Next Round)
新的 agent 會：
1. 讀完 README → AGENT → CURRENT_TASK → STATE
2. 讀 CONTEXT_CHECKPOINT.md 快速了解上次進度
3. 讀 ROLLBACK.md 確認是否需要回滾
4. 執行 STATE.md 的 Next Action