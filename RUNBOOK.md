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
5. 只接著做 Next Action