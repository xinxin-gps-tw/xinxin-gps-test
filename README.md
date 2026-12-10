# 欣欣環保 GPS｜司機手機網頁測試版

此版本是連接 Supabase 的前端測試原型，所有新增勤務、GPS 與文字紀錄均固定 `is_test=true`。

## 檔案
- `index.html`：登入、讀取今日指派給自己的測試派工、選擇車輛、開始／結束勤務、GPS 記錄與離線待上傳佇列、文字勤務紀錄。
- `manifest.webmanifest`：可加入手機主畫面的 PWA 設定。
- `sw.js`：只快取靜態外殼；GPS 佇列由頁面 localStorage 管理。

## 部署
1. 將這三個檔案放在 GitHub repository 根目錄。
2. GitHub repository → Settings → Pages。
3. Source 選 `Deploy from a branch`，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
4. 等待 GitHub Pages 顯示網站網址，再用 Android Chrome 開啟。
5. 首次開啟填入 Supabase Project URL 與 `sb_publishable_` 開頭的 Publishable Key。
6. 使用 Supabase Auth 中已建立、且 `user_profiles.role='driver'`、`active=true` 的司機帳號登入。

## 重要限制
- **僅測試用途，尚未完成 RLS／司機帳號實測，不可投入正式勤務。**
- 前端只能使用 Publishable Key；不可放入 `sb_secret_`、`service_role` 或任何私密金鑰。
- 本網頁版需要保持頁面開啟才能穩定取得 GPS；手機鎖屏、切換 App、瀏覽器被系統暫停時，不保證持續定位。正式背景定位需原生 Android/iOS App。
- GPS 點位以 `recorded_at` 保存手機定位時間，`received_at` 由資料庫預設伺服器接收時間；離線點先放在本機佇列，網路恢復且頁面仍開啟時嘗試補傳。
- 本版本沒有照片上傳、正式派工建立、CSV 匯入匯出、地圖或背景定位。
- 若資料庫 RLS 或觸發器拒絕操作，畫面會顯示錯誤；不要為了讓程式通過而關閉 RLS 或放寬資料庫權限。
