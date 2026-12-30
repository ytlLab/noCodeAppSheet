# 第 02 週｜生活智慧計算機 App

## 1. 學習目標

你將做出可輸入單價、數量、折扣與分帳人數的購物／聚餐計算工具，學會 Number、Decimal、Price、Percent、App formula、Initial value、Valid_If 與 Virtual Column。完成後可查看歷次計算與每人應付金額。

使用私人 Google 帳號及免費原型測試；不必付費部署。所有紀錄皆使用虛構資料，不收集真實學生個資。

## 2. 建立 Google 試算表

1. 開啟 [Google 試算表](https://sheets.google.com)，建立空白試算表，命名為 `W02_生活智慧計算機`。
2. 將第一個工作表重新命名為 `Calculations`。各資料表如下；若有多個工作表，按底部「＋」新增並重新命名。
3. 各區塊分別複製到對應工作表的 A1（定位字元分隔）。若集中在一欄，使用「資料 → 將文字分隔成欄」，選定位字元。
4. 確認第一列是欄名，不合併儲存格，不刪除唯一編號。

### Calculations

```tsv
CalcID	Title	UnitPrice	Quantity	Discount	People	Total
C001	聚餐	250	4	10%	4	900
C002	文具採購	80	3	25%	2	180
C003	電影票	300	2	0%	2	600
```
<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/f566f2a6-85e1-4f40-8a81-03cdad5532c4" />

## 3. 建立 AppSheet App

1. 開啟 [AppSheet](https://www.appsheet.com/)，使用相同帳號登入。
2. My Apps → Create → App → Start with existing data（從自己的資料開始）；App 名稱設定為 `W02_生活智慧計算機`。
3. 選 Google Sheets，選取剛才的試算表，進入編輯器。
4. 在 **Data** 確認下列資料表：`Calculations`。若未自動加入，使用 Add new table（＋），選原試算表及缺少的工作表。
5. 先儲存（Save）。在欄位設定確認下節的 Key 與 Type，再設關聯及公式。
6. Calculations 許可 Adds、Updates；本課不需 Deletes。

## 4. 設定欄位型態與運算式

在 **Data → 資料表 → 欄位**（舊版 Data → Columns）逐欄設定。中文名稱填 Display name（需要運算式時加雙引號），英文欄名保留。若要新增 Virtual Column，使用資料表內「＋／Add virtual column」，不要新增到試算表。輸入公式時按試驗／檢查（若有），再連續按 Done、Save。

| 欄位 | Type | 中文顯示名稱 | 重要設定 |
|---|---|---|---|
| CalcID | Text | 編號 | Key、隱藏、不可編輯 |
| Title | Text | 名稱 | Label、必填 |
| UnitPrice | Price | 單價 | 必填 |
| Quantity | Number | 數量 | 必填 |
| Discount | Percent | 折扣率 | 必填 |
| People | Number | 分帳人數 | 必填 |
| Total | Price | 折扣後總額 | 實體計算欄 |
| Subtotal | Price | 原始總額 | Virtual Column |
| PerPerson | Decimal | 每人金額（元） | Virtual Column、小數 2 位 |
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/de631768-fd0f-4ed3-8bcd-cfe3100da192" />

### 4.1 輸入欄位與防呆

1. CalcID 設 Key、Initial value 為 `UNIQUEID()`，Show?、Editable? 關閉；Title 設 Label。
2. 在 Quantity 與 People 的 Initial value 都填 `1`；Discount 的 Initial value 填 `0`。
3. 展開 Data validity。在 UnitPrice 的 Valid_If 填 `[_THIS] >= 0`；Quantity、People 各填 `[_THIS] >= 1`。
4. Discount Type 設 Percent，Valid_If 填：

```appsheet
AND([_THIS] >= 0, [_THIS] <= 1)
```

Percent 的實際值 0.1 等於 10%，不是 10。若輸入畫面帶 %，依預覽顯示輸入 10%；若 Google Sheets 不呈現百分比，選 E 欄設定「格式 → 數字 → 百分比」。Price 的貨幣符號可按介面 Locale 調整，課堂統一以新臺幣金額概念示範。

### 4.2 實體欄位 App formula

點 Total → Auto Compute → App formula，填入：

```appsheet
ROUND([UnitPrice] * [Quantity] * (1 - [Discount]) * 100) / 100.0
```

保留 Initial value 空白；不可由表單手動改寫總額。此公式在 App 儲存新增或修改時更新試算表的 Total。本例預填三筆正確結果，既有資料不一定因新增公式立即重算；可用 App 修改後重新儲存驗證。

### 4.3 新增虛擬欄位
<img width="400" height="150" alt="image" src="https://github.com/user-attachments/assets/a0be9068-4421-4099-b597-56b22f62f969" />

1. Add virtual column，Name 為 Subtotal，Type Price，App formula：

```appsheet
[UnitPrice] * [Quantity]
```

2. 再建 PerPerson，Type Decimal，Display name「每人金額（元）」，小數位設 2（若提供），App formula：

```appsheet
IF([People] > 0, ROUND([Total] * 100 / [People]) / 100.0, 0)
```

3. 儲存。IF 的防呆避免除以零。兩個虛擬欄位不會出現在試算表；四捨五入後每人金額乘人數可能有少量尾差，這是估算工具，實際付款須協調尾差。

## 5. 設計 App 介面及功能
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/6946b63b-646b-4018-813f-d2fd0a2cb762" />

進入 **Views**（舊版 UX → Views）。若已有自動建立的主畫面或 system-generated Detail/Form，可直接調整，不必重複建立。新增 View 後設定名稱、For this data、View type 及 Position（主導覽 first/next 等；輔助畫面可選 ref）。

### 5.1 歷次計算
1. 建立「計算紀錄」View：資料來源 Calculations，Deck，主導覽，Primary header Title、Secondary header Total（若欄位可選）。
2. 在 Calculations_Detail 的 Column order 放 Title、UnitPrice、Quantity、Discount、People、Subtotal、Total、PerPerson。

### 5.2 輸入表單
1. 找 Calculations_Form，Column order 為 Title、UnitPrice、Quantity、Discount、People、Total；若 Total 的計算欄在表單可顯示，顯示為唯讀即可。
2. 按「＋」試填資料。表單儲存後到 Detail 查看 Subtotal、Total、PerPerson。
3. 選 Settings → Theme & Brand 調整主色；保留金額欄位顯示清楚。

## 6. 實作測試

在右側預覽以新增、修改或切換畫面測試；表單 Save 後按 Sync，確認試算表同步。表內虛擬欄位僅在 App 顯示。

| 測試 | 操作 | 預期 |
|---|---|---|
| 原有紀錄 | 聚餐 | 原價 1000、總額 900、每人 225 |
| 新增 | 單價 120、數量 3、折扣 20%、人數 2 | 原價 360、總額 288、每人 144 |
| 修改 | 將上例折扣改為 0% | 總額 360、每人 180 |
| 防呆 | 人數 0 或折扣 120% | 不允許正常儲存 |
| 同步 | 開啟試算表 | Total 更新，Subtotal、PerPerson 不出現 |
| 尾差 | 單價 100、1 件、0%、3 人 | 每人約 33.33 |

## 7. 手機預覽及分享

右側預覽切換手機尺寸。若要在手機開啟，從 AppSheet 的開啟 App／分享入口取得使用者端連結，以自己的帳號登入測試。不要傳送編輯器網址，也不要公開試算表。免費原型測試最多 10 位使用者（含建立者），正式公開部署不在本課要求內。

## 8. 進階挑戰（選做）

**挑戰 A：省下多少錢。** 詳細資料新增「折扣省下金額」，1000 元打九折時顯示 100 元。

**挑戰 B：服務費試算。** 以折扣後總額加收 10% 固定服務費，另外顯示含服務費總額及每人應付金額，不改寫原本結果。

## 9. 常見問題

| 問題 | 排除方式 |
|---|---|
| 折扣結果異常 | 確認 Type Percent 與實際比例，20% 為 0.2 |
| 無法計算 | 檢查所有引用欄名、欄位型態與必填 |
| 金額只顯示整數 | 確認 Price/Decimal 的小數位顯示設定 |
| 試算表找不到虛擬欄位 | 正常；Virtual Column 僅在 App 使用 |
| 修改後試算表仍是舊值 | 必須在 App 儲存並同步 |

## 10. 課後思考

1. 為什麼 People 不可為 0？
2. Total 與 PerPerson 為何使用不同欄位設計？
3. 折扣 30% 與打七折有什麼關係？

## 11. 參考資源與版本說明

- [AppSheet 官方說明中心](https://support.google.com/appsheet/)
- [免費使用說明](https://support.google.com/appsheet/answer/10104499)
- [原始 App 模板文章](https://cloudinsight.cc/zh/blog/appsheet-examples-templates)
- [虛擬欄位](https://support.google.com/appsheet/answer/10106758)
- [運算式基礎](https://support.google.com/appsheet/answer/10104642)

功能位置依編輯器版本調整。本教材已檢查資料結構、公式與預期數值，但尚未以私人帳號完整實機驗證；教師授課前應依第 6 節先試作。
