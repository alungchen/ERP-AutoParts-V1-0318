# 上傳 GitHub + 佈署 Cloudflare Pages

## 一、上傳到 GitHub

### 1. 在本機（專案資料夾內）若尚未初始化 Git

```bash
git init
git add .
git commit -m "Initial commit"
```

若 `git commit` 要求設定身分：

```bash
git config user.name "你的名字"
git config user.email "你的信箱"
```

### 2. 在 GitHub 建立新儲存庫

1. 登入 [GitHub](https://github.com) → **New repository**
2. 取名（例如 `ERP-AutoParts`），**不要**勾選加入 README（本機已有內容時較單純）
3. 建立後，照頁面上「push an existing repository」的指令執行，例如：

```bash
git branch -M main
git remote add origin https://github.com/你的帳號/ERP-AutoParts.git
git push -u origin main
```

> 若使用 SSH，把 `origin` 網址改成 `git@github.com:你的帳號/ERP-AutoParts.git`。

---

## 二、佈署到 Cloudflare Pages

### 1. 連結 GitHub

1. 登入 [Cloudflare Dashboard](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
2. 授權 GitHub 後，選你的儲存庫與分支（通常是 `main`）

### 2. 建置設定（Vite + React）

| 項目 | 值 |
|------|-----|
| **Framework preset** | `Vite`（或 None 亦可） |
| **Build command** | `npm run build` |
| **Build output directory** | `dist` |
| **Root directory** | `/`（若整個 repo 就是此專案） |

Node 版本：若建置失敗，在專案根目錄可加環境變數 `NODE_VERSION` = `20`（在 Pages 專案 **Settings → Environment variables**）。

### 3. 儲存並部署

第一次儲存後會自動建置；完成後會得到 `*.pages.dev` 網址。

### 4. 自訂網域（選用）

在該 Pages 專案 **Custom domains** 綁定你的網域，依指示在 DNS 加 CNAME。

---

## 本專案已包含

- `public/_redirects`：讓 **React Router** 在子路徑重新整理時仍載入 `index.html`（避免 404）。

若之後改用 **HashRouter** 或改為 **Workers** 動態路由，可再調整此檔。
