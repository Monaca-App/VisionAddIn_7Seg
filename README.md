<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# VisionAddIn_7Seg - 7 セグメント数値読取アドオン

👉 [← VisionAddIn 統合本体に戻る](https://github.com/Monaca-App/VisionAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-VisionAddIn%20Addon-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Planned%20(Phase%202)-yellow.svg)]()

## 📖 概要

**VisionAddIn_7Seg** は、Excel 外観自動化アドイン **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** 上で動作する **7 セグメント LED / LCD 数値読取専用アドオン（`VisionAnalysis.7Seg.dll`）** です。

RS-232C や GPIB・LAN などの通信ポートを持たない旧型計測器・温調器・デジタルパネルメータ・圧力計・恒温槽の 7 セグメント数値表示を、市販 USB カメラで撮影して直接数値データへ変換し、標準 `.xlsx` ワークシートの結果セルへ自動転記します。

> [!NOTE]
> **公開ステータスおよび利用前提**  
> 本アドオンは現在設計・開発中（Phase 2 予定）の公開予定製品です。  
> [VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn) 上で動作する選択購入型アドオン（対応ライセンスファイル：`VisionAddIn_7Seg.License`、ライセンス未配置時は 10 分間の期間限定試用モードで動作予定）として提供されます。詳細マニュアルは **[7Seg 取扱説明書](./Manual/7Seg/7Seg取扱説明書.Md)** 、システム設計仕様は **VisionAddIn設計仕様書.md** をご参照ください。

---

## ✨ 主な機能・特徴

1. **7 セグメント専用 7 点輝度サンプリングによる高精度デコード**
   * 汎用 OCR では誤読しやすい 7 セグメント表示に対し、ROI 内を二値化・傾き補正・桁分割した上で各桁の 7 セグメント（a〜g）＋小数点（dp）の輝度占有率から直接デコードします。
2. **LED（明字／暗背景）＆ LCD（暗字／明背景）の両極性に対応**
   * `LIGHT_ON_DARK` / `DARK_ON_LIGHT` の極性指定により、赤・緑の 7 セグ LED 表示器から反射型液晶パネルメータまで幅広く読取り可能です。
3. **通信ポート非搭載の既存設備を低コストでデジタル化**
   * 設備本体を買い替えることなく、USB カメラを設置するだけで定周期ロギング・自動合否判定・DB 登録ラインへ組み込めます。

---

## 🔌 提供コマンド仕様

| コマンド名 | 引数（Param 1 〜 Param 3） | 結果セル戻り値 | 主な用途 |
| :--- | :--- | :--- | :--- |
| **`Vis_Read7Seg`** | `P1`: ROI 名<br>`P2`: 桁数・極性（例 `4,LIGHT_ON_DARK`）<br>`P3`: 小数点有無（`AUTO` / `NONE`） | 数値文字列（例 `12.34`） | 通信ポートのない旧型計測器・温調器・パネルメータの数値自動読取 |

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須本体** | [VisionAddIn](https://github.com/Monaca-App/VisionAddIn) |
| **同梱エンジン** | 自前 7 セグメント専用解析エンジン（外部 OCR モデル不要） |
| **対応ライセンス** | `VisionAddIn_7Seg.License`（未配置時は 10 分間試用モード予定） |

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

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **本体製品ページ**: [VisionAddIn - Excel 検査工程・外観自動化アドイン](https://github.com/Monaca-App/VisionAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
