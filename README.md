# poth0le

poth0le は、iPhone / iPad 向けの MobileGestalt カスタマイズアプリです。脱獄することなく、設定の変更、バックアップ、復元まで、すべて端末上だけで行えます。パソコンは不要です。

このリポジトリでは、poth0le の IPA と、アプリがアップデート確認に使う `update.json` を配布しています。

## ダウンロード

| 項目 | 内容 |
| --- | --- |
| 最新バージョン | 2.7.0（ビルド 7） |
| IPA | [poth0le-2.7.0.ipa](https://raw.githubusercontent.com/uirusu1234sub-dev/poth0le-releases/main/poth0le-2.7.0.ipa) |
| アップデート情報 | [update.json](https://raw.githubusercontent.com/uirusu1234sub-dev/poth0le-releases/main/update.json) |
| 対応 OS | iOS / iPadOS 26.0 以降 |
| 価格 | 無料（オープンソース、GNU GPL v3） |

## 機能

| カテゴリ | 内容 |
| --- | --- |
| パック | 省電力、Proモデル向け、Apple Intelligence、高輝度ディスプレイ、iPhone SE向け、島＋ホームバー、カメラ機能、実験用の 8 種 |
| 常時表示 | AOD低更新モード、常時表示、フリップブック、件数 1/3/5、AOD Vibrancy、高輝度AOD |
| ディスプレイ | Dynamic Island、ホームバー（サブタイプ 2436/2556/2736）、Liquid Glass 低電力、視差効果停止、HDR写真、PWMフラグ |
| デバイス | 起動・終了音、充電上限、タップウェイク、アクションボタン、カメラコントロール、衝突SOS、ステージマネージャ、iPadアプリ互換 |
| インテリジェンス | Apple Intelligence 機能フラグ、生成モデルシステム、Siri AIモード、地域コード |
| 上級者向け | Apple内部機能、InternalBuild、Security Research Device |
| キー編集 | MobileGestalt の CacheExtra 全キーの検索（日本語名対応）・編集・追加・削除、お気に入り登録 |
| プロファイル | 変更の組み合わせを保存・共有（識別子キーは自動で除外）、JSON の読み込み |
| 安全策 | 適用前の自動バックアップ、手動バックアップの作成と書き出し、書き込み後の検証、バックアップ一覧、復元、変更履歴、変更の差分確認 |
| リスプリング | アプリ単体で SpringBoard を再起動できます。設定の適用やバックアップの復元のあとに案内が表示され、ホームとツールからも実行できます |
| AI案内 | やりたいことを自然な言葉で入力すると、該当するプリセット・キー・画面へ案内します。Apple Foundation Models（オンデバイス）に対応し、任意で OpenAI 互換のリモートAIも接続できます |
| ツール | ファイルブラウザ（読み取り専用）、アプリ一覧とキャッシュ整理、デバイス情報、バッテリーと温度のライブ表示、画面更新の実測（FPS計測）、状態チェック、外観のアクセントカラー、壁紙・アイコン画像メーカー、デーモン図鑑、診断とログ |
| アップデート | 新しいバージョンの公開を検知して通知します。「情報 ＞ ソフトウェアアップデート」からダウンロードできます |

プリセットは合計 40 件です。UI は日本語で、設定アプリのようなグループ化リストを基調としています。Liquid Glass は iOS 26 の公式 API によるシステム素材を使用し、タブバーもシステムの Liquid Glass タブバーです。設定項目とタブのアイコンには Apple の SF Symbols を使用し、ライト／ダークはシステムモードに自動で追従します。

## インストール方法

1. 上の表のリンクから IPA をダウンロードしてください。
2. SideStore、LiveContainer、siboot、SideInstaller など、お使いのサイドローディング方法でインストールしてください。
3. 署名には使用可能な App Group が最低 1 つ必要です。LiveContainer（iOS 27.3 以降）では、未使用の追加 App Group が最低 1 つ必要です。用意できない場合は、LiveContainerを使わず単体でインストールしてください。
4. インストール後、アプリを開いてください。アクセス経路（iOS 27.3 以降は hotd0g、それ以前は worse_query）は自動で選ばれます。「ツール ＞ 診断と設定」で切り替えもできます。

## 使い方

1. ホームタブから使いたいプリセットを選ぶか、「キー編集」で個別のキーを変更してください。AI案内にやりたいことを入力して、該当する設定へ案内してもらうこともできます。
2. 変更はまず予約されます。適用バーの差分で内容を確認してから、まとめて適用してください。
3. 適用前には自動でバックアップが作成され、適用後には書き込み内容の検証が行われます。
4. 適用後は、表示される案内からリスプリングしてください。ホームとツールからも実行できます。リスプリングで反映されない設定は、端末を再起動してください。
5. 元に戻したいときは、プリセットをオフにして適用するか、「ツール ＞ バックアップ」から復元してください。
6. よく使う変更の組み合わせは、プロファイルとして保存できます。

## 対応バージョン

- iOS / iPadOS 26.0 以降（Liquid Glass を使用するため、それ以前にはインストールできません）
- iOS 27.3 以降: hotd0g 経由
- iOS 27.2 以前: worse_query 経由

## アップデートについて

アプリは起動時（6 時間に 1 回まで）と「情報 ＞ ソフトウェアアップデート」で公開先を確認し、新しいバージョンが公開されていれば、タブのバッジ、ホームタブの案内、通知でお知らせします。

ダウンロードした IPA は、共有シートから SideStore / LiveContainer などへ渡してインストールしてください。iOS の仕様により、アプリ自身は新しいバージョンを直接インストールできません。

Bundle ID は全バージョン共通で `com.poth0le.app` に固定しています。アプリ拡張機能（ウィジェットなど）も含んでいないため、署名に必要な App ID はこの 1 つだけです。同じ Apple ID で署名して上書きインストールすれば、アップデートのたびに新しい App ID を消費することはありません。アプリ内のデータ（バックアップやプロファイルなど）もそのまま引き継がれます。なお、署名ツール側で Bundle ID を変更した場合や、別の Apple ID で署名した場合は、別の App ID として扱われます。

## 注意点

- 本アプリは非脱獄環境で動作しますが、MobileGestalt の変更はシステムの挙動に影響します。変更前に必ずバックアップを作成し、自己責任でご利用ください。ご自身が所有している端末でのみお使いください。
- バックアップファイル（MobileGestalt の plist）には端末の識別子が含まれます。外部に共有せず、ご自身の保管用として「ファイル」などに保存してください。
- LTPO に対応していない液晶パネルの端末では、パネル自体のリフレッシュレートは下げられません。「AOD低更新モード」で減らせるのはロック画面の描画更新だけです。バックライトは点いたままのため、画面を消している状態より電池を消費する場合があります。
- PosterBoard への壁紙の直接インストールは iOS 27.3 では未対応です。壁紙ファイルの中身確認と画像作りはできます。
- リスプリングを実行すると、一時的にロック画面へ戻る場合があります。OS のバージョンや設定の内容によっては、リスプリングだけでは反映されず、端末の再起動が必要な場合があります。
- 電池の最大容量・サイクル数は、非脱獄では取得できません。
- ファイルブラウザとキャッシュ整理の到達範囲は、署名と OS のバージョンにより変わります。

## クレジット

以下のオープンソースプロジェクトを利用し、または参考にしています。

- [GestaltX](https://github.com/huami1314/GestaltX)（huamidev、GPL-3.0）: MobileGestalt へのアクセス層、リスプリング実装の適応元
- NeoSpring（neonmodder123 の手法、skadz108 の Swift 実装、[rooootdev/neospring](https://github.com/rooootdev/neospring)）: リスプリング
- [Nouvborne/Ketamine](https://github.com/Nouvborne/Ketamine)（GPL-3.0）: リスプリング実装の適応元
- [hotd0g](https://github.com/lostfnm/hotd0g)（lostfnm）: iOS 27.3 以降のアクセス経路
- worse_query（forcequitOS / Taj C）: iOS 27.2 以前のアクセス経路
- MGKeys / Nugget: キー対応表の参照
- Apple SF Symbols: 設定項目とタブのアイコン
- sparrowcode/SettingsIconGenerator（MIT）: 設定アイコンの寸法の参考
- Nirma/SFSymbol（MIT）、Rspoon3/SFSymbols（MIT）: シンボル名の確認
- [rryam/ErabiKit](https://github.com/rryam/ErabiKit)（MIT）: 設定行コンポーネント
- [GonzaloFuentes28/LiquidGlassCheatsheet](https://github.com/GonzaloFuentes28/LiquidGlassCheatsheet)（MIT）、sk1gl4a/LiquidGlass-SwiftUI-Showcase（MIT）: Liquid Glass の UI パターン

## ライセンス

GNU GPL v3 です。
