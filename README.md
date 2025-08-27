# TodoList React Practice

- 使用javascript, tailwindcss

- 以 `npm run dev` 執行，跑在locolhost
  
- 簡介：按照教學講義練習完todo list之後，參與社團網站開發，負責活動公告部分


## 功能介紹：

- 表單元件共用設計
  - 新增／編輯共用元件：活動表單使用同一個 component 處理新增與編輯邏輯，透過 props 控制模式與初始資料，減少重複程式碼。
  - 互斥操作邏輯：一次只能操作一個活動，切換模式時會根據狀態暫存或清除資料，避免使用者誤操作。
  - 暫存機制：若在新增活動時切換到編輯，輸入中的資料會暫存；反之，編輯中的未儲存更改則會直接清除，確保資料一致性。
  - 動態場次管理：表單支援新增／刪除場次，並在提交時自動過濾空白場次，提升使用者體驗與資料準確性。
- 場次管理機制
  - 多場次支援：每個活動可新增多個場次，包含「日期、時間、地點」欄位。
  - 場次過濾邏輯：若場次欄位皆為空，提交時會自動排除；只要有一欄有值就會保留。
  - 過期場次處理：活動中的場次若已過期，會以刪除線標示；若所有場次皆過期，整個活動會被移至最下方的「已過期活動區塊」，並依過期時間由近到遠排序。
- 活動內容呈現
  - 說明文字展開／收合：若活動說明超過兩行，會顯示「顯示更多／顯示較少」按鈕，支援展開與收合。
  - 報名連結：以 URL 顯示，暫定不做格式驗證。
- 排序邏輯
  - 公布時間排序：依活動的發布時間由近到遠排列。
  - 活動時間排序：以尚未過期的最近場次為排序依據，過期活動不參與排序。


## 介面：

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/936d0adf-fb9d-423f-9398-f49fbd0f4987" />


新增活動

<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/a85b931f-98a5-4b1d-9451-2c9691667cfe" />


編輯活動

<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/98c8e6f5-551c-4b8d-a412-45fe3ce9a9ff" />

過期活動

<img width="600" height="560" alt="image" src="https://github.com/user-attachments/assets/313fda15-0427-4c3c-9c8a-52b131d65288" />

