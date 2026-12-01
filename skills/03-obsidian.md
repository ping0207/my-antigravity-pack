# Skill 03：Obsidian 知識庫（Vault）串接規範

## 1. 模組目標
透過 MCP 工具（如 `@bitbonsai/mcpvault`）連接使用者本機的 Obsidian 筆記庫，實現專案進度自動歸檔與既有筆記檢索。

## 2. 安裝與設定步驟（需先取得使用者批准）
1. **詢問真實路徑：** 不可自行猜測路徑，必須先向使用者詢問其本機 Obsidian Vault 的完整資料夾路徑（例如 `D:\Obsidian\MyVault`）。
2. **安裝與註冊：** 經使用者批准後，安裝 `@bitbonsai/mcpvault` 並將使用者提供的 Vault 路徑寫入 AntiGravity MCP 設定中。
3. **連線測試：** 設定完成後，僅執行一次「讀取根目錄資料夾清單」測試連線，不主動修改任何現有筆記。

## 3. 筆記寫入與格式規範
* 寫入新筆記前，先向使用者確認目標資料夾與檔名（建議格式：`YYYY-MM-DD_主題名稱.md`）。
* 所有寫入 Obsidian 的筆記一律使用標準 Markdown 語法，開頭附上簡潔的 YAML Frontmatter（包含 `date`、`tags` 欄位），並保持結構整齊、無多餘雜訊。
