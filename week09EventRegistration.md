# 第 09 週｜校園活動報名系統

## 1. 學習目標

完成活動及報名的雙資料表，使用 Ref、COUNT、SELECT 計算名額，Valid_If 檢查容量與重複報名，學習 Action 一鍵報到。只做單人循序測試，不進行真實全校報名；示範地址均為 example.com。

使用私人 Google 帳號及免費原型測試；不必付費部署。所有紀錄皆使用虛構資料，不收集真實學生個資。

## 2. 建立 Google 試算表

1. 開啟 [Google 試算表](https://sheets.google.com)，建立空白試算表，命名為 `W09_校園活動報名系統`。
2. 將第一個工作表重新命名為 `Events`。各資料表如下；若有多個工作表，按底部「＋」新增並重新命名。
3. 各區塊分別複製到對應工作表的 A1（定位字元分隔）。若集中在一欄，使用「資料 → 將文字分隔成欄」，選定位字元。
4. 確認第一列是欄名，不合併儲存格，不刪除唯一編號。

### Events

```tsv
EventID	EventName	EventDate	Capacity	Place
EV01	桌遊體驗	2026-12-31	3	示範教室 A
EV02	攝影工作坊	2026-12-31	2	示範教室 B
EV03	美術體驗	2026-12-31	1	示範教室 C
```

### Registrations

```tsv
RegistrationID	EventID	Participant	Email	RegisteredAt	CheckedIn	CheckInAt
R001	EV01	測試甲	a@example.com	2026-12-01 09:00:00	FALSE	
R002	EV01	測試乙	b@example.com	2026-12-01 09:10:00	TRUE	2026-12-01 09:30:00
R003	EV02	測試丙	c@example.com	2026-12-01 09:20:00	FALSE	
```

固定日期只用於教學驗算，未做活動截止時間限制；本課只檢查名額與重複。

## 3. 建立 AppSheet App

1. 開啟 [AppSheet](https://www.appsheet.com/)，使用相同帳號登入。
2. My Apps → Create → App → Start with existing data（從自己的資料開始）；App 名稱設定為 `W09_校園活動報名系統`。
3. 選 Google Sheets，選取剛才的試算表，進入編輯器。
4. 在 **Data** 確認下列資料表：`Events`、`Registrations`。若未自動加入，使用 Add new table（＋），選原試算表及缺少的工作表。
5. 先儲存（Save）。在欄位設定確認下節的 Key 與 Type，再設關聯及公式。
6. Events 設 Read-only；Registrations 設 Adds、Updates，不開 Deletes。Updates 是 Action 所必需。

## 4. 設定欄位型態與運算式

在 **Data → 資料表 → 欄位**（舊版 Data → Columns）逐欄設定。中文名稱填 Display name（需要運算式時加雙引號），英文欄名保留。若要新增 Virtual Column，使用資料表內「＋／Add virtual column」，不要新增到試算表。輸入公式時按試驗／檢查（若有），再連續按 Done、Save。

### 4.1 活動 Events
| 欄位 | Type | 中文顯示 | 設定 |
|---|---|---|---|
| EventID | Text | 活動編號 | Key |
| EventName | Text | 活動名稱 | Label |
| EventDate | Date | 活動日 | 必填 |
| Capacity | Number | 容量 | 正整數 |
| Place | Text | 地點 | 選填 |
| RegisteredCount | Number | 已報名人數 | Virtual Column |
| Remaining | Number | 剩餘名額 | Virtual Column |
| CheckedCount | Number | 已報到人數 | Virtual Column |

EventID 設 Key、EventName 設 Label。先完成 Registrations 基本欄位，再於 Events 建三個虛擬欄位（Number）。

RegisteredCount：
```appsheet
COUNT(SELECT(Registrations[RegistrationID], [EventID] = [_THISROW].[EventID]))
```
Remaining：
```appsheet
[Capacity] - [RegisteredCount]
```
CheckedCount：
```appsheet
COUNT(SELECT(Registrations[RegistrationID],
  AND([EventID] = [_THISROW].[EventID], [CheckedIn] = TRUE)))
```
保留真實差額，不把負值強制變成 0，以便看到超額問題。

### 4.2 報名 Registrations
| 欄位 | Type | 中文名稱 | 設定 |
|---|---|---|---|
| RegistrationID | Text | 報名編號 | Key、隱藏 |
| EventID | Ref | 活動 | 參照 Events、必填 |
| Participant | Text | 示範姓名 | Label、必填 |
| Email | Email | 示範電郵 | 必填 |
| RegisteredAt | DateTime | 報名時間 | 自動填入 |
| CheckedIn | Yes/No | 已報到 | 自動 FALSE，表單不可編輯 |
| CheckInAt | DateTime | 報到時間 | 初始空白，表單不可編輯 |

1. RegistrationID Key、Initial value `UNIQUEID()`，Show?、Editable? 關閉。
2. EventID Type Ref，Referenced table Events。Participant 設 Label。
3. RegisteredAt Initial value `NOW()`、Editable? 關閉。
4. CheckedIn Initial value `FALSE`、CheckInAt 留空。兩欄 Editable_If 輸入 `FALSE`，App formula 都留空；手動表單不可變更，但 Action 可更新。
5. 防止既有報名在普通表單變更活動／示範姓名／電郵：三欄各設定 Editable_If：
```appsheet
NOT(IN([RegistrationID], Registrations[RegistrationID]))
```
這是表單行為限制，不是安全權限；新增時可輸入，既有資料只能由設定允許的作業更新。初始值與公式不要反覆產生新 ID。

### 4.3 名額及重複報名驗證
1. Email → Data validity → Valid_If 輸入：
```appsheet
AND(
  ISNOTBLANK([EventID]),
  COUNT(SELECT(Registrations[RegistrationID],
    AND([EventID] = [_THISROW].[EventID],
      [RegistrationID] <> [_THISROW].[RegistrationID])))
    < [EventID].[Capacity],
  COUNT(SELECT(Registrations[RegistrationID],
    AND([EventID] = [_THISROW].[EventID],
      LOWER([Email]) = LOWER([_THISROW].[Email]),
      [RegistrationID] <> [_THISROW].[RegistrationID]))) = 0
)
```
2. Invalid value error（若有）填 `"活動名額已滿或此電郵已報名。"`。
3. EventID 及 Email 放於 Form，Email 在 EventID 後。選 EventID 後輸入 Email；本課只用 example.com 示範地址。公式檢查同一活動、排除目前報名編號、忽略大小寫；不同活動可以使用同一地址。
4. 在測試中先 Sync 最新名額，再新增。AppSheet 表單驗證不能防止多人同時報名、離線報名或外部修改造成超額。

## 5. 設計 App 介面及功能

進入 **Views**（舊版 UX → Views）。若已有自動建立的主畫面或 system-generated Detail/Form，可直接調整，不必重複建立。新增 View 後設定名稱、For this data、View type 及 Position（主導覽 first/next 等；輔助畫面可選 ref）。

### 5.1 活動及報名畫面
1. Views 建「活動列表」：Events、Deck 或 Table，顯示 EventName、EventDate、Capacity、RegisteredCount、Remaining、CheckedCount。
2. Events_Detail 顯示上述欄及 Related Registrations。
3. 建「報名紀錄」：Registrations、Table，顯示 EventID、Participant、Email、CheckedIn、CheckInAt，按 RegisteredAt descending。
4. Registrations_Form Column order：EventID、Participant、Email（其餘自動或唯讀欄不放）。

### 5.2 建立一鍵報到 Action
1. 左側 **Actions**（舊版 Behavior → Actions），選新增。
2. 設 Action name「報到」、For a record of this table 選 Registrations。
3. Do this 選 **Data: set the values of some columns in this row**。
4. Set these columns 加入 CheckedIn = `TRUE`，CheckInAt = `NOW()`。
5. Only if this condition is true：

```appsheet
NOT([CheckedIn])
```

6. Position 選 Prominent 或 Primary（版本不同），選勾選圖示，視需要開啟確認提示（如有）。
7. 儲存並同步；進入未報到者 Detail 點報到，返回後應顯示已報到、時間；再次開啟不應有報到按鈕。
8. Format Rules 新增「已報到」，來源 Registrations，條件 `[CheckedIn] = TRUE`，欄位 Participant、CheckedIn，綠色勾號。
9. Action 是可操作的資料更新；本課由 App 建立者模擬報名與報到，不是分離真正報到員權限。

## 6. 實作測試

在右側預覽以新增、修改或切換畫面測試；表單 Save 後按 Sync，確認試算表同步。表內虛擬欄位僅在 App 顯示。

| 測試 | 操作 | 預期 |
|---|---|---|
| 初始 | 活動列表 | EV01 2/3、剩 1、報到 1；EV02 1/2、剩 1；EV03 0/1 |
| 重複 | EV01 填 A@example.com | 拒絕（已有 a@example.com） |
| 不同活動 | EV03 填 a@example.com | 可報名；同步後 EV03 剩 0 |
| 合法 | EV01 填 d@example.com | 成功，EV01 剩 0 |
| 超額 | EV01 再填 e@example.com | 拒絕 |
| 一鍵報到 | 對 EV01 的 d@example.com 點報到 | CheckedIn TRUE、時間產生、報到總數增 1 |
| 重複報到 | 再開同一 Detail | 報到按鈕隱藏，時間不被改寫 |

## 7. 手機預覽及分享

右側預覽切換手機尺寸。若要在手機開啟，從 AppSheet 的開啟 App／分享入口取得使用者端連結，以自己的帳號登入測試。不要傳送編輯器網址，也不要公開試算表。免費原型測試最多 10 位使用者（含建立者），正式公開部署不在本課要求內。

## 8. 進階挑戰（選做）

**挑戰 A：尚有名額的活動。** 製作專用活動畫面，只顯示剩餘名額大於 0 的活動。

**挑戰 B：未報到清單。** 製作專用報名清單，只顯示尚未報到的紀錄，執行報到後該紀錄自清單消失，但完整報名仍保留。

## 9. 常見問題

| 問題 | 排除方式 |
|---|---|
| 名額一直不變 | 確認 COUNT 比對外層 EventID、儲存並同步 |
| 重複地址仍可報名 | 檢查 Email Valid_If，EventID 先選、現有資料已同步 |
| Action 找不到 CheckedIn | 必須是實體欄、非 Key、無 App formula |
| 報到時間無法更新 | CheckInAt 為 DateTime、無 App formula、Action 有設定 |
| 報到按鈕不見 | 確認尚未報到、Action 來源 Registrations、Position 不是 Hide |

## 10. 課後思考

1. 為什麼活動表與報名表分開？
2. 為什麼比對 Email 時使用 LOWER？
3. 有何方法避免多人同時搶最後名額？本課驗證為何不足？

## 11. 參考資源與版本說明

- [AppSheet 官方說明中心](https://support.google.com/appsheet/)
- [免費使用說明](https://support.google.com/appsheet/answer/10104499)
- [原始 App 模板文章](https://cloudinsight.cc/zh/blog/appsheet-examples-templates)
- [Editable_If](https://support.google.com/appsheet/answer/10107954)
- [運算式基礎](https://support.google.com/appsheet/answer/10104642)

功能位置依編輯器版本調整。本教材已檢查資料結構、公式與預期數值，但尚未以私人帳號完整實機驗證；教師授課前應依第 6 節先試作。
