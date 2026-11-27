# 台股/ETF 即時盤後監控 Android App（雲端自動編譯 APK）

## 3 步驟在雲端免費生出 APK（免裝 Android Studio）

1. **建立 GitHub 儲存庫**
   - 登入 [GitHub](https://github.com)，點右上角 `+` → `New repository`，名稱隨便填（例如 `tw-stock-apk`），按 `Create repository`。
2. **上傳檔案**
   - 解壓縮本壓縮包後，點頁面的 `uploading an existing file`。
   - **重要**：請把解壓後資料夾**裡面的所有檔案與資料夾**（包含 `.github`、`app`、`build.gradle`、`settings.gradle`、`gradle.properties`）一起拖曳上傳，然後按綠色的 `Commit changes`。
3. **下載 APK 安裝到手機**
   - 點儲存庫上方的 **`Actions`** 分頁，會看到 `Build Android Debug APK` 正在跑（約 1～2 分鐘出現綠色勾勾）。
   - 點進該次執行紀錄，拉到最下方 **`Artifacts`** 區塊，點擊 **`TWStockMonitor-Debug-APK`** 即可下載並解壓出 `app-debug.apk` 傳到手機安裝。

## App 內建功能
- **直接增減股票**：上方輸入代號（如 `2330`、`0050`）、選上市/上櫃按 `+ 新增`，點卡片右上 `✕` 可移除，自動永久儲存於手機本機。
- **自動更新開關**：預設每 5 秒自動刷新報價（可切換 `5 秒 / 10 秒 / 30 秒 / 60 秒` 或取消勾選）。
- **總經濾網 + 三大法人籌碼**：頂部顯示加權、費半、那指、VIX、台幣；每檔卡片整合月線乖離、RSI(14)、量比、TWSE/TPEX 外資/投信/三大合計買賣超（張）與異常警示。
