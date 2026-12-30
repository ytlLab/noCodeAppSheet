# 第 05 週｜校園意見調查 App

## 1. 學習目標

設計校園午餐意見調查，學會表單單選、多選、文字題、必填及資料驗證；用 Chart 統計滿意度分布，再用 Dashboard 結合圖表及回覆紀錄。每份回覆使用匿名代號，不蒐集姓名、身分證號或真實電子郵件。

使用私人 Google 帳號及免費原型測試；不必付費部署。所有紀錄皆使用虛構資料，不收集真實學生個資。

## 2. 建立 Google 試算表

1. 開啟 [Google 試算表](https://sheets.google.com)，建立空白試算表，命名為 `W05_校園意見調查`。
2. 將第一個工作表重新命名為 `Responses`。各資料表如下；若有多個工作表，按底部「＋」新增並重新命名。
3. 各區塊分別複製到對應工作表的 A1（定位字元分隔）。若集中在一欄，使用「資料 → 將文字分隔成欄」，選定位字元。
4. 確認第一列是欄名，不合併儲存格，不刪除唯一編號。

### Responses

```tsv
ResponseID	RespondentCode	Topic	Rating	Favorites	Comment	SubmittedAt
R001	S01	午餐	5	口味 , 份量	示範：很滿意	2026-12-01 12:00:00
R002	S02	午餐	4	價格	示範：希望增加選擇	2026-12-01 12:05:00
R003	S03	午餐	3	口味	示範：普通	2026-12-01 12:10:00
R004	S04	午餐	5	口味 , 衛生	示範：喜歡	2026-12-01 12:15:00
R005	S05	午餐	2	份量	示範：可改善	2026-12-01 12:20:00
```

SubmittedAt 欄確認日期時間格式。所有資料使用代號；本 App 並非對全校公開問卷。

## 3. 建立 AppSheet App

1. 開啟 [AppSheet](https://www.appsheet.com/)，使用相同帳號登入。
2. My Apps → Create → App → Start with existing data（從自己的資料開始）；App 名稱設定為 `W05_校園意見調查`。
3. 選 Google Sheets，選取剛才的試算表，進入編輯器。
4. 在 **Data** 確認下列資料表：`Responses`。若未自動加入，使用 Add new table（＋），選原試算表及缺少的工作表。
5. 先儲存（Save）。在欄位設定確認下節的 Key 與 Type，再設關聯及公式。
6. Responses 設為 Adds-only（僅新增），避免一般測試者改寫舊回覆。這不構成真正匿名或權限管理。

## 4. 設定欄位型態與運算式

在 **Data → 資料表 → 欄位**（舊版 Data → Columns）逐欄設定。中文名稱填 Display name（需要運算式時加雙引號），英文欄名保留。若要新增 Virtual Column，使用資料表內「＋／Add virtual column」，不要新增到試算表。輸入公式時按試驗／檢查（若有），再連續按 Done、Save。

| 欄位 | Type | 中文名稱 | 設定 |
|---|---|---|---|
| ResponseID | Text | 回覆編號 | Key、隱藏 |
| RespondentCode | Text | 匿名代號 | Label、必填 |
| Topic | Enum (Text) | 調查主題 | 午餐、社團、課程；必填 |
| Rating | Enum (Number) | 滿意度 | 1、2、3、4、5；必填 |
| Favorites | EnumList (Text) | 重視項目 | 口味、份量、價格、衛生、選擇多樣；可複選 |
| Comment | LongText | 其他意見 | 選填 |
| SubmittedAt | DateTime | 填答時間 | 自動產生、不可編輯 |

### 4.1 設定表單欄位
1. ResponseID 設 Initial value `UNIQUEID()`、Key，關閉 Show?、Editable?；RespondentCode 設 Label、Required?。
2. Topic 設 Enum、Base type Text，Values 輸入午餐、社團、課程；Initial value `"午餐"`。關閉 Allow other values。
3. Rating 設 Enum、Base type Number；Values 輸入 1 至 5，Input mode 選 Buttons（如有）。關閉 Allow other values、開啟 Required?。1 表示很不滿意，5 表示很滿意。不設定預設值，以免誤填。
4. Favorites 設 EnumList、Base type Text；填上表五個 Values，關閉 Allow other values；選合適的多選輸入模式（若有）。在試算表以逗號分隔既有多選值；開啟原 R001，驗證「口味」與「份量」是兩個選項，而不是合成文字。
5. SubmittedAt 的 Initial value：

```appsheet
NOW()
```

關閉 Editable?、Reset on edit?；不使用 App formula，避免後續更新時間被重算。Comment 選填。

## 5. 設計 App 介面及功能

進入 **Views**（舊版 UX → Views）。若已有自動建立的主畫面或 system-generated Detail/Form，可直接調整，不必重複建立。新增 View 後設定名稱、For this data、View type 及 Position（主導覽 first/next 等；輔助畫面可選 ref）。

### 5.1 問卷入口
1. Views → New view，名稱「填寫問卷」，For this data Responses，View type Form，Position 主導覽。
2. Column order 選 RespondentCode、Topic、Rating、Favorites、Comment（不需顯示 ID 及時間）。
3. 在右側預覽切換「填寫問卷」，測試單選與複選；按 Save 後需同步。

### 5.2 回覆紀錄與調查圖表
1. 建立「回覆紀錄」View：Responses、Table，顯示 RespondentCode、Topic、Rating、Favorites、SubmittedAt；Sort by SubmittedAt descending。
2. 建立「滿意度分布」View：Responses、Chart，Chart type Histogram，Chart columns 選 Rating，Group aggregate 選 COUNT（或預設計數）。此處每個分數的高度代表回覆筆數，不是分數總和。
3. 兩個 View 可設 Position ref 作為儀表板子畫面；若欲讓學生獨立切換，也可放主導覽。

### 5.3 組成儀表板
1. Views → New View，名稱「調查分析」，View type Dashboard，Position 主導覽。
2. View entries（或 Views 清單）依序加入「滿意度分布」與「回覆紀錄」，大小選 Medium/Large（如有）。
3. Interactive mode 先關閉，確保圖表為全部資料的統計；手機可開啟 Use tabs in mobile view（若提供）。
4. Save；切換儀表板，點選回覆並驗證表格。此版為所有主題的總體統計。

## 6. 實作測試

在右側預覽以新增、修改或切換畫面測試；表單 Save 後按 Sync，確認試算表同步。表內虛擬欄位僅在 App 顯示。

| 測試 | 操作 | 預期結果 |
|---|---|---|
| 初始 | 滿意度分布 | 2 分 1 筆、3 分 1 筆、4 分 1 筆、5 分 2 筆；1 分可能無柱 |
| 必填 | 不選 Rating | 無法正常儲存 |
| 複選 | 選口味與衛生、填代號 S06、給 4 分 | 能同時保存兩個選項 |
| 更新 | 儲存同步後查看圖表 | 4 分增為 2 筆，共 6 筆 |
| 時間 | 檢查新列 SubmittedAt | 自動填入填答時間 |
| 儀表板 | 切換到調查分析 | 同畫面有圖表與回覆紀錄（手機可能分頁） |

## 7. 手機預覽及分享

右側預覽切換手機尺寸。若要在手機開啟，從 AppSheet 的開啟 App／分享入口取得使用者端連結，以自己的帳號登入測試。不要傳送編輯器網址，也不要公開試算表。免費原型測試最多 10 位使用者（含建立者），正式公開部署不在本課要求內。

## 8. 進階挑戰（選做）

**挑戰 A：午餐專用分析。** 另外製作圖表，只統計午餐主題，其他主題不得混入。

**挑戰 B：待改善回覆。** 建立清單，只顯示滿意度 1 或 2 分的回覆，讓教師方便檢視改善意見。

## 9. 常見問題

| 問題 | 排除方式 |
|---|---|
| 多選只能選 1 個 | Type 為 EnumList，不是 Enum |
| Rating 圖表沒有筆數分布 | 選 Histogram、Rating，確認是 COUNT |
| Dashboard 沒有圖表 | 先建立 Chart View，再加入 View entries |
| 時間未產生 | 檢查 NOW() 在 Initial value 而非 App formula |
| 試算表多選變一段文字 | 確認既有資料用逗號分隔，App 欄位 Base type Text |

## 10. 課後思考

1. Enum 與 EnumList 有什麼差異？
2. 為什麼不能預設滿意度為 5 分？
3. 調查結果是否能只靠五筆虛構回覆推論全校？為什麼？

## 11. 參考資源與版本說明

- [AppSheet 官方說明中心](https://support.google.com/appsheet/)
- [免費使用說明](https://support.google.com/appsheet/answer/10104499)
- [原始 App 模板文章](https://cloudinsight.cc/zh/blog/appsheet-examples-templates)
- [Chart View](https://support.google.com/appsheet/answer/10107847)
- [Dashboard View](https://support.google.com/appsheet/answer/10106384)

功能位置依編輯器版本調整。本教材已檢查資料結構、公式與預期數值，但尚未以私人帳號完整實機驗證；教師授課前應依第 6 節先試作。
