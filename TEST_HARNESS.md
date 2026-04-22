# TEST_HARNESS

## Purpose
本檔案定義交付前**必須執行**的所有驗證步驟。  
agent 不可以在未執行完整驗證的情況下宣稱「完成」。

---

## Pre-Delivery Verification Stages

### Stage 0: Sanity Check
交付前第一步驟 — 確認基本狀況

**檢查清單**:
```bash
# 1. 檢查最終輸出目錄是否存在
[ -d outputs/final ] && echo "✓ outputs/final 存在" || echo "✗ 缺少 outputs/final"

# 2. 檢查最終輸出不為空
[ "$(ls -A outputs/final)" ] && echo "✓ 有輸出檔案" || echo "✗ outputs/final 為空"

# 3. 檢查 STATE.md 是否已更新
grep -q "2026-04-" STATE.md && echo "✓ STATE.md 已更新" || echo "✗ STATE.md 未更新"

# 4. 檢查是否有中間輸出
[ "$(ls -A outputs/interim)" ] && echo "✓ 有中間成果" || echo "⚠ 中間成果為空（可能正常）"
```

**預期結果**:
- ✓ outputs/final 存在
- ✓ 有輸出檔案
- ✓ STATE.md 已更新
- ⚠ 中間成果 （可選）

---

### Stage 1: File Existence Verification

**驗證所有預期的最終交付檔案是否存在**

```bash
# 1. 檢查 final_report.md
[ -f outputs/final/final_report.md ] && echo "✓ final_report.md 存在" || echo "✗ 缺少 final_report.md"

# 2. 檢查 summary.csv
[ -f outputs/final/summary.csv ] && echo "✓ summary.csv 存在" || echo "✗ 缺少 summary.csv"

# 3. 檢查 manifest.txt
[ -f outputs/final/manifest.txt ] && echo "✓ manifest.txt 存在" || echo "✗ 缺少 manifest.txt"

# 4. 列出所有最終檔案
ls -lah outputs/final/
```

**預期結果**:
- ✓ 全部檔案存在
- 檔案大小 > 0 （非空）

**如果失敗**:
1. 停止交付流程
2. 記錄缺失的檔案
3. 更新 STATE.md：設定 Blocker
4. 不要假裝檔案存在

---

### Stage 2: File Format Validation

**驗證每個檔案的格式是否合法**

#### 2.1 Markdown Format
```bash
# 驗證 final_report.md
head -20 outputs/final/final_report.md
# 預期：以 # 開頭的標題，有合理的結構

# 檢查 Markdown 語法（若有工具）
npm install -g markdown-link-check  # 可選
markdown-link-check outputs/final/final_report.md
```

**預期結果**:
- 檔案不為空
- 有適當的 Markdown 結構（# 標題、## 小節等）
- 沒有明顯的格式錯誤

#### 2.2 CSV Format
```bash
# 驗證 summary.csv
head -5 outputs/final/summary.csv
# 預期：第一行是欄位名，後續都是資料行

# 檢查 CSV 語法
python -c "
import csv
with open('outputs/final/summary.csv') as f:
    reader = csv.DictReader(f)
    rows = list(reader)
    print(f'✓ CSV 格式合法，共 {len(rows)} 筆資料')
" 2>/dev/null || echo "✗ CSV 格式有誤"
```

**預期結果**:
- 檔案能被正確解析為 CSV
- 至少有 1 欄（column）
- 至少有 1 筆資料

#### 2.3 Text/Manifest Format
```bash
# 驗證 manifest.txt
head -10 outputs/final/manifest.txt
# 預期：列出各個檔案名稱

wc -l outputs/final/manifest.txt
# 預期：至少 5 行以上
```

**預期結果**:
- 檔案非空
- 有適當的列表結構
- 能清晰識別各檔案

---

### Stage 3: Content Validation

**驗證每個檔案的內容是否符合需求**

