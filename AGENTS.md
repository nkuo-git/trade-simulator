# AGENTS.md — 小小操盤手（trade-simulator）

給接手維護這個專案的人或 AI 助手（目前是 OpenAI Codex）看的。2026-12 起專案從 Claude 移交給 Codex 維護，
這份文件和 repo 本身就是全部的交接資料，不需要再查其他地方。最後更新：2026-12-22。

延伸閱讀：`docs/HISTORY.md`（決策時間線與原因）、`docs/design/`（logo 方案圖、第一版截圖）。

## 專案是什麼

給 Nick 家裡的國中生孩子用的模擬股票交易遊戲，介面全繁體中文，台股＋美股。
Nick 要求「全部都做」：虛擬資金、歷史快轉挑戰、新聞事件卡、分階段課程解鎖、交易理由必填與回顧、
對手是定期定額 0050、排行榜與徽章、家長專區、即時（延遲）報價模式、Android App、家長／小孩分手機同步、Email 登入。

- 網站：https://nkuo-git.github.io/trade-simulator/
- Android APK 固定下載連結（永遠是最新版，檔名不變）：
  https://github.com/nkuo-git/trade-simulator/releases/latest/download/trade-simulator.apk
- Repo：`nkuo-git/trade-simulator`（公開，預設分支 `main`）

## 架構

純靜態網頁，沒有後端伺服器、沒有建置步驟、沒有 npm 相依套件。

```
index.html, manifest.webmanifest, sw.js   PWA 外殼；sw.js 是「先網路、失敗才用快取」
icon*.png, icon.svg, apple-touch-icon.png  logo「K線三兄弟」（深藍底紅綠 K 棒）
css/style.css
js/app.js            全部畫面與遊戲邏輯（單檔，約 1200 行）：儲存、交易、挑戰、課程、家長專區、同步流程
js/content.js        內容資料：課程 LESSONS、挑戰 SCENARIOS、新聞 EVENTS、徽章 BADGES、交易理由、頭像
js/sync.js           Firestore 讀寫（從 gstatic CDN 動態載入 Firebase JS SDK 10.12.2）
js/firebase-config.js  Firebase 網頁設定；設成 null 就退回單機模式
firestore.rules      Firestore 安全規則（要手動貼到 Firebase 主控台才會生效）
data/symbols.json    股票清單（id、Yahoo 代號、名稱、市場、說明）與匯率代號
data/history/*.json  2000 年起的週收盤價（含股利還原），{id, d:[日期], c:[收盤], raw}，由排程寫入並 commit
data/live.json       延遲報價；只存在於部署產物中，不 commit
scripts/fetch_data.py  只用 Python 標準函式庫抓資料（history / live 兩個子命令）
android/             純 Java 的 WebView 外殼，載入上面的網站網址
.github/workflows/   deploy.yml、android.yml、e2e.yml、check-firebase.yml
.github/e2e/family.mjs  Playwright 實機測試（家長＋小孩流程）
```

### 狀態與資料
- 每台裝置的進度存在 localStorage（key `kidtrader.v1`）。
- 登入後同步到 Firestore：
  - `families/{6碼家庭代碼}`：家長密碼雜湊 `pinHash`、起始資金、`controls[玩家id]`（家長下發的解鎖／重設／改名／移除）
  - `families/{代碼}/profiles/{玩家id}`：玩家完整進度（JSON 字串）
  - `users/{email，點換成逗號}`：這個 Email 屬於哪個家庭、家長或小孩、有哪些玩家
- Email 登入不需要密碼。家長 Email 在新裝置登入時要輸入一次家長密碼（SHA-256 雜湊後比對）。
- 家庭代碼本身就是權限（知道代碼就能讀寫該家庭）。

