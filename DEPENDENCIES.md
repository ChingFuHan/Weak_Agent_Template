# DEPENDENCIES

## Purpose
所有本 repo 執行所需的依賴在此集中列出。  
每輪執行前，agent 必須檢查所有依賴是否就緒。

---

## System Requirements

### Operating System
- Linux / macOS / Windows
- 推薦：Linux (Ubuntu 20.04+)

### Python Version
- **最低要求**: Python 3.8
- **推薦版本**: Python 3.10+

**檢查指令**:
```bash
python --version
# 或
python3 --version
```

**預期輸出**:
```
Python 3.10.x 或以上
```

---

## Python Packages

### Currently Required
（在有實際任務後補充）

| 套件名稱 | 最低版本 | 用途 | 安裝指令 |
|---------|---------|------|---------|
| 待補充 | — | — | — |

**批量安裝**:
```bash
pip install -r requirements.txt
# 或手動安裝各個套件
```

### Optional Packages
（增強功能，非必需）

| 套件名稱 | 用途 |
|---------|------|
| 待補充 | — |

---

## External Services / Tools

### Required Tools
- Git （版本控制）
- 其他必要 CLI 工具

**檢查指令**:
```bash
git --version
```

### API Keys / Credentials
（如果有外部服務依賴，在此列出）

| 服務名 | 是否必需 | 配置位置 | 說明 |
|-------|--------|--------|------|
| 待補充 | — | — | — |

---

## File Dependencies

### Required Config Files
- `configs/` 中的設定檔（詳見 FILE_MAP.md）
- 路徑：`./configs/`

**檢查指令**:
```bash
ls -la configs/
```

### Required Data Files
（如果任務需要輸入資料，在此列出）

| 檔案名稱 | 位置 | 必需性 | 說明 |
|---------|------|-------|------|
| 待補充 | — | — | — |

### Required Directories
必須存在的資料夾：
- `./src/` — 主要程式碼
- `./scripts/` — 可執行腳本
- `./configs/` — 設定檔
- `./outputs/interim/` — 中間輸出
- `./outputs/final/` — 最終輸出
- `./logs/` — 執行日誌

**檢查指令**:
```bash
mkdir -p src scripts configs outputs/interim outputs/final logs
```

---

## Pre-Execution Verification Checklist

執行任何任務前，必須執行此檢查清單：

### Step 1: System & Python
```bash
# 檢查 Python 版本
python --version

# 若低於 3.8，安裝新版 Python
# （過程因 OS 而異）
```
- [ ] Python 版本 >= 3.8

### Step 2: Dependencies
```bash
# 檢查是否有 requirements.txt
ls -la requirements.txt

# 若有，安裝所有依賴
pip install -r requirements.txt

# 若沒有，手動檢查必要套件
pip list | grep [套件名]
```
- [ ] 所有必要套件已安裝

### Step 3: Directories
```bash
# 檢查所有必要資料夾是否存在
ls -la src/ scripts/ configs/ outputs/
```
- [ ] 所有必要資料夾存在

### Step 4: Config Files
```bash
# 檢查設定檔是否存在
ls -la configs/
cat configs/[檔案名]  # 驗證內容
```
- [ ] 所有必要設定檔存在且格式正確

### Step 5: Test Entrypoints
```bash
# 檢查主程式是否能加載（不必執行，只測試語法）
python -m py_compile scripts/main.py
python -c "import src; print('src module loads OK')"
```
- [ ] 主程式能正常加載

---

## If Dependencies Are Missing

### Missing Python Package
```bash
# 安裝指定套件
pip install [套件名]

# 或從 requirements.txt 安裝全部
pip install -r requirements.txt

# 驗證安裝成功
python -c "import [套件名]; print([套件名].__version__)"
```

**若仍失敗**：
1. 記錄錯誤訊息到 FAILURES.md
2. 設定 Blocker：「缺少套件 [名稱]，等候人類安裝」
3. 停止執行，不要自行修改 requirements.txt

### Missing Config File
```bash
# 檢查是否有範例
ls -la configs/*.example
ls -la configs/*.template

# 若有範本，複製並修改
cp configs/config.example.yaml configs/config.yaml
```

**若無範本**：
1. 記錄：「缺少設定檔 [名稱]」
2. 設定 Blocker：「缺少設定檔，等候人類補充」
3. 不可自行發明設定內容
4. 更新 STATE.md

### Missing Directory
```bash
# 建立遺漏的資料夾
mkdir -p [資料夾路徑]
```

**正常情況下應該已存在** — 若不存在，查檢 git 是否正確 clone

---

## Dependency Version Lock

以下是本 repo 最後驗證成功的依賴版本：

```
Python: 3.10.x
[套件名]: [版本] （待補充）
```

---

## Troubleshooting

### Python Version Mismatch
**問題**: `Python 3.7 detected, but 3.8+ required`  
**解決**:
```bash
# 安裝新版 Python 或使用 virtualenv
python3.10 -m venv venv
source venv/bin/activate
```

### Import Errors
**問題**: `ModuleNotFoundError: No module named 'xxx'`  
**解決**:
```bash
pip install [套件名]
```

### Permission Denied on Configs
**問題**: 無法讀取 configs/ 檔案  
**解決**:
```bash
chmod +r configs/*
```

### Script Not Executable
**問題**: `Permission denied` 執行腳本  
**解決**:
```bash
chmod +x scripts/*.py
```

---

## When Adding New Dependencies

若任務需要新的套件，應該：
1. 記錄在 CURRENT_TASK.md 的 Inputs
2. 更新本檔案的「Python Packages」表格
3. 新增到 requirements.txt
4. 記錄在 DECISIONS.md（若是重大決定）
5. 新 agent 執行前會自動檢查

---

## Next Round Dependency Check

重啟時，新 agent 應執行：
```bash
# Quick check
python --version
ls -la src/ scripts/ configs/ outputs/
pip list | head -20
```

若有任何遺漏，立即停止並更新 STATE.md 的 Blockers。
