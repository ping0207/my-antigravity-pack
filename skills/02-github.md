# Skill 02：GitHub CLI 與 GitHub Pages 部署規範

## 1. 模組目標
串接 GitHub CLI（`gh`），實現專案版本控制、自動推送程式碼，以及將靜態網頁自動化部署至 GitHub Pages。

## 2. 安裝與授權步驟（需先取得使用者批准）
1. **檢查工具：** 確認本機是否已安裝 `git` 與 GitHub CLI（`gh`）。若未安裝，經使用者批准後透過 `winget install --id GitHub.cli`（Windows）進行安裝。
2. **環境變數檢查：** 若終端機中存在無效或過期的 `GITHUB_TOKEN` 環境變數，先提醒使用者排查，避免干擾 `gh auth login`。
3. **登入授權：** 引導使用者執行 `gh auth login` 完成瀏覽器驗證。

## 3. 推送與 GitHub Pages 部署 SOP
1. **安全檢查：** 每次執行 `git add` 與 `git commit` 前，確認專案根目錄已有 `.gitignore`，且未包含 `.env`、金鑰或個人隱私檔案。
2. **靜態網站部署：**
   * 若專案為純 HTML/CSS/JS 或前端打包靜態產物，自動產生標準的 `.github/workflows/deploy-pages.yml` 工作流程設定檔。
   * 提醒使用者在 GitHub 儲存庫的 `Settings > Pages` 中將 Source 設為 `GitHub Actions`（首次設定需於網頁確認）。
3. **回報網址：** 每次推送完成後，主動提供該儲存庫網址與對應的 GitHub Pages 線上預覽網址。