### 行情資料流程
- `deploy.yml` 排程：台股盤中、美股盤中每 15 分鐘跑 `fetch_data.py live`，每週五 22:00 UTC 跑 `history`。
- 歷史資料：Yahoo Finance chart API 抓日線，重新取樣成週線（以週一為標籤），有變動就由 bot commit「更新歷史行情 [skip ci]」。
- 即時資料：台股優先用證交所 MIS API，失敗再用 Yahoo；美股用 Yahoo。延遲約 15–20 分鐘。
- 整個 repo 目錄（含當次產生的 live.json）上傳成 GitHub Pages artifact 並部署。

### Android
- `MainActivity.java`：WebView 載入網站；JS bridge 讓網頁能存檔（匯出進度）。
- 啟動時查 GitHub API `releases/latest`，若 tag `android-N` 的 N 大於已安裝的 versionCode 就提示更新，
  按「立即更新」在 App 內下載 APK 並用 PackageInstaller 安裝（需要 REQUEST_INSTALL_PACKAGES，第一次要使用者開權限）。
- versionCode ＝ GitHub Actions 的 `GITHUB_RUN_NUMBER`，versionName ＝ `1.0.N`。
- 用 repo 內的固定 keystore（`android/release.keystore`）簽章，新版才能直接覆蓋安裝。自用側載，不上架 Google Play。

## 建置、測試、發版

### 網站
- 沒有建置步驟。push 到 `main` 就會觸發 `deploy.yml` 部署（Pages 來源設為 GitHub Actions）。
- 本機測試：
  ```
  python3 scripts/fetch_data.py history && python3 scripts/fetch_data.py live   # 需要能連 Yahoo / 證交所
  python3 -m http.server
  ```
  連不到外網時，直接用 repo 裡已 commit 的 `data/history/*.json`，live 模式會顯示沒有報價。
- 新增股票：改 `data/symbols.json`，到 Actions 手動跑「更新行情並發布」並勾選「重新抓歷史資料」。

### Android
- push 到 `main` 且改到 `android/**` 或 `android.yml` 時，`android.yml` 建置並發布 Release `android-<run_number>`，附 `trade-simulator.apk`，標為 latest。
- PR 上只建置不發布（但一樣會用掉一個 run number，所以版號會跳號，正常）。
- 想做「假更新」測試 App 內更新：在 `main` 手動 workflow_dispatch `android.yml`，內容不變只是版號變大。
- 本機建置：JDK 17 ＋ Gradle 8.7，在 `android/` 執行 `gradle assembleRelease`。

### 測試
- 沒有單元測試。
- `e2e.yml`（只能手動觸發）：在 ubuntu-24.04 上用 Playwright 1.56.1 對**正式網站和正式 Firebase** 跑家長建家庭→加孩子 Email→孩子登入→同步的流程。會在 Firestore 留下 `e2e-*` 測試使用者和測試家庭（規則禁止刪除）。Ubuntu 26.04 Playwright 還不支援，不要改成 ubuntu-latest。
- `check-firebase.yml`（只能手動觸發）：用 REST GET 讀不存在的文件，確認 Firestore 連得上、規則有效，不寫入任何資料。

## Codex 環境

- 本專案沒有相依套件要安裝：網站是純靜態檔，`scripts/fetch_data.py` 只用 Python 標準函式庫。雲端環境的 setup script 可以留空。
- Android 建置需要 JDK 17 和 Gradle 8.7（AGP 8.5.2，compileSdk 34）。一般不需要在 Codex 裡建 APK：開 PR 後 GitHub Actions 的 `android.yml` 會建置，看它綠燈就代表能編譯。
- Codex 雲端環境預設在 agent 階段**不能上網**。要抓行情或測 Firebase，需在環境設定的 Network access 允許以下網域（只需 GET）：
  `query1.finance.yahoo.com`、`query2.finance.yahoo.com`、`mis.twse.com.tw`、`firestore.googleapis.com`、`www.gstatic.com`、`nkuo-git.github.io`；
  要在環境裡建 APK 另外需要 `services.gradle.org`、`dl.google.com`、`maven.google.com`、`repo1.maven.org`、`plugins.gradle.org`。
  沒開也沒關係：改網頁時用 repo 裡已 commit 的 `data/history/*.json` 加 `python3 -m http.server` 就能在本機測。
