# Skill 01：NotebookLM MCP 串接規範

## 1. 模組目標
透過 MCP（Model Context Protocol）將 Google NotebookLM 串接至 AntiGravity，使 AI 代理能直接查詢、統整指定筆記本中的參考資料與講義內容。

## 2. 安裝與設定步驟（需先取得使用者批准）
1. **確認前置環境：** 檢查本機是否已安裝 Python / `uv` 或對應的執行環境。
2. **安裝套件：** 經使用者批准後，安裝 `notebooklm-mcp-cli`（Windows 環境下若遇權限或路徑問題，需搭配 `cmd /c` 執行）。
3. **寫入設定：** 執行 `nlm setup add antigravity` 或於 AntiGravity MCP 設定檔中加入對應設定。
4. **帳號授權：** 引導使用者完成 Google 帳號登入驗證。

## 3. 日常使用原則
* 當使用者要求「根據某個 NotebookLM 筆記本生成網頁、試題或摘要」時，先列出搜尋到的筆記本名稱向使用者確認目標來源。
* 產出內容時應忠於筆記本內的原始資料，不隨意捏造未提及的數據或定義。
