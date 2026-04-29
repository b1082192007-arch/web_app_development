# 系統架構文件 (Architecture) - 任務管理系統

## 1. 架構總覽
本任務管理系統採用純前端技術 (Vanilla HTML, CSS, JavaScript) 進行開發，無需後端伺服器與資料庫。資料儲存完全依賴客戶端瀏覽器的 Web Storage API。

## 2. 技術堆疊 (Tech Stack)
- **UI 結構**：HTML5 語意化標籤。
- **樣式設計**：Vanilla CSS3，使用 CSS Variables 管理主題色彩與排版，支援 Flexbox / Grid 佈局以及 CSS Transitions/Animations。
- **業務邏輯**：Vanilla JavaScript (ES6+)，負責 DOM 操作、事件監聽及資料邏輯。
- **資料儲存**：`localStorage`。

## 3. 專案結構
```text
/
├── index.html       # 應用程式進入點與介面結構
├── style.css        # 應用程式樣式與動畫設計
├── app.js           # 應用程式核心邏輯與資料管理
└── docs/            # 專案相關文件
    ├── PRD.md
    ├── ARCHITECTURE.md
    └── FLOWCHART.md
```

## 4. 核心模組設計
- **Task Model**：定義任務的資料結構，包含 `id` (唯一識別碼), `text` (任務內容), `completed` (布林值，是否完成)。
- **Storage Manager**：負責將 Task Array 轉換為 JSON 字串並存入 `localStorage`，以及讀取並解析回 JavaScript 物件。
- **UI Renderer**：根據目前的 Task Array 與 Filter 狀態，動態生成 DOM 元素並更新至畫面。
- **Event Handler**：綁定輸入框、新增按鈕、完成/刪除按鈕以及篩選按鈕的互動事件。