- 沒有任何需要放進 Codex 的 secret 或環境變數。
- 修改前後可做的快速檢查：`python3 -m py_compile scripts/fetch_data.py`、`node --check js/app.js`（ES module 語法檢查）、用瀏覽器開本機伺服器實際點一遍。

## Code Review Rules

- 使用者介面文字一律繁體中文，給國中生看得懂；顏色紅漲綠跌。
- 不要加入需要密碼的一般登入（家長密碼除外）、不要讓 Android 更新跳到外部瀏覽器。
- 改 `firestore.rules` 時提醒：repo 裡的規則不會自動生效，要 Nick 到 Firebase 主控台貼上。
- 改 Android 外殼時確認 `versionCode` 仍來自 `GITHUB_RUN_NUMBER`、簽章仍用 `android/release.keystore`，否則使用者無法覆蓋安裝。
- 不要 commit `data/live.json`；`data/history/` 只由排程 bot 更新。

## 外部服務

| 服務 | 用途 |
|---|---|
| GitHub Pages | 架網站 |
| GitHub Actions | 抓行情、部署、建置 APK、實機測試 |
| GitHub Releases ＋ GitHub REST API | 發布 APK、App 檢查新版 |
| Yahoo Finance chart API（query1/query2.finance.yahoo.com） | 歷史與美股延遲報價（非官方、免金鑰） |
| 證交所 MIS API（mis.twse.com.tw） | 台股延遲報價（免金鑰） |
| Firebase / Cloud Firestore（專案 `trade-simulator-690ae`，asia-east1） | 家庭雲端同步、Email 登入對應 |
| gstatic.com CDN | 載入 Firebase JS SDK |

## 金鑰與機密（只列名稱，不寫值）

- **Firebase 網頁設定**：`apiKey`、`authDomain`、`projectId`、`storageBucket`、`messagingSenderId`、`appId`，
  放在 `js/firebase-config.js`（`check-firebase.yml`、`.github/e2e/family.mjs` 也寫死了 `apiKey` 和 `projectId`）。
  這些本來就會公開在網頁裡，不算祕密；安全性靠 `firestore.rules`。
- **Android 簽章**：`android/release.keystore`，alias `tradesim`，`storePassword`／`keyPassword` 寫在 `android/app/build.gradle`。
- **`GITHUB_TOKEN`**：Actions 自動提供，用來 push 歷史資料、建立 Release。沒有設定任何 repository secret。
- Firebase 主控台的登入帳號在 Nick 手上（Google 帳號），改規則或看資料要他操作。

## 重要決定和原因

- **純靜態＋GitHub Pages**：免費、不用維護伺服器。瀏覽器不能直接抓 Yahoo／證交所（CORS），所以改由 Actions 定時抓成檔案。
- **延遲報價而非即時**：免費來源只有延遲報價，練習用夠了。
- **週線**：歷史挑戰一週一週前進，週線夠用且檔案小。
- **紅漲綠跌**：照台灣習慣。
- **定期定額 0050 當對手**；但 Yahoo 的 0050 歷史從 2008-12 才有，2008 金融海嘯挑戰的基準改用加權指數（TWII）。
- **Firebase Firestore 同步、不用 Firebase Auth**：Nick 要求家長和小孩用不同手機；之後要求「用 Email 識別就好，不需要密碼」。
  所以規則是 open-by-path：知道路徑（家庭代碼或 Email）就能讀寫，但不能列出全部家庭或使用者。
- **家長密碼**只在家長 Email 換新裝置時要求，避免小孩打家長 Email 進去改設定。
- **Android 用 WebView 外殼**：網站更新後 App 自動是新內容，只有外殼改版才需要更新 APK。
- **keystore commit 進 repo**：讓 CI 每次用同一把鑰匙簽章、可以覆蓋安裝；這是自用側載 App 的取捨。
- **App 內更新，不開瀏覽器**：Nick 明確要求（2026-10-24，android-7 起）。
- **logo 選 C「K線三兄弟」**：Nick 從 4 個方案中選的（2026-10-24）。

