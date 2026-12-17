# Bootstrap Studio

以 Vite、Bootstrap 5 與 Bootstrap Icons 製作的繁體中文響應式品牌首頁。

## 本機啟動

```sh
npm ci
npm run dev
```

## 建置檢查

```sh
npm run build
npm run preview
```

## 發佈到 GitHub Pages

1. 在 GitHub 建立一個新的 **Public** repository（例如 `bootstrap-studio`）。不要勾選自動建立 README、`.gitignore` 或 License，避免與本機專案產生合併衝突。
2. 在 VS Code 開啟此專案資料夾，打開 Terminal，確認目前位置是專案根目錄。
3. 將 GitHub 頁面提供的 repository HTTPS 網址設為 `origin`，再把 `main` 分支推送上去：
   ```sh
   git remote add origin https://github.com/YOUR-USERNAME/bootstrap-studio.git
   git add .
   git commit -m "Build Bootstrap Studio landing page"
   git push -u origin main
   ```
   若 `origin` 已存在，改用 `git remote set-url origin https://github.com/YOUR-USERNAME/bootstrap-studio.git`，再執行後續指令。
4. 在 GitHub repository 開啟 **Settings → Pages**，將 **Build and deployment → Source** 設為 **GitHub Actions**。
5. 開啟 **Actions** 分頁，等待 **Deploy Vite site to GitHub Pages** 工作完成且顯示綠色勾勾。
6. 網站網址會是 `https://YOUR-USERNAME.github.io/bootstrap-studio/`。之後推送到 `main`，GitHub Actions 就會自動重新建置並發佈。
7. 發佈完成後，在瀏覽器打開該網址；使用 `Win + Shift + S` 擷取畫面，請保留瀏覽器網址列，確保截圖上看得到公開網址。

> 若 repository 名稱不是 `bootstrap-studio`，GitHub Pages 網址的最後一段也要換成實際 repository 名稱。GitHub Pages 首次部署可能需要幾分鐘。
