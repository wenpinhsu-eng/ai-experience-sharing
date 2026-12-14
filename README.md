# AI 實務經驗分享

本公開儲存庫管理經核准的互動式 HTML 簡報。

- [VOL.01｜利用 AI，獲得使用其他工具的能力](https://wenpinhsu-eng.github.io/ai-experience-sharing/vol01/)（V0.8，共 8 頁）

## 預覽與發布

直接開啟 `docs/index.html`，或在專案根目錄執行 `python3 -m http.server 3000 --bind 127.0.0.1 --directory docs` 後，以瀏覽器開啟本機 3000 埠。

由管理員在 Settings → Pages → Build and deployment 選擇 Deploy from a branch，指定 `main` 和 `/docs` 後按 Save。啟用後，推送更新至 main 即可觸發部署。在 Actions 確認部署成功，再檢查[系列首頁](https://wenpinhsu-eng.github.io/ai-experience-sharing/)。

## 新增主題

1. 先依 [AGENTS.md](AGENTS.md) 完成公開審查並取得使用者核准。
2. 依序建立 `docs/vol01/index.html`、`docs/vol02/index.html` 等。各期素材放在當期目錄，以相對路徑引用。
3. 從首頁以 `./vol01/` 等相對路徑連結。第一期網址為 `https://wenpinhsu-eng.github.io/ai-experience-sharing/vol01/`。修訂時保留原目錄，不改名或重用編號。
4. 更新 CHANGELOG.md，測試首頁、主題頁與連結。逐檔暫存後以 `git diff --cached` 複核，提交並執行 `git push origin main`。
