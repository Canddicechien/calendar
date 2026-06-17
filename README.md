# Catherine Calendar 📅

一個簡潔好用的線上行事曆,支援多人帳號登入、雲端同步、台灣國定假日自動標示。
所有資料即時儲存在雲端,換手機、換電腦登入後資料都在。

線上版:<https://calendar-app-0515.web.app>

---

## ✨ 功能

- **帳號系統** — 以 Email 註冊／登入,每個帳號擁有獨立的行事曆
- **雲端即時同步** — 資料存在 Firebase,任何裝置登入都能看到最新內容
- **事件管理** — 新增、編輯、刪除事件,可設定顏色標籤與置頂
- **當月備註** — 每個月有獨立的備註欄,支援字體大小、粗體、顏色
- **台灣國定假日** — 自動標示國定假日與補班日(含農曆春節、端午、中秋)
- **搜尋** — 快速搜尋過去與未來的事件
- **完成標記** — 可標記單一事件或整天為「已完成」
- **復原／重做** — 操作失誤可一鍵還原
- **個人頭貼** — 可上傳專屬大頭貼

---

## 🛠️ 使用技術

- **前端**:React 18 + Tailwind CSS(透過 CDN 載入,單一 HTML 檔即可運行)
- **後端／資料庫**:Firebase Authentication + Cloud Firestore
- **假日資料**:[ruyut/TaiwanCalendar](https://github.com/ruyut/TaiwanCalendar)

整個專案就是一個 `index.html` 檔案,不需要安裝任何套件、不需要編譯步驟。

---

## 🚀 部署到 GitHub Pages

> 前提:確認你的主檔名是 **`index.html`**(GitHub Pages 預設會找這個檔案)。

1. 把專案推上 GitHub
   ```bash
   git init
   git add .
   git commit -m "first commit"
   git branch -M main
   git remote add origin https://github.com/你的帳號/你的repo名稱.git
   git push -u origin main
   ```

2. 進入 GitHub repo → **Settings** → 左側選單 **Pages**

3. 在「Build and deployment」的 **Source** 選 **Deploy from a branch**

4. **Branch** 選 `main`、資料夾選 `/ (root)`,按 **Save**

5. 等約 1 分鐘,頁面上方會出現你的網址,類似:
   `https://你的帳號.github.io/你的repo名稱/`

之後每次 `git push`,GitHub Pages 都會自動更新。

---

## 🔥 Firebase 設定(如果要接到自己的 Firebase 專案)

如果你是要 fork 這個專案、改用自己的 Firebase,請替換 `index.html` 裡的這段設定:

```javascript
const MY_FIREBASE_CONFIG = {
    apiKey: "...",
    authDomain: "...",
    projectId: "...",
    storageBucket: "...",
    messagingSenderId: "...",
    appId: "..."
};
```

這些參數可以在 **Firebase 控制台 → 專案設定 → 一般設定 → 你的應用程式** 找到。

接著請務必在 **Firestore → 規則** 設定安全規則,確保每個人只能存取自己的資料:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/{appId}/users/{userId}/{document=**} {
      allow read, write: if request.auth != null
                         && request.auth.uid == userId;
    }
  }
}
```

---

## 🔒 關於安全性

你可能會注意到 `index.html` 裡直接寫了 Firebase 的 `apiKey`。**這是正常且安全的** —— Firebase 的網頁金鑰本來就是設計成公開的,它只是用來識別你的專案,不是密碼。

真正保護資料的是上面的 **Firestore 安全規則**,只要規則設定正確(每個人只能讀寫自己的資料),就算金鑰公開在 GitHub 上也不會有人能偷看別人的行事曆。

---

## 💻 本地預覽

因為是純靜態 HTML,直接用瀏覽器打開 `index.html` 就能跑,不需要架伺服器。

---

## 📝 備註

- 程式內建的農曆假日對照表目前涵蓋到 **2035 年**。
- 事件的照片功能會把圖片一起存進雲端文件,大量使用時可能達到單一文件 1MB 上限,目前一般使用無虞。
