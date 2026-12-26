<p><img src="assets/images/app-icon.png" alt="Emby Companion" width="96" height="96"></p>

# Emby 觀影助手

[English](README.md) | [简体中文](README.zh-CN.md) | **繁體中文**

---

**更優雅地探索、訂閱與播放你的 Emby 媒體庫**

Emby 觀影助手是一款免費的原生 Mac 應用程式。瀏覽影視榜單，同步 Emby 媒體庫，看看哪些作品已入庫、哪些劇集還缺幾集。想看的作品已入庫，就用內建播放器直接觀看。還沒入庫，可以透過 Seerr 提出請求，或用 MoviePilot 訂閱。

**沒有 Emby 伺服器也可以使用。** 設定自己的 TMDB API Key，即可獨立瀏覽榜單、探索 48 個廠牌與平台、搜尋影視和人物，查看評分與簡介。Emby 與訂閱服務都可依需求連線。

[下載 GitHub 版（Mac）](https://github.com/ffinly/emby-companion/releases/latest) · [官網](https://mc.gpt2d.com?utm_source=github) · [少數派介紹](https://sspai.com/post/116958) · [版本記錄](https://github.com/ffinly/emby-companion/releases) · [問題與建議](https://github.com/ffinly/emby-companion/issues/new/choose)

本儲存庫提供安裝包、使用說明與問題回報；應用程式閉源，不提供影視資源、伺服器帳號或第三方服務憑證。

## 下載版本

### GitHub 版（Mac）

**GitHub 版完全免費，無需購買 Pro。** 支援連線至一個 Emby 伺服器，同一個伺服器可設定多條線路。設定和快取儲存在本機，支援加密備份與還原。App Store 版另提供 iCloud 同步。兩版共用核心程式碼，通用改進和適用的修正會同步。

**預設啟用內建播放器**，無需另裝播放軟體。也可在「連結與設定 → 播放 → 預設播放器」切換至 SenPlayer、Infuse 或 VidHub。

### App Store 版（iPhone、iPad、Mac）

**觀影助手已在 App Store 上架，歡迎使用。** TMDB 相關功能免費，包括瀏覽榜單和片單、廠牌探索，以及透過 TMDB 搜尋影視與人物等。連線至 Emby、Jellyfin 或飛牛影視（Fygo TV）媒體庫，以及使用訂閱服務，均需解鎖 Pro。Pro 可在 App 內一次買斷，支援家人共享。

除中國大陸和阿富汗外，其他 App Store 地區皆可下載。 [App Store 下載](https://apps.apple.com/app/apple-store/id6839256973?pt=129864094&ct=github&mt=8)

**TestFlight** 各地區皆可透過邀請連結加入。測試版內購使用 Apple 沙盒，不會實際扣款。 [加入測試](https://testflight.apple.com/join/637gGQZd)

Apple TV 版仍在開發中。

## 介面預覽

截圖會隨頁面的淺色或深色主題自動切換。

### iPhone（App Store 版）

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/iPhone.zh-TW.dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/images/iPhone.zh-TW.png">
  <img src="assets/images/iPhone.zh-TW.png" alt="觀影助手：iPhone 版截圖">
</picture>

*瀏覽榜單和片單，搜尋媒體庫，在 TMDB 查看人物作品。*

### Mac

macOS 26 及以上版本採用 Liquid Glass 外觀，較早版本使用經典樣式。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/home.zh-TW.dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/images/home.zh-TW.png">
  <img src="assets/images/home.zh-TW.png" alt="Emby 觀影助手：首頁廠牌探索">
</picture>

*首頁廠牌探索。連線並同步 Emby 後可顯示媒體庫；有可續播記錄時顯示「繼續觀看」。*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/poster-wall.zh-TW.dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/images/poster-wall.zh-TW.png">
  <img src="assets/images/poster-wall.zh-TW.png" alt="Emby 觀影助手：榜單篩選與海報網格">
</picture>

*瀏覽影視榜單，篩選作品並查看 Emby 入庫狀態。*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/what-to-watch.zh-TW.dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/images/what-to-watch.zh-TW.png">
  <img src="assets/images/what-to-watch.zh-TW.png" alt="Emby 觀影助手：選片牆">
</picture>

*選片牆：從核心片單或媒體庫，挑選下一部想看的電影或劇集。*

## 配合 Emby Collection Sync 使用

如果你希望在 Emby 伺服器端按榜單自動建立合集，可配合 [Emby Collection Sync](https://github.com/ffinly/emby-collection-sync) 使用。腳本負責同步片單、整理 Emby 合集，並按設定透過 MoviePilot 自動補片。

Emby 觀影助手會線上讀取該專案的公開榜單設定，並在本機保留最近一次成功同步的榜單。連線同一 Emby 伺服器後，可核對入庫與缺集、選片播放或手動訂閱。應用程式內合集根據庫內電影使用 TMDB 資訊自動建立，不顯示伺服器自訂合集。兩個專案均可獨立使用，也可組合成從片單整理到 Mac 選片觀看的一套方案。

## 主要功能

### 發現影視

- **選片牆**：連結 Emby、同步媒體庫並補全庫內 TMDB 資料後，從核心片單已入庫作品或整個媒體庫挑選電影和劇集，支援未觀看篩選、全螢幕海報牆及獨立深淺色外觀。合集資訊更新和庫外片單資料補全不影響進入。
- **片單牆**：查看核心片單的入庫和觀看進度，在「核心片單設定」中調整順序，在觸控式軌跡板上左右滑動翻頁。
- **榜單探索**：瀏覽 IMDb、豆瓣、TMDB、影展與獎項等榜單，查看排名和入庫狀態；從作品詳情查看收錄它的榜單。預設榜單隨 [Emby Collection Sync](https://github.com/ffinly/emby-collection-sync) 更新，也可透過「新增 TMDB 片單」匯入線上片單。
- **廠牌探索**：按電影廠牌、動畫廠牌、歐美劇集和亞洲劇集瀏覽 48 個廠牌與平台的作品，支援作品篩選，顯示入庫、觀看和訂閱狀態。
- **搜尋與人物作品**：按片名、人物、合集名稱或編號搜尋，支援 TMDB／IMDb 編號及作品連結；片名留空可瀏覽所選地區的熱門影視。查看作品宣傳語、簡介、評分、演職人員與人物作品集，人物作品支援依演員、導演、編劇等參與身分篩選；詳情頁可就地展開演職人員的庫內其他作品，也可前往 TMDB、IMDb 和豆瓣。電影詳情頁還可連結至 Letterboxd。
- **核心片單入庫率** 選擇你關心的片單，重複收錄的作品只統計一次。點選首頁入庫率，直接查看已入庫的核心片單作品。
- **分享海報**：為作品、片單、人物和合集製作海報，儲存圖片或直接分享。片單海報可選擇 3:4 或 9:16 的比例，也可切換淺色和深色外觀。

### 媒體庫與播放

- **首頁與繼續觀看** 從首頁進入電影、劇集或合集，或從「繼續觀看」接著看上次的版本。電影統計包含短片。
- **片單篩選** 在媒體庫依全部、核心片單、其他片單或未入選篩選作品，還可以搭配觀看狀態、年份和類型。
- **媒體庫與合集**：瀏覽 Emby 電影、劇集、季度與分集，支援電影／劇集／短片篩選，查看可播放版本並管理觀看狀態；可從播放版本或分集按右鍵查看檔案及影片、音訊、字幕軌道資訊。在「設定 → 外觀」中可隱藏觀看記錄與進度，也可單獨隱藏首頁媒體庫或「繼續觀看」。
- **TMDB 合集**：根據庫內電影自動建立合集，查看完整成員、集齊狀態與缺少作品，支援篩選、排序及批次訂閱。
- **作品比對**：Emby 缺少 TMDB ID 時，優先使用 IMDb ID 查詢。影集也可使用 TVDB ID 查詢。無法確認唯一結果時，保留 Emby 原有資料。
- **劇集組**：有可用劇集組時，在劇集播放區域的季度選單中查看自動推薦或手動切換，補全對應的分集標題與簡介；季集編號和播放順序保持不變。
- **入庫與缺集核對**：根據已同步的 Emby 資料顯示入庫狀態，依目前分季或劇集組核對缺季與缺集，並顯示缺少的集號。尚未核對或總集數未知時會另行提示。無需連線至訂閱服務即可核對缺集。
- **內建播放器** 在獨立視窗中播放，支援全螢幕、子母畫面、選集、章節、倍速、音軌和字幕。
- **多線路與外部播放** 同一 Emby 伺服器可分別指定同步和播放線路。也可以使用 SenPlayer、Infuse 或 VidHub 播放，並將觀看進度同步回 Emby。
- **分段影片** 同一版本的多個分段在版本清單和「繼續觀看」中合併顯示。預設選取上次觀看的分段，可按 `PART 1`、`DISC 2` 等標記選段，將滑鼠移到分段上即可查看完整檔名。各分段分別記錄進度，完整版本之間仍會同步進度。

### 訂閱、快取與備份

- **Seerr 請求**：連線至自己的 Seerr 伺服器後，可在作品詳細資訊頁面請求電影或按季請求影集，在「請求管理」中查看處理進度。
- **MoviePilot 訂閱**：連接自己的 MoviePilot 伺服器後，可為尚未入庫的電影或缺集的季度提交訂閱。系統會自動略過已有的訂閱。你可以搜尋訂閱，也可以批次暫停、恢復或取消訂閱。
- **預設服務**：同時連線至 Seerr 和 MoviePilot 時，兩邊的記錄會分別同步。可在「連結與設定」中切換預設服務。
- **資料與圖片快取**：同步片單與媒體庫時自動補全所選語言的 TMDB 資料，供國家、類型篩選與作品詳情使用；連結 Emby 後還會快取人物及整季分集資料，圖片按需載入。可查看同步結果、重試失敗項目，並管理快取或重建本機搜尋索引。支援自動偵測與修復 TMDB 快取中遭污染的片名和人物姓名，也可手動修正。
- **備份與還原**：按需選擇設定、片單、快取及使用偏好，匯出加密備份並選擇還原範圍。

## 語言與顯示

在「連結與設定 → 語言」分別設定介面、預設片單、TMDB 中繼資料及海報語言。介面支援 33 種語言，也可跟隨系統。預設片單和 TMDB 中繼資料可跟隨介面，也可獨立選擇語言。

榜單同步會讀取並快取上游提供的多語名稱，切換已有名稱無需重新下載。影視與人物資料、分集資訊及同步歷史中的作品名稱跟隨 **TMDB 中繼資料語言**，不同語言資料分別快取；缺少對應資料時保留可用的 Emby 內容。資料重新整理只更新本機，不改寫伺服器中繼資料。

海報可選原語言、中文或英文。已有圖片可重複使用，未快取圖片仍需連線。媒體庫名稱支援預設中英對照與自訂顯示名稱，留空保留原名稱，僅影響本應用程式。

在「連結與設定 → 外觀」選擇外觀模式（自動／淺色／深色，預設跟隨系統）、調整海報大小，並在支援的系統上切換 Liquid Glass 與經典樣式。

## 鍵盤快捷鍵（macOS）

| 快捷鍵 | 操作 |
| --- | --- |
| ⌘1 / ⌘2 / ⌘3 | 首頁 / TMDB 搜尋 / Emby 媒體庫 |
| ⌘4 | 選片牆 |
| ⌘5 | 本次最後瀏覽的榜單或廠牌；沒有記錄時開啟預設榜單 |
| ⌘6 | 開啟預設服務的請求管理（Seerr）或訂閱管理（MoviePilot） |
| ⌘, / ⌘R / ⌘F | 設定 / 重新整理目前頁面 / 搜尋 |
| ⌘[ | 返回上一頁；詳情中關閉目前詳情 |
| ⌘] | 前往瀏覽歷史中的下一頁（有前進記錄時可用） |
| 方向鍵 | 在作品與分集卡片間移動選取；預覽開啟時切換作品 |
| 空白鍵 | 預覽滑鼠指向或鍵盤選取的作品；再按關閉 |
| Return | 開啟完整詳情；播放對話框中執行目前選項 |
| Esc | 關閉目前預覽、詳情或播放對話框；無浮層時清除選取 |
| Tab / Shift+Tab | 切換播放對話框選項，亦支援方向鍵和滑鼠懸停選擇；點空白處可關閉對話框 |

**使用內建播放器時**，按空白鍵暫停或繼續。拖曳進度條時向上移動滑鼠，可更精細地調整時間。按 Esc 優先取消拖曳或收起選單，回到播放畫面後再按 Esc 離開全螢幕。

**全螢幕選片牆內**：P 暫停／繼續漂移，D 切換深淺色；在牆面上按 Esc 後，3 秒內再按一次返回。

其他瀏覽頁面中，海報及卡片下方文字皆支援空白鍵預覽。捲動保留鍵盤選取項目；選取卡片移出可視範圍，或滑鼠接手後重新開始鍵盤操作時，從目前完整可見的第一張開始。

輸入框取得焦點時，方向鍵、空白鍵、Return 和 Esc 維持輸入框的原有操作。⌘F 會全選既有搜尋文字；按 Return 送出搜尋後釋放輸入焦點，不自動選取結果，按方向鍵才開始選取。

## 下載與初次使用

需要 **macOS 14.4 或更新版本**，通用安裝包支援 **Apple Silicon 與 Intel**。從 [最新 Release](https://github.com/ffinly/emby-companion/releases/latest) 下載 DMG，將 **Emby Companion.app** 拖入「應用程式」；取代舊版前先結束應用程式。

也可以透過 [Homebrew](https://brew.sh/) 安裝：

```bash
brew install --cask ffinly/tap/emby-companion
```

安裝後仍可在應用程式內檢查及安裝更新。

### 首次設定

全新安裝後，首頁會顯示「快速設定」。你可以手動設定、體驗「離線示範」，或從加密備份檔還原。已有設定的使用者可從「連結與設定 → 關於應用 → 快速設定」重新開啟。

1. **設定 TMDB API**：個人使用可免費申請自己的 API Key。展開「如何申請 API Key」，按步驟開啟 [TMDB API 設定](https://www.themoviedb.org/settings/api)，閱讀 [API 使用條款](https://www.themoviedb.org/api-terms-of-use)，將 **32 位 API Key（v3）**填入應用程式，再點「測試並儲存」；不要填更長的 API Read Access Token。
2. **設定 Emby 伺服器（可選）**：填入伺服器位址、使用者名稱和密碼，點「登入並同步 Emby」。媒體庫會在背景同步，無需 Emby Premiere；沒有 Emby 可以跳過，仍可瀏覽榜單、搜尋和廠牌。
3. **設定訂閱服務（可選）**：選擇 Seerr 或 MoviePilot。跳過 Emby 時，這一步也會自動跳過。
   - **Seerr**：先填入可信任的 Seerr 服務位址，按一下「繼續」或按 Return 鍵。依伺服器提供的選項，使用 Emby 帳號、Seerr 本機帳號或 Seerr API Key 登入。若偵測失敗，可參照 Seerr 網頁版手動選擇登入方式。
   - **MoviePilot**：填入服務位址，使用帳號和密碼登入。如有提示，請輸入驗證碼。也可使用至少 **16 個字元**的 API 權杖，權杖可從 MoviePilot「設定 → 系統 → 基本設定」複製。
4. 設定完成後點選「開始使用」。榜單和媒體庫會在背景同步。連結 Emby 後，可在「連結與設定 → 播放 → 預設播放器」選擇內建播放器或已安裝的外部播放器。

TMDB 的 API 位址與圖片位址通常保持預設，僅使用自建反向代理時修改。「TMDB 代理」僅用於 TMDB 資料、圖片和片單；未啟用時跟隨系統代理。軟體更新、Emby、Seerr 與 MoviePilot 始終跟隨系統代理。

可分別清除 TMDB、Seerr 和 MoviePilot 的設定。清除 TMDB 設定需先登出 Emby，代理設定會保留。登出 Emby 會清除其位址、帳號、權杖、線路及本機媒體庫、專屬圖片和搜尋索引，保留 TMDB 片單、共用快取、訂閱服務設定與應用程式偏好。尚未回傳的播放進度獨立保留，重新登入原伺服器與帳號後繼續同步，不修改伺服器上的媒體或觀看記錄。

<a id="zh-hant-emby-routes-and-players"></a>

## 線路與播放器

登入後，在「連結與設定 → Emby → 線路管理」新增和管理線路。同一伺服器與帳號的多條線路共用媒體庫快取，可分別指定同步主線路與預設播放線路。透過連結預覽並匯入設定時，GitHub 版使用 `ecplayer://importserver`，新版 App Store 和 TestFlight 版使用 `mediacompanion://importserver`。格式請見「線路管理 → 透過連結匯入 Emby 伺服器」。如果應用程式提示 Emby 登入已失效，可以重新登入並沿用現有線路和本機快取。

### 內建播放器

從作品詳情、媒體庫或「繼續觀看」開啟影片，播放進度會同步回 Emby。

| 想做什麼 | 操作 |
| --- | --- |
| 開播時直接使用全螢幕 | 在播放設定中開啟「預設全螢幕播放」。預設使用獨立視窗。 |
| 連續追劇 | 「自動播放下一集」預設開啟。連續播放和手動選集都會優先配對這次選擇的版本。例如，選了 4K 後，某一集只有 1080p，後續有 4K 時會自動切回。 |
| 切換版本 | 切換同一集或同一部電影的版本時，優先從目前進度繼續播放。 |
| 調整倍速 | 開啟倍速選單查看目前可用的選項，最高支援 3×。 |
| 跳過片頭或片尾 | 兩個自動跳過選項預設關閉。影片有可辨識的片段標記時，可以手動跳過。 |
| 選擇劇集 | 在選集清單中查看觀看進度和可用的影片規格。點選某一集即可切換。 |
| 調整字幕 | 在播放視窗調整字幕大小和位置。同一次連續播放會沿用這些調整。 |

內建播放器使用 [AetherEngine](https://github.com/superuser404notfound/AetherEngine)。如果某個片源播放異常，可切回熟悉的外部播放器。

### 外部播放器

選擇外部播放器時，請先在 Mac 上安裝對應的應用程式。

| 外部播放器 | 支援關閉播放視窗後回傳進度的版本 |
| --- | --- |
| SenPlayer | 6.1.1 及以上 |
| Infuse | 8.4.7 及以上 |
| VidHub | 2.3.5 及以上 |

外部播放器的進度回傳無需單獨開啟。**觀看結束時請關閉播放視窗，避免直接結束外部播放器。** 應用程式只同步播放器實際回傳的進度，網路異常時可在首頁重試。

播放期間建議保持本程式執行，以維持 Emby 工作階段與播放歷史。僅關閉本程式視窗不影響保活；完全結束本程式或偵測到播放器結束後會停止保活，但仍可接收稍後送達的有效進度回呼。

### 播放記錄

在「連結與設定 → 播放 → 查看播放日誌」查看播放器呼叫、保活、回呼與同步記錄，支援篩選、搜尋、按播放請求查看及匯出 `.log`。記錄與展開的 Ping 明細隨捲動自動載入；成功 Ping 預設隱藏，在全部檢視中合併顯示。日誌僅儲存在本機，保留最近 7 天、最多 20,000 筆，不記錄播放連結與金鑰。

## 軟體更新

使用 GitHub 版時，可在「連結與設定 → 軟體更新」手動檢查更新，或啟用自動檢查與下載。下載顯示進度，支援中斷後續傳；驗證通過後由使用者選擇安裝並重新啟動，驗證失敗會停止安裝。失敗時可查看並複製本次更新的診斷詳情。

支援多語言的更新日誌隨目前介面語言顯示；舊版單語言日誌保留原文。

## 快取與備份

「連結與設定」提供快取清理、本機搜尋索引重建及加密備份。清理本機快取不刪除 Emby 伺服器內容，連結與登入資訊保留；之後可重新同步。「TMDB 快取清理」可單獨清除搜尋結果快取，保留片單、媒體庫資料與圖片。

更換裝置時，可以匯出加密備份移轉設定。若要一併移轉媒體快取或目前帳號的觀看紀錄，請勾選下表中的對應項目。

| 備份內容 | 包含的資料 |
| --- | --- |
| TMDB API 設定 | API 位址、圖片位址與 API Key |
| 訂閱伺服器設定 | MoviePilot、Seerr 的位址、帳號、登入憑證和預設服務 |
| TMDB 榜單 | 榜單內容、自訂片單、片單設定與核心片單範圍 |
| TMDB 快取 | 影視、合集、分集、人物與劇集組資料及圖片 |
| 媒體伺服器設定 | 伺服器、線路、目前帳號、登入權杖及觀看記錄 |
| 媒體庫備份 | 媒體庫、本機合集、分集、劇集組選擇及 Emby 圖片 |
| 使用偏好 | 語言、外觀、播放與隱私偏好 |

匯出時選擇內容，設定至少 **8 個字元**的密碼，儲存為 `.ecbackup`；未設定服務對應的項目不可選擇。還原時可再次選擇備份中包含的範圍：設定、榜單與偏好取代對應內容，快取合併。核心片單設定隨「TMDB 榜單」備份；觀看記錄隨「媒體伺服器設定」備份，僅包含目前帳號，還原時核對伺服器與帳號並保留較新的記錄。

備份可能包含 API 金鑰與登入資訊，請妥善保管檔案和密碼。

## 隱私與回報

連線資訊與快取儲存在本機。應用程式根據功能向你設定的服務、TMDB 和 GitHub 請求資料；GitHub 榜單設定與更新請求不攜帶 TMDB API Key 或 Emby 登入憑證。

遇到問題或有功能建議，歡迎透過 [GitHub Issues](https://github.com/ffinly/emby-companion/issues/new/choose) 選擇對應範本提交。

回報問題時，可在「連結與設定 → 關於應用」點「匯出診斷資訊」，附上產生的 `.txt` 檔案、操作步驟及錯誤截圖。診斷檔案彙整版本、設定概況、快取與同步狀態、最近錯誤、更新診斷，以及最近最多 **10 次播放**的日誌（連續成功 Ping 合併彙整），不發起新的網路請求。

診斷檔案自動隱藏伺服器位址、帳號、憑證、檔案路徑及作品編號，作品標題替換為同一檔案內一致的代號；文字跟隨匯出時的介面語言。應用程式內播放日誌及其獨立匯出仍保留真實標題，分享這些日誌或截圖前，請自行隱藏觀看內容與私人資訊。

## 📈 Star History

<a href="https://www.star-history.com/?repos=ffinly%2Femby-companion&amp;type=date&amp;legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=ffinly/emby-companion&amp;type=date&amp;theme=dark&amp;legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=ffinly/emby-companion&amp;type=date&amp;legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=ffinly/emby-companion&amp;type=date&amp;legend=top-left" />
  </picture>
</a>

## 許可與第三方說明

軟體使用條款見[使用許可](LICENSE.txt)。

可在「關於應用 → 開源授權與致謝」查看元件和授權原文。GitHub 版使用的播放器、更新元件及其他相依項目詳見[第三方說明](THIRD_PARTY_NOTICES.md)。

## TMDB 署名

<a href="https://www.themoviedb.org"><img src="assets/images/tmdb-logo.svg" alt="TMDB" width="200"></a>

本產品使用 TMDB API，但未經 TMDB 認可或認證。

This product uses the TMDB API but is not endorsed or certified by TMDB.

[The Movie Database](https://www.themoviedb.org) · [API 使用條款](https://www.themoviedb.org/api-terms-of-use)

Emby、Seerr、MoviePilot、各播放器及 TMDB 的名稱和標識歸各自權利人所有。本應用與這些服務的運營方無隸屬或認證關係。
