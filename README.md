# maimai DX International — Song Database

> 純前端的 maimai でらっくす（maimai DX）國際版歌曲資料庫，整合定數查詢、Rating 試算與目標攻略建議。

這是一個單檔 HTML 的網頁工具，提供 maimai DX 國際版的歌曲／譜面資料瀏覽，並內建 **Rating 計算機** 與 **Rating Advisor（目標攻略建議）**。歌曲資料透過自架的 Cloudflare Worker API 取得（後端再向 `arcade-songs.zetaraku.dev` 取資料並以 KV 快取），前端完全靜態。

## 主要功能

採頁籤式單頁介面，分為三大功能頁：

- **🎵 SONGS（歌曲資料庫）**
  - 以歌名 / 藝術家搜尋。
  - 依難度（BASIC / ADVANCED / EXPERT / MASTER / RE:MASTER / 宴譜 UTAGE）、類別（CATEGORY）、版本（VERSION）篩選。
  - 可依歌名 / 等級 / 版本排序，分批「載入更多」。
  - 點擊歌曲開啟彈窗，顯示各難度的等級、定數，以及 SSS+ / SSS 對應 Rating。
  - 封面圖直接引用官方 `maimaidx-eng.com` 圖庫。
  - 頂部狀態列顯示連線狀態與最後更新時間，可手動「↺ 更新」強制刷新後端資料。
- **⭐ RATING CALC（Rating 計算機）**
  - 輸入 Best 50 與 Recent 15 合計，估算總 Rating。
  - 單曲試算：輸入定數，列出在 S / S+ / SS / SS+ / SSS / SSS+ 各成就率下的單曲 Rating。
  - 內建成就率係數對照表（97% ×20.0 ～ 100.5%+ ×22.4）。
  - 提供 Master / Re:Master 定數一覽與各成就率 Rating。
- **📈 ADVISOR（Rating Advisor）**
  - 輸入目前 Rating 與目標 Rating（含 10000～15000 快速目標按鈕），分析達標所需的提升路徑。
  - 可選填 Best 50 目前最低貢獻值，產生更貼近現況的推薦攻略。

## 技術棧

- **純前端**：單一 HTML 檔（HTML + CSS + 原生 JavaScript），無建置工具、無前端框架。
- **後端 API（外部相依）**：歌曲資料來自 Cloudflare Worker（`const API_BASE` 設定），Worker 向 `arcade-songs.zetaraku.dev` 取資料並以 **KV 快取 6 小時**。前端以 `fetch` 呼叫 `${API_BASE}/api/songs`（加 `?refresh=1` 可強制刷新）。
- **非 PWA**：本專案沒有 `manifest.json` / Service Worker，是一般網頁，不具離線安裝能力。
- **字型**：Google Fonts `Orbitron`、`Noto Sans TC`。
- **介面語言**：繁體中文（zh-TW）。

## 檔案結構

```
maimai-/
├── index.html        # 主程式，API_BASE 已指向正式 Worker（約 46KB）
├── index-final.html  # 與 index.html 內容完全相同（備份／最終版副本）
└── maiami.html       # 與 index.html 功能相同，但 API_BASE 為未設定的範本佔位字串
```

三個檔案的差異說明：

- **`index.html` 與 `index-final.html`**：內容**完全相同**，`API_BASE` 已設定為正式後端，開箱即可連線。
- **`maiami.html`**：除了 `API_BASE` 仍是範本佔位值 `https://YOUR_WORKER_NAME.YOUR_SUBDOMAIN.workers.dev` 之外，與 `index.html` 完全相同。可視為「待設定的範本版」——需自行填入 Worker URL 才能載入資料。

> 換言之，三檔的唯一實質差異就是 `API_BASE` 設定值；功能、版面、計算邏輯皆一致。

## 如何使用

1. 直接用 `index.html`（已連好正式後端）即可開箱使用：部署到任意靜態空間或本機開啟，等待頂部狀態列顯示連線成功後即可瀏覽資料。
2. 若要使用自己的後端：複製 `maiami.html`（範本版），用文字編輯器打開，找到
   ```js
   const API_BASE = 'https://YOUR_WORKER_NAME.YOUR_SUBDOMAIN.workers.dev';
   ```
   改成你實際部署的 Cloudflare Worker URL，例如 `https://maimai-db-api.yourname.workers.dev`，存檔後開啟即可。
3. 進入後可在 `SONGS / RATING CALC / ADVISOR` 三個頁籤間切換使用查詢與試算功能。

> 注意：歌曲資料需要後端 Worker 正常運作；若 `API_BASE` 未設定或無法連線，頁面會顯示設定提示與錯誤狀態。
