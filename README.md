# 棲風 × 阿伴 (A-Ban)｜新竹深耕 × 全台漫遊心靈陪伴與生活指南

- **專案定位**：以原版棲風（NestWind）六大模組為基底，整合阿伴（A-Ban）時段關懷、語音朗讀與跨區探索體驗的單檔靜態網頁（`index.html`）。
- **GitHub 儲存庫**：`https://github.com/samhuang0808/nestwind-web`
- **GitHub Pages 公開連結**：`https://samhuang0808.github.io/nestwind-web/`
- **交付主檔**：根目錄單一檔案 `index.html`（搭配同層圖片素材如 `dd31304c.png`）

---

## 核心特色與架構

- **零建置單檔架構**：HTML、Tailwind CSS（CDN）、FontAwesome、Leaflet.js 與 JavaScript 內嵌於 `index.html`，可直接部署於 GitHub Pages。
- **新竹 34 處硬刻地標與地圖防呆**：保留新竹在地 34 處高星地標（`HSINCHU_SPOTS`），搭配 ESRI World Street Map 免金鑰底圖、邊界鎖定（`maxBounds`）、11 類自訂圖釘與 `flyTo` 定位。
- **跨區探索與 Universal URL 導航**：切換至新竹以外區域時，同步更新關懷條、歡迎詞、快捷標籤與靈感占卜卡顯示，並透過 Google Maps Universal Search URL 開啟外部導航（免綁卡、免暴露 Places API Key）。
- **心靈樹洞與手動語音**：依情緒分桶與輪替回應，支援 Web Speech API（`zh-TW`）手動朗讀與語音輸入。
- **本機持久化**：異鄉人名片、封蠟日記與時光膠囊、微光同行與足跡收藏皆存於瀏覽器 `localStorage`。

---

## 六大功能模組

1. **漫遊對話**：雙重模式切換（地圖探索找店／心靈樹洞陪伴）、1/3 精選推薦卡片、動態區域快捷列。
2. **靈感占卜**：抽卡與打卡解鎖金色成就卡，支援新竹地圖定位與外縣市 Google 地圖搜尋跳轉。
3. **地圖全覽**：分類篩選與圖釘氣泡框，整合導航與同行邀約。
4. **封蠟日記**：私密樹洞書寫、火漆封蠟回信與歷史紀錄重溫。
5. **微光同行**：低社交壓力同行公佈欄，支援自創默契標籤與默默同行（+1）。
6. **足跡收藏**：收藏地點管理、私房筆記編輯與成就卡檢視。

---

## 目錄建議（發布前請保持乾淨）

```text
nestwind-web/
├── index.html          # 唯一對外發布主檔（由最新收斂版改名覆蓋）
├── README.md           # 專案說明文件
└── dd31304c.png        # 阿伴徽章／頭像素材（若使用請放同層）
```

---

## 推送到 GitHub 與啟用 GitHub Pages

### 方法一：Git 指令推送（推薦）

```bash
# 1. 建立本機資料夾並放入整理後的 index.html、README.md、dd31304c.png
mkdir nestwind-web && cd nestwind-web
git init
git branch -M main

# 2. 綁定遠端儲存庫（若尚未建立，先在 GitHub 建立空 repo: nestwind-web）
git remote add origin https://github.com/samhuang0808/nestwind-web.git

# 3. 暫存、提交並推送
git add index.html README.md dd31304c.png
git commit -m "feat: publish NestWind x A-Ban index.html and README"
git push -u origin main
```

### 方法二：GitHub 網頁直接上傳

1. 進入 `https://github.com/samhuang0808/nestwind-web`。
2. 點擊 **Add file → Upload files**，拖入 `index.html`、`README.md` 與 `dd31304c.png`。
3. 填寫 Commit message 後點擊 **Commit changes**。

### 啟用 `index.html` 公開連結（GitHub Pages）

1. 在儲存庫點選 **Settings → Pages**。
2. **Build and deployment → Source** 選擇 **Deploy from a branch**。
3. **Branch** 選擇 **`main`**、資料夾選 **`/ (root)`**，按 **Save**。
4. 等待約 1～2 分鐘部署完成，即可透過 `https://samhuang0808.github.io/nestwind-web/` 開啟使用（檔名必須為根目錄 `index.html`）。

---

## 專案範圍與限制說明

- **未達成項目**：LINE Bot 與網站雙向整合未於本次專題完成，已於簡報與說明中列為未達成與後續改善項目。
- **金鑰控管**：前端 BYOK 僅供測試時記憶體暫存（重整即清），預設免 Key 示範引擎；外縣市採 Universal URL 導航，避免在靜態前端暴露 Maps API Key。