## 已知問題與風險

- **排程不準**：GitHub 的 cron 在負載高時會延遲或跳過，實際上延遲報價常常好幾個小時才更新一次，不是每 15 分鐘。
- **公開 repo 的排程會在 60 天沒有活動時被 GitHub 自動停用**。目前每週 bot commit 歷史資料應該能維持活動，但如果停了要到 Actions 頁面重新啟用。
- **Firestore 規則沒有身分驗證**：任何人只要猜到家庭代碼（6 碼）或知道某人的 Email，就能讀寫那份資料。對自家小孩用可接受，不適合公開給陌生人。
- **規則禁止刪除**，所以 e2e 測試留下的資料（測試家庭 `SX733P`、`AJJCLW`，`e2e-` 開頭的使用者）只能從 Firebase 主控台手動刪。
- **keystore 和密碼在公開 repo**：理論上別人可以簽出能覆蓋安裝的 APK。不過 App 只從這個 repo 的 Releases 下載更新。
- 雲端開發環境如果沒開網路或沒把下面「Codex 環境」列的網域加進允許清單，就抓不到真實行情、也打不開正式網站；要測正式網站最可靠的是跑 `e2e.yml`。
- `sw.js` 快取名稱固定為 `kidtrader-v1`；因為是先網路後快取，一般不影響更新。
- Firebase JS SDK 從 CDN 載入，CDN 掛掉時同步會失效（單機玩不受影響）。
- 未登入（「先不連線」）時進度只在那台裝置，換裝置要用家長專區的匯出／匯入。

## 待辦（沒有正在進行的工作）

目前沒有開著的 PR 或未完成的需求。可以考慮的事：
- 清掉 Firestore 裡的 e2e 測試資料（需要 Nick 在主控台操作）。
- 刪除已經 squash 合併過的舊分支 `claude/project-thread-2t694b`（PR #2、#3）、`claude/project-thread-raebzx`（PR #1），以及交接 PR #4 合併後的 `claude/project-thread-pq9klb`。
- 如果要更穩：考慮 Firebase Auth（Email 連結登入）並收緊規則；把 keystore 移到 repository secret。
- 若需要更準時的報價更新，改用外部排程觸發 `workflow_dispatch`。

## Nick 的偏好與規則

- 用**繁體中文**溝通，App 介面也全繁中；說明要白話、一步一步，他會照著做。
- commit 訊息和 PR 標題用繁體中文，描述這次改了什麼（例如「Android 更新改成在 App 內下載並安裝，不再開瀏覽器」）。
- 改動走 PR，**合併前先問 Nick**，他回「合併」才合併。PR 上會建置 APK 確認能編譯再請他合併。
- 不要開瀏覽器讓使用者自己下載安裝，更新要在 App 內完成。
- 登入只用 Email，不要密碼（家長密碼除外）。
- 顏色紅漲綠跌。
- 對象是國中生：文字、說明、課程要小孩看得懂。
- 外部操作（Firebase 主控台建資料庫、貼規則）需要 Nick 自己做時，給完整可貼上的內容與步驟。

## 不在 repo 裡的東西（只有 Nick 能存取）

- Firebase 專案本身：Firestore 資料、實際生效的安全規則（repo 的 `firestore.rules` 是副本，改了要手動貼到主控台）、主控台帳號。
- GitHub 設定：Pages 來源＝GitHub Actions、Actions 權限、已發布的 Releases／APK（目前有 android-1、3、4、5、7、8，最新是 android-8）。
- 部署產物裡的 `data/live.json`。
- 過去在 Claude 上的對話紀錄（重要決定和原因已整理進 `docs/HISTORY.md` 和本文件，不需要原始紀錄）。

設計素材已經搬進 `docs/design/`；第一版原始碼壓縮檔和 repo 第一個 commit（e5f986c）內容相同，所以沒有另外放。
