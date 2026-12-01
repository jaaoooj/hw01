# 拾光｜文創設計學系

一個以繁體中文呈現的文創設計系網站，包含系所介紹、系所動態與可搜尋的歷屆作品榮譽牆。採用純 HTML、CSS 和 JavaScript，無需安裝套件或建置步驟。

## 在電腦上預覽

直接用瀏覽器開啟 `index.html`。若要使用本機伺服器，可以執行：

```bash
python -m http.server 8000
```

接著開啟 `http://localhost:8000`。

## 作品資料

作品清單目前放在 `app.js` 的 `works` 陣列中，是版型展示用的示範資料。正式公開前，請替換作品名稱、作者、年度、分類、標籤和圖片網址；圖片可放在專案內的 `images/` 目錄，再將 `image` 與 `imgUrl()` 更新為本機圖片路徑。

## 上傳到 GitHub

在 GitHub 建立一個新的空白 repository，接著在此資料夾執行：

```bash
git init
git add .
git commit -m "建立文創系系網與作品榮譽牆"
git branch -M main
git remote add origin https://github.com/<你的帳號>/<repository 名稱>.git
git push -u origin main
```

把範例網址換成 GitHub repository 的 HTTPS 網址。

## 部署到 Render

1. 登入 Render 並連結 GitHub 帳號。
2. 選擇 **New + → Blueprint**，挑選剛上傳的 repository。
3. Render 會讀取 `render.yaml`，建立 Static Site。網站更新後也會隨 GitHub 的 `main` 分支自動重新部署。

也可以在 Render 建立 **Static Site**，指定 repository、branch `main`，並將 **Publish Directory** 設為 `.`；本專案不需要 Build Command。
