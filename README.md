<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# VisionAddIn_7Seg - 7 セグメント数値読取アドオン

👉 [← VisionAddIn 統合本体に戻る](https://github.com/Monaca-App/VisionAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-VisionAddIn%20Addon-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Active%20(v0.9.7)-brightgreen.svg)]()

## 📖 概要

> [!TIP]
> **通信ポートのない旧型計測器・温調器・パネルメータも、「カメラを向けるだけ」で Excel へ自動ロギング！**  
> **VisionAddIn_7Seg** を導入すると、RS-232C や GPIB が付いていない既存設備の **7 セグメント LED / LCD 数値表示** を市販 USB カメラで読み取り、そのまま Excel セルへ自動転記できます。  
> 設備の改造や高価な買い替えは一切不要。最大 16 桁・小数点自動検出・LED/LCD 両極性に対応した専用エンジンで、レトロフィット IoT と自動記録化を今日から実現します。

**VisionAddIn_7Seg** は、Excel 外観自動化アドイン **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** 上で動作する **7 セグメント LED / LCD 数値読取専用アドオン（`VisionAnalysis.7Seg.dll`）** です。

> [!NOTE]
> **公開ステータスおよび利用前提**  
> 本アドオンは実装完了済み（Active / v0.9.7）の選択購入型アドオンです。  
> [VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn) 上で動作します（対応ライセンスファイル：`VisionAddIn_7Seg.License`、ライセンス未配置時は 10 分間の期間限定試用モードで動作）。詳しい手順・撮影のコツ・トラブル対策は **[7Seg 取扱説明書](./Manual/7Seg/7Seg取扱説明書.Md)** をご参照ください。

---

## 🌟 導入メリット（Before / After）

| 比較項目 | 導入前（目視読取・手書き転記） | 導入後（VisionAddIn_7Seg 導入） |
| :--- | :--- | :--- |
| **定期記録の負担** | 1 時間ごとに温調器・圧力計を巡回して手メモ・Excel 入力 | カメラ定期撮像で Excel へ自動転記・トレンドグラフ化まで全自動 |
| **読み間違い・転記ミス** | `6` と `8` の見間違いや小数点の位置ズレが発生 | 専用 7 点サンプリング＋小数点自動検出で数値と証跡画像を同時保全 |
| **設備更新コスト** | 通信機能付き計器への交換や PLC 増設に数十万円かかる | 市販 Web カメラ＋Excel だけで既存設備をそのままデジタル化 |

---

## 🏭 こんな現場・業務におすすめ（活用シーン）

| 現場・業務 | 対象表示のタイプ | 指定パラメータの例 |
| :--- | :--- | :--- |
| **恒温槽・乾燥炉・リフロー炉の温度ロギング** | 4 桁 赤色 LED（小数点あり） | `"4,LIGHT_ON_DARK", "AUTO"` |
| **旧型安定化電源・電子負荷の電圧／電流記録** | 4 桁 緑色 LED（小数点あり） | `"4,LED", "AUTO"` |
| **圧力計・流量計・回転計パネルメータの監視** | 5〜6 桁 発光 LED（整数） | `"5,LIGHT_ON_DARK", "NONE"` |
| **デジタルテスター・温湿度計・電子秤の液晶読取** | 4 桁 液晶 LCD（明背景・黒文字） | `"4,DARK_ON_LIGHT", "AUTO"` |

---

## ✨ 主な機能・特徴

1. **7 セグメント専用 7 点輝度サンプリングによる高速・高精度デコード**
   * 汎用 OCR では途切れ文字で誤読しやすい 7 セグメント表示に対し、ROI を桁数（1〜16 桁）で分割して各桁の 7 セグメント（a〜g）＋小数点（DP）の輝度から直接ビットマスク復号します。外部 OCR ライブラリ不要で超軽量動作します。
2. **LED（明字／暗背景）＆ LCD（暗字／明背景）の両極性 ＋ 小数点自動検出 ＋ 8bit マスク表示**
   * `LIGHT_ON_DARK`（`LED`）と `DARK_ON_LIGHT`（`LCD`）の両極性、`AUTO` による小数点（`.`）自動付与、さらにデバッグ・調整用の **8bit マスク値（`bit0〜6: a〜g / bit7: DP`）** のライブプレビュー重畳・コマンド出力オプションに対応します。
3. **既存設備のレトロフィット IoT ＆ DB 自動連携**
   * 設備本体に手を入れずカメラを置くだけで、Excel 合否判定や [DBAddIn](https://github.com/Monaca-App/DBAddIn) への自動蓄積ラインへ組み込めます。テスト画像入力時は `.7seg.txt` サイドカーファイルにも対応します。

---

## 🚀 最短 3 ステップ導入イメージ ＆ マクロ記述例

1. **カメラを表示器の真正面に固定する（AE / AF ロック）**
2. **全桁の数字ぴったりに検査枠（ROI）を登録する**
3. **Excel シートから `Vis_Read7Seg` を実行するだけ！**

```csv
,SEQUENCE, 010, Cam_Open, "FILE:.\TestImages"
,SEQUENCE, 020, Cam_SetROI, "ROI_7SEG", "0.25,0.35,0.50,0.30"
,SEQUENCE, 030, Cam_Capture
,SEQUENCE, 040, Vis_Read7Seg, "ROI_7SEG", "4,LIGHT_ON_DARK", "AUTO"
,SEQUENCE, 050, Cam_PasteToCell, "B10", "320,240"
,SEQUENCE, 060, Cam_Close
```

* **セル出力例**: `OK: 12.34`（小数点あり） ／ `OK: 0850`（整数モード）

---

## 🔌 提供コマンド仕様

| コマンド名 | 引数（Param 1 〜 Param 4） | 結果セル戻り値 | 主な用途 |
| :--- | :--- | :--- | :--- |
| **`Vis_Read7Seg`** | `P1`: ROI 名<br>`P2`: 桁数・極性（例 `4,LIGHT_ON_DARK` / `4,DARK_ON_LIGHT`、既定 `4` 桁・`LIGHT_ON_DARK`、最大 16 桁）<br>`P3`: 小数点有無（`AUTO` / `NONE`、既定 `NONE`）<br>`P4`: 8bit マスク出力（任意：`MASK` / `HEX`） | `OK: 12.34`（認識不能桁は `?`）<br>※8bit マスク有効時: `OK: 12.34 [0x06,0xDB,0x4F,0x66]` | 通信ポートのない旧型計測器・温調器・パネルメータの数値自動読取 |

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須本体** | [VisionAddIn](https://github.com/Monaca-App/VisionAddIn) |
| **同梱エンジン** | 自前 7 セグメント専用解析エンジン（外部 OCR モデル不要）＋ `.7seg.txt` サイドカー対応 |
| **対応ライセンス** | `VisionAddIn_7Seg.License`（未配置時は 10 分間試用モード対応） |

---

## 🔗 VisionAddIn 機能別アドオン・ラインナップ

| フェーズ | アドオン名 | 提供コマンド | ページ |
| :---: | :--- | :--- | :---: |
| **Phase 1** | **`VisionAddIn_Barcode`** | `Vis_ReadBarcode`（QR / 1D・2D 読取） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Barcode) |
| **Phase 1** | **`VisionAddIn_Color`** | `Vis_CheckColor`（LED 点灯色・点滅判定） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Color) |
| **Phase 1** | **`VisionAddIn_Inspect`** | `Vis_CheckPresence` / `Vis_DiffCheck`（部品有無・差分） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Inspect) |
| **Phase 2** | **`VisionAddIn_7Seg`** *(本ページ)* | `Vis_Read7Seg`（7 セグ数値読取） | 本ページ |
| **Phase 2** | **`VisionAddIn_Ocr`** | `Vis_Ocr`（液晶・銘板 OCR） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Ocr) |
| **Phase 2** | **`VisionAddIn_Measure`** | `Vis_MeasureDim`（寸法・角度計測） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Measure) |
| **Phase 3** | **`VisionAddIn_AI`** | `Vis_OnnxInfer`（ONNX 外観 AI 推論） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_AI) |

