# WebM 播放器

電腦和 Android 都能用的 WebM 音檔播放器（PWA 網頁程式），安裝後可離線使用。

- 選檔 → 「▶ 放 / ⏸ 停」
- 速度 `<  1.00x  >`：每按一下 ±0.05（範圍 0.25–3.00），點中間數字重設為 1.00
- 按「停」時自動記錄進度和速度，下次開同一個檔（檔名＋大小相同）自動從該處繼續
- 跳轉：輸入 時 : 分 : 秒 →「跳轉」（或按 Enter）從該處開始播放；時數不設上限（可超過 24 小時、上百小時）
- 播完會清除記錄；超過 7 天沒動的記錄會自動刪除
- 音檔只在本機讀取，不會上傳
- 電腦鍵盤：空白鍵 放/停、← → 倒退/前進 5 秒、`[` `]` 減/加速

## 附近傳檔（類似 LocalSend）

1. 兩台裝置連同一個 Wi‑Fi，都按右上角的 📡 圖示啟用 → 各自得到代碼（手機 `m123`、電腦 `c456`）
2. 幾秒後會出現對方的代碼按鈕 → 點下去 → 選檔案（可多選）→「傳送」
3. 接收端跳出確認 →「接受」→ 收完自動存到預設的下載資料夾

說明與限制：

- 瀏覽器無法發 UDP 廣播，也無法和真正的 LocalSend App 互通。找裝置時透過 PeerJS 公共伺服器（`0.peerjs.com`）交換代碼和連線資訊，因此**啟用時需要網路**；公網 IP 相同的裝置會互相看到。
- 檔案用 WebRTC 點對點直接傳（加密），不經過伺服器，也不使用 TURN 中繼。所以 Wi‑Fi 若開了「AP 隔離」（常見於訪客網路、部分公司網路），會找得到對方但傳不過去。
- 接收端會把檔案先放在記憶體再存檔，非常大的檔案（例如 1 GB）在手機上可能不夠記憶體。
- 一次收多個檔案時，Chrome 第一次會詢問「允許下載多個檔案」，請選允許。
- PeerJS 函式庫在 `peerjs.min.js`（v1.5.5），已加入離線快取。

## 本機測試

在 `player` 資料夾裡執行：

```powershell
uv run python -m http.server 8000
```

（如果在上一層 `Y2M` 資料夾執行，要改成 `uv run python -m http.server 8000 -d player`。）

用 Chrome 開 <http://localhost:8000>。（離線功能需要 http/https，直接雙擊 index.html 可以播放，但無法安裝和離線使用。）

## 發布到 GitHub Pages

1. 在 GitHub 建立新的 **public** repo，例如 `webm-player`
2. 進 repo →「Add file → Upload files」，把本資料夾裡除了 README 以外的檔案全部拖上去：
   `index.html`、`sw.js`、`peerjs.min.js`、`manifest.webmanifest`、`icon.svg`、`icon-192.png`、`icon-512.png`、`icon-maskable.png`
3. Settings → Pages → Build and deployment → Source 選「Deploy from a branch」，Branch 選 `main`、`/ (root)` → Save
4. 等一兩分鐘，網址會是 `https://<你的帳號>.github.io/webm-player/`

## 安裝

- **Android**：Chrome 開上面網址 → 右上選單 →「安裝應用程式」或「加到主畫面」
- **電腦**：Chrome / Edge 開網址 → 網址列右側的安裝圖示

第一次需要連網；之後開飛航模式也能從主畫面開啟使用。

### 不想出現在應用程式清單？

安裝成 App 後，會出現在 Android 的應用程式抽屜和「設定 → 應用程式」、Windows 的開始功能表和「已安裝的應用程式」。這是系統行為，程式無法關閉。不想這樣的話就不要安裝，改用：

- **Android**：Chrome 選單 →「加到主畫面」→ 選 **「建立捷徑」**（不要選「安裝」）
- **電腦**：存成書籤

不安裝一樣能離線使用：只要連網開過一次，程式就已快取在瀏覽器裡。差別只是會在 Chrome 分頁中開啟（上方有網址列），不是獨立視窗。

## 改版

修改檔案後，把 `sw.js` 第一行的 `webm-player-v1` 版本號加 1，再上傳到 GitHub。使用者下次連網開啟時會自動更新（有時需要關掉 App 再開一次）。