#### 3.1 final_report.md Must Contain
```bash
# 驗證 final_report.md 包含必要欄位
echo "檢查 final_report.md 內容..."

# 檢查是否有各個必要章節
grep -q "## 本輪任務目標\|# 任務目標" outputs/final/final_report.md && echo "✓ 有任務目標" || echo "✗ 缺少任務目標"
grep -q "## 實際完成事項\|# 完成事項" outputs/final/final_report.md && echo "✓ 有完成事項" || echo "✗ 缺少完成事項"
grep -q "## 未完成事項\|# 未完成事項" outputs/final/final_report.md && echo "✓ 有未完成事項" || echo "✗ 缺少未完成事項"
grep -q "## 失敗與 Blocker\|# 失敗" outputs/final/final_report.md && echo "✓ 有失敗記錄" || echo "✗ 缺少失敗記錄"
grep -q "## 最終輸出清單\|# 輸出清單" outputs/final/final_report.md && echo "✓ 有輸出清單" || echo "✗ 缺少輸出清單"
grep -q "## 建議下一步\|# 下一步" outputs/final/final_report.md && echo "✓ 有下一步建議" || echo "✗ 缺少下一步建議"
```

**預期結果**:
- ✓ 所有必要章節都出現
- 內容不是虛假或占位符

#### 3.2 summary.csv Must Contain
```bash
# 驗證 summary.csv 有適當的資料
echo "檢查 summary.csv 內容..."

# 顯示前幾行
head -10 outputs/final/summary.csv

# 檢查行數（至少 2 行：header + 1 data row）
lines=$(wc -l < outputs/final/summary.csv)
[ "$lines" -ge 2 ] && echo "✓ 有實際資料（$lines 行）" || echo "✗ 資料不足（僅 $lines 行）"

# 檢查是否有空欄位（警告）
grep ",,\|,$" outputs/final/summary.csv && echo "⚠ 有空欄位" || echo "✓ 沒有明顯空欄位"
```

**預期結果**:
- CSV 至少有 2 行（header + 1 data row）
- 沒有大量空欄位
- 資料看起來合理

#### 3.3 manifest.txt Must Contain
```bash
# 驗證 manifest.txt 列出所有交付物
echo "檢查 manifest.txt 內容..."

# 檢查是否列出各個最終檔案
echo "清單中提及的檔案："
grep -E "^[a-zA-Z]" outputs/final/manifest.txt | head -10

# 驗證清單是否包含本身
grep -q "manifest.txt\|本檔案" outputs/final/manifest.txt && echo "✓ 清單自我參考" || echo "⚠ 清單未自我參考"
```

**預期結果**:
- 清單列出了 final_report.md、summary.csv 等檔案
- 有生成時間戳記
- 有依賴來源說明

---

### Stage 4: Data Integrity Check

**驗證資料是否完整、一致、無虛假**

```bash
# 1. 檢查 final_report.md 是否有虛假語言
# （如「已完成」但 summary.csv 顯示失敗）
echo "檢查資料一致性..."

# 2. 比對 summary.csv 中的計數與 final_report.md 是否一致
report_count=$(grep -c "✓\|完成" outputs/final/final_report.md 2>/dev/null || echo "0")
csv_count=$(wc -l < outputs/final/summary.csv)
echo "Report 提及完成數: $report_count"
echo "CSV 資料行數: $csv_count"

# 3. 檢查是否有明顯的虛假內容
grep -i "TODO\|FIXME\|待補充\|fake\|placeholder" outputs/final/final_report.md && echo "⚠ 發現占位符內容" || echo "✓ 沒有明顯占位符"
```

**預期結果**:
- 檔案間的資料一致
- 沒有明顯的虛假或占位符內容
- 所有宣稱已驗證

---

### Stage 5: Compliance Check

**驗證是否遵守本 repo 的交付規範**

