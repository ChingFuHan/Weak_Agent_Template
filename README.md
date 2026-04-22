# README

## Project Name
Long-task friendly agent workspace

## Project Goal
本專案的目標是讓弱 CLI agent 能在本 repo 中持續執行長任務，
即使中途中斷，也能透過狀態檔與工作流程檔恢復進度。

## Primary Objective
本 repo 目前主線目標：
- 完成指定任務
- 保留中斷恢復能力
- 所有行為可追蹤
- 避免重複踩坑
- 最終輸出集中整理

## What This Repo Is Not
本 repo 不是：
- 任意試驗場
- 無限制重構場
- 想到什麼就做什麼的地方
- 可以隨意覆蓋歷史結果的地方

## Required Reading Order
每次啟動 agent 後，必須先依序閱讀：
1. README.md
2. AGENT.md
3. DECISIONS.md
4. CURRENT_TASK.md
5. STATE.md
6. FINAL_RULES.md

## Required Reading on Re-activation (中斷恢復)
若本輪被中斷後重啟，還需額外閱讀：
7. CONTEXT_CHECKPOINT.md （快速了解上次進度）
8. ROLLBACK.md （判斷是否需要回滾）
9. DEPENDENCIES.md （確認依賴是否就緒）

## Main Working Directories
- `src/`：主要程式碼
- `scripts/`：可執行腳本
- `configs/`：設定檔
- `outputs/interim/`：中間輸出
- `outputs/final/`：最終輸出
- `logs/`：執行記錄
- `rollback_backup_*/`：回滾備份（自動生成）

## Core State & Documentation Files
- `STATE.md`：目前狀態與下一步（最重要）
- `CURRENT_TASK.md`：本輪唯一任務
- `CONTEXT_CHECKPOINT.md`：中斷恢復上下文
- `DEPENDENCIES.md`：依賴檢查清單
- `TEST_HARNESS.md`：交付前驗證步驟
- `ROLLBACK.md`：失敗回滾方案

## Rules of Engagement
- 先理解目前任務，再動手
- 每次只做一個主任務
- 若中途中斷，必須更新 STATE.md
- 若嘗試失敗，必須更新 FAILURES.md
- 若有新結論定案，必須更新 DECISIONS.md
- 不可假裝完成未實際完成的工作

## Definition of Useful Progress
以下才算有效進展：
- 產生可驗證輸出
- 寫入明確狀態
- 降低下一次接手成本
- 排除一個具體 blocker
- 將任務向驗收標準推進

## Forbidden Behavior
- 不可自行擴大任務範圍
- 不可跳過狀態更新
- 不可重複已標記失敗的方向，除非有新證據
- 不可未經記錄就修改核心決策