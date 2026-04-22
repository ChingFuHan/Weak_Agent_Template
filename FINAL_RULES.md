# FINAL_RULES

## Final Delivery Principle
所有最終交付內容，必須集中、可檢查、可審閱、可追溯。

## Final Output Location
所有最終交付物只能放在：
- `outputs/final/`

## Interim Output Location
所有中間輸出只能放在：
- `outputs/interim/`

## Required Final Deliverables
除非 CURRENT_TASK.md 明確另有規定，否則最終至少要有：
- `outputs/final/final_report.md`
- `outputs/final/summary.csv`
- `outputs/final/manifest.txt`

## Naming Rules
- 檔名需穩定、可預測
- 不可使用模糊名稱，例如 `result_new_final_v2_ok.csv`
- 優先使用：
  - `final_report.md`
  - `summary.csv`
  - `errors.csv`
  - `manifest.txt`

## Manifest Requirements
`manifest.txt` 必須列出：
- 所有最終檔案
- 每個檔案用途
- 生成時間
- 依賴來源

## Minimum Final Report Contents
`final_report.md` 至少要包含：
1. 本輪任務目標
2. 實際完成事項
3. 未完成事項
4. 失敗與 blocker
5. 最終輸出清單
6. 建議下一步

## Forbidden Final Delivery Behavior
- 不可只改 code 不交付輸出
- 不可把最終檔案散落在各子資料夾
- 不可用模糊命名掩蓋內容
- 不可不更新 STATE.md 就宣稱完成

## Pre-Delivery Verification
交付前必須執行 TEST_HARNESS.md 中的所有驗證步驟：
- [ ] 所有檔案是否存在
- [ ] 所有檔案格式是否合法
- [ ] 所有檔案內容是否符合預期
- [ ] manifest.txt 是否完整列出所有交付物
- [ ] final_report.md 是否包含所有必要欄位