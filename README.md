# PLC 石灰石混凝土配比設計工具（PWA）

依 ACI 211.7R-15 §6.2「Modified ACI 211.1 method for ground limestone」建立之石灰石波特蘭水泥（PLC）混凝土配比設計計算工具。支援 IL 型水泥（內含石灰石粉）與一般水泥（外加石灰石粉）兩種計算模式，並可安裝為手機／桌面應用程式（PWA）離線使用。

## 檔案結構

```
├── index.html          # 主程式（單頁應用）
├── manifest.json        # PWA 安裝設定檔
├── sw.js                 # Service Worker（離線快取）
├── logo.png              # App 圖示原始檔（根目錄）
├── icon-192.png          # PWA 圖示 192×192
├── icon-512.png          # PWA 圖示 512×512
├── apple-touch-icon.png  # iOS 主畫面圖示 180×180
├── favicon-32.png        # 瀏覽器分頁圖示
└── favicon-16.png        # 瀏覽器分頁圖示（小）
```

## 部署到 GitHub Pages

1. 於 GitHub 建立新 repository（例如 `plc-mixdesign`），將本壓縮檔內所有檔案上傳至 repository **根目錄**（勿放入子資料夾，否則需同步修改 `manifest.json` 與 `sw.js` 內的相對路徑）。
2. 進入 repository 的 **Settings → Pages**。
3. 「Source」選擇 `Deploy from a branch`，Branch 選擇 `main`（或 `master`），資料夾選擇 `/ (root)`，儲存。
4. 等待約 1 分鐘，GitHub 會提供網址，格式為：
   `https://<你的帳號>.github.io/<repository名稱>/`
5. 以手機瀏覽器（Chrome / Safari）開啟該網址：
   - **Android Chrome**：右上角選單 →「安裝應用程式」或「加到主畫面」。
   - **iOS Safari**：分享鈕 →「加入主畫面」。
   - **桌面 Chrome / Edge**：網址列右側會出現安裝圖示，點擊即可安裝。

## 本機測試

由於 Service Worker 需要 HTTPS 或 `localhost` 環境才能註冊，直接以 `file://` 開啟 `index.html` 時 PWA 安裝與離線快取功能不會啟用，但計算功能不受影響、仍可正常使用。若要完整測試 PWA 安裝流程，可在本機啟動簡易伺服器：

```bash
# 於本資料夾內執行
python3 -m http.server 8080
# 瀏覽器開啟 http://localhost:8080
```

## 更新版本

修改 `index.html` 後，請將 `sw.js` 內的 `CACHE_NAME`（例如 `plc-mixdesign-v1` → `v2`）遞增版本號，否則已安裝使用者的瀏覽器可能因快取而看不到最新版本。

## 授權與免責

本工具係依 ACI 211.7R-15 條文邏輯編製之估算工具，僅供配比設計之首次估算參考，實際配比仍應以實驗室或現場試拌結果為準（§6.2.9）。
