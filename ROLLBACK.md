# ROLLBACK

## Purpose
若某一步執行失敗或產生不預期的結果，本檔案提供**安全的回滾方案**。  
避免 agent 陷入無法復原的狀態。

---

## Rollback Principle

### When to Rollback
- 指令執行異常，產生損壞資料
- 中間輸出格式不符預期
- 狀態檔被錯誤修改
- 需要重新嘗試前一步

### When NOT to Rollback
- 工作正常進行中（只是還沒完成）
- 輸出符合預期，只是進度較慢
- 只是想重新開始（直接執行新一輪即可）

---

## Safe Rollback Checklist

執行回滾前：

- [ ] 確認需要回滾的具體原因
- [ ] 已確認回滾不會丟失重要資料
- [ ] 已備份重要狀態檔
- [ ] 了解回滾後的「下一步是什麼」
- [ ] 已在 STATE.md 或 CONTEXT_CHECKPOINT.md 記錄回滾事實

---

## Current Rollback Scenarios

### Scenario 0: First Run (Not Yet Attempted)
若還未執行任何實際工作，可直接開始新一輪。

**回滾步驟**: 無需回滾
**預期結果**: 從 STATE.md 的 Next Action 開始

---

### Scenario 1: Partial File Scan (Safe to Rollback)
若在掃描檔案時中斷，可以安全回滾。

**狀況**:
- 已執行：`python scripts/scan.py`
- 產生了：`outputs/interim/file_scan.txt`
- 但結果不完整或格式有誤

**回滾指令**:
```bash
# 1. 刪除不完整的掃描結果
rm -f outputs/interim/file_scan.txt
rm -f outputs/interim/file_structure.json

# 2. 確認刪除成功
ls -la outputs/interim/
# 預期：file_scan.txt 不存在

# 3. 復原 STATE.md
# 將 STATE.md 的 Last Action 改回上一步
# 將 In Progress 改回 Pending
```

**預期結果**: 回滾後如同未執行過掃描

**下一步**: 重新執行掃描

---

### Scenario 2: Config File Error (Moderate Complexity)
若載入設定檔時出錯。

**狀況**:
- 已執行：`python scripts/load_config.py`
- 錯誤：ConfigError: Invalid format
- 中間狀態：設定被部分載入

**回滾指令**:
```bash
# 1. 確認原始設定檔是否被修改
diff configs/config.yaml.backup configs/config.yaml
# 若有差異，從備份恢復
cp configs/config.yaml.backup configs/config.yaml

# 2. 清除任何部分的快取或臨時檔案
rm -f .config_cache
rm -f outputs/interim/config_*.json

# 3. 驗證設定檔完整性
python -c "import yaml; yaml.safe_load(open('configs/config.yaml'))"
# 預期：無錯誤
```

**預期結果**: 設定檔恢復到已知良好狀態

**下一步**: 檢查設定檔格式，或要求人類補充

---

### Scenario 3: State File Corruption (Carefully Execute)
若 STATE.md 或其他重要狀態檔被誤修改。

**狀況**:
- 某個 agent 誤改了 STATE.md
- Next Action 變成不可執行的內容
- 無法判斷現在應該做什麼

**回滾指令**:
```bash
# 1. 檢查 Git 歷史（若有版本控制）
git log --oneline STATE.md | head -5

# 2. 恢復到最後一個已知良好版本
git checkout HEAD~1 STATE.md

# 或如果沒有 git，從備份恢復
cp STATE.md.backup STATE.md

# 3. 驗證恢復
cat STATE.md | head -20
# 確認 Next Action 是合理的
```

**預期結果**: STATE.md 恢復到已知良好狀態

**下一步**: 按 STATE.md 的 Next Action 繼續

---

### Scenario 4: Partial Database Corruption (Advanced)
若產生的輸出檔案格式損壞，無法繼續處理。

**狀況**:
- 已產生：`outputs/interim/data.json`
- 問題：JSON 格式不合法（缺少括號等）
- 無法被後續步驟讀取

**回滾指令**:
```bash
# 1. 檢查檔案是否確實損壞
python -c "import json; json.load(open('outputs/interim/data.json'))" 2>&1
# 如果有 JSONDecodeError，確認損壞

# 2. 從備份恢復（若有）
[ -f outputs/interim/data.json.backup ] && cp outputs/interim/data.json.backup outputs/interim/data.json

# 3. 若無備份，刪除損壞檔案，重新生成
rm -f outputs/interim/data.json

# 4. 驗證
ls -lah outputs/interim/
```

**預期結果**: 損壞檔案被移除或從備份恢復

**下一步**: 重新執行生成該檔案的步驟

---

## Generic Rollback Flow

若上述場景都不適用，使用通用回滾流程：

### Step 1: Identify What Went Wrong
```bash
# 查看最後的錯誤訊息
tail -50 logs/*.log
# 或查看 FAILURES.md
tail -20 FAILURES.md
```

