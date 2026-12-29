# RM27 SLAM — DESIGN

## 現行跨倉測試 · 合成定位訊息如何往返

[interface_worker.py](../../interface_worker.py) 逐行讀取 JSON，以下箭頭表示請求的處理順序。此入口核對訊息交換，沒有啟動建圖或定位後端。

```mermaid
flowchart TD
    A["coordinator 的合成 JSONL"] --> B{"版本 1、來源正確、序號遞增且為 synthetic？"}
    B -->|否| X["回覆 ok=false 與錯誤"]
    B -->|是| K{"kind"}
    K -->|hello| I["回報程式與依賴身分"]
    K -->|localization| L["LocalizationEstimate.from_dict 再 to_dict"]
    K -->|其他| X
    L -->|欄位錯誤| X
    I --> Y["回覆 ok=true 並帶回序號"]
    L -->|成功| Y
```

[定位資料型別](../../rm27/perception/vision/localization/schema.py) 負責欄位往返。`ok=true` 僅指介面處理成功，無法證明定位精度、地圖重定位或飛行可用性。

復用 [localization](../../rm27/perception/vision/localization/) 的後端適配器、
schema、評估器與重放入口。觀測來源及後端交換以既有型別表達；
[interface_worker.py](../../interface_worker.py) 是合成資料接口驗證，不會執行重定位。

源碼在 [rm27/](../../rm27/)，資料準備及獨立工具在 [tools/](../../tools/)，
驗證在 [tests/](../../tests/)。歷史匯入範圍見 [來源說明](../../docs/PROVENANCE.md)；
保留參數、標定和資料的 provenance。