```bash
echo "檢查規範遵循..."

# 1. STATE.md 是否已更新
grep -q "2026-04" STATE.md && echo "✓ STATE.md 已更新" || echo "✗ STATE.md 未更新"

# 2. CURRENT_TASK.md 是否標記為完成
grep -q "^task_status: done\|Task Status.*done" CURRENT_TASK.md && echo "✓ CURRENT_TASK.md 已標記完成" || echo "⚠ CURRENT_TASK.md 未標記完成"

# 3. 輸出是否只在 outputs/final/（不散落）
find outputs/ -type f ! -path "outputs/final/*" ! -path "outputs/interim/*" && echo "⚠ 有輸出散落在其他位置" || echo "✓ 輸出位置正確"

# 4. 檔案名稱是否穩定、可預測（不是 result_v2_final_ok.csv）
ls outputs/final/ | grep -E "v[0-9]+|final|new|ok" && echo "⚠ 檔案名稱可能過於模糊" || echo "✓ 檔案名稱穩定"
```

**預期結果**:
- ✓ STATE.md 已更新
- ✓ CURRENT_TASK.md 已標記
- ✓ 輸出集中於 outputs/final/
- ✓ 檔案名稱穩定、清晰

---

## Full Verification Script

```bash
#!/bin/bash
echo "=========================================="
echo "完整交付前驗證"
echo "=========================================="

# Stage 0
echo ""
echo "Stage 0: 基本檢查..."
[ -d outputs/final ] && echo "✓ outputs/final 存在" || { echo "✗ 失敗"; exit 1; }
[ "$(ls -A outputs/final)" ] && echo "✓ 有輸出" || { echo "✗ 失敗"; exit 1; }

# Stage 1
echo ""
echo "Stage 1: 檔案是否存在..."
[ -f outputs/final/final_report.md ] && echo "✓ final_report.md" || echo "✗ final_report.md 缺失"
[ -f outputs/final/summary.csv ] && echo "✓ summary.csv" || echo "✗ summary.csv 缺失"
[ -f outputs/final/manifest.txt ] && echo "✓ manifest.txt" || echo "✗ manifest.txt 缺失"

# Stage 2
echo ""
echo "Stage 2: 格式驗證..."
[ $(wc -l < outputs/final/final_report.md) -gt 5 ] && echo "✓ final_report 有內容" || echo "✗ final_report 為空"
python -c "import csv; list(csv.DictReader(open('outputs/final/summary.csv')))" 2>/dev/null && echo "✓ summary.csv 格式正確" || echo "✗ summary.csv 格式有誤"

# Stage 3
echo ""
echo "Stage 3: 內容檢查..."
grep -q "任務\|完成\|失敗" outputs/final/final_report.md && echo "✓ final_report 有實質內容" || echo "✗ final_report 內容不足"

# Stage 4
echo ""
echo "Stage 4: 資料完整性..."
grep -qi "todo\|待補充\|fake" outputs/final/final_report.md && echo "⚠ 發現占位符" || echo "✓ 沒有明顯占位符"

# Stage 5
echo ""
echo "Stage 5: 規範檢查..."
grep -q "Last Updated.*2026-04" STATE.md && echo "✓ STATE.md 已更新" || echo "⚠ STATE.md 可能未更新"

echo ""
echo "=========================================="
echo "驗證完成！"
echo "=========================================="
```

---

## When Verification Fails

若驗證失敗，執行以下流程：

### Option 1: Fix and Re-verify
```bash
# 修復問題（例如補充缺失的章節）
# 然後重新執行驗證
bash TEST_HARNESS.md
```

### Option 2: Record and Block
若無法修復：
```bash
# 1. 記錄失敗
echo "驗證失敗：缺少 [檔案或欄位]" >> FAILURES.md

# 2. 更新 STATE.md
# 將 Task Status 改為 blocked
# 在 Blockers 中寫明原因

# 3. 不要假裝完成
```

---

## Before Declaring Completion

交付前最後檢查清單：

- [ ] 所有檔案存在且 > 0 bytes
- [ ] 所有格式合法（Markdown, CSV, Text）
- [ ] 所有內容是實質的，非占位符
- [ ] STATE.md 已更新
- [ ] CURRENT_TASK.md 已標記完成或 blocked
- [ ] outputs/final/ 是唯一的輸出位置
- [ ] 沒有虛假的完成宣稱
- [ ] 如有失敗，已在 FAILURES.md 記錄

**若全部勾選**，可以宣稱完成。  
**若有任何未勾選**，不可交付，應更新 STATE.md 和 FAILURES.md。
