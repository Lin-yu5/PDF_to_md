# PDF 轉 Markdown 工具 (本地離線與隱私優先)

[English](README.md) | [繁體中文](README_zh.md)

輕量、高效能且注重隱私的本地端工具，可將 PDF 文件轉換為乾淨、適合大型語言模型 (LLM) 與本地端 RAG 管線處理的 GitHub 風格 Markdown (GFM)。

專為處理機密／敏感文件（如技術手冊、製程 SOP、學術文獻）之研究人員與企業打造——具備 **100% 本地離線執行**、**0 雲端 API 成本**，以及 **Windows 右鍵選單原生整合**。

---

## 核心亮點

- **100% 本地端執行，保護資料隱私**：文件完全不離開您的電腦，無遙測、不發送外部網路請求，零資料外洩風險。
- **零 API 費用**：無需申請或填入 OpenAI、Anthropic 或其他雲端 Vision API 金鑰，版面分析與 OCR 辨識完全在本機離線執行。
- **自動離線 OCR 辨識**：掃描件與純圖片型 PDF 會透過本機 RapidOCR (ONNX 執行階段) 自動進行光學文字辨識。
- **適合 LLM／RAG 的結構化 Markdown**：精準保留標題階層 (`#`, `##`, `###`)、表格 (`| 欄位1 | 欄位2 |`)、程式碼區塊、項目清單與多欄閱讀排版順序，可直接銜接向量切塊（Chunking）與檢索流程。
- **Windows 右鍵選單整合**：在 Windows 檔案總管的任何 PDF 上點選右鍵，即可一鍵完成轉換 (`轉換為 Markdown (.md)`)。
- **靈活的命令列 (CLI)**：支援單檔轉換、自訂輸出路徑、批次處理與圖片擷取。

---

## 系統架構與轉換引擎比較

| 功能特性 | 本專案 (PyMuPDF4LLM + RapidOCR) | 雲端多模態 API (如 GPT-4o) | 傳統 PDF 提取工具 (如 pypdf) |
| :--- | :--- | :--- | :--- |
| **隱私與安全性** | **100% 本地離線** | 需將文件上傳至雲端伺服器 | 本地端 |
| **使用成本** | **$0.00 (完全免費)** | 按 Token / 圖片張數計費 (累積昂貴) | $0.00 |
| **掃描件 OCR** | **內建本地 ONNX OCR** | 支援 (費用高昂) | 通常無法辨識或回傳空白 |
| **表格解析** | **標準 Markdown 管道表格** | Markdown 表格 | 壓平為無結構的純文字 |
| **標題階層辨識** | **字體大小與字重分析** | 模型推論 | 純文字 |
| **轉換速度** | **毫秒級 (~0.7 秒)** | 3~10 秒網路往返延遲 | 快速 |

---

## 安裝指南

### 前置需求
- Python 3.10 或更高版本（跨平台支援 Windows、macOS 與 Linux）

### 安裝步驟

#### 🪟 Windows 使用者：
```bash
git clone https://github.com/Lin-yu5/PDF_to_md.git
cd PDF_to_md
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

#### 🍎 macOS / Linux 使用者：
```bash
git clone https://github.com/Lin-yu5/PDF_to_md.git
cd PDF_to_md
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

## 快速操作方式 (Windows & macOS)

### 🪟 Windows 右鍵選單設定 (檔案總管)

在 Windows 檔案總管中，對任何 PDF 按右鍵即可直接轉換：

#### 1-鍵快速安裝
在專案目錄下雙擊 `install_context_menu.bat`，或在終端機執行：
```bash
python setup_context_menu.py --install
```

- **免系統管理員權限**：註冊於目前使用者的登錄檔路徑 `HKEY_CURRENT_USER\Software\Classes\SystemFileAssociations\.pdf`。
- **背景無感靜默執行**：使用 `pythonw.exe` 執行，螢幕不會閃爍彈出黑色的命令提示字元視窗。
- **自動產出同目錄**：直接在該 PDF 的同目錄下生成 `<檔案名稱>.md`。

#### 解除安裝
雙擊 `uninstall_context_menu.bat`，或執行：
```bash
python setup_context_menu.py --uninstall
```

### 🍎 macOS 使用者整合方式

- **Mac Finder 右鍵快速動作 (Automator / 捷徑)**：
  - 開啟 Mac 內建的「**Automator (自動操作)**」App，選擇「**快速動作 (Quick Action)**」。
  - 設定「工作流程收到目前的：**PDF 檔案**」於「**Finder**」。
  - 加入動作「**執行 Shell 工序指令 (Run Shell Script)**」，傳遞輸入選擇「**作為引數 (as arguments)**」：
    ```bash
    for f in "$@"; do
        /usr/bin/python3 "/完整路徑/pdf_to_md.py" "$f"
    done
    ```
  - 儲存為「**轉換為 Markdown**」即可在 Finder 右鍵選單的「快速動作」中一鍵轉換。

