# 更新日誌（CHANGELOG）

本文件記錄偽基百科 Android 非官方閱讀器（`hk.uncyclopedia.uncyclopedia_app`）自 V3.0 全面重構版起之版本變更記錄，依**由新到舊**排序。

---

## v3.3.0（Build 6）— 2026-12-20

### 新增功能
- **無通知、最小權限背景運行與斷線自動補救**：
  - 於設定頁新增「允許背景運行（系統電池設定）」快捷入口，點擊直達系統應用程式詳情／電池設定頁（引導設為「無限制」），不新增 `FOREGROUND_SERVICE`、`POST_NOTIFICATIONS` 或任何背景通知。
  - 新增 `BackgroundRecoveryGuard`，在背景期間因系統斷網引發 `ERR_CONNECTION_TIMED_OUT`、`ERR_NETWORK_CHANGED`、`ERR_INTERNET_DISCONNECTED` 等暫時性錯誤時，僅對**一般 GET 閱讀頁面**（嚴格排除編輯送出、POST 表單、認證與登出頁）於切回前台自動靜默重試一次。
- **多外觀皮膚切換（Timeless 預設 ＋ MonoBook ＋ Minerva）**：
  - 設定頁新增「網站皮膚（外觀）」選項並持久化保存；`V3UrlPolicy` 與初始頁／書籤／引導／預載連結動態帶入 `useskin={selectedSkin}`，且保留點擊連結上明確指定的 `useskin=` 參數。
- **內建「更新日誌」頁面與 `Releases/` 歸檔流程**：
  - 納入 `CHANGELOG.md` 資源並於設定頁新增「更新日誌」入口，顯示目前版本號（`v3.3.0 (Build 6)`）並可直接於 App 內閱讀完整歷史變更。
  - 建立 `Releases/` 集中歸檔歷代與當版簽章版 Release `.apk`，納入標準打包規範。

### 優化改進
- **兩層式主題架構重構（通用層 ＋ 三套皮膚專屬層）**：
  - 全數改由 `UserScript(AT_DOCUMENT_START)` 早期注入，統一於 `:root` 定義語意色彩變數，完整適配 `.mw-parser-output`、`#siteNotice`、`#toc`、`.infobox`、`.wikitable`、`.navbox`、`.mw-message-box`、`pre`、`code`、`.mw-highlight`、`blockquote`、表單／編輯框／OOUI／WikiEditor，並為 **Diff 修訂間差異頁**重新調校高對比深色／米黃配色。
  - 啟用 `allowBackgroundAudioPlaying: true` 且嚴禁在切出背景時呼叫 `pauseTimers()`，配合完整 `android:configChanges` 設定避免切回重建 Activity 或重載 WebView。
- **三套皮膚細節隔離**：
  - `body.skin-timeless`：僅隱藏站標，維持 100% 原生工具列排版與實心選單／半透明黑遮罩。
  - `body.skin-monobook`：於米黃與黑暗模式移除預設背景網格貼圖（`background-image: none`），隱藏 `#p-logo`，適配 `#content`、`#footer`、側欄卡片、標籤列接縫與行動抽屜。
  - `body.skin-minerva`：隱藏 `.branding-box`，全面覆寫 `.header-container`、`footer.minerva-footer`、側邊抽屜（`#mw-mf-page-left`、`.navigation-drawer`、`.main-menu-mask`）與搜尋／通知／編輯全螢幕 `.overlay`，消除點開閃白問題。

### 問題修復
- **修復 OLED 黑暗模式 Timeless／Minerva 圖標全黑消失**：不再對外層容器套用濾鏡，改為精準鎖定漢堡選單、齒輪、帳號圖標、通知鈴鐺／信箱、搜尋按鈕、工具列偽元素、OOUI／WikiEditor／Minerva 葉節點圖標套用反色濾鏡（排除 progressive／destructive／invert 彩色圖標與監視星號獨立微調，絕不反色 `<img>`）。
- **修復 OLED 黑暗模式行內硬編碼深色字過暗**：於 `DOMContentLoaded` 後掃描 `.mw-parser-output` 與 `#siteNotice` 內 `style="color:..."` 元素，僅對位於透明／深色背景且亮度過低的文字自動提亮，保留彩虹特效與自帶淺色底卡片配對。

---

## v3.2.0（Build 5）— 2026-12-14

