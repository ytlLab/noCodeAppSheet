# 第 10 週｜線上請假與審核系統

## 1. 學習目標

整合前九週的資料表、Ref、日期計算、Slice、Format Rules、Action，建立模擬申請、核准、退回、重新送審流程，認識 Automation 的 Bot、Event、Process、Task。使用完全虛構的姓名與請假原因，不作真正校務審核。

使用私人 Google 帳號及免費原型測試；不必付費部署。所有紀錄皆使用虛構資料，不收集真實學生個資。

## 2. 建立 Google 試算表

1. 開啟 [Google 試算表](https://sheets.google.com)，建立空白試算表，命名為 `W10_線上請假與審核系統`。
2. 將第一個工作表重新命名為 `Applicants`。各資料表如下；若有多個工作表，按底部「＋」新增並重新命名。
3. 各區塊分別複製到對應工作表的 A1（定位字元分隔）。若集中在一欄，使用「資料 → 將文字分隔成欄」，選定位字元。
4. 確認第一列是欄名，不合併儲存格，不刪除唯一編號。

### Applicants

```tsv
ApplicantID	ApplicantName	GroupName
A001	模擬申請人甲	示範甲班
A002	模擬申請人乙	示範乙班
A003	模擬申請人丙	示範丙班
```

### LeaveRequests

```tsv
RequestID	ApplicantID	LeaveType	StartDate	EndDate	Reason	Status	SubmittedAt	ReviewedAt
L001	A001	事假	2026-12-30	2026-12-31	教學示例	待審核	2026-12-01 09:00:00	
L002	A002	公假	2026-12-30	2026-12-30	教學示例	核准	2026-12-01 09:05:00	2026-12-01 10:00:00
L003	A003	事假	2026-12-30	2026-12-31	教學示例	退回	2026-12-01 09:10:00	2026-12-01 10:05:00
```

此為模擬審核資料。日期及原因均虛構，勿以學校公務帳號或實際請假資料測試。

## 3. 建立 AppSheet App

1. 開啟 [AppSheet](https://www.appsheet.com/)，使用相同帳號登入。
2. My Apps → Create → App → Start with existing data（從自己的資料開始）；App 名稱設定為 `W10_線上請假與審核系統`。
3. 選 Google Sheets，選取剛才的試算表，進入編輯器。
4. 在 **Data** 確認下列資料表：`Applicants`、`LeaveRequests`。若未自動加入，使用 Add new table（＋），選原試算表及缺少的工作表。
5. 先儲存（Save）。在欄位設定確認下節的 Key 與 Type，再設關聯及公式。
6. Applicants 設 Read-only；LeaveRequests 設 Adds、Updates，不開 Deletes。Action 必須可更新資料。

## 4. 設定欄位型態與運算式

在 **Data → 資料表 → 欄位**（舊版 Data → Columns）逐欄設定。中文名稱填 Display name（需要運算式時加雙引號），英文欄名保留。若要新增 Virtual Column，使用資料表內「＋／Add virtual column」，不要新增到試算表。輸入公式時按試驗／檢查（若有），再連續按 Done、Save。

### 4.1 申請人 Applicants
| 欄位 | Type | 中文 | 設定 |
|---|---|---|---|
| ApplicantID | Text | 申請人編號 | Key |
| ApplicantName | Text | 模擬姓名 | Label |
| GroupName | Text | 示範班級 | 選填 |

ApplicantID 設 Key、ApplicantName 設 Label。

### 4.2 請假紀錄 LeaveRequests
| 欄位 | Type | 中文 | 設定 |
|---|---|---|---|
| RequestID | Text | 申請編號 | Key、隱藏 |
| ApplicantID | Ref | 申請人 | 參照 Applicants、必填 |
| LeaveType | Enum (Text) | 假別 | 事假、病假、公假、其他；必填 |
| StartDate | Date | 開始日期 | 必填 |
| EndDate | Date | 結束日期 | 必填、不得早於開始 |
| Reason | LongText | 原因 | 必填、虛構 |
| Status | Enum (Text) | 審核狀態 | 待審核、核准、退回 |
| SubmittedAt | DateTime | 送審時間 | 自動 |
| ReviewedAt | DateTime | 最後審核時間 | 初始空白 |
| Days | Number | 申請日數 | Virtual Column |

1. RequestID 設 Key、Initial value `UNIQUEID()`、Show?、Editable? 關閉。
2. ApplicantID Type Ref，來源 Applicants。LeaveType Enum，Values 輸入四種假別、關閉 Allow other values。
3. StartDate Initial value `TODAY()`；EndDate Initial value `[StartDate]`，可修改；EndDate 的 Valid_If：

```appsheet
[_THIS] >= [StartDate]
```
4. Status Enum，Values 待審核、核准、退回；Initial value `"待審核"`；Editable_If 設 `FALSE`，App formula 留空，Reset on edit? 關閉。
5. SubmittedAt Initial value `NOW()`；ReviewedAt 不設 Initial value；兩欄 Editable_If `FALSE`，App formula 留空。
6. 為了模擬「送審後不能任意改內容」，ApplicantID、LeaveType、StartDate、EndDate、Reason 各設定 Editable_If：
```appsheet
OR(NOT(IN([RequestID], LeaveRequests[RequestID])), [Status] = "退回")
```
新列可填，既有退回紀錄可修改，待審核／核准不能在表單更改。這些限制不是資料存取安全機制。
7. 將 LeaveType、Reason 設 Required?，不要求真實病歷或私人資訊。

### 4.3 計算請假日數
Data → LeaveRequests → Add virtual column，Name Days，Type Number，App formula：
```appsheet
IF(
  AND(ISNOTBLANK([StartDate]), ISNOTBLANK([EndDate]), [EndDate] >= [StartDate]),
  ROUND(TOTALHOURS([EndDate] - [StartDate]) / 24) + 1,
  0
)
```
本課以曆日為單位，包含首尾兩日，不扣例假日、不計半日；相同起訖日期應為 1。實際請假規則需另訂。

## 5. 設計 App 介面及功能

進入 **Views**（舊版 UX → Views）。若已有自動建立的主畫面或 system-generated Detail/Form，可直接調整，不必重複建立。新增 View 後設定名稱、For this data、View type 及 Position（主導覽 first/next 等；輔助畫面可選 ref）。

### 5.1 申請、紀錄與待審核
1. Views 建「請假紀錄」：LeaveRequests、Table/Deck，主導覽，顯示 ApplicantID、LeaveType、Days、Status、SubmittedAt；Sort by SubmittedAt descending。
2. LeaveRequests_Form Column order：ApplicantID、LeaveType、StartDate、EndDate、Reason。
3. LeaveRequests_Detail 顯示上述欄位、Days、Status、SubmittedAt、ReviewedAt；狀態欄保持可見但表單不可手動改。
4. Data → LeaveRequests → Add slice，Name PendingLeaves，Row filter condition `[Status] = "待審核"`，保留所有欄與可用 Actions、Updates。
5. 建「待審核」View：PendingLeaves、Deck，主導覽，Sort by SubmittedAt ascending。

### 5.2 建立三種審核 Action
在 **Actions**（舊版 Behavior → Actions）依序建立三個動作，每個 For a record of this table = LeaveRequests，Do this = Data: set the values of some columns in this row，Position 為 Prominent 或 Primary。

| Action name | Set these columns | Only if this condition is true |
|---|---|---|
| 核准 | Status = `"核准"`；ReviewedAt = `NOW()` | `[Status] = "待審核"` |
| 退回 | Status = `"退回"`；ReviewedAt = `NOW()` | `[Status] = "待審核"` |
| 重新送審 | Status = `"待審核"`；SubmittedAt = `NOW()`；ReviewedAt = `""` | `[Status] = "退回"` |

1. 各動作選不同圖示（勾號、返回、送出）；可啟用確認提示。
2. 對待審核 L001 點核准；同步後應移出待審核清單、核准和退回按鈕消失。
3. L003 為退回，先編輯虛構原因、Save，再從 Detail 點重新送審；回到待審核。ReviewedAt 清空代表等待下一次審核。
4. 建 Format Rules，來源 LeaveRequests，條件分別 `[Status] = "待審核"`、`[Status] = "核准"`、`[Status] = "退回"`；選 Status 欄，以橙、綠、紅區別。

### 5.3 認識 Automation（設定練習，不要求寄信成功）
Bot 是自動執行的工作流程；Event 指觸發事件；Process 指步驟；Task 是具體任務。以下僅建立草稿示範「核准時通知建立者」，不寄真實學生通知。免費方案的郵件／排程執行有功能限制。
1. 左側 Automation → Bots → New Bot；命名「核准通知示範」。
2. 新增 Event（資料變更類型 App），資料表 LeaveRequests，Data change type 只勾 Updates。
3. Event condition：
```appsheet
AND(
  [_THISROW_BEFORE].[Status] <> [_THISROW_AFTER].[Status],
  [_THISROW_AFTER].[Status] = "核准"
)
```
4. 建立 Process，加入 Run a task 步驟，選 Send an email（若版本提供）。To 僅填**建立者自己的地址**；不要填學生、同學或其他人。Subject「AppSheet 核准通知（測試）」；Body「這是教學原型測試，請勿視為正式審核通知。」不放真實資料。
5. 儲存設定；先保持 Bot 停用。教師可在自己的測試帳號明確啟用並觀察 Automation Monitor 是否有紀錄，請勿因郵件未成功而要求付費。課堂必做僅能展示 Event/Process/Task 設定，完成三個 Action 即可完成審核。
6. 免費原型不要求支付訂閱、排程執行或將通知寄給他人。

## 6. 實作測試

在右側預覽以新增、修改或切換畫面測試；表單 Save 後按 Sync，確認試算表同步。表內虛擬欄位僅在 App 顯示。

| 測試 | 操作 | 預期 |
|---|---|---|
| 初始 | 檢查 L001、L002 | Days 分別 2、1；L001 為待審核 |
| 日期防呆 | 結束早於開始 | 不允許儲存 |
| 新申請 | 同日起訖，原因「教學測試」 | Days=1、狀態待審核 |
| 核准 | 對新列點核准 | 核准、ReviewedAt 有值，移出待審核 |
| 退回 | 對 L001 點退回 | 狀態退回，可編輯內容 |
| 重新送審 | 修改 L001 原因，儲存，點重新送審 | 待審核、ReviewedAt 空白 |
| 防止重複 | 已核准 Detail | 無核准／退回／重新送審按鈕 |
| 自動化認識 | 展示 Bot 草稿 | Event、Process、Task 設定可辨識；不要求實際寄信 |

## 7. 手機預覽及分享

右側預覽切換手機尺寸。若要在手機開啟，從 AppSheet 的開啟 App／分享入口取得使用者端連結，以自己的帳號登入測試。不要傳送編輯器網址，也不要公開試算表。免費原型測試最多 10 位使用者（含建立者），正式公開部署不在本課要求內。

## 8. 進階挑戰（選做）

**挑戰 A：各狀態統計。** 建立圖表，以狀態分類顯示申請筆數，核准或退回後統計會更新。

**挑戰 B：待審核事假。** 新增「待審核事假」View，只顯示假別事假且狀態待審核的紀錄；其他狀態或假別都不能顯示。

## 9. 常見問題

| 問題 | 排除方式 |
|---|---|
| Days 不是正確天數 | StartDate、EndDate 為 Date，使用 TOTALHOURS/24 並 +1 |
| Action 無法更新欄位 | Status／ReviewedAt／SubmittedAt 為實體欄，App formula 必須空白 |
| 退回後不能編輯 | 檢查 Editable_If 條件及資料表 Updates |
| 待審核畫面沒有按鈕 | 檢查 Slice actions、Updates、Action condition |
| 免費帳號寄信未成功 | 先檢查 Bot 是否停用；正式寄送／排程受限，不影響本課核心成果 |

## 10. 課後思考

1. Event 與 Action 有何不同？
2. 為什麼 核准後不能再核准一次？
3. 模擬的狀態／按鈕條件與正式角色權限有什麼差異？

## 11. 參考資源與版本說明

- [AppSheet 官方說明中心](https://support.google.com/appsheet/)
- [免費使用說明](https://support.google.com/appsheet/answer/10104499)
- [原始 App 模板文章](https://cloudinsight.cc/zh/blog/appsheet-examples-templates)
- [TOTALHOURS()](https://support.google.com/appsheet/answer/10108287)
- [Automation 元件](https://support.google.com/appsheet/answer/11431791)
- [Editable_If](https://support.google.com/appsheet/answer/10107954)

功能位置依編輯器版本調整。本教材已檢查資料結構、公式與預期數值，但尚未以私人帳號完整實機驗證；教師授課前應依第 6 節先試作。
