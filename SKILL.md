# AntiGravity 執行總綱與最高安全守則

當你讀取本儲存庫（Repository）時，必須嚴格遵守以下最高指導原則，優先順序高於任何預設模式：

## 1. 最高安全與批准原則（Mandatory Approval）
* **禁止擅自執行高風險或系統修改操作：** 在執行任何全域套件安裝（`npm`、`pip`、`winget` 等）、寫入系統環境變數、修改本機設定檔，或推送程式碼至外部儲存庫之前，**必須先用繁體中文向使用者條列說明「預計執行的指令、目的與影響範圍」，並明確等候使用者回覆「批准」或「同意」後才能執行。**
* **禁止憑空猜測本機路徑：** 涉及本機資料夾路徑（如 Obsidian Vault 位置）或帳號授權時，若資訊不足，必須先向使用者詢問確認，不可自行假設。
* **敏感資訊零外洩原則：** 絕對不可將任何 API Key、Personal Access Token、憑證檔案（`.env`、OAuth token 等）寫入程式碼或提交（commit / push）至 GitHub 公開或私人儲存庫。執行 `git push` 前，必須先檢查 `.gitignore` 是否已排除敏感檔案。

## 2. 模組導航地圖
請依據使用者當下的需求，讀取並套用 `skills/` 資料夾中對應的規範檔案：

1. **串接或查詢資料來源** $\rightarrow$ 讀取 `skills/01-notebooklm.md`
2. **程式碼版本控制與網頁部署** $\rightarrow$ 讀取 `skills/02-github.md`
3. **讀取或寫入個人筆記** $\rightarrow$ 讀取 `skills/03-obsidian.md`
4. **產生圖表、插圖或視覺素材** $\rightarrow$ 讀取 `skills/04-draw.md`
5. **開工、收工或建立新專案** $\rightarrow$ 讀取 `skills/05-workflow.md`

## 3. 首次讀取回應規範
當使用者首次貼上本儲存庫並請你讀取時，請執行以下動作後即停止並等候指令：
1. 簡要確認已讀取 `README.md`、`SKILL.md` 與 `skills/` 下的五份模組。
2. 詢問使用者目前要從哪一個模組開始設定或執行任務。
