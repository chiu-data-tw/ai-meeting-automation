# AI Meeting Automation

> 使用 n8n 串接 Google Drive、Whisper、Ollama 與 Gmail，將會議錄音自動轉換為繁體中文會議摘要與文件。

## Project Overview

這是一個以 n8n 建置的 AI 會議自動化工作流。

當新的會議錄音檔案進入指定的 Google Drive 資料夾後，工作流會自動：

1. 偵測新的會議錄音
2. 下載錄音檔
3. 透過 Whisper / ASR 將語音轉成逐字稿
4. 將逐字稿送至本地 Ollama / llama3
5. 使用 AI 產生繁體中文會議摘要
6. 透過 JavaScript 將 AI 結果整理成文件格式
7. 將會議紀錄文件儲存至 Google Drive
8. 透過 Gmail 寄送會議紀錄

整個流程由 n8n 串接各個服務，將原本需要人工處理的「錄音 → 逐字稿 → 摘要 → 文件 → 寄送」流程自動化。

---

## Problem

會議結束後，通常需要人工完成：

- 整理錄音檔
- 將錄音轉成文字
- 閱讀逐字稿
- 整理會議重點
- 製作會議紀錄文件
- 儲存文件
- 寄送給相關人員

這些工作具有高度重複性，也容易因為人工整理而耗費時間。

因此，本專案將這些步驟整合成一個自動化工作流。

---

## Solution

使用 n8n 作為流程編排核心。

當 Google Drive 偵測到新的會議錄音後：

```text
Google Drive
     │
     ▼
n8n Workflow
     │
     ▼
Download Audio
     │
     ▼
Whisper / ASR
     │
     ▼
Ollama / llama3
     │
     ▼
JavaScript
     │
     ├──────────────► Google Drive
     │
     └──────────────► Gmail
```

透過這個流程，可以將會議錄音自動轉換成可閱讀、可儲存與可寄送的會議紀錄。

---

## Architecture

![AI Meeting Automation Architecture](docs/architecture.png)

### n8n Workflow

![n8n Workflow](docs/workflow.png)

### Workflow Flow

**1. Google Drive Trigger**

監測指定資料夾，當新的檔案建立時啟動 workflow。

**2. Download File**

取得觸發事件中的檔案並下載錄音內容。

**3. Whisper / ASR**

透過 HTTP Request 將錄音送至本地 ASR 服務，產生逐字稿。

**4. Ollama / llama3**

將逐字稿送至本地 Ollama，使用 `llama3` 產生繁體中文的重點摘要與條列式會議紀錄。

**5. JavaScript**

使用 n8n Code node 處理 AI 回傳內容：

- 取得 Ollama 回傳文字
- 將文字整理成 HTML
- 建立 Word 相容的文件內容
- 產生 `.doc` 檔案

**6. Output**

產生的會議紀錄同時：

- 上傳至 Google Drive
- 透過 Gmail 寄送

---

## Technologies

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Google Drive | 錄音檔來源與文件儲存 |
| Whisper / ASR | 語音轉文字 |
| Ollama | 本地 LLM 推論 |
| llama3 | 會議摘要生成 |
| JavaScript | AI 輸出處理與文件格式轉換 |
| Gmail | 會議紀錄寄送 |
| Docker | 本地服務環境整合 |

---

## Key Implementation

### 1. Event-driven Automation

使用 Google Drive Trigger 監測新建立的檔案。

```text
New Meeting Recording
        ↓
Google Drive Trigger
        ↓
Start Workflow
```

不需要人工手動啟動 workflow。

### 2. Speech-to-Text

透過 HTTP Request 將錄音檔以 multipart form-data 傳送至本地 ASR 服務。

```text
Audio File
    ↓
Whisper / ASR
    ↓
Transcript
```

### 3. Local LLM Summarization

逐字稿會被送至本地 Ollama API。

使用的模型：

```text
llama3
```

Prompt 要求模型以繁體中文整理：

- 重點摘要
- 條列式會議記錄

### 4. JavaScript Document Processing

n8n Code node 使用 JavaScript 處理 Ollama 回傳內容。

主要處理：

```text
Ollama Response
      ↓
取得 AI 文字
      ↓
Markdown / newline → HTML
      ↓
建立 Word-compatible HTML
      ↓
Buffer
      ↓
.doc
```

這個步驟讓 AI 產生的文字可以進一步成為可儲存與寄送的會議紀錄文件。

---

## Workflow

完整 workflow：

```text
Google Drive Trigger
        ↓
Download File
        ↓
Whisper / ASR
        ↓
Ollama / llama3
        ↓
JavaScript
        ↓
   ┌────┴────┐
   ↓         ↓
Google Drive Gmail
```

Workflow JSON：

`workflow/ai-meeting-automation.json`

---

## My Role

本專案中，我負責：

- n8n workflow 流程設計
- Google Drive workflow 串接
- HTTP API 串接
- Whisper / ASR 流程整合
- Ollama / llama3 整合
- AI Prompt 設計
- JavaScript 資料處理
- AI 輸出轉換為文件格式
- Google Drive 文件儲存
- Gmail 寄送流程
- Workflow 測試與除錯
- 公開版 workflow 的敏感資訊清理

---

## What This Project Demonstrates

這個專案主要展示我對以下能力的實作：

### Workflow Automation

能夠使用 n8n 將多個服務串成完整自動化流程。

### API Integration

透過 HTTP Request 整合 ASR 與本地 LLM API。

### AI Application

不是單純呼叫 AI，而是將 AI 放進實際工作流程：

```text
Input
→ AI Processing
→ Data Transformation
→ File Output
→ Notification
```

### Data Processing

使用 JavaScript 對 AI 回傳資料進行格式轉換與文件產生。

### System Integration

整合：

- Google Drive
- Whisper / ASR
- Ollama
- JavaScript
- Gmail

形成完整的自動化閉環。

---

## Project Result

本專案將原本需要人工完成的流程：

```text
會議錄音
↓
人工轉錄
↓
人工整理
↓
人工製作文件
↓
人工寄送
```

轉換為：

```text
上傳會議錄音
↓
n8n 自動啟動
↓
Whisper 轉逐字稿
↓
Ollama 產生摘要
↓
JavaScript 產生文件
↓
Google Drive 儲存
+
Gmail 寄送
```

---

## Public Workflow

本 repository 提供經過公開化處理的 n8n workflow JSON：

```text
workflow/
└── ai-meeting-automation.json
```

公開版本已移除實際使用環境中的私人／識別資訊，例如：

- Google Drive 資源識別資訊
- Credential ID
- Gmail Webhook ID
- n8n Instance ID
- Workflow Version ID
- Workflow ID

因此 repository 中的 workflow 主要用於展示流程設計與技術實作。

---

## Important Note

此 workflow 使用本地服務：

- Whisper / ASR
- Ollama

公開的 workflow JSON 保留流程設計，但實際執行環境需要自行設定相對應的服務與 credentials。

Google Drive 與 Gmail 的 credentials 不包含在公開 repository 中。

---

## Repository Structure

```text
ai-meeting-automation/
│
├── README.md
│
├── docs/
│   ├── .gitkeep
│   └── architecture.png
│
└── workflow/
    └── ai-meeting-automation.json
```

---

## Portfolio Positioning

這個專案定位為：

**AI Automation / Workflow Integration**

適合展示：

- AI 應用
- n8n 自動化
- API Integration
- Workflow Design
- JavaScript Data Processing
- Local LLM Integration
- Business Process Automation

---

## Author

Built as an AI automation portfolio project.

**Focus:** n8n / AI Automation / API Integration / Workflow Design
