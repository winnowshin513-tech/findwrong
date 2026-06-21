# 改錯字練習本

一個給孩子練習「找錯字、手寫訂正」的小工具，內建首頁、開始測驗、題庫維護、改考卷、寫過的題目五個畫面。資料儲存在瀏覽器本機（localStorage），不需要後端伺服器。

## 檔案說明

```
index.html      網頁主檔
styles.css      樣式（已編譯好，不用再處理）
app.js          程式邏輯（已打包好，不用再處理）
manifest.json   PWA 設定（讓手機/平板可「加入主畫面」）
sw.js           離線快取（造訪過一次後，沒網路也能繼續用）
icon-192.png    App 圖示
icon-512.png    App 圖示
fonts/BpmfGenSekiGothic-R.ttf   題目文字使用的字體（源樣注音黑體）
```

這些檔案彼此用相對路徑互相參照，**請維持原本的資料夾結構**（`fonts` 要是一個子資料夾，其餘檔案放根目錄），不要打散。

字體檔約 7.8MB，第一次連線會下載一次，之後瀏覽器／離線快取會記住，不用每次重新下載。

## 放到 GitHub Pages，用網址跨裝置使用

1. 到 GitHub 建立一個新的 Repository（Public 或 Private 皆可，Private 也能開 Pages）。
2. 把這些檔案上傳到 repo 的「根目錄」，**並保留 `fonts` 這個子資料夾**：
   - 網頁版操作：開啟 repo → **Add file → Upload files** → 把 `index.html`、`styles.css`、`app.js`、`manifest.json`、`sw.js`、`icon-192.png`、`icon-512.png` 直接拖進去 → Commit。
   - 接著再上傳 `fonts` 資料夾：再次 **Add file → Upload files**，把整個 `fonts` 資料夾（含 `BpmfGenSekiGothic-R.ttf`）拖進去（GitHub 網頁版支援直接拖資料夾，會自動保留 `fonts/` 路徑）→ Commit。
   - 若已經有舊版檔案在 repo 裡，這次上傳會直接覆蓋同名檔案即可（更新字體＋程式邏輯）。
3. 進入 repo 的 **Settings → Pages**。
4. 在「Build and deployment」→ Source 選 **Deploy from a branch**，Branch 選 **main**，資料夾選 **/(root)**，按 **Save**。
5. 等 1–2 分鐘，畫面會出現網址，格式通常是：
   `https://你的帳號.github.io/repo名稱/`
6. 之後在平板、手機、電腦上，只要打開這個網址，就是同一份程式（畫面會依螢幕大小自動放大填滿）。

## 關於資料儲存

- 每個瀏覽器（裝置）各自儲存自己的作答紀錄，**不會自動跨裝置同步**。例如在平板上用 Chrome 作答的紀錄，不會出現在手機 Safari 裡。
- 若想要「彥碩/彥綸無論用哪台裝置都看到同一份資料」，目前版本不支援，如果之後需要這個功能（例如加上雲端同步），可以再請我加上。
- 同一台裝置、同一個瀏覽器，重新整理或關閉再打開都不會遺失資料。

## 加入主畫面（可選，更像一個 App）

- **iPad（Safari）**：開啟網址 → 分享 → 加入主畫面。
- **Android（Chrome）**：開啟網址 → 右上角選單 → 安裝應用程式 / 加到主畫面。

加入主畫面後會以全螢幕、無網址列的方式開啟，且首次造訪後即使沒有網路也能繼續使用（已快取網頁內容）。

## 之後想再修改畫面或功能？

直接把這次的需求告訴我即可，我會重新產生整套檔案讓你覆蓋上傳到 GitHub。
