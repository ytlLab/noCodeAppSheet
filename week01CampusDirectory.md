# 第 01 週｜校園通訊錄 App

## 1. 學習目標

完成本週後，你能使用 Google 試算表建立資料來源、設定 AppSheet 欄位型態、理解 Key 與 Label、建立清單及詳細資料畫面，並新增、修改、搜尋聯絡人。

本課使用私人 Google 帳號及免費原型測試功能，不需要寫傳統程式，也不需要正式部署。所有姓名、電話及電子郵件均為虛構示範資料，請勿輸入真實同學個資或撥打示範電話。

## 2. 建立 Google 試算表

1. 使用私人 Google 帳號登入 [Google 試算表](https://sheets.google.com)。
2. 建立空白試算表，檔名改為「W01_校園通訊錄」。
3. 將底部工作表重新命名為 `Contacts`。
4. 複製以下整段定位字元分隔資料，貼到 A1。若全部集中在一欄，選取該欄，使用「資料 → 將文字分隔成欄」，分隔符號選定位字元。

```tsv
ContactID	Name	Category	Role	Phone	Email	Photo	Notes
C001	林小星	社團	攝影社社員		star@example.com		喜歡攝影
C002	陳小海	班級	班長		sea@example.com		負責班級事務
C003	王小樹	行政	圖書館志工		tree@example.com		協助圖書整理
C004	李小雲	社團	桌遊社社員		cloud@example.com		喜歡桌遊
C005	張小光	班級	學藝股長		light@example.com		協助課堂活動
```
5. 選取 E 欄，設定「格式 → 數字 → 純文字」，避免電話前導零消失。電話及圖片先留空。
6. 確認第一列為欄名、每列為一位聯絡人、沒有合併儲存格，ContactID 不重複。

<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/6478392f-f1fa-4efd-ab38-1f7ff2cee884" />

**觀念：** 資料表像一份名冊；欄是資料屬性，列是一筆紀錄。ContactID 是每筆紀錄的唯一識別碼，不應使用可能重複的姓名當識別碼。

## 3. 建立 AppSheet App

1. 開啟 [AppSheet](https://www.appsheet.com/)，以同一個 Google 帳號登入。
2. 如出現 Google Drive 授權提示，確認為官方服務後依畫面授權。
3. 在 My Apps 頁面選擇 **Create → App → Start with existing data**（依介面版本可能顯示為從自己的資料開始）。
4. App 名稱輸入 `W01_校園通訊錄`，分類可選 Other 或 Education（若有提供）。
5. 選擇 Google Sheets 資料來源，找到剛建立的 `W01_校園通訊錄`。
6. 等待 AppSheet 建立 App，進入編輯器。
7. 左側選擇 **Data**，確認存在 `Contacts` 資料表。若沒有，使用新增資料表按鈕，選取同一份試算表及 Contacts 工作表。
8. 確認資料表允許 Adds、Updates；本節課不要求 Deletes，可關閉刪除權限。儲存設定。
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/e50cc04a-bbd7-412b-9495-fdd8aa983c03" />
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/a961af5c-e0b3-4f43-a32b-c761dae85979" />

**檢查點：** 右側預覽應能看到五筆資料。若沒有，確認資料來源、工作表名稱及同步狀態。
<img width="400" height="600" alt="image" src="https://github.com/user-attachments/assets/2a23eab2-ffd6-4f1c-b397-5d06fcf645fa" />

## 4. 設定欄位型態

在左側 Data 選取 Contacts，進入欄位設定（舊版介面為 Data → Columns）。逐欄修改如下：

| 欄位 | Type | 顯示名稱 | 設定 |
|---|---|---|---|
| ContactID | Text | 聯絡人編號 | Key 開啟、Show 關閉、Editable 關閉 |
| Name | Name（或 Text） | 姓名 | Label 開啟、Required 開啟 |
| Category | Enum | 分類 | Required 開啟 |
| Role | Text | 身分／職務 | 選填 |
| Phone | Phone | 電話 | 選填 |
| Email | Email | 電子郵件 | 選填 |
| Photo | Image | 照片 | 選填 |
| Notes | LongText | 備註 | 選填 |
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/c34cf87c-15b1-426b-a408-eae8447bad44" />

### 5.1 設定唯一識別碼 Key

1. 點選 ContactID 的欄位編輯圖示。
2. Type 設為 Text，勾選 Key。
3. 在 Auto Compute 區域的 **Initial value** 輸入：

```appsheet
UNIQUEID()
```

4. 關閉 Editable? 與 Show?，不要將公式填入 App formula。
5. 確認其他欄位沒有被指定為 Key（若原本使用 `_RowNumber`，確認已改用 ContactID）。
6. 儲存。

Initial value 只在新增紀錄時提供初始值，既有 C001 等編號不需更改。Key 不應在修改紀錄時重新產生。

### 5.2 設定 Label

選取 Name 欄位，勾選 Label。若其他文字欄位已被設為 Label，可取消，讓姓名成為主要顯示名稱。Label 是供人辨識的名稱，Key 是供系統辨識的唯一編號。

### 5.3 設定分類下拉選單

1. 選取 Category，Type 設為 Enum，Base type 設為 Text。
2. 在 Type details 的 Values 逐一加入 `班級`、`社團`、`行政`、`其他`。
3. 關閉 Allow other values，開啟 Required?。
4. Input mode 可選 Dropdown（若介面提供）。
5. 儲存並預覽新增表單，確認只能選擇指定分類。
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/0287f664-7a42-4283-b31f-df97b77263bb" />

### 5.4 設定中文顯示名稱

逐欄進入 Display 區域，將 Display name 設為上表中文名稱。若欄位要求運算式，可輸入帶雙引號的文字，例如 `"姓名"`。不要直接修改 Google Sheets 的英文欄名，以免造成欄位結構不同步。

<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/108bbf7b-bf74-4f25-a066-35af32abfc1c" />

## 5. 設計 App 介面

### 6.1 聯絡人清單

1. 左側選擇 **Views**（舊版為 UX → Views）。
2. 找到系統建立的 Contacts 主畫面，或使用新增 View 建立。
3. View name 設為「校園通訊錄」。
4. For this data 選 Contacts。
5. View type 選 **Deck**；若想呈現表格，也可選 Table。
6. Position 選 Primary navigation 中適合的位置（例如 first）。
7. 在 Deck 的 View options 設定 Primary header 為 Name、Secondary header 為 Role、Main image 為 Photo（若提供這些選項）。
8. Sort by 選 Name、Ascending；Group by 選 Category。
9. 儲存，確認清單依分類呈現。
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/b5391553-fff0-4c83-9601-93f37eb522e3" />

### 6.2 詳細資料畫面

1. 在 Views 找到 Contacts_Detail 等系統產生的 Detail View；若未顯示，展開系統產生的 Views。
2. 設定 Column order，依序放入 Name、Category、Role、Phone、Email、Photo、Notes。
3. 點選預覽中的一位聯絡人，確認可看到詳細資料。
<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/23bec859-7bb6-44ee-99b4-f12afc06dbb4" />

### 6.3 新增及修改表單

1. 找到 Contacts_Form 等系統產生的 Form View。
2. 設定 Column order 為 Name、Category、Role、Phone、Email、Photo、Notes。
3. 在預覽按 `+`，確認姓名及分類為必填，ContactID 不顯示。
4. 開啟既有聯絡人，確認有編輯圖示。

若找不到系統畫面，可先直接測試清單的新增及詳細資料功能；AppSheet 通常會自動產生對應畫面，不必重複建立。

### 6.4 搜尋與外觀

在 Data 的欄位設定中，確認 Name、Role、Category 的 Searchable? 已開啟（若有此選項）。回到清單預覽，使用放大鏡搜尋「攝影」。可在 Settings 的 Theme & Brand 或介面對應的品牌設定調整主色及 App 圖示；外觀不影響資料功能。

## 6. 實作測試

| 測試 | 操作 | 預期結果 |
|---|---|---|
| 新增 | 姓名輸入黃小月，分類選社團，職務輸入美術社社員 | 清單新增一筆 |
| 唯一編號 | 儲存並同步後開啟試算表 | 新列 ContactID 自動產生且不重複 |
| 必填 | 新增時留空姓名，嘗試儲存 | 無法正常儲存，提示必填 |
| 分類 | 開啟分類選單 | 只提供指定四種分類 |
| 修改 | 將黃小月職務改為美術社幹部 | 同一筆資料更新，ID 不變 |
| 搜尋 | 搜尋美術 | 顯示符合的聯絡人 |
| 圖片 | 選擇一張非個資的示範圖片 | 儲存同步後詳細畫面顯示圖片 |

每次操作後如有待同步圖示，按 Sync，確認試算表也已更新。不要直接在試算表新增沒有 Key 的資料列。

## 7. 手機預覽及分享

使用編輯器右側手機預覽切換裝置尺寸。若要在手機瀏覽器開啟，可從 AppSheet 的分享或開啟 App 選項取得 App 連結，使用建立者自己的 Google 帳號登入測試。不要把編輯器網址當成 App 使用網址。

免費方案以原型測試為主，通常最多 10 位測試者（含建立者），不是不限人數公開發布。分享給同學並非本週必要任務；若要分享，先確認帳號授權及測試者限制，不要公開含個資的試算表。

## 8. 進階挑戰（選做）

**挑戰 A：預設分類。** 讓新增聯絡人時自動預選「班級」，但仍可改選其他分類。確認既有資料不受影響。

**挑戰 B：社團專用清單。** 新增「社團聯絡人」畫面，只顯示分類為「社團」的聯絡人，原本的完整通訊錄仍須保留。

## 9. 常見問題

| 問題 | 排除方式 |
|---|---|
| 找不到試算表 | 確認 Google 帳號相同及 Drive 授權 |
| 新增按鈕不見 | 檢查資料表是否允許 Adds、目前是否為可新增的 View |
| Key 重複警告 | 檢查 ContactID 是否空白或重複，以及 Initial value 是否正確 |
| 新增表單沒有分類選單 | 確認 Enum、Values 及欄位顯示設定 |
| 試算表未更新 | 先儲存表單，再同步並檢查錯誤訊息 |
| 新增試算表欄位後 App 看不到 | 在 Data 對該表執行 Regenerate schema，再檢查欄位設定 |
| 手機無法上傳圖片 | 檢查瀏覽器權限、網路及檔案存取權限 |

## 10. 課後思考

1. 為什麼不能直接用姓名作為 Key？
2. Initial value 與 App formula 有什麼不同？
3. 若要加入生日欄位，應使用哪種 Type？

## 11. 參考資源與版本說明

- [AppSheet 官方說明中心](https://support.google.com/appsheet/)
- [免費使用說明](https://support.google.com/appsheet/answer/10104499)
- [原始 App 模板文章](https://cloudinsight.cc/zh/blog/appsheet-examples-templates)

本講義採用新版編輯器的常見英文功能名稱，並附部分舊版路徑。實際按鈕位置可能隨版本調整。本教材尚未在私人帳號逐步實機驗證；正式授課前請教師依第 6 節完成測試，並確認當時免費方案限制。
