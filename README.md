# AI Meeting Automation

使用 n8n 將會議錄音自動轉換為 AI 生成的會議紀錄，並完成文件儲存與 Email 寄送。

## Project Overview

AI Meeting Automation 是一套以 n8n 建立的會議紀錄自動化流程。

當會議錄音檔放入指定的 Google Drive 資料夾後，系統會自動下載錄音、進行語音轉文字，再透過本地 Ollama LLM 產生繁體中文會議摘要，最後將整理後的會議紀錄儲存至 Google Drive，並透過 Gmail 寄送。

## Problem

會議錄音產生後，通常需要經過多個人工處理步驟：

1. 找到並下載會議錄音
2. 將錄音轉換為文字
3. 整理會議內容與摘要
4. 製作會議紀錄文件
5. 儲存文件
6. 寄送給相關人員

這些步驟具有高度重複性，因此將流程自動化，減少人工處理工作。

## Solution

透過 n8n 將整個流程串接起來：

Google Drive
→ Speech-to-Text
→ Ollama LLM
→ JavaScript 資料處理
→ Google Drive / Gmail

當新的會議錄音進入指定資料夾後，n8n 自動啟動工作流並完成後續處理。

## Workflow

1. 監測 Google Drive 指定資料夾
2. 取得新的會議錄音檔
3. 下載錄音檔
4. 呼叫 Speech-to-Text API 取得逐字稿
5. 將逐字稿送至 Ollama LLM
6. 產生繁體中文會議摘要
7. 使用 JavaScript 進行資料格式處理
8. 產生會議紀錄文件
9. 將文件儲存至 Google Drive
10. 透過 Gmail 寄送會議紀錄

## Technologies

- n8n
- Docker
- Google Drive
- Gmail
- Speech-to-Text / ASR
- Ollama
- LLM
- JavaScript
- HTTP API

## Project Status

Completed workflow prototype.

The workflow has been tested as an end-to-end automation flow from meeting audio input to document storage and email delivery.

## Author

Hui
