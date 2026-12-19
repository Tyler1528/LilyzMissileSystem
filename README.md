# Lilyz Missile System（LMS）

Ultimate Admiral: Dreadnoughts — Missile System MOD

# LMS v1.1.0 零基礎安裝教學

Beginner Installation Guide

本教學提供給第一次接觸 UAD MOD 的玩家。

如果你從來沒有安裝過 MOD，也沒有關係，請按照下方的步驟操作。

## 關於安裝這件事……

原本以為安裝 MOD 是一件很簡單的事情，直到我自己站在新手的角度進行了一次安裝壓力測試，才發現事情沒有想像中那麼簡單。XD

```mermaid
flowchart TD
    subgraph A["作者原本想像的流程"]
        A1["下載 LMS"] --> A2["安裝 LMS"]
        A2 --> A3["開始遊戲！"]
    end

    subgraph B["新手實際面對的流程"]
        B1["下載 MelonLoader"] --> B2["安裝 MelonLoader"]
        B2 --> B3["尋找並安裝 TAF"]
        B3 --> B4["下載 PowerShell 7"]
        B4 --> B5["下載並解壓 LMS"]
        B5 --> B6["確認遊戲安裝路徑"]
        B6 --> B7["執行安裝前檢查"]
        B7 --> B8["自動安裝及合併資料表"]
        B8 --> B9["確認 MOD 正常載入"]
        B9 --> B10["終於可以開始遊戲了！"]
    end

    style A3 fill:#d4edda,stroke:#528b60,color:#23452c
    style B10 fill:#d4edda,stroke:#528b60,color:#23452c
    style B3 fill:#fff3cd,stroke:#c9a227,color:#665000
    style B4 fill:#fff3cd,stroke:#c9a227,color:#665000
    style B7 fill:#e0edff,stroke:#5484bd,color:#23456c
    style B8 fill:#e0edff,stroke:#5484bd,color:#23456c
```

沒錯，連作者自己都覺得麻煩。

由於我長期使用已經安裝好各種前置工具的遊戲環境，沒有注意到第一次接觸 MOD 的玩家會遇到這麼多問題。

不過，LMS 本身已經提供自動安裝、資料表合併、更新、移除及回退功能，大家不需要自行修改遊戲的 CSV 資料表。

目前仍然是公開測試版本，還請各位小力鞭打。

