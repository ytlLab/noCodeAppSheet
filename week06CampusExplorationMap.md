# 第 06 週｜校園探索與打卡地圖

## 1. 學習目標

學會 LatLong、Address、Map、Ref，建立景點資料與打卡紀錄的關聯，並認識 HERE() 取得裝置位置。使用虛構景點名稱及公開區域的示範座標，不代表實際校園，也不要求學生回傳位置。

使用私人 Google 帳號及免費原型測試；不必付費部署。所有紀錄皆使用虛構資料，不收集真實學生個資。

## 2. 建立 Google 試算表

1. 開啟 [Google 試算表](https://sheets.google.com)，建立空白試算表，命名為 `W06_校園探索與打卡地圖`。
2. 將第一個工作表重新命名為 `Places`。各資料表如下；若有多個工作表，按底部「＋」新增並重新命名。
3. 各區塊分別複製到對應工作表的 A1（定位字元分隔）。若集中在一欄，使用「資料 → 將文字分隔成欄」，選定位字元。
4. 確認第一列是欄名，不合併儲存格，不刪除唯一編號。

### Places

```tsv
PlaceID	PlaceName	Location	Address	Photo	Description
P001	示範圖書角	25.0330, 121.5654			閱讀區
P002	示範探索廣場	25.0340, 121.5650			活動集合區
P003	示範藝術角	25.0335, 121.5663			作品展示區
```

### CheckIns

```tsv
CheckInID	PlaceID	VisitTime	VisitLocation	Note
V001	P001	2026-12-01 10:00:00	25.0330, 121.5654	模擬打卡
V002	P002	2026-12-01 10:15:00	25.0340, 121.5650	模擬打卡
```

Location 與 VisitLocation 貼入後確認各自只有一格，逗號是緯經度分隔符，不是表格分隔符。地圖需網路；可選擇不開啟定位。

## 3. 建立 AppSheet App

1. 開啟 [AppSheet](https://www.appsheet.com/)，使用相同帳號登入。
2. My Apps → Create → App → Start with existing data（從自己的資料開始）；App 名稱設定為 `W06_校園探索與打卡地圖`。
3. 選 Google Sheets，選取剛才的試算表，進入編輯器。
4. 在 **Data** 確認下列資料表：`Places`、`CheckIns`。若未自動加入，使用 Add new table（＋），選原試算表及缺少的工作表。
5. 先儲存（Save）。在欄位設定確認下節的 Key 與 Type，再設關聯及公式。
6. Places 設 Read-only；CheckIns 設 Adds-only。

## 4. 設定欄位型態與運算式

在 **Data → 資料表 → 欄位**（舊版 Data → Columns）逐欄設定。中文名稱填 Display name（需要運算式時加雙引號），英文欄名保留。若要新增 Virtual Column，使用資料表內「＋／Add virtual column」，不要新增到試算表。輸入公式時按試驗／檢查（若有），再連續按 Done、Save。

### 4.1 景點資料表 Places
| 欄位 | Type | 中文 | 設定 |
|---|---|---|---|
| PlaceID | Text | 景點編號 | Key |
| PlaceName | Text | 景點名稱 | Label、必填 |
| Location | LatLong | 景點座標 | 必填 |
| Address | Address | 地址 | 選填 |
| Photo | Image | 照片 | 選填 |
| Description | LongText | 景點介紹 | 選填 |

1. PlaceID 設 Key，PlaceName 設 Label。Places 為固定教學資料。
2. Location 必須為 LatLong，檢查每列包含緯度、經度（先緯度後經度）。Address 作為可選文字地址，地圖本課使用 Location，不需填真實地址。

### 4.2 打卡紀錄 CheckIns
| 欄位 | Type | 中文 | 設定 |
|---|---|---|---|
| CheckInID | Text | 打卡編號 | Key、隱藏 |
| PlaceID | Ref | 景點 | 參照 Places、必填 |
| VisitTime | DateTime | 打卡時間 | 自動填入 |
| VisitLocation | LatLong | 打卡座標 | 必填 |
| Note | LongText | 紀錄 | 選填 |

1. CheckInID 設 Key、Initial value `UNIQUEID()`、不可編輯，Show? 關閉。
2. PlaceID Type = Ref；Referenced table / Source table 選 Places，關閉 Is a part of?。在表單下拉選單應顯示 PlaceName，而試算表儲存 PlaceID。
3. VisitTime Initial value `NOW()`，不可編輯。
4. VisitLocation Initial value：

```appsheet
[PlaceID].[Location]
```

這是模擬打卡的景點座標，而非真實裝置位置。若選完景點沒有自動帶入，手動輸入其表內示範座標；可保持可編輯。若學校核准並自願測試裝置定位，可只在教室示範把 Initial value 暫改為 `HERE()`，確認瀏覽器位置權限；不保存／上傳個人裝置座標，測試完取消表單並還原上述公式。
5. Note 選填。Save；在 Places 可能出現 Related CheckIns 逆向關聯欄（由 AppSheet 自動建立），不要把它加入試算表。

## 5. 設計 App 介面及功能

進入 **Views**（舊版 UX → Views）。若已有自動建立的主畫面或 system-generated Detail/Form，可直接調整，不必重複建立。新增 View 後設定名稱、For this data、View type 及 Position（主導覽 first/next 等；輔助畫面可選 ref）。

### 5.1 校園景點清單
1. View「探索景點」：Places，Deck，主導覽，Primary header PlaceName、Main image Photo。
2. Places_Detail 顯示 PlaceName、Location、Address、Photo、Description 及自動 Related CheckIns（若已產生）。

### 5.2 景點地圖
1. Views → New view，名稱「景點地圖」，For this data Places，View type Map，Position 主導覽。
2. View options 的 Map column / Location column 選 Location；若有顯示圖釘名稱的選項，選 PlaceName。
3. Save，右側預覽應有三個圖釘。點擊一個圖釘查看景點名稱，必要時放大地圖。
4. 圖示位置是教學座標，不是學校實地位置。

### 5.3 打卡紀錄清單
1. 建立「打卡紀錄」：CheckIns、Table 或 Deck，主導覽，顯示 PlaceID、VisitTime、VisitLocation、Note；Sort by VisitTime descending。
2. CheckIns_Form 欄位順序 PlaceID、VisitTime、VisitLocation、Note。
3. 按「＋」選「示範藝術角」，確認打卡座標為該景點座標；必要時手動填入，輸入「模擬打卡」後儲存。
4. 回到探索景點詳細頁，檢查 Related CheckIns；若未出現，確認 Ref 來源／Detail column order。

## 6. 實作測試

在右側預覽以新增、修改或切換畫面測試；表單 Save 後按 Sync，確認試算表同步。表內虛擬欄位僅在 App 顯示。

| 測試 | 操作 | 預期 |
|---|---|---|
| 地圖 | 開啟景點地圖 | 3 個示範景點圖釘 |
| Ref | 開啟打卡表單選景點 | 選單顯示景點名稱 |
| 模擬打卡 | 選 P003 景點、填入其示範座標 | 新增紀錄，VisitTime 自動產生 |
| 試算表 | 查看 CheckIns 新列 | PlaceID 為 P003，非名稱 |
| 逆向關聯 | 開啟示範藝術角詳情 | 相關打卡新增一筆 |
| 定位 | 未允許 GPS | 仍可完成所有必做任務 |

## 7. 手機預覽及分享

右側預覽切換手機尺寸。若要在手機開啟，從 AppSheet 的開啟 App／分享入口取得使用者端連結，以自己的帳號登入測試。不要傳送編輯器網址，也不要公開試算表。免費原型測試最多 10 位使用者（含建立者），正式公開部署不在本課要求內。

## 8. 進階挑戰（選做）

**挑戰 A：打卡位置地圖。** 新增一個地圖畫面，使用打卡紀錄的座標顯示所有模擬打卡點。

**挑戰 B：景點打卡次數。** 每個景點的詳細畫面新增「打卡次數」，即使沒有打卡也應顯示 0。

## 9. 常見問題

| 問題 | 排除方式 |
|---|---|
| 地圖沒有圖釘 | 檢查 Location Type、緯經度順序及網路 |
| 景點下拉顯示 P001 | Places 的 PlaceName 應設 Label |
| Ref 不能選景點 | 先確認 Places 的 Key 及資料表是否加入 |
| 初始值沒有隨景點更新 | 手動用景點座標完成模擬；不要改成真實座標 |
| 手機定位不允許 | 不須開啟；依本課模擬座標測試 |

## 10. 課後思考

1. Ref 為何保存編號而非景點名稱？
2. LatLong 與 Address 有何不同？
3. 為何打卡工具不應預設蒐集學生的真實所在地？

## 11. 參考資源與版本說明

- [AppSheet 官方說明中心](https://support.google.com/appsheet/)
- [免費使用說明](https://support.google.com/appsheet/answer/10104499)
- [原始 App 模板文章](https://cloudinsight.cc/zh/blog/appsheet-examples-templates)
- [HERE()](https://support.google.com/appsheet/answer/10107405)
- [LATLONG()](https://support.google.com/appsheet/answer/10107965)

功能位置依編輯器版本調整。本教材已檢查資料結構、公式與預期數值，但尚未以私人帳號完整實機驗證；教師授課前應依第 6 節先試作。
