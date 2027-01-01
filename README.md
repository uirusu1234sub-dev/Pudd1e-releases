# Pudd1e releases

iPhone / iPad 向け MobileGestalt カスタマイズアプリ「Pudd1e」の IPA 配布リポジトリです。脱獄せずに機能フラグを切り替え、通常は表示されない設定や機能を試すことができます。設定の適用、バックアップ、復元はすべて端末上だけで完結します。

最初の公開バージョン **27** を、2027年1月1日に公開しました。

画面は日本語、英語、中国語（簡体字）、スペイン語に対応し、システム言語にも合わせられます。ソースコードと英語版の説明は [Pudd1e](https://github.com/uirusu1234sub-dev/Pudd1e)（[English README](https://github.com/uirusu1234sub-dev/Pudd1e/blob/main/README.en.md)）にあります。

## ダウンロード

- 最新版：[Pudd1e 27](https://github.com/uirusu1234sub-dev/Pudd1e-releases/releases/download/v27/Pudd1e-27.ipa)
- リリースページ：[Pudd1e 27](https://github.com/uirusu1234sub-dev/Pudd1e-releases/releases/tag/v27)
- SHA-256：`37c4a57d521e7a310c981b32459b6ca18fd02ca67fc45b6cd35762157494d740`

配布する IPA は最新版だけです。アプリ内のアップデート確認は、このリポジトリの `update.json` を参照します。

## 機能

- プリセットとパック：Dynamic Island、Dynamic Island を常に描画、ホームバー、Liquid Glass の調整、Apple Intelligence 機能フラグ、機種偽装など
- 個別設定とキー編集：Gestalt の項目を1つずつ確認・変更し、CacheExtra のキーを検索・編集・追加・削除
- 変更の確認：適用前に変更前と変更後の一覧を確認し、各変更を個別に取り消し
- バックアップ：適用前の自動バックアップ、手動バックアップの作成・書き出し・復元、書き込み後の検証と変更履歴
- リスプリング：アプリ単体で SpringBoard を再起動
- プロファイルと設定コード：名前付き保存、JSON、文字列、Pudd1eShare で同じ設定を共有。Pudd1eShare は、送る側が操作し、受け取る側は Pudd1e を開いた iPhone を近づけるだけで Bluetooth により自動で受け取り、確認してから復元を予約
- ツール：ファイルブラウザと編集、アプリ一覧とキャッシュ整理、壁紙、カスタマイズ、Wi-Fi ファイル共有、ストレージ分析、クラッシュログ、ネットワーク診断、ショートカット連携、工房と監査など
- 設定：言語、外観、背景のない Liquid Glass アイコン（波紋3種類とレガシー3色、ホーム画面の色合い表示に対応）、危険な項目の有効化
- フィードバック：アプリ内から匿名で送信。長い内容は本文と詳細に分けて送信
- 情報：バージョン、ライセンス、対応 OS、製作者（プラネット・マンティス）を表示

通常の画面には表示されないデベロッパー項目もあります。クイックスタートはその中だけにあります。

Dynamic Island を常に描画する設定は、何も表示されていないときも Dynamic Island 自体を描画し続けるためのものです。反映にはリスプリングが必要です。

## 対応環境

- iOS / iPadOS **26.0 以降**
- IPA は `Pudd1e-<バージョン>.ipa` の1種類です
- MobileGestalt の読み書きは iOS 27.3 以降の経路に対応しています。利用できる機能は端末と OS により異なります
- 署名には使用可能な App Group が最低1つ必要です
- LiveContainer で使う場合（iOS 27.3 以降）は、未使用の追加 App Group が最低1つ必要です。ない場合は単体でインストールしてください

## インストール

1. IPA をダウンロードします
2. siboot、SideStore、AltStore などで署名してインストールします。PC は不要です
3. 起動したら、まず「バックアップ」タブで現在の状態を保存してください

Bundle ID は全バージョン共通で `com.poth0le.app` に固定し、アプリ拡張も含んでいないため、署名に必要な App ID はこの1つだけです。同じ Apple ID で署名して上書きインストールすれば、アップデートのたびに新しい App ID を消費せず、アプリ内のデータも引き継がれます。署名ツール側で Bundle ID を変更した場合や、別の Apple ID で署名した場合は、別の App ID として扱われます。

## 使い方

1. 「プリセット」、プリセットの一番下にある「キー編集」、またはツールの「管理」にある「個別設定」で変更したい項目を選びます。変更はすぐに書き込まれず、まず予約されます
2. 画面下の件数をタップすると、変更前と変更後の一覧を確認できます
3. 画面下の適用バーから適用します。適用前に自動でバックアップが作成されます
4. 適用後は案内からリスプリングしてください。反映されない場合は端末を再起動してください
5. 元に戻すときは、プリセットをオフにして適用するか、「バックアップ」タブから復元してください

## バージョン番号

最初の公開バージョンは 27 です。それ以降は公開日に合わせて `27.<月>.<その月の何回目の公開か>` と付けます。たとえば 2027年2月の3回目の公開は `27.2.3` です。試作品にはその後に `Beta 1`、`Beta 2` のように付けます（例：`27 Beta 2`、`27.2.3 Beta 4`）。

## アップデート

アプリは起動時（6時間に1回まで）と「情報」＞「ソフトウェアアップデート」で新しいバージョンを確認し、見つかればタブのバッジやホームの案内で知らせます。アップデート画面から IPA をダウンロードし、共有シートで署名ツールに渡して入れてください。iOS の仕様により、アプリ自身が IPA を直接インストールすることはできません。

## 注意点

- 機能フラグを切り替えても、対応するハードウェアがない機能は動作しません。機種偽装は Face ID やカメラなどに影響することがあります
- Pudd1e 自体は Apple ID での署名、端末とのペアリング、直接インストール、再署名はできません。署名とインストールには専用ツールが必要です
- MobileGestalt の plist、ペアリングファイル、証明書には端末の識別子や秘密情報が含まれるため、外部に共有しないでください
- 自分が所有している端末でのみ使ってください。変更は自己責任です

## クレジット

- 製作者：プラネット・マンティス
- MobileGestalt へのアクセス層：[GestaltX](https://github.com/huami1314/GestaltX)（huamidev、GPL-3.0）を参考に組み込んでいます
- hotd0g：[lostfnm](https://github.com/lostfnm/hotd0g)、worse_query：forcequitOS / Taj C
- キー対応表：MGKeys / Nugget
- Dynamic Island を常に描画する設定のキー：Samae および Nugget（GPL-3.0）のカタログを参照しました
- 詳しいクレジットは [Pudd1e](https://github.com/uirusu1234sub-dev/Pudd1e) の README をご覧ください

## ライセンス

[GNU GPL v3](https://github.com/uirusu1234sub-dev/Pudd1e/blob/main/LICENSE)

セキュリティ研究と教育目的に限ります。

## AltStore / SideStore source

Add this source URL in AltStore, SideStore, LiveContainer, or Feather:

```text
https://raw.githubusercontent.com/uirusu1234sub-dev/Pudd1e-releases/main/source.json
```

## AltStore／SideStoreソース

AltStore、SideStore、LiveContainer、Featherで、次のソースURLを追加してください。

```text
https://raw.githubusercontent.com/uirusu1234sub-dev/Pudd1e-releases/main/source.json
```
