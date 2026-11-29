# 交接說明：留白教室 White Space

給接手的人（或 AI 代理）看的。先讀完這份，再動程式。

## 現況

- 線上網址：https://white-space-eight.vercel.app/
- 後台：https://white-space-eight.vercel.app/admin/
- 準備申請的正式網域：`whitespace.tw`（申請好之後的設定步驟見下方「自訂網域」）
- GitHub：`feresa/white-space`
- 正式分支：`main`（Vercel 的 Production Branch 已設為 `main`，合併進 `main` 就會自動部署正式網站）
- 開發分支：`claude/funny-franklin-njhmmf`，改完開 PR 合併到 `main`
- Vercel 專案：`white-space`（團隊 `feresas-projects`）
  - 專案 ID `prj_37geyHyApaHCm8ZLjw5guyDy2MiF`、團隊 ID `team_6O7SXniEatoAJw5DbAC9L7JB`

## 技術架構

- Node.js + Express，沒有前端框架。入口 `server.js`；Vercel 透過 `api/index.js` + `vercel.json` 執行（所有路徑都轉到 `/api`）。
- 儲存層 `storage.js`：
  - 本機：存在 `data/`（`content.json`、`uploads/`、`backups/`、`auth.json`）
  - 線上：有環境變數 `BLOB_READ_WRITE_TOKEN` 時改用 Vercel Blob（私有）
- 首頁範本 `views/index.html`，伺服器把內容塞進 `window.WS_CONTENT`。
- 前台 `public/`（`style.css`、`script.js`、`assets/`）。後台 `admin/`（`admin.js`、`admin.css`）。
- 初始內容 `seed/content.json`（第一次啟動、資料是空的時候用）。
- 內容的清理與預設值都在 `server.js` 的 `cleanContent` / `cleanEntry` / `cleanMenu` / `cleanImage`。新增欄位時要加在這裡，不然存檔會被濾掉。
  - 舊資料相容：讀取時自動補上預設值（例如 IG 連結、頁尾、輪播秒數），不用手動改線上資料。

## 密碼與機密

- 線上後台密碼：Vercel 專案環境變數 `ADMIN_PASSWORD`（不要寫進程式或文件）。
- 改密碼：Vercel → Settings → Environment Variables 改 `ADMIN_PASSWORD` → Redeploy。
- 其他環境變數：`SESSION_SECRET`、`BLOB_READ_WRITE_TOKEN`。
- 後台 API 寫入請求要帶標頭 `X-WS-Admin: 1`（防 CSRF），自己寫腳本呼叫 API 時要記得加。

## 本機開發與測試

```bash
npm install
ADMIN_PASSWORD=test-pass-123 DATA_DIR=/tmp/ws-data PORT=3100 node server.js
```

前台 http://localhost:3100 ，後台 http://localhost:3100/admin/

- 用 Playwright 開 1920／1440／390 寬截圖檢查，手機用 `isMobile: true, hasTouch: true`。
- 照設計稿改版時：先從設計稿量出像素（青蛙、文字的位置與大小），再跟網站截圖用同樣方式量，誤差控制在幾 px 內，最後並排截圖給使用者看。
- 雲端沙箱連不到 `vercel.app`；要看線上資料可用 Vercel MCP 的 `web_fetch_vercel_url`（例如 `/api/content`）。

## 目前的功能與設計決定（不要改掉）

### 首頁與分類
- **首頁**：白底，Logo 置中（點 Logo 回首頁），下方選單＋一條線，卡片 16:9 格狀，電腦 3 欄／平板 2 欄／手機 1 欄。手機卡片圖用原圖比例。
- **選單**：圖示是從設計稿切出來的 SVG（`public/assets/menu/icon-*.svg`），文字用 Nunito 800。手機版固定兩欄（2 / 2 / 1）。
- **分類**：Bulletin Board、Teacher、Classroom Activities、Weekly diary，網址 `/c/<slug>`。
  - 後台「網站設定 → 顯示在首頁」可決定哪些分類的文章不放首頁、只在分類頁出現（目前線上全部都顯示）。
  - Instagram 選單連到 https://www.instagram.com/white_space_life （後台選單沒填連結時自動補上）。
- **卡片**：標題下方只顯示「一行簡介」，不顯示分類。
- **排序**：首頁和分類頁依文章「日期」由新到舊。

### 文章視窗
- 整頁白底（不是浮動紙張）。
- **電腦版（1001px 以上）不滿版**：內容寬 `--pw = min(1152px, 60vw)`，其餘尺寸都用「設計稿數值 × pw / 1152」換算（設計稿 1920 寬：內容 1152、左右各留 384）。
- **上方固定列**：左 Logo（點了回首頁）、右兩顆圓形按鈕（下一篇、關閉），下方細線；捲動時固定。
  - 上一篇、分享交給瀏覽器（手機內建瀏覽器底部本來就有）。打開文章會記一筆瀏覽紀錄，按瀏覽器「返回」＝關閉文章。
  - 打開時焦點放在文章本身，按鈕不能出現焦點方框。
