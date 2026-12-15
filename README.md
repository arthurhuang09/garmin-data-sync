# garmin-data-sync

用 Go 原生執行檔將 Garmin Connect 資料存入本機 SQLite。一般同步使用 Personal API，不需要 Python、Go、額外安裝 SQLite 或瀏覽器。需要訓練準備度、負荷與比賽預測時，再執行獨立的進階同步。

[下載與版本紀錄](https://github.com/arthurhuang09/garmin-data-sync/releases) · [Agent Skill](skills/garmin-data-sync/SKILL.md)

[下載 v2.1.1 正式版](https://github.com/arthurhuang09/garmin-data-sync/releases/tag/v2.1.1)。進階同步支援在專用 Chrome 視窗完成登入與多因素驗證。從舊版升級時，請先使用獨立的 v2 資料庫，保留既有排程。

這是非官方工具。請使用自己的 [Garmin Personal API Key](https://developer.garmin.com/gc-developer-program/personal/personal-faq/) 存取個人資料。同步會連線至 Garmin，資料庫和匯出檔保存在本機。回報問題時請勿附上金鑰、Cookie、驗證碼、資料庫或包含個人健康與位置資訊的檔案。

## 授權

執行檔可免費使用，作者保留核心原始碼和執行檔的權利。未經許可請勿重新包裝、再散布或販售。[執行檔使用條款](BINARY_LICENSE.md) · [第三方聲明](THIRD_PARTY_NOTICES.txt)

[MIT 授權](LICENSE) 僅適用於 README 和 Agent Skill（含參考文件）。

## 交給 Agent 安裝

將下面整段貼給能操作電腦的 Agent。它會安裝 CLI 和配套 skill。若已安裝舊版，請保留原有資料庫與排程。

```text
請在這台電腦為目前使用者安裝 arthurhuang09/garmin-data-sync 的 Go v2 執行檔和 garmin-data-sync skill。
1. 偵測 macOS 或 Windows 及原生 CPU 架構 arm64 或 amd64。查詢 https://github.com/arthurhuang09/garmin-data-sync/releases 。若我明確指定測試版，僅使用該版本，否則只選最新正式版。找不到符合條件的版本就停止。記下確切版本。不要要求我貼 token。
2. 從同一個 Release 下載對應的 garmin-data-sync-darwin-{arch} 或 garmin-data-sync-windows-{arch}.exe、garmin-data-sync-skill.zip、LICENSE、BINARY_LICENSE.md、THIRD_PARTY_NOTICES.txt 和 SHA256SUMS 到暫存目錄。依 SHA256SUMS 核對其餘五個檔案的 SHA-256。缺檔、重複項目或校驗失敗就停止。解壓前確認 ZIP 只含 garmin-data-sync/LICENSE、garmin-data-sync/SKILL.md 與 garmin-data-sync/references/operations.md。
3. 把 BINARY_LICENSE.md 和 THIRD_PARTY_NOTICES.txt 一併保存在使用者的 garmin-data-sync 文件目錄。只安裝符合這台電腦的執行檔。macOS 放到 ~/.local/bin/garmin-data-sync 並賦予執行權限，Windows 放到 %LOCALAPPDATA%\Programs\garmin-data-sync\garmin-data-sync.exe。必要時僅將安裝目錄加到目前使用者的 PATH。不要停用系統安全機制。
4. 將解壓後的 garmin-data-sync 整個目錄（含 references）裝到目前 Agent 的使用者技能目錄。Codex 使用 $CODEX_HOME/skills，未設定時使用家目錄下的 .codex/skills。若已有同名程式或 skill，先比對版本與內容。若會覆蓋舊版、客製內容或影響現有排程，將新版本放到獨立的暫存目錄並回報衝突，不要自行替換。
5. 用絕對路徑執行 --version、sync --help、advanced sync --help、browser --help，確認版本與 Release 一致且 SKILL.md 及 references/operations.md 可讀。告訴我安裝路徑、版本、是否需重新開啟終端或 Agent，以及我接下來要執行的 config set-api-key 完整指令。不要讀取或索取金鑰、登入、同步、建立排程或改動任何既有資料庫。
```

## 手動安裝

從 [Releases](https://github.com/arthurhuang09/garmin-data-sync/releases) 選取符合平台的執行檔，一併下載 `BINARY_LICENSE.md` 和 `THIRD_PARTY_NOTICES.txt`，使用同一版本的 `SHA256SUMS` 核對 SHA-256。建議放在只有自己能存取的目錄，每個 Garmin 帳號使用獨立的資料庫。CI 執行檔未經 Apple 公證或 Windows 發行簽章。

| 平台 | 執行檔 |
|---|---|
| Mac Apple Silicon | `garmin-data-sync-darwin-arm64` |
| Mac Intel | `garmin-data-sync-darwin-amd64` |
| Windows x64 | `garmin-data-sync-windows-amd64.exe` |
| Windows ARM64 | `garmin-data-sync-windows-arm64.exe` |

macOS 可用 `shasum -a 256 檔名`，Windows PowerShell 可用 `Get-FileHash 檔名 -Algorithm SHA256`。請先比對檔名和雜湊值再執行。需要 Agent 支援時，另下載同一版本的 `garmin-data-sync-skill.zip`，校驗後將解壓出的 `garmin-data-sync` 目錄放入 Agent 的技能目錄，保留 references 子目錄。

## 設定金鑰

依 [Garmin 官方說明](https://developer.garmin.com/gc-developer-program/personal/personal-api/) 在 Garmin Connect Web 建立 Personal API Key。執行下列指令，等提示出現後再貼上金鑰，輸入時不顯示文字。程式會先向 Garmin 驗證，成功後寫入 macOS 鑰匙圈或 Windows 認證管理員。重跑設定會取代原本的金鑰。

macOS Apple Silicon 範例

```sh
chmod +x ./garmin-data-sync-darwin-arm64
./garmin-data-sync-darwin-arm64 config set-api-key
./garmin-data-sync-darwin-arm64 sync --profile activities --days 1
```

Windows x64 PowerShell 範例

```powershell
.\garmin-data-sync-windows-amd64.exe config set-api-key
.\garmin-data-sync-windows-amd64.exe sync --profile activities --days 1
```

同步金鑰的讀取順序為 `--api-key-file PATH`、`GARMIN_PERSONAL_API_KEY`、系統憑證庫、家目錄下的 `.config/garmin/connect-personal-api-key`。Bearer token 只保留在記憶體。使用舊版環境變數時，系統憑證庫的新金鑰不會生效。

## 一般同步

以下假設已把執行檔改名為 `garmin-data-sync`（Windows 為 `garmin-data-sync.exe`）並放在 PATH。預設使用目前目錄下的 `garmin-v2.db`，無法直接讀寫舊版資料庫。請為每個帳號使用獨立資料庫。排程應指定執行檔及 `--database` 的絕對路徑。

```sh
garmin-data-sync --database garmin-v2.db sync --profile all
garmin-data-sync status
garmin-data-sync audit
garmin-data-sync backfill --profile health --from 2026-11-01 --to 2026-11-30
garmin-data-sync sync --profile sleep --since 2026-11-01 --until 2026-11-02
garmin-data-sync fit sync --activity-id 123
garmin-data-sync fit rebuild --activity-id 123
```

| Profile | 範圍 |
|---|---|
| activities | 活動清單與明細、活動課表、FIT、活動類型、心率區間設定、VO₂ max |
| sleep | 睡眠、血氧、區間睡眠摘要 |
| health | 偏好設定、每日摘要、步數、心率、HRV、呼吸摘要、壓力、Body Battery、體重、體重目標、V2 區間摘要、飲水、營養、體適能年齡、健康活動、VO₂ max |
| all | 上述三種範圍，不含 cycle |
| cycle | 生理週期摘要與每日紀錄，需明確使用 `sync --profile cycle` 或 `backfill --profile cycle`。資料可能含症狀和懷孕紀錄，CSV 與 JSON 也會包含已同步的紀錄 |

- 每個 profile 分開記錄進度。未指定日期時，首次從 30 天前同步至今天，之後從上次成功日期前一天開始。日期依本機日曆計算，起訖日皆包含。明確日期、`--days N`（含截止日共 N 天）及 backfill 不會改變例行同步進度。
- 整次同步在同一筆交易內，錯誤會回滾。大量歷史資料建議分段補抓，避免單次網路或 FIT 錯誤導致整批重來。成功輸出 JSON 的 new_activity_ids、updated_activity_ids 根據活動摘要變化判定。
- `--no-files` 跳過下載，`--no-trackpoints` 只存 ZIP。若裝置或匯入活動的原始格式無法解析，先用其中一個選項。fit sync 可強制重新核對指定活動的檔案，fit rebuild 使用本機 ZIP 重建軌跡。
- `activities` 以 ID 保存摘要、詳細資料與已執行課表，`archives` 保存原始 ZIP 及 SHA-256，`trackpoints` 保存軌跡。其他回應按路徑與參數存入 `responses`，區間查詢可能重疊，不能直接加總。`daily_summary` 與 `sleep` 是方便查詢的檢視表。

`audit` 離線檢查資料庫內的候選欄位名稱，區分有值、空值和未觀察到，不輸出量測值。

## 選配進階分析

一般 `sync` 和 `backfill` 不會啟動瀏覽器。進階指令透過 Garmin Connect 網頁讀取訓練準備度、恢復時間、訓練狀態、急性與慢性負荷、耐力分數、爬坡分數，以及 5K、10K、半馬和全馬預測。兩種來源可共用同一帳號的 v2 資料庫，各自維護進度。網頁介面可能隨 Garmin 改版而失效。

### 首次登入與按需同步

macOS 和 Windows 都只需要同一個執行檔與 Google Chrome。執行 `advanced login` 後，在一般 Chrome 專用視窗勾選保持登入，完成 Garmin 登入、網頁驗證與多因素驗證。看到 Garmin 首頁後，請在專用視窗完全退出 Chrome（macOS 按 ⌘Q，Windows 從選單選擇退出）。只關閉分頁可能讓程式繼續等待。程式會重新開啟專用設定檔，確認登入仍有效後自動關閉驗證視窗。若登入未保留，請確認有勾選保持登入。專用設定檔位於 `~/.garmin-data-sync/chrome-v2`，請勿與日常 Chrome 共用或複製到其他電腦。

```sh
garmin-data-sync advanced login
garmin-data-sync advanced sync --days 1
garmin-data-sync advanced sync
garmin-data-sync advanced backfill --from 2026-11-01 --to 2026-11-30
```

預設會重用本機 Go 常駐服務，沒有啟動服務時會自行開啟專用 Chrome，作業結束後關閉。訓練準備度每批最多查六天，缺日再單日補查。`--chrome` 強制直接使用專用設定檔，常駐服務使用中時會拒絕第二個擁有者。

### 選配常駐服務

```sh
garmin-data-sync browser start
garmin-data-sync browser status
garmin-data-sync advanced sync --days 1
garmin-data-sync browser stop
```

`browser start` 啟動背景程序，預設顯示 Chrome，沒有建立開機排程。`browser serve` 適合前景執行或由系統排程管理。已登入後可選用 `--headless`，網站可能要求額外驗證。確認狀態為 `ready` 再同步。遇到 `authentication_required` 或 `verification_required`，請在可見視窗完成 `advanced login`。若常駐服務已占用設定檔且需要重新登入，請先執行 `browser stop`，完成 `advanced login` 後再依原設定啟動服務。請勿自動重試驗證或在聊天中貼上憑證。

macOS 預設使用 `~/.garmin-data-sync/browser.sock`，Windows 使用目前帳號專用的 named pipe。只有指定 `advanced sync --socket PATH` 才會連到其他服務，例如舊版 macOS 的 `~/.garmin-browserd/browserd.sock`。

進階指令不用 API Key。日期規則與一般同步相同，只有不帶日期的 `advanced sync` 更新進度。首次同步可能需數分鐘。結果的 records 欄位是各資料集有值的日數。CSV 和 JSON 匯出也會包含已同步的進階資料。

| SQLite 表或檢視表 | 用途 |
|---|---|
| `advanced_daily` | 每天 11 個欄位。訓練準備度與恢復時間沿用既有日報規則，採用 Garmin 回傳順序中當日最後一筆有效資料 |
| `advanced_readiness` | 每天各時點的資料。若要比較起床後與運動後狀態，請依 timestamp_local 和 input_context 挑選 |
| `advanced_sources` | 五組進階查詢各日選出的 JSON，與官方 API 的 responses 分開存放 |

## 離線匯出

```sh
garmin-data-sync export json --output out-json
garmin-data-sync export csv --output out-csv
garmin-data-sync export fit --activity-id 123 --output out-fit
garmin-data-sync export gpx --activity-id 123 --output out-gpx
garmin-data-sync export tcx --activity-id 123 --output out-tcx
```

使用尚未存在的輸出目錄。CSV 與 JSON 包含資料表及檢視表，原始 ZIP 另用 fit 匯出。GPX 與 TCX 從本機 ZIP 解碼，需要有時間與 GPS 點。TCX 目前只支援單一跑步或單車 session，缺少圈數、計時、熱量、強度或支援的觸發資訊時會回報錯誤。資料庫、ZIP 和匯出檔包含健康及位置資料，請自行保護。