---

## 🚀 インストール・セットアップ手順

<a href="https://github.com/Monaca-App/VisionAddIn_7Seg/raw/main/Setup/VisionAddIn_7Seg_Setup.zip" title="クリックするとセットアッププログラム一式をダウンロードします">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`VisionAddIn_7Seg_Setup.zip`](https://github.com/Monaca-App/VisionAddIn_7Seg/raw/main/Setup/VisionAddIn_7Seg_Setup.zip)）が直接ダウンロードされます。展開後、`VisionAnalysis.7Seg\setup.exe`（または `VisionAnalysis.7Seg.Setup.msi`）を実行してください。

> [!IMPORTANT]
> **導入前提**  
> 本エクステンションを利用するには、事前に **[VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn)** （`Vision.Setup` および `VisionAddIn.Setup`）をインストールしておく必要があります。

### 配布アーカイブ（本リポジトリ `Setup/` 配下）

* **アーカイブ**: [`Setup/VisionAddIn_7Seg_Setup.zip`](https://github.com/Monaca-App/VisionAddIn_7Seg/raw/main/Setup/VisionAddIn_7Seg_Setup.zip)（収録内容: `VisionAnalysis.7Seg/setup.exe`, `VisionAnalysis.7Seg/VisionAnalysis.7Seg.Setup.msi`）

### 導入ステップ

1. **Microsoft Excel** および **Vision** をすべて終了します。
2. ダウンロードした **`VisionAddIn_7Seg_Setup.zip`** を展開し、 **`VisionAnalysis.7Seg/`** フォルダ内の **`setup.exe`** （または **`VisionAnalysis.7Seg.Setup.msi`** ）を実行します。
   * ※ 管理者権限（UAC 承認）が必要です。Windows SmartScreen の警告が表示された場合は、「詳細情報」→「実行」をクリックして続行してください。
   * ※ 拡張 DLL は `C:\Program Files (x86)\Monaca_App_Store\Monaca Common\` へ、サンプル資材は `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\VisionAddIn\Read\7Seg\` へ配置されます。
3. インストール完了後、Excel（または `Vision.exe`）を起動し、`Vis_Read7Seg` コマンドが利用可能であることを確認します。

### アンインストール手順
* Windows の「設定」>「アプリ」>「インストールされているアプリ」から **`Monaca VisionAnalysis.7Seg`** を選択してアンインストールしてください。

---

## 💳 ライセンス・購入プラン（VisionAddIn_7Seg）

> [!NOTE]
> **試用動作およびオンライン決済について**  
> ライセンス未配置・無効時は、Excel アドイン（`VisionAddIn`）・`Vision.exe` 単体起動ともに 10 分間の期間限定版として動作します（10 分超過後は未保有機能のみスルー／ロック）。  
> 用途や利用期間に合わせて、一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

| プラン | 価格（税別） | お支払い・お申込み |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥49,000** | [👉 一括購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_7seg) |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。中長期のプロジェクトにおすすめです。 | **¥4,400** / 月 | [👉 月額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_7seg) |
| **週額サブスクリプション**<br>週単位で手軽に利用できるプランです。短期評価や単発テストにおすすめです。 | **¥1,500** / 週 | [👉 週額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_7seg) |

* ※ **ライセンスファイル名**: `VisionAddIn_7Seg.License`
* ※ **推奨配置先**: `%USERPROFILE%\Desktop\Monaca\License\VisionAddIn_7Seg.License`（または `%USERPROFILE%\Desktop\Monaca\VisionAddIn_7Seg.License`、`VisionEmulator` と共用可能）
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ。ご購入前の `whoami` 確認手順は [VisionAddIn 本体 README](https://github.com/Monaca-App/VisionAddIn) をご参照ください）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **本体製品ページ**: [VisionAddIn - Excel 検査工程・外観自動化アドイン](https://github.com/Monaca-App/VisionAddIn)
* **詳細マニュアル**: [7Seg 取扱説明書](./Manual/7Seg/7Seg取扱説明書.Md)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