**[LMS 最新版本下載](https://github.com/Tyler1528/LilyzMissileSystem/releases/latest)**

---

# 第一章｜安裝前置需求

## Q01：我想玩飛彈 MOD，需要下載什麼？

| 名稱 | 用途 | 需求 |
|---|---|---|
| UAD Build 20510515 | 遊戲本體支援基準 | 必須 |
| MelonLoader 0.7.2 | 讓遊戲載入 MOD | 必須 |
| TAF 3.22.0-B3 | 載入造船零件及科技資料 | 必須 |
| PowerShell 7.2 或以上 | 執行 LMS 安裝及維護工具 | 安裝時需要 |
| DIP GG 1.3.5 | 作者使用的遊戲平衡環境 | 推薦、選用 |
| LMS v1.1.0 | 飛彈 MOD 本體 | 必須 |

注意：LMS 的 All-in-One 是指包含完整的 LMS 本體、資源、資料及安裝工具，不包含其他第三方前置工具。

## Q02：這些東西在哪裡下載？

| 項目 | 下載位置 |
|---|---|
| MelonLoader 官方安裝器 | [點擊前往](https://github.com/LavaGang/MelonLoader.Installer/releases/latest) |
| MelonLoader 0.7.2 | [點擊前往](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.2) |
| TAF 官方專案 | [點擊前往](https://github.com/DukeDagor/UADRealismDIP) |
| TAF 版本發布頁面 | [點擊前往](https://github.com/DukeDagor/UADRealismDIP/releases) |
| TAF 測試版本目錄 | [點擊前往](https://github.com/DukeDagor/UADRealismDIP/tree/main/TweaksAndFixes/TAF_Nightly) |
| PowerShell 7 | [點擊前往](https://github.com/PowerShell/PowerShell/releases) |
| DIP GG | [點擊前往](https://www.nexusmods.com/ultimateadmiraldreadnoughts/mods/7?tab=files) |
| LMS v1.1.0 | [點擊前往](https://github.com/Tyler1528/LilyzMissileSystem/releases/tag/v1.1.0) |

TAF 請優先使用作者測試過的 3.22.0-B3 版本。

目前尚未確認該版本的精確公開下載位置。如果找不到 B3，請留言告知作者或向 TAF 維護者確認來源。

其他版本尚未完成全面相容性驗證。

## Q03：這些前置工具究竟是什麼？

### MelonLoader

讓遊戲能夠載入 DLL 類型 MOD 的工具。

### TAF

Tweaks And Fixes，提供 UAD 的功能擴充及資料載入支援。

LMS 使用 TAF 載入造船廠的飛彈零件及科技資料。

**沒有 TAF，即使 LMS 的 DLL 能夠載入，也無法完成正常的飛彈安裝。**

### PowerShell 7

Windows 上用於執行指令及自動化操作的工具。

LMS 使用 PowerShell 7 處理安裝、更新、移除及資料表合併。

只在執行這些維護操作時需要使用，平常遊玩不必開著 PowerShell。

### DIP GG

遊戲平衡及內容調整 MOD。

作者使用 DIP GG 1.3.5 進行飛彈傷害、裝甲、穿甲及船體結構測試。

DIP GG 並不是強制安裝項目。

---

# 第二章｜完整安裝流程

## Q04：我要怎麼找到遊戲安裝路徑？

Steam 玩家請按照以下步驟：

1. 開啟 Steam。
2. 進入遊戲收藏庫。
3. 右鍵點擊 Ultimate Admiral: Dreadnoughts。
4. 選擇「管理」。
5. 點擊「瀏覽本機檔案」。
6. 點擊檔案總管上方的網址列。
7. 複製完整路徑。

例如：

`D:\SteamLibrary\steamapps\common\Ultimate Admiral Dreadnoughts`

正確的資料夾應該能夠找到：

- Ultimate Admiral Dreadnoughts.exe
- GameAssembly.dll
- UnityPlayer.dll
- Ultimate Admiral Dreadnoughts_Data

每個人的安裝位置可能不同，請以自己的實際路徑為準。

## Q05：MelonLoader 要怎麼安裝？

1. 開啟 MelonLoader 官方安裝器下載頁面。
2. 下載 Windows 版本的安裝器。
3. 開啟安裝器。
4. 選擇 Ultimate Admiral: Dreadnoughts。
5. 選擇 MelonLoader 0.7.2。
6. 點擊 Install。
7. 等待安裝完成。
8. 啟動遊戲一次。

如果找不到你的遊戲，請使用手動新增遊戲功能，指定遊戲的 EXE 執行檔。

第一次啟動可能需要較長時間。

如果 MelonLoader 提示缺少執行環境，請根據官方文件確認是否需要安裝下列項目：

- [.NET 6 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)
- [Microsoft Visual C++ 執行環境](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/)

非官方修改版遊戲未經作者測試，無法保證相容性。

## Q06：我打開 UAD，出現黑色視窗，成功了嗎？

恭喜！你已經完成了重要的一步。

這個黑色視窗通常是 MelonLoader 的主控台，用於顯示 MOD 載入資訊。

如果遊戲能夠正常進入主選單，代表 MelonLoader 至少已經成功啟動。

不過，黑色視窗出現不代表所有 MOD 均已成功載入。

後續仍需要確認 TAF 與 LMS 的載入結果。

遊戲日誌位置：

`MelonLoader\Latest.log`

## Q07：TAF 要怎麼安裝？

請先關閉遊戲。

從 TAF 維護者提供的來源取得對應版本，依照原作者的說明安裝。

正常安裝後，遊戲目錄中應包含：

`Mods\TweaksAndFixes.dll`

接著啟動遊戲，確認 TAF 正常載入。

注意事項：

- 不要同時安裝多份不同版本的 TAF。
- 如果 DPI 系列或其他 MOD 已經附帶 TAF，請先確認版本。
- 如果安裝 DIP GG，請再次確認最後保留的 TAF 版本。
- 目前 LMS 使用的測試版本為 3.22.0-B3。

## Q08：MelonLoader 和 TAF 都安裝好了，接下來呢？

現在終於可以安裝飛彈了！

1. 關閉遊戲。
2. 前往 LMS GitHub 發布頁面。
3. 找到頁面下方的 Assets。
4. 下載 `LMS-1.1.0-All-in-One.zip`。
5. 將 ZIP 完整解壓縮至遊戲資料夾之外。
6. 開啟解壓縮後的 LMS 資料夾。
7. 確認可以看到 Setup.ps1 與 manifest.json。

不需要下載 Source code (zip) 或 Source code (tar.gz)。

**特別提醒：不要先將解壓後的 LMS 資料夾手動搬進 Mods。**

正式安裝腳本會自動複製 LMS 並完成資料表合併。

請保留這份解壓縮資料夾，日後更新、移除或回退時仍會用到。

## Q09：PowerShell 7 要怎麼下載與開啟？

下載位置：

https://github.com/PowerShell/PowerShell/releases

選擇適用 Windows x64 的官方安裝套件，安裝 PowerShell 7.2 或以上版本。

完成後：

1. 開啟解壓縮後的 LMS 資料夾。
2. 確認可以看到 Setup.ps1。
3. 點擊檔案總管上方的網址列。
4. 輸入 `pwsh`。
5. 按下 Enter。

也可以從 Windows 開始功能表開啟 PowerShell 7，再切換到 LMS 資料夾。

確認 PowerShell 版本：

```powershell
$PSVersionTable.PSVersion
```

顯示結果必須為 7.2 或以上。

Windows 內建的 Windows PowerShell 5.1 與 PowerShell 7 是不同版本的工具。

目前 LMS 安裝腳本無法使用 Windows PowerShell 5.1 執行。

## Q10：Setup.ps1 是什麼？我要怎麼使用？

這是 LMS 提供的正式安裝工具。

主要負責：

- 檢查遊戲及前置工具。
- 檢查 LMS 安裝包完整性。
- 檢查資料表衝突。
- 備份原有資料。
- 自動複製 LMS。
- 合併飛彈零件及科技資料表。
- 更新、移除與回退。

請先關閉遊戲及備份重要存檔。

### 第一步：確認目前所在資料夾

如果你已經在解壓後的 LMS 資料夾開啟 PowerShell 7，可以直接進入第二步。

如果不是，請使用：

```powershell
Set-Location -LiteralPath "C:\你的資料夾\LMS"
```

請替換成自己解壓縮後的實際 LMS 路徑。

### 第二步：安裝前檢查

```powershell
./Setup.ps1 -GameRoot "你的遊戲資料夾" -Action Check
```

例如：

```powershell
./Setup.ps1 -GameRoot "D:\SteamLibrary\steamapps\common\Ultimate Admiral Dreadnoughts" -Action Check
```

請將範例路徑替換成自己的遊戲安裝路徑，並保留兩邊的引號。

看到以下訊息後，代表安裝前檢查成功：

`Preflight OK for LMS 1.1.0`

注意，預檢會確認必要檔案及資料表，但不代表玩家的 Steam Build、TAF 版本與遊戲內載入狀態都已完成驗證。

### 第三步：正式安裝

確認檢查通過後，執行：

```powershell
./Setup.ps1 -GameRoot "你的遊戲資料夾" -Action Install
```

例如：

```powershell
./Setup.ps1 -GameRoot "D:\SteamLibrary\steamapps\common\Ultimate Admiral Dreadnoughts" -Action Install
```

安裝工具會自動：

1. 備份受管理的原有資料。
2. 建立 Mods/LMS。
3. 安裝 LMS 本體。
4. 合併飛彈零件資料表。
5. 合併科技資料表。
6. 驗證安裝結果。

你不需要手動修改 CSV，也不需要自行複製 DLL。

### 第四步：確認安裝成功

安裝完成後，應出現類似以下訊息：

`Install verified. Backups are under LMS-Backups/...`

請記下輸出中的 BackupId，並保留備份資料。

如果已經安裝相同的內容，工具可能顯示：

`Already in requested state.`

若出現錯誤、權限不足或資料表衝突，請停止操作並保留訊息，不要強制繼續安裝。

---

# 第三章｜安裝執行檢查表

如果不確定自己完成了哪些步驟，可以使用以下清單逐項確認。

| 順序 | 執行項目 | 成功判定 |
|---|---|---|
| 01 | 找到遊戲目錄 | 可以看到遊戲 EXE |
| 02 | 備份存檔及原有 MOD | 備份已保存 |
| 03 | 安裝 MelonLoader | 遊戲正常啟動 |
| 04 | 安裝 TAF | 日誌確認載入 |
| 05 | 安裝 DIP GG（選用） | 遊戲正常運行 |
| 06 | 安裝 PowerShell | 版本為 7.2 或以上 |
| 07 | 下載 LMS ZIP | 取得完整安裝包 |
| 08 | 解壓縮至遊戲目錄外 | 可以看到 Setup.ps1 |
| 09 | 執行 Check | 出現 Preflight OK |
| 10 | 執行 Install | 出現 Install verified |
| 11 | 啟動遊戲 | LMS 正常載入 |
| 12 | 進入自訂戰鬥 | 可以找到 VLS 發射器 |
| 13 | 安裝並指定目標 | 發射器可正常使用 |
| 14 | 發射飛彈 | 正常命中及扣除彈藥 |

完成以上項目後，即可開始遊玩。

---

# 第四章｜遊戲內容及操作

## Q11：我要怎麼確認 LMS 正常載入？

重新啟動遊戲，確認：

- MelonLoader 正常啟動。
- TAF 正常載入。
- LMS 正常載入。
- 遊戲可以進入主選單。
- 自訂戰鬥的造船廠可以找到飛彈發射器。

如需詳細資訊，請查看遊戲目錄的：

`MelonLoader\Latest.log`

## Q12：有哪些飛彈及發射器？

標準安裝提供三種 VLS 垂直發射器，以及五個飛彈技術世代。

| 類型 | 建議用途 | VLS 備彈量 |
|---|---|---|
| 輕型 | 輕裝甲艦艇及上層建築 | 12 枚 |
| 中型 | 泛用型海戰攻擊 | 6 枚 |
| 重型 | 重裝甲艦艇及船體結構 | 4 枚 |

不同飛彈具有不同傷害、穿甲及冷卻能力。

上述用途僅為建議，不限制玩家自行選擇目標。

## Q13：飛彈科技在哪裡？

目前標準安裝沿用遊戲的鍋爐科技發展體系。

| 世代 | 科技參考年代 |
|---|---|
| Mk I | 1920 年 |
| Mk II | 1930 年 |
| Mk III | 1940 年 |
| Mk IV | 1950 年 |
| Mk V | 1960 年 |

Mk I 的武器設定以 1920 年為參考，標準零件沒有專屬 LMS 研究前置門檻。

Mk II 至 Mk V 則沿用相應的鍋爐科技解鎖條件。

以上年份為參考年代，實際可用性仍取決於遊戲科技及造船條件。

獨立飛彈科技樹與箱式發射器屬於選配內容，並非標準安裝範圍。

## Q14：哪些艦艇可以安裝飛彈？

| 艦種 | 支援情況 |
|---|---|
| BB 戰艦 | 輕型、中型、重型 |
| BC 戰鬥巡洋艦 | 輕型、中型、重型 |
| CA 重巡洋艦 | 輕型、中型、重型 |
| DD 驅逐艦 | 專用輕型 |

目前每艘艦艇最多安裝一座 LMS 發射器，並且需要符合遊戲原生掛載規則。

## Q15：為什麼我在造船廠找不到飛彈？

請檢查：

- 是否已安裝 TAF。
- TAF 與 LMS 是否正常載入。
- LMS Install 是否成功完成。
- 當前科技是否符合要求。
- 艦艇種類是否支援。
- 是否具有合適的掛載位置。
- 是否已安裝另一座 LMS 發射器。

目前標準安裝以 VLS 垂直發射器為主。

## Q16：飛彈裝上去了，怎麼發射？

進入戰鬥後：

1. 開啟 LMS 操作面板。
2. 選擇搭載飛彈發射器的己方艦艇。
3. 點擊「指定目標」。
4. 選擇可見的敵方艦艇。
5. 點擊發射按鈕或按下 Z 鍵。

也可以透過分區選擇面板指定船體攻擊區域。

LMS 支援多艦聯合齊射。

| 快捷鍵 | 功能 |
|---|---|
| Z | 發射飛彈 |
| X | 取消尚未發射的指令 |

已經發射的飛彈無法召回。

若不能發射，請先查看面板提示，確認敵方目標、彈藥、冷卻及發射器狀態。

## Q17：如何切換語言？

LMS 支援：

- 繁體中文
- 簡體中文
- English
- 日本語

預設跟隨遊戲語言，也可以透過 LMS 的語言按鈕手動切換。

安裝包內另附四語言說明文件。

---

# 第五章｜更新、卸載及回退

## Q18：未來 LMS 更新了，我要重新安裝嗎？

不需要先移除舊版。

請先關閉遊戲，下載並解壓縮新版本，按照相同方式執行 Check 與 Install。

更新時會保留現有的 LMS Settings。

相同且內容一致的 LMS 資料列不會重複加入。

如果偵測到重複 DLL、資料表或內容衝突，安裝工具會停止並顯示相關原因。

## Q19：如果我不想繼續使用 LMS，要怎麼移除？

LMS 已提供正式移除功能，因此不需要手動刪除飛彈零件及科技資料。

請先關閉遊戲，並備份重要存檔及艦艇設計。

在原本解壓縮後的 LMS 資料夾開啟 PowerShell 7，執行：

```powershell
./Setup.ps1 -GameRoot "你的遊戲資料夾" -Action Remove
```

例如：

```powershell
./Setup.ps1 -GameRoot "D:\SteamLibrary\steamapps\common\Ultimate Admiral Dreadnoughts" -Action Remove
```

看到以下訊息，代表移除已通過驗證：

`Remove verified. Backups are under LMS-Backups/...`

移除工具會：

- 移出 LMS 本體。
- 清除可辨識的官方 LMS 零件資料。
- 清除可辨識的官方 LMS 科技資料。
- 保留其他 MOD 資料。
- 保留此次操作的備份。

MelonLoader、TAF 與 DIP GG 可以繼續保留。

如果偵測到自訂資料列、重複項目或其他科技引用，移除工具可能停止。請保留錯誤訊息並回報。

注意：含有 LMS 零件的原有艦艇設計或戰役存檔，移除後可能無法正常載入。

## Q20：如果安裝出現問題，可以還原嗎？

可以。

LMS 安裝、更新與移除操作會建立對應的備份紀錄。

請先找到該次操作輸出的 BackupId。

接著關閉遊戲，執行：

```powershell
./Setup.ps1 -GameRoot "你的遊戲資料夾" -Action Restore -BackupId "你的備份ID"
```

BackupId 為操作時產生的 32 位十六進位識別碼。

看到以下訊息，代表回退已通過驗證：

`Restore verified. Backups are under LMS-Backups/...`

回退會恢復指定操作之前的 LMS 及受管理共用資料表狀態。

請注意：

- 回退不會還原遊戲戰役存檔。
- 如果之後修改過共用資料表，工具可能拒絕回退，以避免覆蓋其他 MOD。
- 個人 Settings 可能恢復至當時的版本。
- 建議另外備份想保留的新設定。

---

# 第六章｜常見問題及相容性

## Q21：我沒有安裝 DIP GG，可以玩嗎？

DIP GG 並不是強制安裝的。

LMS 已通過不含 DIP 資料的隔離安裝測試。

不過，純 UAD 搭配 MelonLoader、TAF 與 LMS 的完整實戰相容性仍待驗證。

作者主要是在 DIP GG 1.3.5 的環境下測試：

- 飛彈傷害。
- 裝甲互動。
- 穿甲能力。
- 船體結構損傷。
- 部件損傷。
- 起火及進水。

因此，如果大家想體驗比較接近影片中的遊戲效果，會推薦使用相同版本。

## Q22：我可以直接開始戰役嗎？

建議先進入自訂戰鬥測試一次。

因為這段時間我基本上都在開發及測試飛彈，自己甚至還沒有好好玩過一場完整的戰役（笑）。

目前戰役模式尚未完成全面測試。

請先備份原有存檔，確認飛彈能正常安裝、發射及造成傷害，再開始戰役遊戲。

## Q23：為什麼高倍速下有時候沒有爆炸聲音？

這是目前已知的問題。

在高倍速及密集命中的情況下，部分爆炸音效可能被合併或無法完整播放。

可以降低遊戲倍速，確認音效是否正常。

## Q24：下載的安裝器突然消失，或 Windows 出現安全警報？

請先檢查：

- 瀏覽器下載紀錄（Ctrl + J）。
- Windows 下載資料夾。
- Windows 安全性的保護歷程記錄。

如果出現安全警報，請立即停止操作，保留相關訊息，並確認下載來源及檔案完整性。

**請勿為了安裝 MOD 而直接關閉防毒軟體、放行來源不明的檔案或繞過安全機制。**

## Q25：SHA256SUMS.txt 是什麼？

這是用來核對下載檔案完整性的校驗清單。

不需要將它安裝進遊戲。

作者本機正式 LMS v1.1.0 ZIP 的 SHA-256：

`4164AB90C27B11CAEAFFB949E5C6C9052FB55B28EF67981648BFFFB76D084697`

請以 GitHub 發布頁面對應的版本及校驗清單進行比對。

## Q26：還是不能玩怎麼辦？

請盡可能提供以下資訊：

- UAD 遊戲版本及 Build。
- MelonLoader 版本。
- TAF 版本。
- PowerShell 版本。
- LMS 版本。
- 是否安裝 DIP GG。
- 是否安裝其他 MOD。
- 發生問題的操作步驟。
- PowerShell 的錯誤訊息。
- MelonLoader 主控台截圖或 Latest.log 的相關片段。
- 如果是造船問題，請提供艦種、年代及科技資訊。

分享日誌時，請先遮蔽私人路徑、帳號及個人資訊。

這樣我比較能知道大家到底在哪一個步驟遇到了問題，而不是我們一起猜測。XD

---

# 最後

目前 LMS 仍然是公開測試版本。

由於我目前沒有中國大陸的檔案發布管道，如果各位遇到 GitHub 下載問題，先說聲抱歉，我會再視情況考慮其他發布方式。

也感謝之前留言表示想玩這個 MOD 的各位，算是給了我繼續把這個作品做完的動力。

希望大家玩得開心。

Developed by Lilyz
