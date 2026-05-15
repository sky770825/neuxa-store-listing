# 店家登錄平台 — Store Listing Template

一個仿 Yelp / Google Maps 風格的店家曝光登錄平台，純前端單頁應用，店家資料儲存於瀏覽器 localStorage（展示模式），可擴展串接 Google Sheets 作為後端資料庫。

## 功能特色

- **店家登錄表單** — 名稱、分類、電話、地址、營業時間、描述、照片上傳（含圖片壓縮）
- **店家列表展示** — 卡片式網格，顯示照片、名稱、分類、星等評分、地址、營業時間
- **搜尋過濾** — 依店家名稱/地址/描述即時搜尋 + 分類篩選晶片
- **地圖總覽** — Google Maps 嵌入式地圖顯示所有店家位置
- **聯絡按鈕** — 一鍵撥打電話、Google Maps 導航
- **RWD 響應式設計** — 桌面 3 欄、平板 2 欄、手機 1 欄
- **表單驗證** — 必填欄位即時檢查、電話格式驗證

## 技術架構

- 純 HTML + CSS + JavaScript，無框架依賴
- CSS 變數驅動的設計系統，方便更換主題色
- localStorage 儲存店家資料（離線可用）
- Google Fonts 載入 Noto Sans TC 字體
- 照片以 Base64 儲存（自動壓縮至 600px 寬、JPEG 70% 品質）

## 設計系統

| 屬性 | 值 |
|------|-----|
| 主色 Primary | `#2D5016` 森林綠 |
| 背景 Background | `#F5F5F0` 米白 |
| 字體 Font | Noto Sans TC |
| 圓角 Radius | 8px / 12px / 16px |
| 陰影 Shadow | 三層級 (sm / md / lg) |

---

## 自訂分類

編輯 `index.html` 中的 `CATEGORIES` 陣列（約第 680 行）：

```javascript
const CATEGORIES = ['餐廳', '咖啡廳', '零售商店', '美容美髮', '醫療診所', '教育學習', '生活服務', '運動健身', '其他'];
```

修改陣列內容即可自動更新：
- 篩選列的晶片按鈕
- 表單中的分類下拉選單
- 預設展示資料（`DEMO_STORES`）的分類也需一併更新

---

## 串接 Google Sheets（後端資料庫）

### 步驟 1：建立 Google Sheet

1. 前往 [Google Sheets](https://sheets.google.com) 建立新試算表
2. 第一列設定標題行：`id | name | category | phone | address | hours | description | rating | photo | createdAt`
3. 填入店家資料

### 步驟 2：發佈為 Web App

1. 選單：**擴充功能 → Apps Script**
2. 貼入以下程式碼：

```javascript
function doGet(e) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  const data = sheet.getDataRange().getValues();
  const headers = data[0];
  const rows = data.slice(1);
  
  const stores = rows.map(row => {
    const obj = {};
    headers.forEach((h, i) => { obj[h] = row[i] || ''; });
    return obj;
  });
  
  return ContentService
    .createTextOutput(JSON.stringify(stores))
    .setMimeType(ContentService.MimeType.JSON);
}

function doPost(e) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  const store = JSON.parse(e.postData.contents);
  sheet.appendRow([
    store.id, store.name, store.category, store.phone,
    store.address, store.hours, store.description,
    store.rating, store.photo, store.createdAt
  ]);
  return ContentService.createTextOutput(JSON.stringify({ success: true }));
}
```

3. 點擊 **部署 → 新部署**，選擇「網頁應用程式」
4. 存取權設為「任何人」
5. 複製部署 URL（格式：`https://script.google.com/macros/s/.../exec`）

### 步驟 3：修改前端程式碼

在 `index.html` 的 `<script>` 區塊中，將 `getStores()` 和 `saveStores()` 替換為 API 呼叫版本：

```javascript
const API_URL = 'https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec';

async function getStores() {
  try {
    const res = await fetch(API_URL);
    const stores = await res.json();
    // 快取到 localStorage 作為離線備援
    localStorage.setItem('neuxa_stores', JSON.stringify(stores));
    return stores;
  } catch (e) {
    // 離線時使用快取
    const cached = localStorage.getItem('neuxa_stores');
    return cached ? JSON.parse(cached) : [];
  }
}

async function saveStores(stores) {
  // Google Sheets 不支援批次覆寫，此處僅更新 localStorage
  // 完整 CRUD 需在 Apps Script 中實作 PUT/DELETE 端點
  localStorage.setItem('neuxa_stores', JSON.stringify(stores));
}
```

> ⚠️ **注意：** 照片以 Base64 格式儲存，單一儲存格有 50,000 字元限制。建議照片儲存於第三方服務（Cloudinary、Imgur），僅在 Sheets 中儲存 URL。

---

## Google Maps API 設定

地圖區塊使用的是無需 API Key 的 `google.com/maps?q=...&output=embed` 嵌入模式，可直接運作。

若要使用更完整的 Google Maps Embed API（需 API Key）：

1. 前往 [Google Cloud Console](https://console.cloud.google.com)
2. 啟用 **Maps Embed API**
3. 建立 API 金鑰，限制 HTTP 來源為你的網域
4. 在 `index.html` 中搜尋 `YOUR_GMAPS_API_KEY`，替換為你的金鑰
5. 取消註解 API Key 版本的 iframe，移除無 Key 版本的 fallback

---

## 展示資料

模板內建 6 筆台北地區展示店家：

| 店家 | 分類 |
|------|------|
| 森林咖啡館 | 咖啡廳 |
| 綠意小館 | 餐廳 |
| 日光髮藝沙龍 | 美容美髮 |
| 安心牙醫診所 | 醫療診所 |
| 城市瑜伽工作室 | 運動健身 |
| 文具共和國 | 零售商店 |

首次載入時自動寫入 localStorage。若要重置展示資料，在瀏覽器開發者工具執行：

```javascript
localStorage.removeItem('neuxa_stores');
location.reload();
```

---

## 部署方式

1. 將 `index.html` 上傳至任何靜態網頁託管服務：
   - **Netlify** — 拖曳資料夾即可部署
   - **GitHub Pages** — Push 至 repo 的 `main` 分支
   - **Vercel** — `vercel` CLI 一鍵部署
   - **任意 HTTP Server** — `python -m http.server 8080`

2. 無需建置步驟，直接開啟即可運作。

---

## 檔案結構

```
store-listing/
├── index.html    # 主應用程式（HTML + CSS + JS）
└── README.md     # 本文件
```
