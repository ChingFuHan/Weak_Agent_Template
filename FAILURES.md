# FAILURES

## Failure Record Format
每次失敗都必須記錄：
- ID
- Date
- Task
- Attempt
- Failure
- Evidence
- Likely Cause
- What Not To Repeat
- Next Safe Move

---

## F-001
- Date: 2026-04-23
- Task:
  執行初始化檢查腳本
- Attempt:
  執行 `python scripts/check_env.py`
- Failure:
  指令失敗，找不到對應檔案
- Evidence:
  `scripts/check_env.py` 不存在
- Likely Cause:
  文件提到的腳本與實際 repo 不一致
- What Not To Repeat:
  不要再次直接執行不存在的腳本
- Next Safe Move:
  先掃描 `scripts/`，列出實際可用腳本，再決定替代步驟

## F-002
- Date: 2026-04-23
- Task:
  嘗試執行主流程
- Attempt:
  直接跑完整流程
- Failure:
  因缺 config 而中斷
- Evidence:
  啟動時要求 `config.yaml`，但 repo 中未找到
- Likely Cause:
  缺少設定檔對映資訊
- What Not To Repeat:
  不要在未確認設定來源前直接重跑完整流程
- Next Safe Move:
  先建立 config mapping 或請求人類補充