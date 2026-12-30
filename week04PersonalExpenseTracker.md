# 第 04 週｜個人生活記帳本 App

## 1. 學習目標

建立收入、支出與月統計。學會以 SUM、SELECT、YEAR、MONTH 取得同一月份的資料，使用 Slice 整理支出、Chart 顯示分類金額比例。使用虛構金額，不輸入真實財務資訊。

使用私人 Google 帳號及免費原型測試；不必付費部署。所有紀錄皆使用虛構資料，不收集真實學生個資。

## 2. 建立 Google 試算表

1. 開啟 [Google 試算表](https://sheets.google.com)，建立空白試算表，命名為 `W04_個人生活記帳本`。
2. 將第一個工作表重新命名為 `Transactions`。各資料表如下；若有多個工作表，按底部「＋」新增並重新命名。
3. 各區塊分別複製到對應工作表的 A1（定位字元分隔）。若集中在一欄，使用「資料 → 將文字分隔成欄」，選定位字元。
4. 確認第一列是欄名，不合併儲存格，不刪除唯一編號。

### Transactions

```tsv
TxnID	Title	TxnDate	Kind	Category	Amount	Notes
X001	零用金	2026-12-01	收入	零用金	2000	示範
X002	午餐	2026-12-02	支出	餐飲	120	示範
X003	筆記本	2026-12-03	支出	文具	80	示範
X004	公車	2026-12-04	支出	交通	30	示範
X005	飲料	2026-12-05	支出	餐飲	50	示範
X006	獎勵金	2026-11-30	收入	其他	300	上月
```

### Months

```tsv
MonthID	MonthStart
M202612	2026-12-01
M202611	2026-11-01
```

日期採固定 2026 年 11/12 月，方便驗算，不需更改為授課當月。

## 3. 建立 AppSheet App

1. 開啟 [AppSheet](https://www.appsheet.com/)，使用相同帳號登入。
2. My Apps → Create → App → Start with existing data（從自己的資料開始）；App 名稱設定為 `W04_個人生活記帳本`。
3. 選 Google Sheets，選取剛才的試算表，進入編輯器。
4. 在 **Data** 確認下列資料表：`Transactions`、`Months`。若未自動加入，使用 Add new table（＋），選原試算表及缺少的工作表。
5. 先儲存（Save）。在欄位設定確認下節的 Key 與 Type，再設關聯及公式。
6. Transactions 允許 Adds、Updates；Months 設 Read-only（唯讀）。

## 4. 設定欄位型態與運算式

在 **Data → 資料表 → 欄位**（舊版 Data → Columns）逐欄設定。中文名稱填 Display name（需要運算式時加雙引號），英文欄名保留。若要新增 Virtual Column，使用資料表內「＋／Add virtual column」，不要新增到試算表。輸入公式時按試驗／檢查（若有），再連續按 Done、Save。

### 4.1 Transactions（收支紀錄）
| 欄位 | Type | 顯示名稱 | 設定 |
|---|---|---|---|
| TxnID | Text | 編號 | Key、隱藏 |
| Title | Text | 項目 | Label、必填 |
| TxnDate | Date | 日期 | 必填 |
| Kind | Enum (Text) | 收支 | 收入、支出；必填 |
| Category | Enum (Text) | 分類 | 必填 |
| Amount | Price | 金額 | 必填、大於 0 |
| Notes | LongText | 備註 | 選填 |

1. TxnID Initial value `UNIQUEID()`、不可編輯；TxnDate Initial value `TODAY()`。
2. Kind 的 Values 設收入、支出，Initial value `"支出"`，關閉 Allow other values。
3. Category Enum 的 Values 設零用金、餐飲、文具、交通、其他；關閉 Allow other values。為使類別配合收支，在 Valid_If 填：
```appsheet
IF([Kind] = "收入", LIST("零用金", "其他"), LIST("餐飲", "文具", "交通", "其他"))
```
4. Amount Valid_If `[_THIS] > 0`。不以負數表示支出，而是用 Kind 區分。

### 4.2 Months（月統計）
| 欄位 | Type | 顯示名稱 | 設定 |
|---|---|---|---|
| MonthID | Text | 月編號 | Key |
| MonthStart | Date | 統計月份 | Label |
| Income | Price | 收入合計 | Virtual Column |
| Expense | Price | 支出合計 | Virtual Column |
| Balance | Price | 結餘 | Virtual Column |

在 Months 建立三欄虛擬欄位，分別設定 App formula：

Income：
```appsheet
SUM(SELECT(Transactions[Amount],
  AND([Kind] = "收入", YEAR([TxnDate]) = YEAR([_THISROW].[MonthStart]),
  MONTH([TxnDate]) = MONTH([_THISROW].[MonthStart]))))
```
Expense：
```appsheet
SUM(SELECT(Transactions[Amount],
  AND([Kind] = "支出", YEAR([TxnDate]) = YEAR([_THISROW].[MonthStart]),
  MONTH([TxnDate]) = MONTH([_THISROW].[MonthStart]))))
```
Balance：
```appsheet
[Income] - [Expense]
```

SELECT 內的 TxnDate 是 Transactions 的資料；[_THISROW].[MonthStart] 是正在查看的 Months 資料。每列代表一個月，年和月要同時符合，避免跨年混算。月份表初始僅兩列，可由教師在試算表新增其他月份及唯一 MonthID，後續 Sync。

## 5. 設計 App 介面及功能

進入 **Views**（舊版 UX → Views）。若已有自動建立的主畫面或 system-generated Detail/Form，可直接調整，不必重複建立。新增 View 後設定名稱、For this data、View type 及 Position（主導覽 first/next 等；輔助畫面可選 ref）。

### 5.1 收支清單與月統計
1. 建立「收支明細」：Transactions、Table、主導覽；Sort by TxnDate descending、Group by Kind，顯示 TxnDate、Title、Category、Amount。
2. Transactions_Form 欄位順序 Title、TxnDate、Kind、Category、Amount、Notes。
3. 建立「每月統計」：Months、Table、主導覽，顯示 MonthStart、Income、Expense、Balance；Sort by MonthStart descending。Months_Detail 顯示這四欄。

### 5.2 支出 Slice
1. Data → Transactions → Add slice，Name Expenses、Source Transactions。
2. Row filter condition `[Kind] = "支出"`，保留全部欄位。另建「支出明細」Table 或 Deck，For this data Expenses。

### 5.3 分類支出圖
1. Views → New view，「支出分類圖」，For this data Expenses、View type Chart、Position next。
2. Chart type 選 Aggregate pie（聚合圓餅圖）；Chart columns 選 Category、Group aggregate 選 SUM: Amount（名稱依版本略異），打開圖例。
3. 如版本不提供聚合圓餅圖或金額總和，使用 Expenses 的 Table 並 Group by Category、Group aggregate SUM: Amount，先驗證實際金額。也可另選聚合柱狀圖。
4. 本圖為全部支出月份的分類比例；不是上方月統計的範圍。切勿用筆數 COUNT 當作金額。

## 6. 實作測試

在右側預覽以新增、修改或切換畫面測試；表單 Save 後按 Sync，確認試算表同步。表內虛擬欄位僅在 App 顯示。

| 測試 | 操作 | 預期 |
|---|---|---|
| 12 月 | 打開 2026-12 統計 | 收入 2000、支出 280、結餘 1720 |
| 11 月 | 打開 2026-11 統計 | 收入 300、支出 0、結餘 300 |
| 分類圖 | 初始資料 | 餐飲 170、文具 80、交通 30 |
| 新增 | 日期 2026-12-06，支出餐飲 70 | 12 月支出 350、結餘 1650，餐飲 240 |
| 防呆 | 支出金額 0、負數 | 拒絕儲存 |
| 類別 | 收入選餐飲 | 不允許正常儲存 |
| 同步 | 查看 Transactions | 新增紀錄保存，月份虛擬欄重新計算 |

## 7. 手機預覽及分享

右側預覽切換手機尺寸。若要在手機開啟，從 AppSheet 的開啟 App／分享入口取得使用者端連結，以自己的帳號登入測試。不要傳送編輯器網址，也不要公開試算表。免費原型測試最多 10 位使用者（含建立者），正式公開部署不在本課要求內。

## 8. 進階挑戰（選做）

**挑戰 A：指定月份的支出圖。** 顯示 2026 年 12 月的所有支出，其他月份不能混入。

**挑戰 B：每月餐飲支出。** 在 Months 的月統計增加「餐飲支出」金額；只統計該年、該月及支出餐飲類別。

## 9. 常見問題

| 問題 | 排除方式 |
|---|---|
| SUM 結果為 0 | Amount 必須為數值，確認日期與 Kind |
| 不同月份結果相同 | SELECT 要使用 [_THISROW].[MonthStart] 比對年、月 |
| 分類圖顯示筆數 | Group aggregate 改成 SUM: Amount |
| 改 Kind 後分類無效 | 重選 Category，不保留不相容的舊值 |
| 無法在 App 新增月份 | Months 設為唯讀；由試算表新增唯一月份列並同步 |

## 10. 課後思考

1. 收入與支出為何均以正數記錄？
2. 為什麼月統計不能只比較 MONTH()？
3. 圓餅圖的比例應以金額或筆數計算？

## 11. 參考資源與版本說明

- [AppSheet 官方說明中心](https://support.google.com/appsheet/)
- [免費使用說明](https://support.google.com/appsheet/answer/10104499)
- [原始 App 模板文章](https://cloudinsight.cc/zh/blog/appsheet-examples-templates)
- [SUM()](https://support.google.com/appsheet/answer/10107699)
- [Chart View](https://support.google.com/appsheet/answer/10107847)

功能位置依編輯器版本調整。本教材已檢查資料結構、公式與預期數值，但尚未以私人帳號完整實機驗證；教師授課前應依第 6 節先試作。
