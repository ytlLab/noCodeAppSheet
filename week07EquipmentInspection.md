# 第 07 週｜校園設備巡檢系統

## 1. 學習目標

建立設備清單及巡檢紀錄，使用 Ref 對應設備、Image 回報照片、Show_If 依結果控制欄位、Required_If 讓異常時必須說明；製作異常清單，讓紀錄清楚可追蹤。照片使用非個資的自製圖或教學圖片。

使用私人 Google 帳號及免費原型測試；不必付費部署。所有紀錄皆使用虛構資料，不收集真實學生個資。

## 2. 建立 Google 試算表

1. 開啟 [Google 試算表](https://sheets.google.com)，建立空白試算表，命名為 `W07_校園設備巡檢系統`。
2. 將第一個工作表重新命名為 `Equipment`。各資料表如下；若有多個工作表，按底部「＋」新增並重新命名。
3. 各區塊分別複製到對應工作表的 A1（定位字元分隔）。若集中在一欄，使用「資料 → 將文字分隔成欄」，選定位字元。
4. 確認第一列是欄名，不合併儲存格，不刪除唯一編號。

### Equipment

```tsv
EquipmentID	EquipmentName	Room
E001	示範投影機	教室 A
E002	示範電風扇	教室 B
E003	示範電腦	教室 C
```

### Inspections

```tsv
InspectionID	EquipmentID	InspectAt	Result	Issue	Photo
I001	E001	2026-12-01 09:00:00	正常		
I002	E002	2026-12-01 09:10:00	異常	無法啟動	
I003	E003	2026-12-01 09:20:00	正常		
```

Photo 先留空，試算表新增列時 AppSheet 會儲存圖片路徑（圖片檔案另存於資料來源相關資料夾）；不要複製真實人像或校內敏感資訊。

## 3. 建立 AppSheet App

1. 開啟 [AppSheet](https://www.appsheet.com/)，使用相同帳號登入。
2. My Apps → Create → App → Start with existing data（從自己的資料開始）；App 名稱設定為 `W07_校園設備巡檢系統`。
3. 選 Google Sheets，選取剛才的試算表，進入編輯器。
4. 在 **Data** 確認下列資料表：`Equipment`、`Inspections`。若未自動加入，使用 Add new table（＋），選原試算表及缺少的工作表。
5. 先儲存（Save）。在欄位設定確認下節的 Key 與 Type，再設關聯及公式。
6. Equipment 設 Read-only；Inspections 設 Adds-only。

## 4. 設定欄位型態與運算式

在 **Data → 資料表 → 欄位**（舊版 Data → Columns）逐欄設定。中文名稱填 Display name（需要運算式時加雙引號），英文欄名保留。若要新增 Virtual Column，使用資料表內「＋／Add virtual column」，不要新增到試算表。輸入公式時按試驗／檢查（若有），再連續按 Done、Save。

### 4.1 設備資料表 Equipment
| 欄位 | Type | 中文 | 設定 |
|---|---|---|---|
| EquipmentID | Text | 設備編號 | Key |
| EquipmentName | Text | 設備名稱 | Label |
| Room | Text | 位置 | 選填 |

設定設備編號為 Key、設備名稱為 Label。此表固定。

### 4.2 巡檢資料表 Inspections
| 欄位 | Type | 中文 | 設定 |
|---|---|---|---|
| InspectionID | Text | 巡檢編號 | Key、隱藏 |
| EquipmentID | Ref | 設備 | 參照 Equipment、必填 |
| InspectAt | DateTime | 巡檢時間 | 自動填入 |
| Result | Enum (Text) | 結果 | 正常、異常；必填 |
| Issue | LongText | 異常說明 | 異常時必填 |
| Photo | Image | 佐證照片 | 異常時可上傳 |

1. InspectionID 的 Initial value `UNIQUEID()`、Key 開啟、Show?、Editable? 關閉。
2. EquipmentID Type Ref，Reference table Equipment、Required? 開啟。
3. InspectAt Initial value `NOW()`、Editable? 關閉。
4. Result Enum、Base type Text、Values 正常、異常；關閉 Allow other values、開啟 Required?，不預設結果。
5. Issue 的 Display → Show_If 輸入：

```appsheet
[Result] = "異常"
```

在 Data validity → Required_If（Required? 的運算式入口）輸入同一個條件；不是無條件勾選必填。
6. Photo Type Image，Show_If 同樣填 `[Result] = "異常"`；Required? 關閉，避免瀏覽器或設備無法拍照時不能完成課程。
7. Save。Show_If 只影響呈現；切換正常不會保證舊欄值被刪除。若學生在新表單填了異常說明後改選正常，請先清空說明再切換。此課資料表只新增，保存後不要求修改。

## 5. 設計 App 介面及功能

進入 **Views**（舊版 UX → Views）。若已有自動建立的主畫面或 system-generated Detail/Form，可直接調整，不必重複建立。新增 View 後設定名稱、For this data、View type 及 Position（主導覽 first/next 等；輔助畫面可選 ref）。

### 5.1 設備及巡檢清單
1. 建「設備清單」：Equipment、Deck，Primary header EquipmentName、Secondary Room。Detail 顯示 Room 及 Related Inspections（若有）。
2. 建「巡檢紀錄」：Inspections、Table/Deck，主導覽，Sort by InspectAt descending，顯示 EquipmentID、InspectAt、Result、Issue。
3. Inspections_Form Column order 為 EquipmentID、InspectAt、Result、Issue、Photo。

### 5.2 異常清單
1. Data → Inspections → Add slice，Name AbnormalInspections，Source Inspections。
2. Row filter condition：

```appsheet
[Result] = "異常"
```

3. 保留全部欄位。Views 新增「異常設備回報」：AbnormalInspections、Deck，主導覽、按 InspectAt 由新到舊。
4. Format Rules → New rule，來源 Inspections，條件 `[Result] = "異常"`，欄位 Result、EquipmentID，設紅色警告圖示。
5. 這個清單顯示所有異常**歷史紀錄**，並非設備當前狀態。不要把曾異常就一定仍異常當成結論。

## 6. 實作測試

在右側預覽以新增、修改或切換畫面測試；表單 Save 後按 Sync，確認試算表同步。表內虛擬欄位僅在 App 顯示。

| 測試 | 操作 | 預期 |
|---|---|---|
| 正常 | 新增 E001，選正常 | Issue、Photo 隱藏，能儲存 |
| 異常 | 新增 E003，選異常，不填 Issue | Issue/Photo 顯示，不允許正常儲存 |
| 修正 | 填寫「螢幕無畫面」 | 可儲存，時間與 ID 自動產生 |
| 照片 | 選非個資圖片（選做） | 詳細資料可顯示圖片 |
| Slice | 切換異常設備回報 | 初始 I002 以及新增異常出現 |
| 關聯 | 查看 E003 Detail | 新增紀錄出現在相關巡檢 |
| 同步 | Google Sheets | EquipmentID 為 E003，Result 為異常 |

## 7. 手機預覽及分享

右側預覽切換手機尺寸。若要在手機開啟，從 AppSheet 的開啟 App／分享入口取得使用者端連結，以自己的帳號登入測試。不要傳送編輯器網址，也不要公開試算表。免費原型測試最多 10 位使用者（含建立者），正式公開部署不在本課要求內。

## 8. 進階挑戰（選做）

**挑戰 A：設備所在位置。** 巡檢詳細畫面自動顯示設備所在教室，不讓學生重複輸入。

**挑戰 B：異常次數。** 在每個設備的詳細資料中顯示累計異常回報次數，正常巡檢不納入。

## 9. 常見問題

| 問題 | 排除方式 |
|---|---|
| 正常也顯示 Issue | 確認 Show_If 放 Issue 欄且條件正確 |
| 異常可不填說明 | 檢查 Required_If 是否放 Issue 的必填運算式 |
| 正常無法儲存 | 不要無條件勾選 Issue 必填 |
| 圖片無法選 | 確認 Image 型態、網路、裝置檔案權限；照片非必填 |
| 異常清單仍有正常 | View 來源須為 AbnormalInspections |

## 10. 課後思考

1. Show_If 與 Required_If 有什麼不同？
2. 為什麼一台設備可有多筆巡檢紀錄？
3. 歷史異常紀錄與目前故障狀態為何不能混為一談？

## 11. 參考資源與版本說明

- [AppSheet 官方說明中心](https://support.google.com/appsheet/)
- [免費使用說明](https://support.google.com/appsheet/answer/10104499)
- [原始 App 模板文章](https://cloudinsight.cc/zh/blog/appsheet-examples-templates)
- [運算式基礎](https://support.google.com/appsheet/answer/10104642)

功能位置依編輯器版本調整。本教材已檢查資料結構、公式與預期數值，但尚未以私人帳號完整實機驗證；教師授課前應依第 6 節先試作。