### Step 2: Identify What to Rollback
```bash
# 查看最後修改的檔案
ls -lt outputs/interim/ | head -10
ls -lt . | head -10
```

### Step 3: Backup Current State
```bash
# 在執行回滾前，先備份目前狀態
mkdir -p rollback_backup_$(date +%s)
cp outputs/interim/* rollback_backup_*/
cp STATE.md rollback_backup_*/STATE.md.bak
cp FAILURES.md rollback_backup_*/FAILURES.md.bak
```

### Step 4: Execute Rollback
```bash
# 根據問題刪除受損檔案
rm -f [受損檔案]

# 或從備份恢復
cp [檔案].backup [檔案]

# 驗證
ls -la [位置]
```

### Step 5: Update Documentation
```bash
# 更新 STATE.md
# - Last Action: 改為已驗證的上一步
# - In Progress: 清空
# - Completed: 移除被回滾的步驟（若有）
# - Next Action: 設為回滾後應做的步驟

# 記錄回滾事實到 FAILURES.md
echo "
## F-XXX
- Date: $(date -u)
- Task: [任務名]
- Attempt: [嘗試內容]
- Failure: [失敗內容]
- Recovery: 已執行回滾，參考 ROLLBACK.md
- Next Safe Move: [下一步是什麼]
" >> FAILURES.md
```

### Step 6: Verify Rollback Success
```bash
# 確認回滾後的狀態
cat STATE.md | grep "Next Action"
# 預期：Next Action 是合理、可執行的

# 確認受損檔案已移除或恢復
ls -la [位置]

# 確認沒有其他副作用
git status  # 若有版本控制
```

---

## Rollback Prevention Best Practices

### For Weak Agents
1. **Before Each Step**: 備份重要狀態檔
2. **During Execution**: 產生中間輸出到 `outputs/interim/`
3. **On Error**: 立即停止，不要繼續嘗試
4. **Documentation**: 更新 CONTEXT_CHECKPOINT.md

### For Human Supervisors
1. **Monitor Execution**: 定期檢查 outputs/ 的變化
2. **Verify Outputs**: 每輪結束後檢查 TEST_HARNESS.md
3. **Keep Backups**: 重要檔案備份
4. **Review STATE.md**: 確認 Next Action 合理

---

## Dangerous Operations (Do NOT Rollback)

以下操作請勿回滾，即使看起來有問題：

- ❌ 不要刪除 `outputs/final/` 中的任何檔案
  - 最終輸出一旦交付，不可更改
  - 如需修改，應新建新一輪任務

- ❌ 不要修改已定案的 DECISIONS.md
  - 若決策錯誤，應新增新決策而非刪除舊決策
  - 保留完整決策歷史

- ❌ 不要隨意修改 FAILURES.md
  - 失敗記錄是 agent 學習的基礎
  - 添加新記錄可以，不要刪除舊記錄

- ❌ 不要嘗試「偽造」成功
  - 若回滾後仍無法成功，應記錄為失敗
  - 不可虛假宣稱完成

---

## After Successful Rollback

回滾成功後：

1. **更新 STATE.md**
   ```
   Last Action: [回滾之前的安全狀態]
   Next Action: [明確的下一步]
   Fallback: [若仍失敗的備用方案]
   ```

2. **記錄在 CONTEXT_CHECKPOINT.md**
   ```
   回滾事實: 執行了回滾操作
   原因: [為什麼需要回滾]
   恢復點: [回滾到的狀態]
   ```

3. **不要立即重試**
   - 等待下一輪 agent 啟動
   - 讀完所有檔案後再決定是否重試
   - 可能需要人類介入

---

## When Rollback is Not Enough

若即使回滾也無法解決問題：

1. **記錄失敗** → FAILURES.md
2. **設定 Blocker** → STATE.md
3. **尋求人類協助** → 更新 STATE.md 的 "Required Human Attention"
4. **不要無限重試** → 最多嘗試 3 次，之後停止

---

## Rollback Audit Trail

每次回滾都應在 ROLLBACK_LOG.txt 中記錄：

```
[2026-04-23 01:45:00] 執行回滾：刪除損壞的 file_scan.txt
[2026-04-23 01:45:15] 驗證：outputs/interim/file_scan.txt 不存在 ✓
[2026-04-23 01:45:20] STATE.md 已更新
[2026-04-23 01:45:25] 回滾完成，Next Action: 重新執行掃描
```

查看完整回滾歷史：
```bash
cat ROLLBACK_LOG.txt
```

---

## Rollback Checklist Template

```
[ ] 確認需要回滾的原因
[ ] 已備份當前狀態到 rollback_backup_*/
[ ] 已識別需要刪除/恢復的檔案
[ ] 已執行回滾指令
[ ] 已驗證回滾成功
[ ] 已更新 STATE.md
[ ] 已記錄在 FAILURES.md 或 CONTEXT_CHECKPOINT.md
[ ] 已不帶任何負面預設的等待下一輪
```
