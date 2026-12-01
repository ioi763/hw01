# 創意文化設計學系系網

以原生 HTML、CSS 與 JavaScript 製作的靜態系網，無需安裝依賴或建置步驟。

## 頁面功能

- 學系介紹與聯絡入口
- 歷屆學生作品卡片、關鍵字搜尋、年份與類別篩選
- 點選作品查看詳細介紹
- 榮譽牆展示代表作品與獎項
- 手機與桌面版響應式版面

## 本機預覽

直接開啟 `index.html`，或在此資料夾執行 `python3 -m http.server 8000`，再瀏覽 `http://localhost:8000`。

## 部署至 Render

專案根目錄已附 `render.yaml`。將儲存庫連結至 Render Blueprint，Render 會以 Static Site 發布根目錄中的檔案。

## 上線前請更新

目前作品與獎項為示範內容，聯絡信箱也是佔位地址。請在 `index.html` 的 `projects`、`honors` 資料及聯絡區塊替換為系上核實且獲授權公開的資料。
