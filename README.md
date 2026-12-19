# GTNH 2.9.3 繁體中文翻譯包（測試版）

這個分支（`gtnh-2.9.3`）是給 **GTNH 2.9.3** 用的繁中翻譯包，目前是測試版。想找 2.9.0 正式版的翻譯包，請看 [main 分支](https://github.com/Konenala21/GTNH-2.9.0-zh-TW/tree/main)。這是個人整理的版本，**GTNH 2.9.3 是遊戲版本，beta 3 指的是翻譯包**。

## 下載

[下載繁中翻譯包 ZIP](https://github.com/Konenala21/GTNH-2.9.0-zh-TW/releases/download/zh-tw-beta.3-for-gtnh-2.9.3/GTNH-2.9.3-zh-TW-beta3.zip)

## 安裝

1. 關閉遊戲，打開 GTNH 2.9.3 實例的 `.minecraft` 資料夾。
2. 如果你自己改過繁中語言檔，先備份那些檔案。
3. 把 ZIP 裡的內容解壓到 `.minecraft`。保留原本的資料夾結構，遇到同名語言檔時覆寫。
4. 開啟遊戲，選擇「繁體中文」。

這份 ZIP 是完整的翻譯包，不需要先安裝 2.9.0 版。要解壓到 `.minecraft`，**不要直接放進 `resourcepacks`**。

## 相對 2.9.0 版的變動

- 補上 2.9.3 新增的約 1,240 個鍵。
- 修正 2.9.3 英文原文改動後已經過時的譯文，包含 EnderIO、GregTech 管道與 Waila 顯示等格式有變的字串。
- 補譯 307 條原本只有英文的字串，並依 2.9.3 簡中更新了 GregTech 約 117 條譯文與任務書 25 條譯文。
- 作物培育機等機器的 T8 以上名稱，改採 GTNH 中文 Wiki 的名稱。
- 血魔法導覽書 398 條由作者人工翻譯。官方沒有這本書的簡中，劇情文字沒有其他來源可對照。人名由作者自行取名。

## 驗證狀況

靜態比對涵蓋 2.9.3 的 75,619 個英文鍵，繁中缺鍵為 0；佔位符、色碼與換行已逐條比對。ZIP 內共 296 個檔案，已核對路徑與 SHA256。

**尚未在遊戲內驗證。** 新增的 TaskNH 語言檔是否被 TXLoader 載入、各處實際顯示是否正常，都還沒有確認，所以這是預發布版本。若遇到翻譯或排版異常，歡迎回報。

翻譯來源和授權資訊見 [NOTICE](NOTICE.md) 與 [LICENSE](LICENSE)。這是個人維護的翻譯包；GTNH 官方的翻譯參與方式可看[官方說明](https://www.gtnewhorizons.com/GTNH-Dev-Doc/contributing/contribute-translations/)。
