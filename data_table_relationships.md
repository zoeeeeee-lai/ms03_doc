# 資料表間串接關係

## 資料表之間關聯圖的意義與用途
> 資料表之間關聯圖是用來顯示不同資料表如何透過外鍵連接的視覺化圖表，它幫助開發者快速理解系統中各個業務實體的關聯性。
### 1. 意義：
  - 視覺化呈現資料表之間的邏輯關係和依賴性
  - 展示系統中各個業務實體如何相互連接和影響
  - 提供資料庫架構的整體概觀和設計邏輯

### 2. 用途：
  - 幫助開發者理解資料流向和業務流程關係
  - 協助新成員快速掌握系統資料架構
  - 優化資料庫效能和索引設計
  - 確保資料維護和異動的正確性

## 範例：
> 清楚表達各個資料表是如何串接，例如A table的哪個欄位跟B table的哪個欄位串接，並且切分不同Domain劃分不同的資料領域，例如：Car, FOTA, GPRS, Tracker...
### 1. Example for Grouping Domain：
![example](images/image-6.png)
### 2. Example for Relationship of tables：
![example](images/image-5.png)
圖片範例參考：https://larablog.abokuo.com/blog/database-tables-of-larablog