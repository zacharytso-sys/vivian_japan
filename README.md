# 2027 藏王滑雪行程

> 手機優先的行程頁，用 GitHub Pages 免費架站。加入主畫面即可當成 App 使用。

行程：2027/1/2–1/9，山形 → 藏王雪場 → 銀山溫泉 → 仙台，共 8 天。

---

## 檔案

| 檔案 | 說明 |
|------|------|
| `index.html` | 行程頁：每日時段、住宿與餐廳的 Google 地圖連結、待辦事項、勾選進度 |
| `README.md` | 本說明檔 |

行程頁是純靜態 HTML，沒有後端，也沒有需要安裝的套件。勾選進度存在瀏覽器的 localStorage，只會留在那台裝置上。

---

## 架站

1. 在 repo 的 **Settings → Pages** 選擇 `Deploy from a branch`，Branch 選 `main`、資料夾選 `/ (root)`，按 **Save**。
2. 等 1–2 分鐘，網址為 `https://zacharytso-sys.github.io/vivian_japan/`。

---

## 修改行程

打開 `index.html`，每一天是一個 `<section class="day" id="...">`，每個行程點是一個 `<div class="item">`。要改地圖連結，就替換 `<a class="map" href="...">` 裡的網址。

---

## 注意

GitHub Public repo 的內容所有人都看得到。這個頁面只包含餐廳與住宿的公開資訊，不要把護照號碼、訂單號碼等個人資料放進來。