---

## 命令列 (CLI) 使用說明

> 💡 **提示**：Windows 請使用 `python`，macOS / Linux 使用者請使用 `python3`（或在啟用虛擬環境下執行）。

### 1. 基本轉換
將 PDF 轉換為同目錄下的 Markdown (`document.pdf` -> `document.md`)：
```bash
python pdf_to_md.py document.pdf
```

### 2. 指定輸出檔案路徑
指定目標 Markdown 檔案路徑：
```bash
python pdf_to_md.py document.pdf output.md
# 或使用 -o 參數：
python pdf_to_md.py -o /path/to/custom_output.md document.pdf
```

### 3. 批次轉換
一次轉換多個 PDF 檔案：
```bash
python pdf_to_md.py report1.pdf report2.pdf thesis.pdf
```

### 4. 提取嵌入圖片
將 PDF 中的圖片擷取並存放在專屬資料夾中：
```bash
python pdf_to_md.py --extract-images report.pdf
```

### 5. 強制完整 OCR（掃描講義、圖片投影片）
若文件含有大量拍照講義、掃描表格或插圖投影片，可加上 `--force-ocr` 強制所有頁面進行深度文字辨識：
```bash
python pdf_to_md.py --force-ocr slides.pdf
```

### 6. 保留分頁標籤（投影片／多頁手冊）
在每頁之間自動插入 Markdown 分隔線與頁碼註記（`--- \n*Page N*`）：
```bash
python pdf_to_md.py --page-separators slides.pdf
```

### 7. CLI 參數一覽

```text
usage: pdf_to_md.py [-h] [-o OUTPUT] [--engine {auto,pymupdf4llm,markitdown}]
                    [--extract-images] [--force-ocr] [--page-separators] [-v]
                    [-q] [--version]
                    [inputs ...]

positional arguments:
  inputs                輸入的 PDF 檔案路徑 (可為多個)

options:
  -h, --help            顯示說明訊息並退出
  -o, --output OUTPUT   指定輸出 Markdown 檔案路徑 (單檔模式)
  --engine {auto,pymupdf4llm,markitdown}
                        指定轉換引擎 (預設 auto: 優先使用 pymupdf4llm)
  --extract-images      提取並儲存 PDF 內嵌圖片至本地
  --force-ocr           強制對所有頁面與圖片執行深度 OCR 文字辨識
  --page-separators     在輸出 Markdown 中插入簡報／頁面分隔標記
  -v, --verbose         顯示詳細除錯記錄
  -q, --quiet           靜默模式 (僅在錯誤時輸出)
  --version             顯示程式版本
```

---

## 工程防呆與容錯設計

- **RapidOCR `NoneType` 防護**：修補上游 PyMuPDF4LLM 在純圖／空白頁無可辨識文字時拋出 `TypeError: 'NoneType' object is not iterable` 的異常。
- **智慧雙引擎降級（Fallback）**：若 `pymupdf4llm` 遇到特殊文件解析失敗，自動降級改由 `markitdown` 完成文字擷取。
- **OCR 誤判刪除線清理**：自動合併因掃描線或表格線交錯導致的偽刪除線斷字（`~~word~~`）。
- **右鍵靜默錯誤記錄**：透過檔案總管背景執行失敗時，自動將錯誤堆疊寫入同目錄之 `convert_error.log`，方便除錯。

---

## 專案結構

```text
.
├── pdf_to_md.py                 # 主轉換程式 (支援 CLI 與右鍵選單呼叫)
├── setup_context_menu.py        # 右鍵選單註冊／反註冊工具
├── install_context_menu.bat     # Windows 右鍵選單一鍵安裝批次檔
├── uninstall_context_menu.bat   # Windows 右鍵選單一鍵移除批次檔
├── add_pdf_to_md_context.reg    # 右鍵選單登錄檔模板
├── remove_pdf_to_md_context.reg # 移除右鍵選單登錄檔
├── samples/                     # 測試用範例 PDF 與圖片檔
├── requirements.txt             # 依賴套件清單
├── CHANGELOG.md                 # 版本變更紀錄
├── .gitignore                   # Git 忽略設定
├── LICENSE                      # MIT 開源授權條款
├── README.md                    # 英文說明文件
└── README_zh.md                 # 繁體中文說明文件
```

---

## 開源授權

本專案採用 [MIT License](LICENSE) 授權條款。
