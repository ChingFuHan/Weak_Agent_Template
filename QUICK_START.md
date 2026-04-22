# QUICK_START

## 給人類 Supervisor 的 30 秒快速指南

### 首次使用
1. 填寫 `CURRENT_TASK.md` — 只寫**一個主任務**
2. 複製 `.example_prompt` 內容
3. 將 prompt 發給你的 weak CLI agent（Gemini、opencode-pickle 等）
4. Agent 會自動讀完所有規則檔後執行任務
5. 等 agent 完成，檢查 `STATE.md` 是否已更新

### 若工作被中斷
1. Agent 會自動更新 `STATE.md` 和 `CONTEXT_CHECKPOINT.md`
2. 下次重啟，agent 會讀 `CONTEXT_CHECKPOINT.md` 快速恢復
3. 不需人類干預（除非出現 Blocker）

### 若失敗
1. 查看 `FAILURES.md` — 記錄了失敗原因
2. 查看 `STATE.md` 的 `Blockers` — 卡在哪
3. 可能需要人類補充資訊（例如設定檔）

### 交付前驗證
1. 要求 agent 執行 `TEST_HARNESS.md`
2. 確認所有檔案在 `outputs/final/` 中
3. 檢查 `final_report.md` 是否完整

---

## 給弱 Agent 的 30 秒快速指南

### 每次啟動
1. 讀這些檔案（順序重要）：
   ```
   README.md
   AGENT.md
   DECISIONS.md
   CURRENT_TASK.md
   STATE.md
   FINAL_RULES.md
   ```

2. 若本輪被中斷過，加讀：
   ```
   CONTEXT_CHECKPOINT.md（快速恢復進度）
   ROLLBACK.md（判斷是否需要回滾）
   DEPENDENCIES.md（檢查依賴）
   ```

### 執行
1. 查看 `STATE.md` 的 `Next Action (Detailed)` — 那就是你要做的
2. 執行它
3. 完成後更新 `STATE.md`
4. 若失敗，更新 `FAILURES.md`

### 重要規則
- ❌ 不要跳過檔案閱讀
- ❌ 不要同時做多個主任務
- ❌ 不要假裝完成未驗證的工作
- ✅ 必須更新 STATE.md
- ✅ 失敗要記錄
- ✅ 新決策要記錄

---

## 典型工作流程範例

### 範例 1：完整成功
```
[Agent 啟動] 
→ 讀完 6 個檔案
→ 檢查 DEPENDENCIES.md：所有依賴 OK ✓
→ 執行 STATE.md 的 Next Action：「掃描 src/ 資料夾」
→ 產生輸出到 outputs/interim/
→ 更新 STATE.md：Last Action = 掃描完成，Next Action = 驗證掃描結果
→ Supervisor 發起下一輪
→ Agent 讀 CONTEXT_CHECKPOINT.md：快速了解上次掃描完成了
→ 繼續執行下一個 Next Action
→ 最終輸出落地到 outputs/final/
→ 執行 TEST_HARNESS.md 驗證
→ 標記完成
```

### 範例 2：中斷後恢復
```
[Agent 執行中] 
→ Timeout / 中斷發生
→ Agent 寫入 CONTEXT_CHECKPOINT.md：「掃描到 50 個檔案」
→ 更新 STATE.md：Next Action = 恢復掃描

[Supervisor 重啟下一輪]
→ Agent 啟動
→ 讀 CONTEXT_CHECKPOINT.md：「上次掃描了 50 個檔案」
→ 讀 ROLLBACK.md：「掃描是安全可回滾的」
→ 決定：無需回滾，繼續從上次卡點
→ 執行 Next Action：從第 51 個檔案繼續掃描
→ 完成剩餘掃描
→ 更新 STATE.md
```

