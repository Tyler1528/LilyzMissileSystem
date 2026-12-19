# LilyzMissileSystem
Missile System MOD for Ultimate Admiral: Dreadnoughts
# LMS 零基礎安裝教學

Beginner Installation Guide

本教學提供給第一次接觸 UAD MOD 的玩家。

如果你從來沒有安裝過 MOD，也沒有關係，請依照以下步驟操作。
# Lilyz Missile System（LMS）

Ultimate Admiral: Dreadnoughts 飛彈模組

## 關於安裝這件事……

原本以為安裝 MOD 是一件很簡單的事情，直到我自己站在新手的角度進行了一次安裝壓力測試，才發現事情沒有想像中那麼簡單。XD

```mermaid
flowchart TD
    subgraph A["作者原本想像的流程"]
        A1["下載 LMS"] --> A2["放入 Mods 資料夾"]
        A2 --> A3["開始遊戲！"]
    end

    subgraph B["新手實際面對的流程"]
        B1["下載 MelonLoader"] --> B2["安裝 MelonLoader"]
        B2 --> B3["尋找並安裝 TAF"]
        B3 --> B4["下載 LMS"]
        B4 --> B5["準備 PowerShell 7"]
        B5 --> B6["輸入指令與遊戲路徑"]
        B6 --> B7["安裝 LMS 並合併資料表"]
        B7 --> B8["確認 MOD 正常載入"]
        B8 --> B9["終於可以開始遊戲了！"]
    end

    style A3 fill:#d4edda,stroke:#528b60,color:#23452c
    style B9 fill:#d4edda,stroke:#528b60,color:#23452c
    style B3 fill:#fff3cd,stroke:#c9a227,color:#665000
    style B5 fill:#fff3cd,stroke:#c9a227,color:#665000
    style B6 fill:#fff3cd,stroke:#c9a227,color:#665000
```

沒錯，連作者自己都覺得麻煩。

由於我長期使用已經安裝好各種前置工具的遊戲環境，沒有注意到第一次接觸 MOD 的玩家會遇到這麼多問題。

因此，下方特別準備了一份零基礎 Q&A 安裝教學，後續也會視情況改善安裝流程。

目前仍然是公開測試版本，還請各位輕點鞭打。

