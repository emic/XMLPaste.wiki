# XMLPaste

XMLPasteは、Claris FileMakerのテーブルやフィールド、スクリプト、スクリプトステップ、レイアウトオブジェクト、カスタム関数、テーマなどに関する情報をUTF-8のXMLテキストとしてペーストできるコマンドラインツールです。

<img src="https://raw.githubusercontent.com/wiki/emic/xmlpaste/xmlpaste-logo.png" alt="CLIでClaris FileMaker Proのクリップボードデータをペースト" width="187" height="256" />


## XMLPasteのダウンロード

GitHubのリリース機能を利用して配布しています。macOSをご利用の場合には「xmlpaste-1.2.0-macos.dmg」を、64bit版のWindowsをご利用の場合には「xmlpaste-1.2.0-windows-x64.zip」をダウンロードしてください。

[GitHub.comからダウンロード](https://github.com/emic/xmlpaste/releases)


## コマンドラインインターフェースでクリップボードデータを可視化

XMLPasteは、Claris FileMakerのテーブルやフィールド、スクリプト、スクリプトステップ、レイアウトオブジェクト、カスタム関数、テーマなどに関する情報をUTF-8のXMLテキストとしてペーストできるコマンドラインツールです。


## オープンソースソフトウェア

XMLPasteは、オープンソースソフトウェアであり、無料でご利用いただくことが可能です。Go言語で記述されており、ライセンスはMITライセンスです。


## マルチプラットフォームに対応

マルチプラットフォームに対応しているXMLPasteは、macOSとWindowsの両プラットフォームでご利用いただくことができます。コマンドプロンプトやPowerShell (Windows) 、ターミナルアプリケーション (macOS) でクリップボードデータの内容を表示することができます。


## 対応バージョン
* Claris FileMaker Pro 2025
* Claris FileMaker Pro 2024


## 動作環境
* macOS版 : macOS Sonoma 14, macOS Sequoia 15 or macOS Tahoe 26
* Windows版 : Windows 11 Version 23H2 or later


## 使用手順
1. Claris FileMaker Proでオブジェクトをコピーする（「対応するデータ形式」を参照）
2. コマンドプロンプトやPowerShell (Windows) 、ターミナルアプリケーション (macOS) でxmlpasteを実行する


## 対応するデータ形式
* テーブル
* フィールド
* スクリプト
* スクリプトステップ
* 値一覧
* レイアウトオブジェクト
* カスタム関数
* テーマ
* カスタムメニュー


## 利用可能なオプション一覧
オプション名 | 説明
-- | --
-h (–help) | ヘルプページを表示する
-n | 末尾の改行を出力しない（macOSのみ）
-o (–output) [ファイルパス] | 標準出力の代わりに指定したパスにファイルとして出力する
-p (–pretty) | 出力結果のXMLを整形する
-v (–version) | XMLPasteのバージョン情報を表示する


## 主な更新履歴
### バージョン1.2.0（リリース日：2025年12月4日）
- Claris FileMaker Pro 2025（バージョン22.0.4）に対応しました。
- macOS Tahoe 26およびmacOS Sequoia 15に対応しました。

### バージョン1.1.0（リリース日：2024年8月6日）
- Claris FileMaker Pro 2024のテーマに対応し、Windows版FileMaker Pro 2024でコピーしたテーマをペーストできるようになりました。
- macOS版がIntel プロセッサとApple シリコン両対応のユニバーサルバイナリとしてビルドされるようになり、Apple Silicon搭載Macに正式対応しました。

### バージョン1.0.0（リリース日：2019年4月5日）
- 最初のリリース。