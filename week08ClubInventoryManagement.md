# 第 08 週｜社團物品庫存管理 App

## 1. 學習目標

建構物品主檔與進出紀錄，以 Ref、SUM、SELECT 自動計算庫存，實作入庫、借出、歸還、低庫存提示，以及避免借出超過庫存的輸入驗證。這是單人、依序操作的教學原型，不是真正多人即時庫存交易系統。

使用私人 Google 帳號及免費原型測試；不必付費部署。所有紀錄皆使用虛構資料，不收集真實學生個資。

## 2. 建立 Google 試算表

1. 開啟 [Google 試算表](https://sheets.google.com)，建立空白試算表，命名為 `W08_社團物品庫存管理`。
2. 將第一個工作表重新命名為 `Items`。各資料表如下；若有多個工作表，按底部「＋」新增並重新命名。
3. 各區塊分別複製到對應工作表的 A1（定位字元分隔）。若集中在一欄，使用「資料 → 將文字分隔成欄」，選定位字元。
4. 確認第一列是欄名，不合併儲存格，不刪除唯一編號。

### Items

```tsv
ItemID	ItemName	OpeningStock	AlertLevel	Unit
A001	攝影腳架	10	3	支
A002	桌遊組	5	3	組
A003	延長線	2	1	條
```

### Movements

```tsv
MoveID	ItemID	MoveType	BorrowerCode	Quantity	MoveAt	Notes
M001	A001	借出	B001	3	2026-12-01 10:00:00	模擬借用
M002	A001	歸還	B001	1	2026-12-01 11:00:00	模擬歸還
M003	A002	入庫		2	2026-12-01 12:00:00	補貨
M004	A002	借出	B002	4	2026-12-01 13:00:00	模擬借用
```

借用代號是完全虛構的 B001 等，不是學號。

## 3. 建立 AppSheet App

1. 開啟 [AppSheet](https://www.appsheet.com/)，使用相同帳號登入。
2. My Apps → Create → App → Start with existing data（從自己的資料開始）；App 名稱設定為 `W08_社團物品庫存管理`。
3. 選 Google Sheets，選取剛才的試算表，進入編輯器。
4. 在 **Data** 確認下列資料表：`Items`、`Movements`。若未自動加入，使用 Add new table（＋），選原試算表及缺少的工作表。
5. 先儲存（Save）。在欄位設定確認下節的 Key 與 Type，再設關聯及公式。
6. Items 設 Read-only；Movements 設 Adds-only。先同步再依序操作。

## 4. 設定欄位型態與運算式

在 **Data → 資料表 → 欄位**（舊版 Data → Columns）逐欄設定。中文名稱填 Display name（需要運算式時加雙引號），英文欄名保留。若要新增 Virtual Column，使用資料表內「＋／Add virtual column」，不要新增到試算表。輸入公式時按試驗／檢查（若有），再連續按 Done、Save。

### 4.1 物品主檔 Items
| 欄位 | Type | 中文 | 設定 |
|---|---|---|---|
| ItemID | Text | 物品編號 | Key |
| ItemName | Text | 物品名稱 | Label |
| OpeningStock | Number | 起始庫存 | 固定非負整數 |
| AlertLevel | Number | 警示水位 | 固定非負整數 |
| Unit | Text | 單位 | 選填 |
| Stock | Number | 目前庫存 | 虛擬欄位 |
| OnLoan | Number | 借出未還總量 | 虛擬欄位 |

設定 ItemID 為 Key、ItemName 為 Label。先完成 Movements 基本欄位，再建立以下虛擬欄位。

### 4.2 進出紀錄 Movements
| 欄位 | Type | 中文 | 設定 |
|---|---|---|---|
| MoveID | Text | 異動編號 | Key、隱藏 |
| ItemID | Ref | 物品 | 參照 Items、必填 |
| MoveType | Enum (Text) | 異動種類 | 入庫、借出、歸還；必填 |
| BorrowerCode | Text | 借用代號 | 借出與歸還時必填 |
| Quantity | Number | 數量 | 必填、正整數 |
| MoveAt | DateTime | 異動時間 | 自動填入 |
| Notes | LongText | 備註 | 選填 |

1. MoveID Initial value 設 `UNIQUEID()`、Key、Show? 與 Editable? 關閉。
2. ItemID Type Ref，Referenced table 選 Items，Required? 開啟。MoveType Enum，Values 入庫、借出、歸還，關閉 Allow other values。
3. BorrowerCode 的 Show_If、Required_If 均輸入：
```appsheet
IN([MoveType], LIST("借出", "歸還"))
```
借出和歸還使用同一虛構代號，例如 B001。入庫不填代號。
4. MoveAt Initial value `NOW()`，關閉 Editable?。Quantity 先填 Valid_If `[_THIS] > 0`，完成下一節再改為進階驗證。

### 4.3 自動計算現有庫存

Data → Items → Add virtual column，建立 Type Number 的 OnLoan，App formula：
```appsheet
SUM(SELECT(Movements[Quantity],
  AND([ItemID] = [_THISROW].[ItemID], [MoveType] = "借出")))
-
SUM(SELECT(Movements[Quantity],
  AND([ItemID] = [_THISROW].[ItemID], [MoveType] = "歸還")))
```

再建立 Stock，Type Number，App formula：
```appsheet
[OpeningStock] +
SUM(SELECT(Movements[Quantity],
  AND([ItemID] = [_THISROW].[ItemID], [MoveType] = "入庫")))
- [OnLoan]
```

庫存 = 起始庫存 + 入庫 − 未還量。不要手動修改 Stock 或每次借出再改寫起始庫存。儲存後預覽初始 A001=8、A002=3、A003=2。

### 4.4 防止超借與超還
回 Movements → Quantity → Valid_If，將原有條件換成：
```appsheet
AND(
  [_THIS] > 0,
  ISNOTBLANK([ItemID]),
  SWITCH([MoveType],
    "入庫", TRUE,
    "借出", AND(ISNOTBLANK([BorrowerCode]), [_THIS] <= [ItemID].[Stock]),
    "歸還", AND(
      ISNOTBLANK([BorrowerCode]),
      [_THIS] <=
      SUM(SELECT(Movements[Quantity],
        AND([ItemID] = [_THISROW].[ItemID],
          [BorrowerCode] = [_THISROW].[BorrowerCode],
          [MoveType] = "借出")))
      -
      SUM(SELECT(Movements[Quantity],
        AND([ItemID] = [_THISROW].[ItemID],
          [BorrowerCode] = [_THISROW].[BorrowerCode],
          [MoveType] = "歸還")))
    ),
    FALSE
  )
)
```
在 Invalid value error（若提供）填 `"數量必須大於 0；借出不可超過庫存，歸還不可超過該代號未還量。"`。因本表 Adds-only，驗證針對新紀錄，不需處理舊紀錄編輯。先 Sync 最新資料再新增；借還需逐筆同步。多裝置同時操作、離線或直接改試算表時，仍可能產生不一致。

## 5. 設計 App 介面及功能

進入 **Views**（舊版 UX → Views）。若已有自動建立的主畫面或 system-generated Detail/Form，可直接調整，不必重複建立。新增 View 後設定名稱、For this data、View type 及 Position（主導覽 first/next 等；輔助畫面可選 ref）。

### 5.1 物品與異動
1. Views 建「社團物品」：Items、Deck 或 Table，主導覽；顯示 ItemName、Stock、AlertLevel、Unit、OnLoan。
2. Items_Detail 包含起始庫存、Stock、OnLoan 及 Related Movements（若有）。
3. 建「進出明細」：Movements、Table，Sort by MoveAt descending，顯示 ItemID、MoveType、BorrowerCode、Quantity、MoveAt。
4. Movements_Form Column order 選 ItemID、MoveType、BorrowerCode、Quantity、MoveAt、Notes；Quantity 必須放在其他驗證欄位之後。

### 5.2 低庫存警示
1. Format Rules 新增「低庫存」，來源 Items，條件：
```appsheet
[Stock] <= [AlertLevel]
```
2. 選 ItemName、Stock，紅色與警告圖示。
3. 建「待補貨」Slice：Data → Items → Add slice，Name LowStockItems，Row filter condition 同一公式，保留所有欄位。
4. 新增「待補貨」View，來源 LowStockItems，Table/Deck，主導覽。
5. 初始 A002 應出現在待補貨，A001、A003 不出現。

## 6. 實作測試

在右側預覽以新增、修改或切換畫面測試；表單 Save 後按 Sync，確認試算表同步。表內虛擬欄位僅在 App 顯示。

| 測試 | 操作 | 預期 |
|---|---|---|
| 初始 | 物品清單 | A001=8，A002=3，A003=2 |
| 超借 | A001 借出 9、B003 | 拒絕儲存 |
| 合法借用 | A001 借出 2、B003 | 同步後庫存 6 |
| 超還 | A001 歸還 3、B003 | 拒絕（B003 只借 2） |
| 歸還 | A001 歸還 2、B003 | 庫存回 8 |
| 入庫 | A002 入庫 5 | 庫存變 8，離開待補貨 |
| 追溯 | 查看 A001 詳情 | 保留全部原始及新異動紀錄 |

## 7. 手機預覽及分享

右側預覽切換手機尺寸。若要在手機開啟，從 AppSheet 的開啟 App／分享入口取得使用者端連結，以自己的帳號登入測試。不要傳送編輯器網址，也不要公開試算表。免費原型測試最多 10 位使用者（含建立者），正式公開部署不在本課要求內。

## 8. 進階挑戰（選做）

**挑戰 A：庫存回復量。** 在物品明細顯示「建議補貨量」，以警示水位加 2 為目標，庫存不足才顯示缺口，否則顯示 0。

**挑戰 B：借出未還清單。** 另建一個物品 View，只顯示未還總量大於 0 的物品，可查看對應異動紀錄。

## 9. 常見問題

| 問題 | 排除方式 |
|---|---|
| 庫存錯誤 | 對照 OpeningStock 及依種類篩選的數量、外層 [_THISROW] |
| 歸還不能保存 | 確認代號及 ItemID 和借出紀錄一致，Quantity 未超未還量 |
| Ref 顯示編號 | ItemName 設 Label |
| 借出後庫存未改 | 儲存、同步，檢查 Stock/OnLoan 為 Virtual Column |
| 無法編輯舊紀錄 | 正常，本課只新增，防止改寫追溯紀錄 |

## 10. 課後思考

1. 為什麼異動紀錄不能直接刪除？
2. 如果兩人同時借走最後一件物品，表單驗證有何限制？
3. 目前庫存與借出未還總量的差異是什麼？

## 11. 參考資源與版本說明

- [AppSheet 官方說明中心](https://support.google.com/appsheet/)
- [免費使用說明](https://support.google.com/appsheet/answer/10104499)
- [原始 App 模板文章](https://cloudinsight.cc/zh/blog/appsheet-examples-templates)
- [SUM()](https://support.google.com/appsheet/answer/10107699)
- [虛擬欄位](https://support.google.com/appsheet/answer/10106758)

功能位置依編輯器版本調整。本教材已檢查資料結構、公式與預期數值，但尚未以私人帳號完整實機驗證；教師授課前應依第 6 節先試作。
