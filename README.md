# MARC LOM 教學工具站

MARC LOM 2027「海底核心爭奪戰」的機器人教學工具，全部是網頁，打開就能用，不需要安裝或登入。

**網址：<https://zhengxuetech.github.io/marc-tools/>**

## 工具

| 檔案 | 工具 | 用途 |
|---|---|---|
| `index.html` | 首頁 | 給學生的入口：七張課程卡片、組車、比賽規則 |
| `build.html` | 組車 | 結構編輯器操作步驟、Studio 2.0 安裝 |
| `contest.html` | 第 7 課 比賽整合 | 規則、模擬比賽、實車程式、實車校正 |
| `teacher.html` | 給老師 | 課程安排、各工具版本與功能、待辦、版本紀錄、離線使用 |
| `car-hero.webp`、`car-base.webp` | 首頁插圖 | 範例車的真實零件算圖 |
| `site.css` | 共用樣式 | 上面四頁的外觀，缺了它版面會跑掉 |
| `code-basics.html` | 認識積木與程式 v0.5 | 第 1 課：積木怎麼變成程式、指令字典（函式庫）、抓錯小測驗與生活任務，可切換舊板 UNO 和 R4 板 |
| `motor-basics.html` | 馬達入門模擬器 v0.4 | SG90、TT 馬達、雙馬達小車三個單元，可以直接寫程式執行，附日常情境小測驗 |
| `sensor-basics.html` | 感測器與判斷 v0.4 | 第 4 課：雷射測距、「如果、就、否則」、抓錯小測驗、小車遇到牆會停，可切換舊板 UNO 和 R4 板 |
| `robot-arm.html` | 機械手臂模擬器 v0.3 | 用四顆 SG90 控制機械手臂：關節、力臂與速度、座標控制，可以直接寫程式執行，附日常情境小測驗 |
| `editor.html` | 結構編輯器 v1.1 | 3D 拼車：點孔組裝、孔位吸附、比賽地墊與 32×32 cm 尺寸框、轉軸（手臂、夾爪、輪子會動）、碰撞檢查，讀寫 LDraw `.ldr`、匯出零件清單 CSV |
| `rules-sim.html` | 規則導讀與探勘規劃模擬器 v2.1 | 3D 比賽場地、任務與計分說明、雙車路線示範 |
| `r4-sim.html` | MATRIX Mini R4 程式模擬器 v0.12 | 積木或 C++ 寫程式，逐行亮起附中文說明，含比賽計時計分模式、陀螺儀 PID 練習 |
| `mini-editor.html` | 實車程式編輯器 V6.2（舊板 Matrix Mini UNO） | 排手把按鍵與自動腳本，產生 Arduino 程式；R4 板版本測試中 |
| `files/R4_calibration.txt` | 實車校正程式 | Arduino 程式（`.ino`），量陀螺儀漂移、直走速度、轉彎角度、電壓 |
| `files/example-car-v7.txt` | 範例車 v7 | LDraw `.ldr` 檔，組車頁按鈕會包成 zip 下載 |

## 課程順序

| 課 | 內容 | 工具 |
|---|---|---|
| 1 | 認識積木與程式 | `code-basics.html` |
| 2 | 單顆馬達（SG90、TT 馬達） | `motor-basics.html` |
| 3 | 雙馬達小車 | `motor-basics.html#car` |
| 4 | 感測器與判斷 | `sensor-basics.html` |
| 5 | 機械手臂 | `robot-arm.html` |
| 6 | R4 進階功能：循線、陀螺儀直走、夾取方塊、AprilTag | `r4-sim.html` |
| 7 | 比賽整合：規則、計時計分、實車校正 | `contest.html`、`rules-sim.html`、`r4-sim.html`、`files/R4_calibration.txt` |

組車（Studio 2.0、`editor.html`）可以同時進行。

## 零件庫

結構編輯器不內建零件（約 200 MB）。第一次使用時，按「載入零件庫」選擇零件包 zip，瀏覽器會記住。

- 目前使用 MATRIX 官方的 [MATRIX-Studio2.0-parts](https://github.com/Matrix-Robotics/MATRIX-Studio2.0-parts)（MIT 授權），在 GitHub 按 Code → Download ZIP 下載，不用解壓縮。
- 編輯器讀的是通用的 LDraw 格式，其他 LDraw 零件庫也能載入；料號只有在零件檔裡有寫時才會顯示。

## 使用須知

- 建議用 Chrome 或 Edge。
- 作品只存在自己的瀏覽器裡，換電腦或清除瀏覽紀錄就會不見，重要作品請按「儲存 .ldr」。
- 3D 繪圖（Three.js）與積木（Blockly）程式庫從 CDN 載入，第一次開啟需要網路。
- 模擬器的車速、輪距、左右馬達差異、陀螺儀漂移、三叉戟高度等數值是假設值，以實車校正結果為準。僅供練習，比賽規定與判定以大會公告為準。

## 更新方式

1. 新版工具做好後，用同樣的檔名（`editor.html`、`r4-sim.html`、`rules-sim.html`、`mini-editor.html`、`code-basics.html`、`motor-basics.html`、`sensor-basics.html`、`robot-arm.html`、`index.html`、`build.html`、`contest.html`、`teacher.html`、`site.css`、`car-hero.webp`、`car-base.webp`）蓋掉舊檔。
2. 上傳（commit）到這個 repo 的 main 分支，GitHub Pages 約一兩分鐘後就會更新。
3. 如果瀏覽器還是舊版，按 Ctrl + F5 強制重新整理。

## 開發與授權

開發：何政學（新北市立中正國中）

歡迎教學使用，請註明出處。

Zero Crew｜中正創客社・新北市立中正國中 科技中心
