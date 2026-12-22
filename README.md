# 半熟蛋的非商業委託｜Hanjuku Egg Commission Portfolio

這是一份專為**本機直開**與**靜態網頁免費上架（交作業給老師看）**設計的互動式 3D 委託作品集網站。

## 📁 資料夾結構

```text
hanjuku-egg-portfolio/
├── index.html            ← 網頁主程式（雙擊即可直接用瀏覽器開啟！）
├── assets/
│   ├── images/           ← 15 張本機優化後的作品範例圖（約 6.75 MB，秒載不破圖）
│   └── js/
│       └── three.min.js  ← 本機版 Three.js，無網路也能完整呈現 3D 半熟蛋小島
└── README.md             ← 使用與上架說明
```

> ⚠️ **注意**：分享或上傳時，請將整個 `hanjuku-egg-portfolio` 資料夾（包含 `index.html` 與 `assets/`）**一起上傳或壓縮**，不可只移動單獨一個 `index.html`，否則圖片路徑會找不到。

---

## 💻 方式一：本機直接開啟預覽

直接雙擊 `index.html`，即可在 Chrome / Edge / Safari 中完整操作：
- 拖曳旋轉 3D 半熟蛋小島、滾輪縮放、點擊 4 棟商店小房子與中央半熟蛋
- 切換日間／星夜模式（3D 小島燈火、窗戶與星空會同步切換）
- 切換中文／英文介面
- 試算單人／雙人委託金額並一鍵複製估價與委託單模板
- 依類別篩選 15 張作品範例，點擊開啟燈箱並支援滑鼠局部放大鏡檢視細節
- 勾選 3 項委託須知後解鎖 Threads / Instagram 連結

---

## 🌐 方式二：免費上架產生網址給老師看

### 最快方式：Netlify Drop（免註冊 Git、拖曳 30 秒上架）
1. 前往 [https://app.netlify.com/drop](https://app.netlify.com/drop)（可先免費註冊／登入）
2. 直接把整個 `hanjuku-egg-portfolio` 資料夾拖進網頁中
3. 等待幾秒即可取得公開網址（例如 `https://xxx.netlify.app`），直接交給老師即可！

### 常用作業方式：GitHub Pages（永久免費網址）
1. 在 GitHub 建立一個新的公開 Repository（例如 `hanjuku-egg`）
2. 點選 **Add file → Upload files**，把 `index.html` 與整個 `assets/` 資料夾拖曳上傳並 Commit
3. 進入該 Repository 的 **Settings → Pages**
4. **Source** 選 `Deploy from a branch`，Branch 選 `main` / `/ (root)` 後按 **Save**
5. 等約 1～2 分鐘，上方即會出現正式網址：`https://<你的帳號>.github.io/hanjuku-egg/`

---

## ✏️ 日後快速修改排單狀態

用記事本或 VS Code 打開 `index.html`，找到最上方的 `COMMISSION_STATUS` 區塊：
```js
const COMMISSION_STATUS = {
  state: 'open', // 'open' 綠燈開放 | 'busy' 黃燈排單中 | 'closed' 紅燈暫停
  zh: '12月非商業委託開放中 · 歡迎備齊資料私訊',
  en: 'Dec Non-Commercial Commissions OPEN · DM with full refs'
};
```
存檔後重新整理網頁即可生效。
