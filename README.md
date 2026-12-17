# 摸魚追番

自動抓當季新番的追番網頁，單頁靜態站（GitHub Pages），帳號與收藏同步用 Firebase。

## 功能

- 依當前日期自動判斷季節，向 [AniList](https://anilist.co) GraphQL API 抓當季新番（TV / TV 短篇 / ONA），顯示封面、標題、已播集數、下一集播出時間與倒數、評分、類型。
- 點星星收藏到「我的專區」，專區依下一集播出時間排序；有新集播出會標示「更新了」，可標記已看。
- 開啟頁面與回到前景時自動刷新最新集數；倒數每分鐘更新。
- 每部番附合法觀看來源：AniList 記錄的官方串流連結，以及 YouTube、巴哈姆特動畫瘋、Netflix、Disney+ 搜尋連結。
- Firebase Auth（Email/密碼）登入，未登入看不到主畫面。第一個註冊的帳號就是終身帳號，註冊完成後自動關閉註冊入口，之後所有裝置只剩登入。
- 收藏與已看集數存 Firestore `users/{uid}/state/tracker`，跨裝置即時同步；首次登入會把本機既有收藏與雲端取聯集。

## Firebase 設定（一次性）

1. Firebase Console 建專案，新增 Web 應用程式，複製 `firebaseConfig` 填入 `index.html` 的 `FIREBASE_CONFIG`。
2. Authentication → Sign-in method 啟用 Email/密碼。
3. Authentication → Settings → Authorized domains 加入 `jimmyeyes.com`（GitHub Pages 實際網址）。
4. Firestore Database 建資料庫，把 `firestore.rules` 貼到「規則」並發布。
5. 開網頁註冊第一組帳密（終身帳號），之後註冊入口自動消失。

## 使用

直接開 https://jimmyeyes.com/anime-tracker/ ，用同一組帳密在任何裝置登入即可，手機也可用。