**[LMS 最新版本下載](https://github.com/Tyler1528/LilyzMissileSystem/releases/latest)**

---
---

## Q01：我想玩飛彈 MOD，需要下載什麼？

你需要準備以下工具：

| 名稱                | 用途           | 需求     |
| ----------------- | ------------ | ------ |
| MelonLoader 0.7.2 | 讓遊戲載入 MOD    | 必須     |
| TAF 3.22.0-B3     | 讓遊戲辨認飛彈零件與科技 | 必須     |
| LMS v1.1.0        | 飛彈 MOD 本體    | 必須     |
| PowerShell 7.2+   | 執行 LMS 安裝腳本  | 安裝腳本需要 |
| DIP GG 1.3.5      | 推薦的遊戲平衡環境    | 選用     |

## Q02：這些東西在哪裡下載？

- [MelonLoader 官方安裝器](https://github.com/LavaGang/MelonLoader.Installer/releases/latest)
- [MelonLoader 0.7.2](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.2)
- [TAF 官方專案](https://github.com/DukeDagor/UADRealismDIP)
- [PowerShell 7](https://github.com/PowerShell/PowerShell/releases)
- [DIP GG](https://www.nexusmods.com/ultimateadmiraldreadnoughts/mods/7?tab=files)
- [LMS 最新版本](https://github.com/Tyler1528/LilyzMissileSystem/releases/latest)

TAF 請優先使用作者測試過的 3.22.0-B3 版本。

## Q03：MelonLoader 找不到我的遊戲怎麼辦？

請使用安裝器的手動新增遊戲功能，選擇 UAD 的遊戲執行檔，並指定 MelonLoader 0.7.2。

非官方修改版遊戲未經作者測試，因此無法保證相容性。

## Q04：下載的安裝器突然消失了？

請先檢查：

- 瀏覽器下載紀錄（Ctrl + J）。
- Windows 的下載資料夾。
- Windows 安全性中的保護歷程記錄。

請勿為了安裝 MOD 而直接關閉防毒軟體。

## Q05：我打開 UAD，出現了一個黑色視窗，成功了嗎？

恭喜！你已經完成了重要的一步。

這個黑色視窗是 MelonLoader 的主控台，用於顯示 MOD 載入資訊。

如果遊戲可以正常進入主選單，代表 MelonLoader 至少已經成功啟動。

不過，黑色視窗出現並不代表 TAF 或 LMS 已經成功載入。

請先確認 TAF 的載入資訊，並留意是否有相關錯誤訊息。

## Q06：MelonLoader 和 TAF 都安裝好了，接下來呢？

現在終於可以安裝飛彈了！

1. 關閉遊戲。
2. 下載 LMS All-in-One ZIP。
3. 將 ZIP 解壓縮至遊戲資料夾之外。
4. 開啟解壓縮後的 LMS 資料夾。
5. 找到 Setup.ps1 安裝腳本。

請注意，第一次安裝並不是單純將 LMS 資料夾放進 Mods 就完成了。

你還需要合併飛彈零件及科技資料表。

## Q07：Setup.ps1 是什麼？我要怎麼使用？

這是 LMS 提供的安裝腳本，負責檢查遊戲環境、備份原始資料及合併飛彈資料表。

請在解壓縮後的 LMS 資料夾開啟 PowerShell 7。

首先執行檢查：

`./Setup.ps1 -GameRoot "你的遊戲資料夾" -Action Check`

確認檢查通過後，執行安裝：

`./Setup.ps1 -GameRoot "你的遊戲資料夾" -Action Install`

請將「你的遊戲資料夾」替換成實際的 UAD 安裝路徑。

如果出現錯誤，請保留錯誤訊息，不要強制繼續安裝。

## Q08：我要怎麼確認 LMS 安裝成功？

重新啟動遊戲，確認：

- MelonLoader 正常啟動。
- TAF 正常載入。
- LMS 正常載入。
- 遊戲可以進入主選單。
- 自訂戰鬥的造船廠可以找到飛彈發射器。

如果以上項目均正常，就可以開始測試飛彈了。

## Q09：為什麼我在造船廠找不到飛彈？

請確認以下事項：

- 是否已安裝 TAF。
- 是否完成 LMS 資料表合併。
- 遊戲年份與科技是否符合要求。
- 艦艇種類是否適用。
- 是否具有合適的零件掛載位置。
- 是否已經安裝了一座 LMS 發射器。

每艘艦艇最多安裝一座 LMS 發射器。

## Q10：飛彈裝上去了，怎麼發射？

進入戰鬥後：

1. 在 LMS 面板選擇己方艦艇。
2. 點擊指定目標。
3. 選擇敵方艦艇。
4. 點擊發射，或按下 Z 鍵。

X 鍵可以取消尚未發射的指令。

已經發射的飛彈無法召回。

## Q11：我沒有安裝 DIP GG，可以玩嗎？

DIP GG 並不是強制安裝的。

不過作者主要使用 DIP GG 1.3.5 進行遊戲平衡與傷害測試，因此其他環境下的實際傷害可能有所不同。

純 UAD 搭配 TAF 的完整實戰相容性仍待驗證。

## Q12：我可以直接開始戰役嗎？

建議先進入自訂戰鬥測試一次。

確認飛彈能夠正常安裝、發射及造成傷害，再開始戰役遊戲。

目前戰役模式尚未完成全面測試，建議先備份存檔。

## Q13：為什麼高倍速下有時候沒有爆炸聲音？

這是目前已知的問題。

高倍速及密集命中時，部分爆炸音效可能無法完整播放。

## Q14：還是不能玩怎麼辦？

請提供以下資訊給作者：

- 遊戲版本。
- MelonLoader 版本。
- TAF 版本。
- LMS 版本。
- 是否安裝 DIP GG 或其他 MOD。
- 黑色主控台的錯誤截圖。
- 遇到問題的操作步驟。

目前仍然是公開測試版本，依情況繼續更新。

希望大家玩得開心！

—— Lilyz
