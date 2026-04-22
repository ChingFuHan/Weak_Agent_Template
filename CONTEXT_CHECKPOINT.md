# CONTEXT_CHECKPOINT

## Purpose
本檔案在**每次工作被中斷時**更新，記錄所有能加速重啟的上下文。  
新接手的 agent 讀此檔可快速恢復進度而不需從頭開始。

## When to Update
- 工作流程被中斷時（timeout、error、interruption）
- 已完成一個完整的子任務時
- 產生了重要的中間成果時
- 任何需要記住的狀態變化時

---

## Checkpoint Format

### Current Progress Summary
```
上次完成: [最後完成的具體步驟]
完成時間: [時間戳記]
進度百分比: [X%]
```

### Partial Outputs
```
位置 1: [檔案 A] → 用途：[簡述]
位置 2: [檔案 B] → 用途：[簡述]
位置 3: [檔案 C] → 用途：[簡述]
```

### Important Variables / Parameters
```
參數名稱: [值]
參數來源: [從哪裡取得]
參數用途: [下一步用途]
```

### Data Loaded / Processed
```
資料量: [多少筆]
資料格式: [CSV/JSON/...]
儲存位置: [檔案路徑]
```

### Known Issues / Workarounds
```
問題: [遇過的問題]
原因: [為什麼發生]
解決方案: [上次用的解決法]
```

### Safe Rollback Point
```
可以安全回滾到: [哪個步驟]
回滾指令: [執行什麼恢復]
備份位置: [備份檔案在哪]
```

### Next Resume Instructions
```
重啟時首先: [第一件事]
其次: [第二件事]
檢查清單:
  - [ ] 驗證部分成果完整性
  - [ ] 檢查依賴是否就緒
  - [ ] 確認是否需要回滾
```

---

## Example Checkpoint Entry

```
## Checkpoint from 2026-04-23 01:15:00

### Current Progress Summary
上次完成: 成功掃描了 src/ 資料夾，列出全部 Python 檔案
完成時間: 2026-04-23 01:15:00 +08:00
進度百分比: 25%

### Partial Outputs
位置 1: outputs/interim/file_scan.txt → 用途：記錄所有找到的檔案清單
位置 2: outputs/interim/file_structure.json → 用途：檔案樹狀結構
位置 3: outputs/interim/entry_points.md → 用途：找到的主入口檔

### Important Variables / Parameters
scan_path: /repo/src/
file_pattern: *.py
total_files_found: 47
entry_point_found: scripts/main.py

### Data Loaded / Processed
資料量: 47 個 Python 檔案已掃描
資料格式: 純文字列表 + JSON 結構
儲存位置: outputs/interim/

### Known Issues / Workarounds
問題: 某些目錄需要 sudo 權限
原因: 權限不足
解決方案: 用 --skip-permission-denied 旗標重新掃描

### Safe Rollback Point
可以安全回滾到: 掃描前的初始狀態
回滾指令: rm -rf outputs/interim/*
備份位置: outputs/interim 本身已是備份

### Next Resume Instructions
重啟時首先: 檢查 outputs/interim/ 是否完整
其次: 讀取 entry_points.md 確認入口檔
檢查清單:
  - [x] 驗證部分成果完整性
  - [ ] 檢查依賴（Python 3.8+）是否就緒
  - [ ] 確認是否需要回滾（不需要）
```

---

## Important Notes
1. **這不是最終報告** — 最終成果放在 outputs/final/
2. **這是快速恢復工具** — 讓新 agent 不用從頭開始
3. **只記錄必要資訊** — 不要冗長敘述
4. **必須實時更新** — 中斷發生時立即更新，不要事後補
5. **提供明確指引** — 讓新 agent 知道重啟時該做什麼

---

## Update Checklist
每次更新前，確認以下事項：
- [ ] 完成摘要是否清晰（新 agent 一秒看懂進度）
- [ ] 部分成果位置是否準確（新 agent 能找到檔案）
- [ ] 重要參數是否記錄（新 agent 不用重新計算）
- [ ] 回滾方案是否安全（新 agent 能放心執行）
- [ ] 重啟指引是否具體（新 agent 知道該做什麼）
