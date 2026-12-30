# 第 03 週｜我的任務管理 App

## 1. 學習目標

將作業、考試、生活待辦集中管理，學會 Date、Time、Enum、Slice、Format Rules、Calendar，能依任務狀態分類並以顏色辨識逾期任務。完成後有完整清單、未完成清單及行事曆。

使用私人 Google 帳號及免費原型測試；不必付費部署。所有紀錄皆使用虛構資料，不收集真實學生個資。

## 2. 建立 Google 試算表

1. 開啟 [Google 試算表](https://sheets.google.com)，建立空白試算表，命名為 `W03_我的任務管理`。
2. 將第一個工作表重新命名為 `Tasks`。各資料表如下；若有多個工作表，按底部「＋」新增並重新命名。
3. 各區塊分別複製到對應工作表的 A1（定位字元分隔）。若集中在一欄，使用「資料 → 將文字分隔成欄」，選定位字元。
4. 確認第一列是欄名，不合併儲存格，不刪除唯一編號。

### Tasks

```tsv
TaskID	Title	Category	DueDate	DueTime	Priority	Status	Notes
T001	數學習題	作業	2026-12-01	17:00:00	高	未完成	第 3 章
T002	英語單字	作業	2026-12-31	18:00:00	中	進行中	複習
T003	社團海報	社團	2026-12-31	12:00:00	低	已完成	已繳交
T004	整理書桌	生活	2026-12-31	19:00:00	低	未完成	整理文具
T005	歷史複習	考試	2026-12-01	20:00:00	高	已完成	第 2 單元
```

示範日期是固定的。若不在 2026 年 12 月授課，可將兩個過去日期改為昨天、其餘改為明天；測試時以 App 當天的 TODAY() 為準。

## 3. 建立 AppSheet App

1. 開啟 [AppSheet](https://www.appsheet.com/)，使用相同帳號登入。
2. My Apps → Create → App → Start with existing data（從自己的資料開始）；App 名稱設定為 `W03_我的任務管理`。
3. 選 Google Sheets，選取剛才的試算表，進入編輯器。
4. 在 **Data** 確認下列資料表：`Tasks`。若未自動加入，使用 Add new table（＋），選原試算表及缺少的工作表。
5. 先儲存（Save）。在欄位設定確認下節的 Key 與 Type，再設關聯及公式。
6. Tasks 設為 Adds、Updates。

## 4. 設定欄位型態與運算式

在 **Data → 資料表 → 欄位**（舊版 Data → Columns）逐欄設定。中文名稱填 Display name（需要運算式時加雙引號），英文欄名保留。若要新增 Virtual Column，使用資料表內「＋／Add virtual column」，不要新增到試算表。輸入公式時按試驗／檢查（若有），再連續按 Done、Save。

| 欄位 | Type | 中文名稱 | 設定 |
|---|---|---|---|
| TaskID | Text | 編號 | Key、隱藏、不可編輯 |
| Title | Text | 任務 | Label、必填 |
| Category | Enum (Text) | 類別 | 作業、考試、社團、生活；必填 |
| DueDate | Date | 截止日期 | 必填 |
| DueTime | Time | 截止時間 | 必填 |
| Priority | Enum (Text) | 優先 | 高、中、低；必填 |
| Status | Enum (Text) | 狀態 | 未完成、進行中、已完成；必填 |
| Notes | LongText | 備註 | 選填 |

### 4.1 設定基本欄位
1. TaskID 的 Initial value 設 `UNIQUEID()`，Key 開啟。Title 設 Label。
2. Category、Priority、Status 各設定 Type = Enum、Base type Text，Values 逐一輸入表中選項，關閉 Allow other values；Required? 開啟。
3. DueDate 的 Initial value 輸入 `TODAY()`，DueTime 的 Initial value 輸入 `TIME("17:00:00")`。
4. Status 的 Initial value 為 `"未完成"`，Priority 為 `"中"`。
5. Save；確認日期與時間欄位不是 Text。

### 4.2 建立未完成 Slice
1. Data → Tasks 旁的 Add slice（舊版 Data → Slices → New Slice）。
2. Slice name `OpenTasks`，Source table Tasks，Row filter condition：
```appsheet
[Status] <> "已完成"
```
3. Slice columns 保留全部欄位；Update mode 沿用來源表，允許新增與更新。Save。
4. Slice 不改寫原始資料，只選出符合條件的列，不是安全權限控管。

## 5. 設計 App 介面及功能

進入 **Views**（舊版 UX → Views）。若已有自動建立的主畫面或 system-generated Detail/Form，可直接調整，不必重複建立。新增 View 後設定名稱、For this data、View type 及 Position（主導覽 first/next 等；輔助畫面可選 ref）。

### 5.1 清單與表單
1. 完整任務 View：Tasks、Deck、主導覽；Primary header Title、Secondary header Status、Sort by DueDate ascending，Group by Status。
2. 建立「未完成任務」：OpenTasks、Deck、主導覽；Sort by DueDate、DueTime ascending。
3. Tasks_Form 的 Column order 放 Title、Category、DueDate、DueTime、Priority、Status、Notes。Detail 保留相同資訊。

### 5.2 設定逾期醒目格式
1. 找到 **Format Rules**（舊版 UX → Format Rules），點新增。
2. Rule name「逾期提醒」，For this data 選 Tasks，If this condition is true：
```appsheet
AND([Status] <> "已完成", [DueDate] < TODAY())
```
3. Format these columns/actions 選 Title、DueDate、Status；設定紅色及警告圖示。Save。
4. 本課以日期為逾期基準，今天到期不列為逾期，時間僅供行事曆使用。

### 5.3 建立行事曆
1. Views → New View：名稱「任務行事曆」，Data Tasks，View type Calendar，Position 主導覽。
2. Start date 與 End date 均選 DueDate；Start time 與 End time 均選 DueTime；Description 選 Title；Category 可選 Category（若提供）。
3. 儲存，在月視圖選擇有任務日期，點擊任務查看詳情。若當前月份沒有資料，切換到示範日期所在月份。

## 6. 實作測試

在右側預覽以新增、修改或切換畫面測試；表單 Save 後按 Sync，確認試算表同步。表內虛擬欄位僅在 App 顯示。

| 測試 | 操作 | 預期 |
|---|---|---|
| Slice | 進入未完成任務 | 原始 5 筆中 T001、T002、T004 共 3 筆 |
| 新增 | 新增任務「英文報告」，截止為昨天、狀態未完成 | 清單出現且紅色標示 |
| 完成 | 將該任務改已完成 | 從未完成清單消失，完整清單仍有 |
| 行事曆 | 新增今天 17:00 的任務並切換月／日檢視 | 可在今日查看 |
| 防呆 | 不填任務名稱 | 不得正常儲存 |
| 同步 | 回試算表查看狀態 | 已修改資料更新 |

## 7. 手機預覽及分享

右側預覽切換手機尺寸。若要在手機開啟，從 AppSheet 的開啟 App／分享入口取得使用者端連結，以自己的帳號登入測試。不要傳送編輯器網址，也不要公開試算表。免費原型測試最多 10 位使用者（含建立者），正式公開部署不在本課要求內。

## 8. 進階挑戰（選做）

**挑戰 A：今天到期。** 建立一個專用清單，只顯示今天到期且尚未完成的任務。

**挑戰 B：高優先提醒。** 尚未完成的高優先任務，以橙色或不同圖示提醒；已完成任務不能標示。與逾期規則同時符合時，仍應能辨識逾期狀態。

## 9. 常見問題

| 問題 | 排除方式 |
|---|---|
| Slice 仍有已完成任務 | View 的資料來源須為 OpenTasks、狀態拼字一致 |
| 認不出日期／時間 | Sheets 設正確日期與時間格式、App 欄位 Type 正確 |
| 行事曆沒有事件 | 四項日期／時間設定完整，切到有資料的月份 |
| 紅色不顯示 | 確認 Format rule 來源 Tasks、選了可見欄位，測試日期為昨天 |
| 預設值修改既有紀錄 | Initial value 不放 App formula，Reset on edit? 關閉 |

## 10. 課後思考

1. Slice 與原始資料表有何不同？
2. 為什麼規則要同時檢查日期與任務狀態？
3. 如何改成連今天的截止時間也納入提醒？

## 11. 參考資源與版本說明

- [AppSheet 官方說明中心](https://support.google.com/appsheet/)
- [免費使用說明](https://support.google.com/appsheet/answer/10104499)
- [原始 App 模板文章](https://cloudinsight.cc/zh/blog/appsheet-examples-templates)
- [行事曆 View](https://support.google.com/appsheet/answer/10106383)

功能位置依編輯器版本調整。本教材已檢查資料結構、公式與預期數值，但尚未以私人帳號完整實機驗證；教師授課前應依第 6 節先試作。
