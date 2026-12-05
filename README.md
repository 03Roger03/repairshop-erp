# repairshop-erp — 智慧修車廠管理系統（Python Streamlit + SQL Server）

> 以 Streamlit 建置的修車廠 ERP 網頁系統，依「車主／技師／管理員」三種角色提供不同功能：車主查詢維修進度與費用、技師管理維修工單與車輛入庫、管理員檢視營收並維護客戶與車輛資料。資料庫為 8 張資料表的正規化關聯式設計，附完整建表與示範資料腳本。

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

本專案為網站開發課程期末專案。從實體關係設計開始，規劃品牌、客戶、員工、車輛、零件、維修工單、維修細項與細項用料共 8 個實體，再以 Streamlit 實作具角色權限的操作介面，並透過 pyodbc 以參數化查詢存取 SQL Server。

| 角色 | 登入方式 | 主要功能 |
|---|---|---|
| 車主 | 電話號碼 | 查詢名下車輛的維修狀態、項目與費用 |
| 技師 | 技師姓名 | 新增／刪除維修細項、更新工單狀態、車輛入庫並自動開單、連鎖刪除車輛 |
| 管理員 | 管理密碼 | 累積營業額指標、全廠監控清單、客戶與車輛的新增／刪除 |

---

## 核心特點與技術亮點

- **三角色權限分流**：以 `st.session_state` 保存登入角色與使用者資料，同一支程式依角色渲染完全不同的頁面。
- **車輛入庫自動開單**：技師登記新車時，同一個交易內先 `INSERT` 車輛、再自動為該車建立一張「待維修」工單，減少重複輸入。
- **安全的連鎖刪除**：`safe_delete_vehicle()` 依外鍵相依順序，由 `RepairItemPart → RepairItem → RepairOrder → Vehicle` 逐層刪除後才 `commit`，任何一步失敗都不會留下孤兒資料。
- **參數化查詢**：所有含使用者輸入的 SQL 都使用 `?` 佔位參數，避免 SQL Injection。
- **自訂深色主題**：以注入 CSS 的方式客製 Streamlit 的分頁、按鈕、指標卡片樣式。

## 系統架構與技術棧

| 項目 | 內容 |
|---|---|
| 程式語言 | Python 3 |
| 網頁框架 | Streamlit |
| 資料庫 | Microsoft SQL Server（Windows 驗證） |
| 資料存取 | pyodbc（ODBC Driver 17 for SQL Server）、pandas `read_sql` |
| 資料表 | 8 張（含自我參照外鍵與複合主鍵） |

```mermaid
flowchart LR
    U[使用者] --> L{選擇角色登入}
    L -->|電話| C[車主頁面]
    L -->|技師姓名| T[技師工作站]
    L -->|密碼| A[管理員後台]
    C --> DB[(SQL Server<br/>RepairShopDB)]
    T --> DB
    A --> DB
```

```mermaid
erDiagram
    Brand ||--o{ Vehicle : "品牌"
    Brand ||--o{ Part : "原廠零件"
    Customer ||--o{ Vehicle : "擁有"
    Employee ||--o{ Employee : "上司"
    Employee ||--o{ RepairOrder : "負責"
    Vehicle ||--o{ RepairOrder : "送修"
    RepairOrder ||--o{ RepairItem : "包含"
    RepairItem ||--o{ RepairItemPart : "使用"
    Part ||--o{ RepairItemPart : "被使用"
```

## 專案架構目錄

```
repairshop-erp/
├── app.py                     # Streamlit 主程式（登入、三種角色頁面）
├── requirements.txt           # Python 套件
├── database/
│   └── RepairShopDB.sql       # 建立資料庫、8 張資料表與示範資料
├── LICENSE
└── README.md
```

## 關鍵技術實作細節

### 1. 資料庫設計

`Employee.supervisorID` 參照自身形成組織階層（廠長 → 技師長 → 技師／學徒）；`RepairItemPart` 以 `(iID, pID)` 為複合主鍵，記錄每個維修細項用了哪些零件與數量。工單（`RepairOrder`）與細項（`RepairItem`）分開，讓一張工單可以累計多筆工資與零件費用。

### 2. 技師工作站

左欄為維修內容表單（選車牌 → 填細項、工錢、零件價 → 更新狀態），右欄以 `LEFT JOIN` 顯示全廠即時工單分布，讓尚未有細項的工單也會出現在清單中。

### 3. 直接執行即啟動 Streamlit

程式開頭偵測是否在 Streamlit 執行環境中，若是以 `python app.py` 直接執行，會自動改以 `streamlit run` 重新啟動自己，降低使用門檻。

## 資料來源與授權說明

**資料庫中的客戶、員工、車牌與維修紀錄皆為自行編造的示範資料**，不對應任何真實人物或車輛。品牌客服電話僅作為示範欄位內容。

## 量化成果與效能表現

| 項目 | 數值 |
|---|---|
| 資料表 | 8 張 |
| 示範資料 | 客戶 10、品牌 10、員工 10、零件 10、車輛 30、工單 30、維修細項 35 筆 |
| 角色頁面 | 3 種（車主、技師、管理員） |

## 快速開始

環境需求：Python 3.10 以上、SQL Server（Express 即可）、ODBC Driver 17 for SQL Server。

```powershell
# 1. 在 SSMS 中執行 database/RepairShopDB.sql 建立資料庫與示範資料

# 2. 安裝套件
pip install -r requirements.txt

# 3. 啟動
streamlit run app.py
```

若 SQL Server 不在本機，請修改 `app.py` 中 `DB_CONFIG` 的 `SERVER`。

示範登入：管理員密碼 `admin123`；技師輸入 `李組長`；車主輸入 `0910-123-456`。

## 已知限制與未來改進

- 管理員密碼目前寫在程式中、技師以姓名登入，正式環境應改為帳號密碼表並以雜湊儲存。
- 零件庫存（`Part.stockQty`）尚未在維修用料時自動扣減。

## 個人貢獻

本專案由本人獨立完成，包含資料庫設計、SQL 腳本與 Streamlit 系統實作。

## 結果圖表

<!-- 將截圖放到 docs/ 資料夾後，取消下面的註解：
![登入頁](docs/login.png)
![技師工作站](docs/technician.png)
![管理員後台](docs/admin.png)
-->

## 授權

本專案採用 [MIT License](LICENSE)。Copyright (c) 2026 李基旗
