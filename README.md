# 偽基百科 Android 非官方閱讀器（`v3.2.0`）

基於真實 Chromium 核心（`InAppWebView`）與 **MediaWiki 原生 Timeless 介面**打造的繁體中文偽基百科（Uncyclopedia）Android 閱讀與編輯瀏覽器——完整保留原站腳本、個人工具、2FA 雙重驗證與 reCAPTCHA，同時提供護眼／深色主題切換、Cloudflare 互斥與提前續期、偽基娘看板娘以及 5 項無損載入加速。

---

## APK 下載（`v3.2.0` / `versionCode 5`）

| 檔案 | 適用裝置 | 檔案大小 | SHA-256 校驗碼 |
| :--- | :--- | :--- | :--- |
| [Uncyclopedia-v3.2.0-arm64-v8a.apk](./Uncyclopedia-v3.2.0-arm64-v8a.apk) | **推薦**：主流 64 位元 Android 手機 | `21.5 MB` (`22,534,205` bytes) | `f89af9e752a9354bf2acc8c8a16879263bbad237bd73881dc652e7f7d534f5ae` |
| [Uncyclopedia-v3.2.0-armeabi-v7a.apk](./Uncyclopedia-v3.2.0-armeabi-v7a.apk) | 舊款 32 位元 ARM Android 手機 | `19.3 MB` (`20,198,015` bytes) | `98efa7e611baf6d3857b09e93d809c6e097d4f0878b8d8c65d3dd62437e46aac` |
| [Uncyclopedia-v3.2.0-x86_64.apk](./Uncyclopedia-v3.2.0-x86_64.apk) | Android 模擬器／`x86_64` 架構裝置 | `22.7 MB` (`23,816,398` bytes) | `3cf95b23237571d8177c631e3581c3bf8655ddb0a6a81fbaa8d176a108c0fd49` |
| [Uncyclopedia-v3.2.0-universal.apk](./Uncyclopedia-v3.2.0-universal.apk) | 全架構通用包（不確定裝置架構時選用） | `57.7 MB` (`60,484,552` bytes) | `9a729393be06c1dd6a057ce550023509f50e40167c3787bf9361a1e1d2fbc184` |

> **註**：`arm64-v8a` Split ABI 安裝後於系統內顯示 `versionCode=2005`（通用包為 `versionCode=5`），`versionName` 皆為 `3.2.0`。

---

## 主要特色

- **原生 Timeless 介面與 100% 原站功能**：
  - 完整保留 Timeless 原生頂部與頁面工具列排版及內建圖示（僅隱藏網頁版站標 `#p-logo-text` / `.mw-wiki-logo`），支援全站 `Common.js`、編輯工具、小工具、個人 `common.js`、2FA 雙重驗證（`OATHAuth`）與 reCAPTCHA。
- **三種高對比閱讀主題**：
  - 支援**純白**、**護眼米黃**與**高對比 OLED 純黑**（主背景 `#000000`、實心深灰卡片與下拉選單 `#181818`～`#1E1E1E`、半透明黑遮罩 `rgba(0, 0, 0, 0.65)`），禁用反色濾鏡（`filter: invert()`）並自動屏蔽網頁衝突的深色小工具樣式，兼顧米黃底色頁尾連結對比與公告／寬表格防右側溢位。
- **5 項不閹割原站功能的載入加速優化**：
  1. 精準 URL 判定避免同網域或編碼差異觸發二次重載。
  2. 對非 `debug=true` 之 `/load.php`、`/skins/`、`/resources/`、字型與站內圖片（`80 MB` LRU 上限）提供本機 0ms 磁碟快取；未命中或遇 `403` 時安全退回 WebView 原生抓取，不干擾驗證流程。
  3. 透過 `AT_DOCUMENT_START` 早期注入主題樣式消除首屏白屏閃爍，並為首屏外正文圖片與動圖自動加上 `loading="lazy"` 與 `decoding="async"`。
  4. 監聽一般條目連結的單點 `touchstart` 事件，自動節流插入 `<link rel="prefetch">` 預熱目標頁面（嚴格排除 `Special:`、`action=`、登出、Diff 與外部網域）。
  5. 啟用完整 HTTP／DOM 快取與硬體加速，並於 App 啟動時預熱 WebView 引擎。
