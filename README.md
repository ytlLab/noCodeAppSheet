# AppSheet 無程式碼 App 開發實戰

透過 Google 試算表與 AppSheet，從生活及校園需求出發，循序完成 10 個實用 App。適合無程式設計基礎的學生自主學習，也可作為教師的實作課程教材。

## 課程目標

- 建立 Google 試算表資料來源，理解資料表、欄位、Key 與 Label。
- 利用 AppSheet 設計清單、詳細資料、表單、圖表及儀表板。
- 使用運算式完成自動計算、資料篩選、條件判斷及輸入驗證。
- 建立多資料表關聯、動作（Action）及模擬自動化流程。
- 練習需求分析、功能測試、問題排除與個人資料保護。

## 課程目錄

| 週次 | 實作主題 | 學習重點 |
|---|---|---|
| 01 | [校園通訊錄 App](week01CampusDirectory.md) | 資料表、Key、Label、Enum、Views |
| 02 | [生活智慧計算機](week02SmartCalculator.md) | 欄位型態、App formula、Virtual Column |
| 03 | [我的任務管理 App](week03TaskManager.md) | Slice、Format Rules、Calendar |
| 04 | [個人生活記帳本](week04PersonalExpenseTracker.md) | SUM、SELECT、月份統計、Chart |
| 05 | [校園意見調查 App](week05CampusFeedbackSurvey.md) | Form、EnumList、Chart、Dashboard |
| 06 | [校園探索與打卡地圖](week06CampusExplorationMap.md) | LatLong、Map、Ref、HERE() |
| 07 | [校園設備巡檢系統](week07EquipmentInspection.md) | Ref、Image、Show_If、Required_If |
| 08 | [社團物品庫存管理](week08ClubInventoryManagement.md) | 跨表運算、SUM、SELECT、庫存驗證 |
| 09 | [校園活動報名系統](week09EventRegistration.md) | COUNT、Valid_If、名額檢查、Action |
| 10 | [線上請假與審核系統](week10LeaveRequestApproval.md) | 日期運算、審核流程、Action、Automation |

## 開始學習

### 準備工具

- 私人 Google 帳號
- [Google 試算表（Google Sheets）](https://sheets.google.com/)
- [Google AppSheet](https://www.appsheet.com/)
- 可上網的電腦或平板；手機預覽為選用

### 實作方式

1. 從第 01 週開始，依序開啟各週 Markdown 講義。
2. 複製講義提供的範例資料至 Google 試算表。
3. 依照步驟建立 AppSheet 資料來源、欄位與介面。
4. 完成運算式與功能設定，依實作測試檢查結果。
5. 有餘力者可嘗試每週兩項進階挑戰。

各週皆可建立獨立的 App 原型，不需將前一週的資料表直接接到下一週。

## 教材使用說明

- 學生講義採小駝峰式英文檔名，保留 `week01`～`week10` 編號。
- 每週講義提供學習目標、範例資料、詳細操作、實作測試、選做挑戰、常見問題及課後思考。
- 教師手冊（`teacherManual.md`）另含完整挑戰解答、成果繳交、驗收及評分標準，供教師備課使用。若儲存庫是公開學生教材，請勿上傳教師手冊或含教師手冊的完整 ZIP，以免公開解答。

## 使用限制與注意事項

- 課程以 AppSheet 免費原型開發與測試為主，不要求正式部署、付費訂閱或公開 App。
- 所有範例均使用虛構資料；請勿輸入或公開真實學生個資、請假資訊或私人定位。
- 第 8、9 週的庫存及名額限制為單人循序測試原型，不能保證多人同時操作時的資料一致性。
- 第 10 週的審核及 Automation 為教學模擬，不代表正式安全權限，也不要求自動寄信成功。
- 教材已完成資料結構與範例公式檢查，尚未逐週以私人帳號完成實機驗證；實際介面與免費方案限制可能隨版本調整。

## 參考資源

- [AppSheet 官方說明中心](https://support.google.com/appsheet/)
- [AppSheet 免費使用說明](https://support.google.com/appsheet/answer/10104499)
- [CloudInsight－AppSheet 實用 App 模板文章](https://cloudinsight.cc/zh/blog/appsheet-examples-templates)