- **每篇有自己的網址** `#p=<id>`（瀏覽器分享就會分享這篇）。
- **每次打開文章都從最上面開始**（`showModal()` 之後才設 `scrollTop = 0`，視窗關著時設不了）。
- **左右滑動不換篇**（選取文字時容易誤觸，已拿掉）；換篇只用右上角「>」按鈕或鍵盤左右鍵。
- **大圖**：完整顯示原圖比例。後台「大圖」放 2 張以上就自動輪播：
  - 間隔在後台「網站設定 → 文章大圖輪播間隔（秒）」調整，預設 1.5 秒，可填 0.5～20。
  - 淡入淡出時間＝間隔 × 0.4（最多 0.9 秒）；下方圓點；只有在大圖上左右滑才會換圖。
  - 框的比例照第 1 張，其他張完整放進框裡。第 1 張也是卡片縮圖。
- **內文**：單行換行會保留（`white-space: pre-line`），空一行是新段落。
  - 手機內文字級跟螢幕寬度走：`calc((100vw - 44px) / 22.4)`，一行剛好 20 個字。
- **內容區塊**（`sections`：一張圖＋一段文字）接在內文後面：
  - 電腦版圖 400 寬（依 pw 換算）、圖文左右交錯。
  - 平板圖 400 寬置中；手機圖跟文字同寬、圖在上文字在下。
  - 沒圖就是整段文字。後台可一次上傳多張照片自動建區塊。
- **結尾**：左邊青蛙 `public/assets/frog-end.png`（設計師原圖，已去掉白色底框），右邊中文分類連結「公佈欄／關於老師／課堂活動／週記／IG小黑板」（取自選單的「中文名稱」），再來細線＋版權。
  - 電腦版照 1920 設計稿：青蛙 89 寬、連結字 16、一排。
  - 平板（761–1000）一排；761 以下一排依 vw 縮放。
  - 手機（640 以下）照 435 寬設計稿：青蛙 14.8vw、連結字 3.13vw，分兩行「公佈欄／關於老師」「課堂活動／週記／IG小黑板」，連結底部對齊青蛙。換行靠 `script.js` 在第 2 個連結後插入的 `.modal__br`。
  - 手機內文最後一段到青蛙之間 120px。
- **頁尾**：「版權所有 © 2026 留白教室 White Space | All Rights Reserved.」（後台「網站設定 → 頁尾文字」可改）。

### 圖片
- 上傳時記下原圖寬高（`w`/`h`），前台先留好比例的位置（手機圖還沒載完也不會變細長條）。
- 超過 400KB 的 JPG/PNG/WebP 會在瀏覽器轉成 WebP 再上傳。
- 舊圖沒有寬高的：打開後台那篇文章、按儲存就會補上。

### 防複製
- 前台文字不能選取、複製；圖片不能右鍵、拖曳、iPhone 長按儲存（`style.css` 的 `user-select`、`-webkit-touch-callout`，`script.js` 擋 copy／contextmenu 等事件）。後台不受影響。
- 只能擋一般使用者；截圖、看原始碼還是拿得到。

### 後台
- 長文字框（文章內文、區塊文字）會跟著內容自動長高。
- 標籤寫清楚用途（例如「文章內文（大圖下方、標題之後的文章）」），避免被當成圖片說明。

## 自訂網域（whitespace.tw）

1. 向 .tw 的註冊商（TWNIC 受理註冊機構）申請 `whitespace.tw`。
2. Vercel → 專案 `white-space` → Settings → Domains → 新增 `whitespace.tw` 和 `www.whitespace.tw`（建議 www 轉到主網域）。
3. 照 Vercel 顯示的 DNS 記錄，到註冊商的 DNS 設定新增（通常是根網域一筆 A 記錄、www 一筆 CNAME；以 Vercel 畫面上的值為準）。
4. 等 Vercel 顯示驗證成功、HTTPS 憑證自動發好就完成。舊的 `white-space-eight.vercel.app` 還是能用。

## 使用者偏好

- 回覆用繁體中文，簡潔、口語；不要用「這不是…而是…」句型。
- 使用者是設計導向，會給設計稿或手機截圖要求「照做」：先量比例再改，改完截圖並排比對。注意：使用者傳來的截圖有時是設計稿（目標），不是線上畫面，先確認。
- 每次修改：本機測試 → commit → push 到開發分支 → 開 PR 合併到 `main` → 確認 Vercel 部署完成 → 回報線上網址。

## 待辦／可能的下一步

- 申請並設定 `whitespace.tw` 網域。
- Teacher 分類目前沒有文章。
- 若想保護圖片：可考慮加浮水印（目前只擋右鍵、長按）。
