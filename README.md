# LumaUI

ライトテーマとダークテーマに対応した、フレームワークに依存しない CSS・JavaScript の UI ライブラリです。

[![Version](https://img.shields.io/badge/version-1.6.0-blue.svg)](https://github.com/oSsmXun256/lumaui/releases)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## ページに組み込む

[lumaui.css](lumaui.css) と [lumaui.js](lumaui.js) を HTML と同じディレクトリに置き、次の2行を `<head>` に追加します。

```html
<link rel="stylesheet" href="./lumaui.css">
<script defer src="./lumaui.js"></script>
```

[デモの HTML](demo.html) · [利用ガイド](guide.md) · [更新履歴](CHANGELOG.md)

## デザイン

- 背景色（Surface）、枠線（Border）、影（Elevation）で面の階層を表します。
- 縦タブと、操作できるカード・表示専用カードを使い分けられます。
- 状態表示には `success`、`error`、`warning`、`info` の4色を使います。
- 入力欄などの補助表現にだけ Neumorphism を使い、発光やガラスの効果は使いません。

## 検証

Node.js がある環境では次のコマンドで、結合版 `lumaui.css` が分割モジュールと同期していること、必須トークン/クラスが存在すること、`lumaui.js` の主要な挙動(モーダルのフォーカス復帰・スクロールロック、ドロップダウンのタブストップ除去、トーストのエスケープ処理、タブのキーボード操作)を確認できます。

```bash
npm test    # 検証のみ
npm run build  # lumaui.css を分割モジュールから再生成
```

## バージョン別の変更点

| バージョン | 変更種別 | 主な内容 |
| :--- | :--- | :--- |
| **v1.6.0** | レイアウト改善 | サイドバー付きページのコンテンツを右端まで広げる |
| **v1.5.3** | ライトテーマ改善 | 面の階層・補足文字・セマンティックカラー・操作枠線のコントラストを改善、フラット表示の色付きボタンのホバーを修正 |
| **v1.5.2** | 配布更新 | V1.5.1の横スクロールタブ・モバイル縦タブ修正とアクセシビリティ改善を再検証 |
| **v1.5.1** | UX / レスポンシブ修正 | 横スクロールタブの標準スクロールバーを非表示化、モバイル縦タブの表示崩れを修正、複数選択Dropdownの検索・アクセシビリティを強化 |
| **v1.5** | UX / アクセシビリティ改善 | 縦タブを追加<br>Surface / Elevation階層を整理<br>セマンティックカラーを追加<br>カードの操作可否を明示<br>モーダル・ドロップダウン・アコーディオン・トーストの操作を強化 |
| **v1.4** | メジャーアップデート | CSSモジュールを8つに分割<br>モーダルやトースト用の公式JS導入<br>新規コンポーネント大幅追加<br>ユーティリティクラスの大量追加 |
| **v1.3** | 機能追加 | レスポンシブ・モバイル対応強化 |
| **v1.2** | デザイン調整 | デザインの調整 |
| **v1.1** | デザイン調整 | 影の調整 |