### 新增功能
- 更換為馬鈴薯拼圖啟動圖示（`assets/icon/app_icon.jpg` ＋ `#FFFFFF` Adaptive Icon 安全區留白，支援 `android:icon` 與 `android:roundIcon`）。
- 整合 7 張偽基娘透明立繪：首次隱私說明頁由咬吐司偽基娘登場提醒零第三方傳輸守則；設定頁新增預設關閉之「啟用偽基娘桌寵」開關、切換頻率（`30 秒／1 分鐘／3 分鐘／5 分鐘`）、可垂直拖曳圓形頭像與左側 4.5 秒自動淡出氣泡旁白。
- 新增 5 項非破壞式 WebView 加速優化：消除二次重載、非 `debug=true` 靜態資源與 80 MB LRU 站內圖片 0ms 本機快取（失敗／403 安全退回 WebView）、`AT_DOCUMENT_START` 注入與首屏外圖片懶加載、單一目標 `touchstart` `<link rel="prefetch">`、冷啟動引擎預熱。

### 優化改進
- 強化 `V3UrlPolicy` 網址判斷避免重複改寫，並為二進位字型快取修正 `WebResourceResponse` 編碼標頭。

### 問題修復
- **徹底退回原生 Timeless 工具列排版**：移除先前的工具列 Flex 重排、寬高覆寫與 SVG `mask-image` 替換，僅隱藏 `#p-logo-text` 與 `.mw-wiki-logo`，解決鈴鐺／信箱平鋪與帳號圖示錯位問題。

---

## v3.1.0（Build 4）— 2026-12-14

### 新增功能
- 新增 `CloudflareSessionGuard` 嚴格互斥鎖（`isCloudflareVerifying`）、15 秒冷卻期與滿 `25 分 30 秒` 背景透明續簽 `cf_clearance` 機制。
- 頂部導覽列新增「更新頁面快取（`?action=purge`）」按鈕，並將除錯模式改為保留既有參數與 `#錨點` 的 `?debug=true` 切換開關。
- 新增首次安裝帳號引導頁（登入／註冊前 3 條新手幫助連結＋直接前往註冊頁面／先逛逛），並相容既有已同意免責之舊版安裝不重彈。

### 優化改進
- `Special:UserLogin` 與 `Special:CreateAccount` 全面回歸 Timeless 原生響應式介面（移除自訂表單放大 CSS），確保 2FA 與 reCAPTCHA 運作無干擾並保留自動 Cookie flush。
- 重做高對比 OLED 深色模式（`#000000` 主底、`#181818`～`#1E1E1E` 實心卡片與下拉選單、`rgba(0, 0, 0, 0.65)` 遮罩，禁用 `filter: invert()`）並修正米黃底色頁尾連結對比。

### 問題修復
- 修復首次啟動遇 Cloudflare 時主畫面與背景協助併發跳動，以及過關後多餘 `mainWebView.reload()` 問題。
- 移除自製 Console 偵錯面板（`debug_panel_sheet.dart`）與破版外層 `z-index` 堆疊限制。

---

## v3.0.0（Build 3）— 2026-12-13

### 新增功能
- 全面放棄 `api.php` 條目渲染，重構為單一真實 Chromium `InAppWebView`＋Timeless 基底＋精簡原生頂部導覽列，100% 保留原站腳本、小工具與編輯功能。
- 實作首次啟動強制簡潔版／完整版免責聲明（嚴格依 `PRD_V3.md` 原文）與零第三方資料傳輸隱私說明。
- 支援條目收藏清單、清除本地靜態快取（保留登入 Cookie、收藏與免責紀錄）、純白／米黃／OLED 純黑底色、主網域切換（`uncyclopedia.hk`／`uncyclopedia.tw`／`zh.uncyclopedia.info`）、安全模式（`?safemode=1`）與預設關閉之編輯自動存檔草稿快照（10 秒～10 分鐘 Dirty Check）。
- 嚴格網域邊界：站內 5 組網域收斂導向 `activeHost`，所有外部網站主框架點擊透過 `url_launcher` 跳轉外部 App 或系統瀏覽器。

### 問題修復
- 新增 Android 原生 `CookieManager.flush()` MethodChannel 與升級安全 Drift `MigrationStrategy`，確保覆蓋更新不遺失登入狀態與既有資料。
