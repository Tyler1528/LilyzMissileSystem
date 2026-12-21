# Lilyz Missile System (LMS) v1.2.0

**Ultimate Admiral: Dreadnoughts | Missile System MOD**

[简体中文](#简体中文) | [English](#english) | [繁體中文](#繁體中文) | [日本語](#日本語)

---

# 简体中文

## 关于 LMS

Lilyz Missile System（LMS）是一款为《Ultimate Admiral: Dreadnoughts》独立开发的免费导弹模组，将导弹武器、技术发展及新的战术操作融入游戏原有的海战系统。

经过多次调整与测试，这次终于解决了之前过于复杂的安装问题。

**不再需要 PowerShell、不再需要手动合并数据表，安装好前置工具后，将 LMS 文件夹放入 Mods 即可。**

这是 v1.2.0 的正式发布版，还请各位轻点鞭打 XD。

## 模组特色

- 轻型、中型、重型三种导弹。
- Mk I 至 Mk V，共五个技术世代。
- 原创导弹、发射器模型及图标。
- 垂直发射与同步舱盖动画。
- 水平飞行、末段俯冲及飞行尾烟。
- 发射、命中及爆炸视觉效果。
- LMS 根据目标装甲计算穿透，命中交由游戏原生伤害流程处理，可造成船体及部件损伤、起火或进水。
- 多舰联合齐射。
- 自动攻击分区及手动分区指定。
- 独立导弹弹药管理及战果统计。
- 原生武器栏整合。
- 简体中文、英文、繁体中文及日文界面。

## 导弹类型

| 类型 | 推荐用途 | VLS 备弹量 |
|---|---|---:|
| 轻型 | 轻装甲舰艇及上层建筑 | 12 枚 |
| 中型 | 通用型海战攻击 | 6 枚 |
| 重型 | 重装甲舰艇及船体结构 | 4 枚 |

目前支持 BB、BC、CA，以及使用专用轻型发射器的 DD。

每艘舰艇最多安装一座 LMS 发射器，并遵循游戏原有的安装与挂载限制。

## 科技发展

| 技术世代 | 参考年代 |
|---|---:|
| Mk I | 1920 |
| Mk II | 1930 |
| Mk III | 1940 |
| Mk IV | 1950 |
| Mk V | 1960 |

标准配置中，Mk I 没有专属的 LMS 研究门槛，仍须符合造船条件。Mk II 至 Mk V 通过引擎下的锅炉科技分类研究解锁。

随着技术世代提升，导弹伤害、穿甲能力及冷却性能将逐步改善。

上述年份为参考年代，实际研究与解锁时间取决于游戏科技系统及所使用的兼容模组。

## 安装需求

| 项目 | 版本 | 是否必须 |
|---|---|---|
| UAD | 1.7.0.0 / Build 20510515 | 必须 |
| MelonLoader | 0.7.2 | 必须 |
| TAF | 完整的 3.21.1，或 DIP GG 1.3.5 HF1 随附的 3.22.0-B3 | 必须 |
| LMS | 1.2.0 | 必须 |
| DIP GG | 1.3.5 HF1 | 推荐 |

### 前置工具下载

- [MelonLoader 0.7.2](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.2)
- [MelonLoader 官方安装器](https://github.com/LavaGang/MelonLoader.Installer/releases/latest)
- [TAF 3.21.1](https://github.com/DukeDagor/UADRealismDIP/releases/tag/Minor_Relase_3.21.1)
- [DIP 官方下载页面](https://www.nexusmods.com/ultimateadmiraldreadnoughts/mods/7?category=archived&tab=files)
- [LMS 下载页面](https://github.com/Tyler1528/LilyzMissileSystem/releases)

如果您已经安装了自带兼容 TAF 的 DIP，则不需要重复安装另一份 TAF。

## 安装方法

1. 关闭游戏，备份现有模组、设置与存档，然后安装 MelonLoader 0.7.2。
2. 安装完整的 TAF 3.21.1（DLL 和同版本的 `TAFData`），或安装自带 TAF B3 的 DIP GG 1.3.5 HF1 Standalone。只保留一份 TAF。
3. 下载 `LMS-1.2.0.zip`。
4. 解压缩，将整个 LMS 文件夹放入游戏的 Mods 文件夹。
5. 启动游戏。标准配置会自动加载 20 条 VLS 零件和 4 条科技。

正确的安装位置：

`Ultimate Admiral Dreadnoughts/Mods/LMS/LMS.NativeDamage48.dll`

**无需运行 PowerShell、安装脚本或手动合并 CSV。**

从 v1.1.0 升级时，请先备份并移出旧版 `Mods/LMS`，再放入完整的新文件夹。旧版写入共享 CSV 的数据请依照旧版卸载或回退说明处理。

## 游戏操作

进入造船厂，选择符合条件的舰艇及导弹发射器。

进入战斗后，通过 LMS 操作面板选择己方舰艇、指定敌舰，并选择自动或手动攻击分区，随后发射导弹。

支持多艘舰艇联合齐射。**Z** 发射，**X** 取消尚在排程中的导弹。已经发射的导弹无法召回。

## 游戏平衡

本模组主要在 **DIP GG 1.3.5 HF1** 环境下测试伤害、穿甲能力、装甲交互及船体结构损伤。

DIP 并不是强制安装的。

原版 UAD 搭配 TAF 同样可以使用 LMS，不过实际伤害及战斗表现可能与视频中的效果有所不同。

## 已知限制

- 公开版使用游戏本机的命中音效。高倍速或密集命中时，部分音效可能合并或无法完整播放。
- 其他 TAF 版本尚未经过逐一验证。
- 战役模式尚未完成全面兼容性测试。
- 箱式发射器、筒式发射器及扩展殉爆机制不属于本次主要发布内容。

建议安装后先进入自定义战斗进行测试，再开始战役游戏。

## 授权及下载安全

欢迎免费使用、修改、研究及重新发布 LMS，也允许使用本模组进行具有广告收入、打赏或赞助收入的视频及直播创作。

LMS 本体、衍生模组与原创素材不得出售。禁止付费组合包、会员限定下载等变相收费方式。

重新发布时，请署名 Lilyz，保留著作权和授权声明，附上原始 GitHub 链接，并标明修改者、修改版本及第三方发布身份。

LMS 原作者不保证第三方修改或重新封装版本的安全性及相容性。

完整授权请参阅随附的 `LICENSE.md`。

感谢之前留言表示想玩这个 MOD 的各位，也算是给了我继续把这个作品完成的动力。

希望大家玩得开心！

---

# English

## About LMS

Lilyz Missile System (LMS) is a free, independently developed missile system modification for Ultimate Admiral: Dreadnoughts.

It introduces missile weapons, technological progression, custom launchers, and new tactical controls while integrating with the game's native combat mechanics.

Version 1.2.0 greatly simplifies installation. PowerShell scripts and manual CSV merging are no longer required.

## Features

- Light, medium, and heavy missiles across five technological generations.
- Original missile and launcher models, plus custom launcher icons.
- Vertical launch and synchronized hatch animations.
- Horizontal flight, terminal dive trajectories, and smoke trails.
- Launch and impact visual effects.
- LMS calculates penetration against the target’s armor. The game’s native damage system processes the hit and can apply hull or component damage, fire, or flooding.
- Coordinated multi-ship missile salvos.
- Automatic and manual target-section selection.
- Independent ammunition management and missile battle statistics.
- Native weapon interface integration.
- Interface in Simplified Chinese, English, Traditional Chinese, and Japanese.

## Missile Types

| Type | Recommended Role | VLS Capacity |
|---|---|---:|
| Light | Lightly armored targets and superstructures | 12 |
| Medium | General-purpose naval combat | 6 |
| Heavy | Heavily armored targets and hull structures | 4 |

Supported ship classes include BB, BC, CA, and DD with dedicated light launchers.

Each ship can currently equip one LMS launcher, subject to native mounting restrictions.

## Technology Progression

| Generation | Reference Year |
|---|---:|
| Mk I | 1920 |
| Mk II | 1930 |
| Mk III | 1940 |
| Mk IV | 1950 |
| Mk V | 1960 |

In the standard setup, Mk I requires no dedicated LMS research and still follows shipbuilding requirements. Mk II through Mk V unlock through research in the engine category’s boiler branch.

Later generations improve damage, penetration, and cooldown performance. Actual unlock dates depend on the game's research system and installed mods.

## Requirements

| Component | Version | Requirement |
|---|---|---|
| UAD | 1.7.0.0 / Build 20510515 | Required |
| MelonLoader | 0.7.2 | Required |
| TAF | Full 3.21.1 release or 3.22.0-B3 bundled with DIP GG 1.3.5 HF1 | Required |
| LMS | 1.2.0 | Required |
| DIP GG | 1.3.5 HF1 | Recommended |

- [MelonLoader 0.7.2](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.2)
- [MelonLoader Installer](https://github.com/LavaGang/MelonLoader.Installer/releases/latest)
- [TAF 3.21.1](https://github.com/DukeDagor/UADRealismDIP/releases/tag/Minor_Relase_3.21.1)
- [DIP Download](https://www.nexusmods.com/ultimateadmiraldreadnoughts/mods/7?category=archived&tab=files)
- [LMS Download](https://github.com/Tyler1528/LilyzMissileSystem/releases)

A DIP installation that already includes a compatible TAF version does not require a second TAF installation.

## Installation

1. Close the game and back up your mods, settings, and saves. Install MelonLoader 0.7.2.
2. Install the full TAF 3.21.1 release (the DLL and matching `TAFData`), or DIP GG 1.3.5 HF1 Standalone with its bundled TAF B3. Keep one TAF installation.
3. Download `LMS-1.2.0.zip`.
4. Extract the LMS folder into the game's Mods directory.
5. Launch the game. The standard setup loads 20 VLS part entries and four technologies at startup.

Installation path:

`Ultimate Admiral Dreadnoughts/Mods/LMS/LMS.NativeDamage48.dll`

No PowerShell scripts, additional installers, or manual CSV merging are required.

When upgrading from v1.1.0, back up and move the old `Mods/LMS` folder out before installing the full new folder. Follow the old release’s removal or rollback instructions for any rows it added to shared CSV files.

## Gameplay

Equip an eligible ship with an LMS launcher in the shipyard.

During battle, select friendly ships, designate an enemy target, choose automatic or manual section targeting, and launch missiles using the LMS control panel.

Multiple ships can perform coordinated salvos. Press **Z** to launch or **X** to cancel missiles still queued. Missiles already in flight cannot be recalled.

## Balance and Compatibility

Missile damage, penetration, armor interaction, and structural damage were primarily tested in **DIP GG 1.3.5 HF1**.

DIP is recommended but not mandatory. Actual combat performance may differ in vanilla UAD or other balance environments.

## Known Limitations

- The public release uses impact sounds from the installed game. Some sounds can be combined or skipped at high game speeds or during rapid impacts.
- Other TAF versions have not been individually validated.
- Full campaign compatibility remains unverified.
- Box launchers, canister launchers, and expanded ammunition detonation mechanics are outside the main scope of this release.

Please test LMS in a custom battle before starting a campaign.

## License and Redistribution

Free use, research, modification, and free redistribution are welcome under Lilyz’s custom license.

Monetized gameplay videos, livestreams, advertising, and voluntary donations are permitted.

LMS, derivative mods, and original assets cannot be sold or made available through paid bundles, member-only downloads, or other paywalls.

When redistributing, credit Lilyz, keep the original copyright and license notices, link to the original GitHub project, and identify the modifier, modified version, and unofficial distributor.

The original author cannot guarantee the safety or compatibility of third-party repackaged or modified versions.

See the included `LICENSE.md` for the complete custom license.

Thank you for your support, and enjoy the game!

---

# 繁體中文

## 關於 LMS

Lilyz Missile System（LMS）是一款為《Ultimate Admiral: Dreadnoughts》獨立開發的免費飛彈模組，將飛彈武器、科技發展及全新的戰術操作融入遊戲原有海戰系統。

經過多次調整與測試，v1.2.0 終於解決了過去較為繁瑣的安裝問題。

**不需要 PowerShell、不需要手動合併資料表，安裝好前置工具後，將 LMS 資料夾放進 Mods 即可使用。**

這是 v1.2.0 正式發布版，還請各位小力鞭打 XD。

## 模組特色

- 輕型、中型、重型三種飛彈。
- Mk I 至 Mk V 五個技術世代。
- 原創飛彈與發射器模型及圖示。
- 垂直發射與同步艙蓋動畫。
- 水平飛行、末段俯衝及飛行尾煙。
- 發射、命中及爆炸視覺特效。
- LMS 依目標裝甲計算穿透，命中交由遊戲原生傷害流程處理，可造成船體及部件損傷、起火或進水。
- 多艦聯合齊射。
- 自動分區及手動分區指定。
- 獨立彈藥管理及戰果統計。
- 原生武器欄整合。
- 繁體中文、簡體中文、英文及日文介面。

## 飛彈種類

| 類型 | 建議用途 | VLS 備彈量 |
|---|---|---:|
| 輕型 | 輕裝甲艦艇及上層建築 | 12 枚 |
| 中型 | 泛用型海戰攻擊 | 6 枚 |
| 重型 | 重裝甲艦艇及船體結構 | 4 枚 |

支援 BB、BC、CA，以及使用專用輕型發射器的 DD。

每艘艦艇最多安裝一座 LMS 發射器，並遵循原生造船與掛載限制。

## 科技發展

| 技術世代 | 參考年代 |
|---|---:|
| Mk I | 1920 |
| Mk II | 1930 |
| Mk III | 1940 |
| Mk IV | 1950 |
| Mk V | 1960 |

標準配置中，Mk I 沒有專屬的 LMS 研究門檻，仍須符合造船條件。Mk II 至 Mk V 透過引擎下的鍋爐科技分類研究解鎖。

隨科技進步，飛彈傷害、穿甲能力及冷卻性能逐步提升。

實際研究及解鎖時間取決於遊戲科技系統與相容模組設定。

## 安裝需求

| 項目 | 版本 | 需求 |
|---|---|---|
| UAD | 1.7.0.0 / Build 20510515 | 必須 |
| MelonLoader | 0.7.2 | 必須 |
| TAF | 完整的 3.21.1，或 DIP GG 1.3.5 HF1 隨附的 3.22.0-B3 | 必須 |
| LMS | 1.2.0 | 必須 |
| DIP GG | 1.3.5 HF1 | 推薦 |

- [MelonLoader 0.7.2](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.2)
- [MelonLoader 官方安裝器](https://github.com/LavaGang/MelonLoader.Installer/releases/latest)
- [TAF 3.21.1](https://github.com/DukeDagor/UADRealismDIP/releases/tag/Minor_Relase_3.21.1)
- [DIP 官方下載頁面](https://www.nexusmods.com/ultimateadmiraldreadnoughts/mods/7?category=archived&tab=files)
- [LMS 發布頁面](https://github.com/Tyler1528/LilyzMissileSystem/releases)

若已安裝內含相容 TAF 的 DIP，不需再額外安裝另一份 TAF。

## 安裝方法

1. 關閉遊戲，備份現有模組、設定與存檔，再安裝 MelonLoader 0.7.2。
2. 安裝完整的 TAF 3.21.1（DLL 和同版 `TAFData`），或安裝自帶 TAF B3 的 DIP GG 1.3.5 HF1 Standalone。只保留一份 TAF。
3. 下載 `LMS-1.2.0.zip`。
4. 解壓縮並將 LMS 資料夾放入 Mods。
5. 啟動遊戲。標準配置會自動載入 20 筆 VLS 零件與 4 筆科技。

正確安裝位置：

`Ultimate Admiral Dreadnoughts/Mods/LMS/LMS.NativeDamage48.dll`

不需要執行任何 PowerShell 指令或手動合併 CSV。

自 v1.1.0 升級時，先備份並移出舊版 `Mods/LMS`，再放入完整新版。舊版寫入共用 CSV 的資料，請依原版移除或回退說明處理。

## 遊戲操作

在造船廠選擇符合條件的艦艇並安裝飛彈發射器。

進入戰鬥後，透過 LMS 面板選擇己方艦艇、指定敵艦，以及選擇自動或手動攻擊分區，即可發射飛彈。

支援多艦聯合齊射。**Z** 發射，**X** 取消仍在排程的飛彈。已發射的飛彈無法召回。

## 遊戲平衡

本作品以 **DIP GG 1.3.5 HF1** 作為主要傷害、穿甲、裝甲及船體結構傷害測試環境。

DIP 並非強制安裝。原版 UAD 搭配 TAF 同樣可以使用 LMS，但實際戰鬥表現可能有所不同。

## 已知限制

- 公開版使用遊戲本機的命中音效。高倍速或密集命中時，部分音效可能合併或無法完整播放。
- 其他 TAF 版本尚未逐一驗證。
- 戰役模式尚未完成全面相容性測試。
- 箱式發射器、筒式發射器與擴充殉爆機制不屬於本次主要發布內容。

建議先進入自訂戰鬥測試，再開始戰役遊戲。

## 授權及下載安全

歡迎免費使用、研究、修改及重新發布 LMS，也允許使用本作品製作營利影片、直播及接受打賞。

LMS 本體、衍生模組與原創素材不得販售。禁止付費組合包、會員限定下載等變相收費方式。

重新發布時，請署名 Lilyz、保留著作權與授權聲明、附上原始 GitHub 連結，並標示修改者、修改版本及第三方發布身分。

原作者無法保證第三方修改或重新封裝版本的安全性及相容性。

完整條款請參閱隨附的 `LICENSE.md`。

感謝各位玩家的支持，希望大家玩得開心！

---

# 日本語

## LMSについて

Lilyz Missile System（LMS）は、『Ultimate Admiral: Dreadnoughts』向けに個人で開発した無料のミサイルMODです。

ゲーム本来の海戦システムと連携し、ミサイル兵器、技術開発、独自の発射装置及び新たな戦術操作を追加します。

v1.2.0では導入方法を大幅に簡略化しました。

PowerShellやCSVファイルの手動統合は不要になりました。

## 主な特徴

- 軽量型・中量型・重量型の3種類のミサイル。
- Mk IからMk Vまでの5世代。
- オリジナルのミサイル・発射装置モデルと発射装置アイコン。
- 垂直発射とハッチの連動アニメーション。
- 水平飛行、終末降下及び飛行時の煙。
- 発射・着弾エフェクト。
- LMS が目標の装甲に対する貫通を判定し、ゲーム本体が着弾時の船体・部品損傷、火災、浸水を処理します。
- 複数艦艇による一斉発射。
- 攻撃区画の自動選択及び手動指定。
- 独立した弾薬管理と戦果集計。
- 標準武器インターフェースとの統合。
- インターフェースは簡体字中国語、英語、繁体字中国語、日本語に対応。

## ミサイルの種類

| 種類 | 推奨用途 | VLS搭載弾数 |
|---|---|---:|
| 軽量型 | 軽装甲艦艇・上部構造物 | 12発 |
| 中量型 | 汎用的な対艦攻撃 | 6発 |
| 重量型 | 重装甲艦艇・船体構造 | 4発 |

対応艦種はBB、BC、CA及び専用軽量型発射装置を搭載するDDです。

1隻につき最大1基のLMS発射装置を搭載できます。ゲーム本来の造船・搭載制限も適用されます。

## 技術開発

| 技術世代 | 基準年代 |
|---|---:|
| Mk I | 1920年 |
| Mk II | 1930年 |
| Mk III | 1940年 |
| Mk IV | 1950年 |
| Mk V | 1960年 |

標準構成では Mk I に LMS 専用の研究は不要ですが、造船条件を満たす必要があります。Mk II ～ Mk V はエンジンのボイラー技術を研究することで解放されます。

技術世代が進むにつれて、威力、貫通力及び再発射性能が向上します。

実際の研究完了時期はゲームの研究システム及び導入MODによって異なります。

## 必要環境

| 項目 | バージョン | 必要性 |
|---|---|---|
| UAD | 1.7.0.0 / Build 20510515 | 必須 |
| MelonLoader | 0.7.2 | 必須 |
| TAF | 3.21.1 完全版、または DIP GG 1.3.5 HF1 同梱の 3.22.0-B3 | 必須 |
| LMS | 1.2.0 | 必須 |
| DIP GG | 1.3.5 HF1 | 推奨 |

- [MelonLoader 0.7.2](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.2)
- [MelonLoader インストーラー](https://github.com/LavaGang/MelonLoader.Installer/releases/latest)
- [TAF 3.21.1](https://github.com/DukeDagor/UADRealismDIP/releases/tag/Minor_Relase_3.21.1)
- [DIP ダウンロード](https://www.nexusmods.com/ultimateadmiraldreadnoughts/mods/7?category=archived&tab=files)
- [LMS ダウンロード](https://github.com/Tyler1528/LilyzMissileSystem/releases)

対応するTAFが同梱されているDIPを導入済みの場合、TAFを重複して導入する必要はありません。

## 導入方法

1. ゲームを終了し、既存の MOD、設定、セーブデータをバックアップしてから MelonLoader 0.7.2 を導入します。
2. DLL と同じ版の `TAFData` を含む TAF 3.21.1 完全版、または TAF B3 を同梱した DIP GG 1.3.5 HF1 Standalone を導入します。TAF は一つだけ導入してください。
3. `LMS-1.2.0.zip`をダウンロードします。
4. 解凍したLMSフォルダをゲームのModsフォルダに配置します。
5. ゲームを起動します。標準構成では VLS パーツ 20 件と技術 4 件が自動で読み込まれます。

導入先：

`Ultimate Admiral Dreadnoughts/Mods/LMS/LMS.NativeDamage48.dll`

PowerShellやCSVの手動統合は不要です。

v1.1.0 から更新する場合は、旧 `Mods/LMS` をバックアップして移動してから、新しいフォルダーを配置します。旧版が共有 CSV に書き込んだデータは、その版の削除・復元手順に従ってください。

## 操作方法

造船所で対応する艦艇にミサイル発射装置を搭載します。

戦闘中はLMS操作パネルから味方艦艇、敵艦及び攻撃区画を指定し、ミサイルを発射できます。

複数艦艇による一斉発射にも対応しています。**Z** で発射、**X** で未発射の予約を取り消します。発射済みのミサイルは取り消せません。

## ゲームバランス

本MODのダメージ、貫通力、装甲との相互作用及び船体構造への損傷は、主に **DIP GG 1.3.5 HF1** の環境で検証しています。

DIPは必須ではありませんが、バニラ環境や他のMODでは戦闘結果が異なる場合があります。

## 既知の制限

- 公開版の着弾音はインストール済みのゲームから再生します。高速進行中や着弾が集中した場合、一部の音がまとめられたり、聞こえなくなったりすることがあります。
- その他のTAFバージョンについては個別の動作確認を行っていません。
- キャンペーンモードの完全な互換性は未検証です。
- 箱型・筒型発射装置及び拡張誘爆機能は今回の主要な公開対象に含まれていません。

キャンペーンを開始する前に、カスタムバトルで動作確認を行うことを推奨します。

## ライセンス・再配布

無料での利用、改変、研究及び再配布を歓迎します。

広告収益を伴う動画投稿、ライブ配信、投げ銭及び任意の支援も許可します。

LMS 本体、派生 MOD、オリジナル素材の販売、有料バンドルへの収録、会員限定配布などの実質的な有料化は禁止です。

再配布の際は Lilyz の著作権・ライセンス表記と原プロジェクトの GitHub リンクを残し、改変者、改変版のバージョン、第三者による配布であることを明記してください。

第三者による改変版や再梱包版の安全性及び互換性は保証できません。

詳細は同梱の`LICENSE.md`をご確認ください。

皆様のご支援に感謝いたします。

---

# Credits & Acknowledgements

- **Game-Labs** — Ultimate Admiral: Dreadnoughts
- **LavaGang** — MelonLoader
- **NathanKell & DukeDagor** — Tweaks and Fixes (TAF)
- **Brother Munro** — Dreadnought Improvement Project (DIP)

LMS is an independent, unofficial modification and is not affiliated with or endorsed by the above developers.

Third-party dependencies are not included in the LMS download package. Please obtain them from their respective original distribution pages.

# Download

- `LMS-1.2.0.zip` — Installation package
- `SHA256SUMS.txt` — File integrity verification

SHA-256 for `LMS-1.2.0.zip`

`1D3CF93F2D65D0DB8D44BF864BDF39544DE5F7AF01D8E35B44F571394228DD52`

[Download LMS](https://github.com/Tyler1528/LilyzMissileSystem/releases)

# License

Lilyz’s custom license permits free redistribution of the covered work and monetization of gameplay videos and streams.

See the included `LICENSE.md` for full terms.

Copyright © 2026 Lilyz

**Developed by Lilyz**

感谢各位玩家的支持！

Thank you for your support!

感謝各位玩家的支持！

皆様のご支援に感謝いたします。
