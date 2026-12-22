# 決策時間線

小小操盤手從開始到移交 Codex 的重要決定，依時間排列。現況與規則以 `AGENTS.md` 為準，這裡記錄「為什麼」。

## 2026-10-23 第一版
- Nick 的需求：給家裡的國中生練習投資，台股＋美股，全部功能都要（虛擬資金、歷史快轉、新聞事件卡、課程解鎖、交易理由必填與回顧、和定期定額 0050 比較、排行榜徽章、家長專區、即時模式）。
- 行情能不能即時？免費來源只有延遲報價（幾秒到 15–20 分鐘），而且瀏覽器被 CORS 擋住不能直接抓，所以改由 GitHub Actions 盤中每 15 分鐘抓一次存成檔案。練習用夠了。
- 歷史挑戰用 2000 年起的真實資料，一週一週前進。
- 顏色照台灣習慣紅漲綠跌。
- 架在 GitHub Pages（免費、免伺服器）。Repo 名稱 Nick 自己取為 `trade-simulator`，Pages 來源設為 GitHub Actions。
- 第一版截圖見 `docs/design/preview-v1.jpg`（當時用的是測試用假股價）。

## 2026-10-23 Android App
- Nick 要 Android App。做成 WebView 外殼載入網站，網站改版不必重裝；APK 由 Actions 建置發布到 GitHub Releases，自用側載不上架。
- 同時網站也是 PWA，可以加到主畫面。

## 2026-10-23 家長和小孩分手機
- Nick：家長和小孩用不同手機，家長要能改設定。原本進度只存在單機，所以加上 Firebase Firestore 雲端同步（免費、免信用卡）。
- 家長建立家庭得到 6 碼家庭代碼；家長能看全家進度、解鎖、改名、重設、改起始資金；排行榜全家一起比。
- 規則採「知道路徑才能讀寫，不能列出全部」，沒有登入驗證。

## 2026-10-23 Email 登入
- Nick：「用 mail 識別就好，不需要密碼」，換手機輸入同一個 Email 就帶回進度。
- 家長在家長專區加入孩子的 Email；孩子登入就自動進家庭。
- 家長密碼只用在家長 Email 換新手機登入時，避免孩子用家長 Email 進去改設定。
- Firestore 規則加入 `users`，Nick 在主控台發布。之後用 `e2e.yml` 在正式網站和 Firebase 跑家長＋小孩流程，通過。測試資料留在 Firestore（規則不能刪）。

## 2026-10-24 新 logo
- 畫了 4 個方案（`docs/design/logo-options.png`）：A 牛市小牛、B 存錢小豬、C K線三兄弟、D 金幣發芽。推薦 A，Nick 選了 **C**。
- 套用到網站分頁圖示、PWA 圖示、Android 圖示和首頁標題（`docs/design/logo-C-applied.png`）。PR #1。

## 2026-10-24 Android 更新
- PR #2：App 啟動時檢查 GitHub Releases，有新版跳提示。
- Nick：「不要再跳網頁出來下載，直接在 App 內更新」→ PR #3：App 內下載並用 PackageInstaller 安裝（android-7 起）。Android 規定第一次要允許「安裝不明應用程式」，系統可能還會問一次確認。
- 用 android-8 假更新實機測試成功。
- 固定下載連結 `releases/latest/download/trade-simulator.apk`，檔名永遠不變。
- 版號跳號（PR 建置也會用掉 run number）是正常的。

## 2026-12 交接
- 新增 `AGENTS.md`（PR #4），專案改由 Codex 維護。
