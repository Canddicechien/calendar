# Catherine Calendar

一個線上行事曆，用 Email 註冊帳號後就能使用。資料存在 Firebase，換手機或電腦登入都看得到。會自動標出台灣的國定假日和補班日。

線上版：https://calendar-app-0515.web.app

## 功能

- Email 註冊、登入，每個帳號的行事曆各自分開
- 資料存在雲端，不同裝置之間即時同步
- 新增、編輯、刪除事件，可以設顏色和置頂
- 每個月有一欄備註，可調字體大小、粗體和顏色
- 標示台灣國定假日與補班日，春節、端午、中秋這類農曆節日也算在內
- 搜尋過去和未來的事件
- 單一事件或一整天都可以標記為已完成
- 可以復原、重做
- 可以上傳自己的大頭貼

## 技術

- 前端：React 18、Tailwind CSS，都從 CDN 載入
- 後端：Firebase Authentication、Cloud Firestore
- 假日資料：[ruyut/TaiwanCalendar](https://github.com/ruyut/TaiwanCalendar)

整個專案只有一個 `index.html`，不用安裝套件，也不用編譯。

## 部署到 GitHub Pages

主檔名要是 `index.html`，GitHub Pages 預設會讀這個檔案。

1. 把專案推上 GitHub：

   ```bash
   git init
   git add .
   git commit -m "first commit"
   git branch -M main
   git remote add origin https://github.com/你的帳號/你的repo名稱.git
   git push -u origin main
   ```

2. 到 repo 的 Settings，左側選 Pages。
3. Build and deployment 的 Source 選 Deploy from a branch。
4. Branch 選 `main`，資料夾選 `/ (root)`，按 Save。
5. 大約一分鐘後，頁面上方會顯示網址，格式是 `https://你的帳號.github.io/你的repo名稱/`。

之後每次 `git push`，網站會自動更新。

## 改用自己的 Firebase 專案

fork 之後如果要接自己的 Firebase，把 `index.html` 裡這段設定換掉：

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

這些值可以在 Firebase 控制台的「專案設定 > 一般設定 > 你的應用程式」找到。

接著到 Firestore 的「規則」頁面設定安全規則，讓每個使用者只能讀寫自己的資料：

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

## 關於 apiKey

`index.html` 裡直接寫了 Firebase 的 `apiKey`，這不是疏忽。Firebase 網頁版的金鑰本來就會公開在前端，只用來識別專案，不是密碼。資料的保護靠的是上面的 Firestore 規則，規則設好之後，就算金鑰放在 GitHub 上，別人也讀不到你的行事曆。

## 本地預覽

用瀏覽器直接打開 `index.html` 就能跑，不需要架伺服器。

## 其他

- 農曆假日對照表目前只做到 2035 年。
- 事件的照片會和事件一起存在同一份 Firestore 文件裡，單一文件上限是 1MB，照片放太多可能會超過，一般使用不太會遇到。
