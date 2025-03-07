
# AI 小說家系統 Wiki

## 1. 專案概述

### 1.1 系統簡介
AI 小說家系統是一款基於自然語言處理技術的自動化小說創作工具，旨在幫助用戶快速生成高質量的小說內容，並支援多種類型與即時生成的功能。
這款工具不僅能夠高效生成內容，還可根據用戶需求進行自定義設置，提供多種小說創作的選項，滿足不同創作者的需求。

### 1.2 功能特色
- **多類型支援**：涵蓋武俠、科幻、言情、懸疑等多種題材，滿足各類小說創作需求
- **即時生成**：支持 WebSocket 流式內容輸出，讓小說創作過程更加高效與即時
- **自訂設定**：可調整創意強度、角色設置、劇情走向等，讓每個故事都獨具特色
- **跨平台運行**：兼容 Windows、macOS 和 Linux 系統，輕鬆部署於不同平台

### 1.3 技術架構
- **前端**: Streamlit，提供簡單易用的界面
- **後端**: FastAPI，快速且高效的 Web 服務
- **AI模型**: GPT-2 中文優化版，針對中文語境進行特別優化
- **資料庫**: SQLite，用於存儲生成的故事數據與用戶設定

---

## 2. 快速開始

### 2.1 環境需求
- Python 3.8+
- 至少 4GB 以上的記憶體

### 2.2 安裝步驟
- **克隆倉庫**:
```bash
git clone https://github.com/KMeo1114/ai-novelist.git
cd ai-novelist
```

- **安裝依賴**:
```bash
pip install -r requirements.txt
```

### 2.3 啟動系統
- **啟動後端服務（端口 8000）**:
```bash
uvicorn app:app --host 0.0.0.0 --port 8000
```

- **啟動前端界面（在新終端窗口）**:
```bash
streamlit run streamlit_app.py
```

## 3. 使用指南

### 3.1 大綱生成流程
- 輸入基本信息

- 標題：必填

- 類型：從下拉列表中選擇

- 角色：可選擇多個角色

- 生成操作
```python
# 伪代码示例
generate_outline(title, genre, characters)
```

**輸出示例：**
## 大綱
### 第一章 江湖初現
- 核心衝突：主角遭遇門派追殺
- 角色發展：主角覺醒特殊能力

### 3.2 章節生成參數

| 參數名        | 類型  | 默認值  | 說明                     |
|---------------|-------|---------|--------------------------|
| temperature   | float | 0.7     | 生成內容隨機性（0.1-1.0） |
| top_k         | int   | 50      | 候選詞數量限制            |
| max_length    | int   | 500     | 單次生成最大長度          |

## 4. 開發者文檔

### 4.1 代碼結構
```plaintext
ai-novelist/
├── app.py             # FastAPI 後端主文件
├── streamlit_app.py   # Streamlit 前端邏輯
├── models/            # 模型存儲目錄
│   └── uer-gpt2/      # 中文優化模型文件
├── requirements.txt   # Python 依賴列表
└── stories.db         # SQLite 資料庫文件
```

### 4.2 API 規範

**大綱生成接口**:
```http
POST /generate_outline HTTP/1.1
Content-Type: application/json

{
  "title": "雪中悍刀行",
  "genre": "武俠",
  "characters": ["徐鳳年","姜泥"]
}
```

**章節生成接口**:
```http
WebSocket/write_chapter
{
  "chapter": 3,
  "outline": "## 大綱內容...",
  "previous_summary": "第二章摘要..."
}
```

### 4.3 貢獻流程
- **Fork 倉庫**：點擊 Fork 按鈕
- **創建分支**：`git checkout -b feat/new-feature`
- **提交變更**：`git commit -m "feat: 添加新功能"`
- **推送代碼**：`git push origin feat/new-feature`
- **發起 PR**：[發起 PR](https://github.com/KMeo1114/ai-novelist/pulls)

## 5. 常見問題

### 5.1 安裝問題

**Q: 出現 ModuleNotFoundError: No module named 'ctransformers'**  
✅ 解決方案：
```bash
pip install ctransformers==0.2.27
```

**Q: 模型下載失敗**  
✅ 手動下載步驟：
1. 訪問 [HuggingFace模型頁](https://huggingface.co/uer/gpt2-chinese-cluecorpussmall)
2. 下載所有 `.bin` 和配置文件
3. 放置到 `models/uer-gpt2` 目錄

### 5.2 運行問題

**Q: 後端服務啟動失敗**  
✅ 端口衝突解決方案：
```bash
uvicorn app:app --port 8080
```

**Q: 生成內容重複**  
✅ 參數調整建議：
```python
model.generate(repetition_penalty=1.3)
```

## 6. 發展規劃

### 6.1 開發路線圖
```gantt
title 開發里程碑
dateFormat  YYYY-MM-DD
section 核心功能
多語言支持      :done, 2024-01-01, 30d
角色一致性引擎  :active, 2024-02-01, 60d
可視化編輯器    :2024-04-01, 90d
```

### 6.2 社區資源
🐞 [問題追蹤系統](https://github.com/KMeo1114/ai-novelist/issues)

💡 [功能建議區](https://github.com/KMeo1114/ai-novelist/discussions/categories/ideas)

📖 [開發文檔](https://github.com/KMeo1114/ai-novelist/wiki)

## 7. 許可協議

## 8. 聯繫我們

| 聯繫方式  | 詳情          |
|-----------|---------------|
| 📧 電子郵件 | kaimeow1114@gmail.com |
| 🌐 官方網站 | [https://ai-novelist.com/](https://ai-novelist.com/) |

--

### 格式說明
1. **嚴格遵循標準 Markdown 語法**：
   - 代碼塊使用 ``` 包裹並標註語言類型
   - 表格使用管道符 `|` 對齊
   - 列表使用 `-` 和數字編號
   - 標題層級從 `#` 到 `######`

2. **兼容性驗證**：
   - 所有元素在 GitHub Wiki 中均可正確渲染
   - 特殊元素（徽章、mermaid 圖）需 GitHub 環境支持

3. **可直接複製的內容**：
   - 無混合格式（如 HTML 標籤）
   - 無平台特定語法擴展
