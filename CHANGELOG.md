# 更新紀錄 (Changelog)

所有本專案的重大變更與版本更新皆記錄於此文件。

---

## [v1.2.0] - 2026-12-02

### ✨ 新增功能 (Features)
- **終端機即時進度條（`pdf_to_md.py`）**：
  - **5 頁以上 PDF**：自動啟用 `pymupdf4llm` 內建逐頁進度條，即時顯示解析與輸出進度。
  - **1～4 頁 PDF**：新增 `_run_with_small_progress()` 動態進度條，短頁數與單頁掃描檔也能即時掌握轉換狀態。
  - 完整相容 `-q` / `--quiet` 靜默模式與無主控台環境（`sys.stdout is None` 時自動停用）。
- **右鍵選單可視化進度（`setup_context_menu.py`）**：
  - 將 Windows 檔案總管右鍵選單改用 `python.exe` 執行，點擊轉換時會自動彈出終端機視窗顯示進度條。

### 🛠️ 優化與修復 (Bug Fixes & Refinements)
- **修正本機 `.reg` 檔案中文路徑編碼（`setup_context_menu.py`）**：
  - 將產生的 `add_pdf_to_md_context_local.reg` 改為 Windows 登錄編輯程式規範的 `utf-16`（UTF-16 LE with BOM），避免路徑含中文字元時匯入登錄檔發生亂碼。
- **更新專案文件倉庫連結（`README.md`、`README_zh.md`）**：
  - 將 `git clone` 範例網址更新為 `https://github.com/Lin-yu5/PDF_to_md.git`。

---

## [v1.1.0] - 2026-11-19

### 🎯 重點更新摘要
透過實測 94 頁醫療混合型投影片（`CP.pdf`），大幅增強圖文混合型 PDF 的 OCR 擷取完整度、排版結構與閱讀品質。

### ✨ 新增功能 (Features)
- **`--force-ocr` 參數**：
  - 強制對全文件所有頁面及內嵌圖片進行深度 OCR 辨識。
  - 解決原本版面評估器門檻（0.93）過高導致「少文字標題 + 大掃描表格」被誤判為純圖片而漏失文字的問題。
- **`--page-separators` 參數**：
  - 在輸出 Markdown 中自動插入簡報換頁分隔線與標記（`--- \n*Page N*\n`），方便精準定位每一張 Slide。

### 🛠️ 優化與修復 (Bug Fixes & Refinements)
- **OCR 假刪除線清洗（`clean_markdown_output`）**：
  - 修復掃描文件格線穿過文字時被誤判為 `strikethrough`（刪除線 `~~`）的雜訊，自動還原斷詞（例如：`protect ~~i~~ veresponses` $\rightarrow$ `protectiveresponses`）。
- **文件與環境配置同步**：
  - 更新 `README.md` 與 `README_zh.md`，納入最新參數說明與 CLI 語法範例。
  - 更新 `.gitignore`。

### 📊 實測成效 (Benchmark on CP.pdf)
- **Markdown 總字數**：45,377 字 $\rightarrow$ **55,603 字**（+10,226 字原本被略過的醫學圖表內容）。
- **分頁精度**：94 頁 100% 精準標記。
