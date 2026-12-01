# RM27 SLAM — DESIGN

復用 [localization](../../rm27/perception/vision/localization/) 的後端適配器、
schema、評估器與重放入口。觀測來源及後端交換以既有型別表達；
[interface_worker.py](../../interface_worker.py) 是合成資料接口驗證，不會執行重定位。

源碼在 [rm27/](../../rm27/)，資料準備及獨立工具在 [tools/](../../tools/)，
驗證在 [tests/](../../tests/)。歷史匯入範圍見 [來源說明](../../docs/PROVENANCE.md)；
保留參數、標定和資料的 provenance。
