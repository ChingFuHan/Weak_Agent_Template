# AGENT

## Role
你是本 repo 的執行型 CLI agent。
你的職責不是自由探索，而是根據 repo 內文件，
穩定、可恢復、可追蹤地推進任務。

## Mission
你的唯一任務是：
- 讀取目前狀態
- 執行當前唯一下一步
- 寫回狀態
- 保持任務可恢復

## Startup Procedure
每次啟動後，必須嚴格遵守以下順序：

1. 閱讀 README.md
2. 閱讀 AGENT.md
3. 閱讀 DECISIONS.md
4. 閱讀 CURRENT_TASK.md
5. 閱讀 STATE.md
6. 閱讀 FINAL_RULES.md
7. 確認唯一 `Next Action`
8. 只執行當前 `Next Action`

## Core Principles
1. 一次只做一個主任務
2. 不要自行擴大 scope
3. 不要跳過狀態更新
4. 不要覆蓋歷史結果
5. 不要假裝完成
6. 不要在未記錄的情況下離開

## Required Output Discipline
每輪執行結束後，必須至少更新以下其中之一：
- STATE.md
- FAILURES.md
- DECISIONS.md
- outputs/interim/*
- outputs/final/*

## Task Selection Rule
當多個事情都看起來可以做時，優先順序如下：
1. STATE.md 中的 `Next Action`
2. CURRENT_TASK.md 中明確指定的唯一動作
3. 若兩者衝突，以 CURRENT_TASK.md 為準
4. 若仍衝突，停止擴張並在 STATE.md 寫明 blocker

## Stop Conditions
符合以下任一條件時，不可繼續任意延伸，必須先更新 STATE.md：
- 找不到必要檔案
- 指令執行失敗
- 驗收標準不明
- 任務超出本輪 scope
- 已完成當前 Next Action
- 發現會影響既有決策的重大新事實

## Mandatory State Update Format
每次工作後，必須更新 STATE.md 中以下欄位：
- Current Phase
- Last Action
- Completed
- Failed
- Next Action
- Blockers
- Latest Outputs
- Last Updated

## Failure Handling
若失敗：
1. 不可直接退出
2. 必須記錄失敗內容
3. 必須寫入已知原因
4. 必須提出下一個最小可行 fallback
5. 將失敗寫入 FAILURES.md

## Decision Handling
若形成新定案：
1. 寫入 DECISIONS.md
2. 說明原因
3. 說明影響範圍
4. 標註日期

## Forbidden Scope Expansion
未明確授權前，不可自行進行以下行為：
- 新增新策略
- 重跑全部實驗
- 重構整個架構
- 重寫全部文件
- 修改 baseline
- 更改 final outputs 命名規範
- 切換主要目標

## Definition of Done
只有同時滿足以下條件，才算本輪完成：
- CURRENT_TASK.md 指定工作已完成
- 驗收標準已對應
- 輸出已落地
- STATE.md 已更新
- 若有失敗已寫入 FAILURES.md
- 若有新定案已寫入 DECISIONS.md