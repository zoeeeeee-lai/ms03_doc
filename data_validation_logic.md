# 資料內容的驗證邏輯

## 資料驗證邏輯條件的意義與用途
> 確保後續進入Data Warehouse的資料符合業務規則和品質要求的檢查機制。它能在資料輸入時即時驗證格式、範圍、必填性等條件，防止錯誤或不完整的資料影響系統運作，並維護資料的一致性和可靠性。
### 1. 意義：
  - 建立資料品質控制的第一道防線
  - 確保資料符合預期的業務規則和標準
  - 提供資料輸入和處理的規範化準則
  - 維護系統資料的完整性和一致性

### 2. 用途：
  - 防止無效或錯誤資料進入系統
  - 減少後續資料清理和修正的成本
  - 提升資料分析和報表的準確性
  - 確保業務流程的正常運作
  - 降低系統錯誤和異常的發生率 

## 範例：
> 資料格式規範以及取值範圍、列舉值或限制條件

```json
{
  "column": "vehicle_id",
  "validation_rules": {
    "regex_pattern": "^V[0-9]{8}$"
  }
}
```

```json
{
  "column": "manufacture_date",
  "validation_rules": {
    "date_format": "YYYY-MM-DD",
    "min_date": "2000-01-01",
    "max_date": "2030-12-31"
  }
}
```

```json
{
  "column": "fuel_type",
  "validation_rules": {
    "allowed_values": ["gasoline", "diesel", "hybrid", "electric", "hydrogen"],
    "case_sensitive": false
  }
}
```

```json
{
  "column": "engine_displacement",
  "validation_rules": {
    "min_value": 0.6,
    "max_value": 8.0,
    "decimal_places": 1
  }
}
```

```json
{
  "column": "safety_rating",
  "validation_rules": {
    "min_value": 1,
    "max_value": 5
  }
}
```

```json
{
  "column": "registration_status",
  "validation_rules": {
    "allowed_values": ["active", "suspended", "expired", "cancelled"],
    "not_null": true
  }
}
```