- **Cloudflare 嚴格互斥驗證與背景提前續期**：
  - 主畫面 WebView 遇到 Cloudflare 驗證時單獨完成過關、絕不與背景視窗併發衝突，通過後僅執行 `CookieManager` 落盤而不額外重載；正常瀏覽滿約 **25 分 30 秒** 時於背景掛載不可交互但具手機視窗尺寸的透明 WebView 靜默續簽 `cf_clearance`（逾 7 秒仍需人工操作時才於右下角顯示不擋閱讀的小型互動驗證框）。
- **精簡原生頂部導覽列與實用工具**：
  - 提供條目收藏與清單管理、**更新頁面快取（`?action=purge`）**、**清除本地快取**（只清靜態資源與圖片快取，絕不刪除登入 Cookie、收藏與免責紀錄）、**`?debug=true` 網址除錯開關**、**Safe Mode（`?safemode=1`）**、可選編輯自動存檔草稿（預設關閉，支援 10 秒～10 分鐘 Dirty Check）、三組鏡像網域切換（`uncyclopedia.hk` / `uncyclopedia.tw` / `zh.uncyclopedia.info`）以及外部連結安全跳轉系統瀏覽器／外部 App。
- **偽基娘看板娘（可選桌寵）**：
  - 首次啟動隱私與本地資料說明頁由咬吐司偽基娘登場提醒隱私守則；瀏覽器介面於設定頁提供**「啟用偽基娘桌寵」**獨立開關（預設關閉），開啟後於導覽列下方右側邊緣顯示可垂直拖曳的圓形偽基娘，支援 7 種形態定時切換（30 秒／1 分鐘／3 分鐘／5 分鐘）與點擊彈出旁白氣泡。

---

## 安裝與覆蓋更新說明

- **系統需求**：Android 7.0（API 24）以上裝置。
- **覆蓋更新不掉資料**：同系列版本（`applicationId: hk.uncyclopedia.uncyclopedia_app`）均以同一把 Release 金鑰簽章，直接下載新版 `.apk` 覆蓋安裝即可，**無須先解除安裝**，既有登入狀態 Cookie、收藏書籤、閱讀設定與首次同意紀錄皆會完整保留。
- **簽章憑證指紋**（可用於驗證 APK 來源一致性）：
  - **憑證主體（DN）**：`CN=Uncyclopedia Reader, OU=Mobile, O=Uncyclopedia, L=HK, ST=HK, C=HK`
  - **SHA-256**：`ab7f0b9a8c22214a8f69496ae636cd7d7027cc586d8f22a80f9c4ee5ce64a9ab`

---

## 權限、隱私與免責聲明

- **最小化權限宣告**：本 App 僅宣告 `android.permission.INTERNET` 與 `android.permission.ACCESS_NETWORK_STATE`（以及 AndroidX 內部 `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`），強制關閉明文傳輸（`android:usesCleartextTraffic="false"`），並嚴格禁止 WebView 跨檔案存取（`allowFileAccessFromFileURLs: false`、`allowUniversalAccessFromFileURLs: false`）。
- **零第三方追蹤與零廣告**：App 內不植入任何第三方廣告、數據分析或追蹤 SDK；所有登入憑證、Cookie、收藏、偏好與可選草稿僅存放於手機本地與偽基百科官方網站之間，絕不傳送至任何第三方伺服器。
- **社群與內容免責**：本應用程式為愛好者開發之非官方閱讀瀏覽客戶端，條目與媒體內容版權均歸偽基百科（Uncyclopedia）及其原貢獻者所有（依循原站 CC BY-NC-SA 授權條款）；瀏覽內容僅供娛樂與惡搞文化交流，詳見首次啟動之完整免責聲明。