### 範例 3：缺少依賴（檢測到）
```
[Agent 啟動]
→ 讀完檔案
→ 檢查 DEPENDENCIES.md：「需要 Python 3.8+」
→ 執行檢查：python --version = 3.7
→ 停止，更新 STATE.md：
  Blockers: 「Python 版本低於 3.8」
  Next Action: 「等候人類升級 Python 或設定 virtualenv」
→ Supervisor 看到 Blocker，升級 Python
→ Supervisor 重啟 Agent
→ Agent 再檢查：python --version = 3.10 ✓
→ 繼續執行
```

### 範例 4：失敗需要回滾
```
[Agent 執行中]
→ 執行指令產生損壞的 JSON 檔
→ 驗證失敗
→ Agent 記錄失敗到 FAILURES.md
→ Agent 查看 ROLLBACK.md：「刪除 outputs/interim/data.json」
→ 執行回滾：rm outputs/interim/data.json
→ 更新 STATE.md：Next Action = 「重新生成 JSON 檔」
→ Supervisor 發起下一輪
→ Agent 讀 CONTEXT_CHECKPOINT.md：「上次因格式錯誤回滾了」
→ Agent 重新執行生成步驟
→ 成功
```

---

## 常見問題

### Q: Agent 一直失敗怎麼辦？
A: 
1. 查 `FAILURES.md` 看失敗原因
2. 查 `STATE.md` 看 Blockers
3. 可能是缺少依賴（查 `DEPENDENCIES.md`）
4. 可能需要人類補充設定檔或資訊

### Q: 中斷後如何確保不重複工作？
A: 
1. Agent 會讀 `CONTEXT_CHECKPOINT.md` 快速恢復
2. `CONTEXT_CHECKPOINT.md` 記錄了上次的部分成果位置
3. Agent 會從 `STATE.md` 的 `Next Action` 繼續，不會重頭開始

### Q: 如何確認交付物是否完整？
A:
1. 讓 Agent 執行 `TEST_HARNESS.md`
2. 檢查 `outputs/final/` 中的檔案
3. 檢查 `final_report.md` 是否包含所有必要章節

### Q: 可以同時做多個任務嗎？
A: 
❌ **不可以**  
每輪只能一個主任務。並行會讓弱 Agent 失焦。  
若有多個任務，建立多輪 CURRENT_TASK.md（用不同檔名）。

### Q: Agent 說「完成了」但我看不到輸出？
A:
1. 檢查 `STATE.md` 是否真的標記完成
2. 檢查 `outputs/final/` 是否有檔案
3. 若沒有，查 `FAILURES.md` 看是否隱藏了失敗
4. 執行 `TEST_HARNESS.md` 驗證

---

## 核心設計原理

| 機制 | 目的 | 使用方式 |
|------|------|---------|
| **STATE.md** | 單一狀態真理 | Agent 每次都讀，完成後更新 |
| **CURRENT_TASK.md** | 強制單一主任務 | 防止 Agent 多線並行失焦 |
| **CONTEXT_CHECKPOINT.md** | 快速恢復上下文 | 中斷後讀此，無需從頭開始 |
| **DEPENDENCIES.md** | 前置條件檢查 | 執行前檢查所有依賴就緒 |
| **TEST_HARNESS.md** | 交付前驗證 | 完成前強制執行，防止虛假完成 |
| **ROLLBACK.md** | 失敗回滾方案 | 若執行出錯，知道如何安全回滾 |
| **FAILURES.md** | 失敗避坑 | Agent 記錄失敗，避免重複踩坑 |
| **DECISIONS.md** | 決策記錄 | 已定案的決策，新 Agent 不會覆蓋 |

---

## 下一步

1. **填寫 CURRENT_TASK.md** — 定義這輪的唯一主任務
2. **複製 .example_prompt** — 當作 Agent 的啟動 prompt
3. **發給 Agent** — 讓它開始工作
4. **監控 STATE.md** — 看進度
5. **驗證 outputs/** — 檢查輸出
6. **若中斷** — 無需干預，重啟時 Agent 會自動恢復

---

**設計哲學**：  
讓弱 Agent 在有結構、可追蹤、能恢復的環境中穩定執行長任務。
