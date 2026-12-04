# TapeVaultX Lite — 音声媒体への直接記録

**ふぇすちんLaboratory | Windows XP以降（x86） | v0.8.1-beta**

[通常版・メインページ](README.md) | [English](LITE.en.md) | [简体中文](LITE.zh-CN.md)

## これは何をするソフトですか？

**カセットテープに手紙を書くように、文章を保存するソフトです。**
音楽の代わりに文章を音に変えて録音し、再生するとPCで元の文章に戻せます。
Windows Vista以降では、合言葉（16文字以上のパスワード）を設定して暗号化することもできます。XPでは暗号化できません。

Lite版は文章そのものをテープに保存する専用ソフトです。カセットを鍵にしてPC内の金庫を開ける機能は[通常版](README.md)にあります。

※ 録音のコピーは可能です。未監査のベータ版のため、実際の秘密情報ではなくテスト用の文章でお試しください。

[![Download Lite](https://img.shields.io/badge/Download_Lite-v0.8.1--beta-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/festice32570/TapeVaultX/releases/download/lite-v0.8.1-beta/TapeVaultX-Lite-v0.8.1-beta-win-x86.zip)

**[Lite版 ZIPダウンロード](https://github.com/festice32570/TapeVaultX/releases/download/lite-v0.8.1-beta/TapeVaultX-Lite-v0.8.1-beta-win-x86.zip)** · [リリースノート](https://github.com/festice32570/TapeVaultX/releases/tag/lite-v0.8.1-beta) · [SHA-256](https://github.com/festice32570/TapeVaultX/releases/download/lite-v0.8.1-beta/LITE-SHA256SUMS.txt)

## 概要

カセットなどの音声媒体への文章の直接書き込み・読み出し・照合に特化した軽量版です。単一の32bitネイティブEXE（206 KiB）、追加ランタイム・.NET・TPM不要。通常版の直接記録形式（v2暗号化／v3非暗号化）と互換性を持たせています。PC保管庫・TPM認証・CD復旧は通常版専用です。

## 対応OS・検証状況

| OS | 音声方式 | 暗号化・復号 | 検証状況 |
|---|---|---|---|
| XP | WinMM（既定機器） | 非対応 | 新版の起動・画面表示確認済み |
| Vista | WASAPI／WinMM | 対応 | 対象・未実機確認 |
| 7 | WASAPI／WinMM | 対応 | 新版の起動・画面表示確認済み |
| 8／8.1／10 | WASAPI／WinMM | 対応 | 対象・個別未確認 |
| 11 | WASAPI／WinMM | 対応 | 新版の自己試験合格・GUIと音声は未再検証 |
| 98／98 SE／Me／2000 | WinMM | 非対応 | 対象外。動く可能性はありますが保証しません |

Windows 98は起動・画面表示のみ確認済みで、録音・読み出し・照合等は未検証です。98系・Me・2000は正式対応・保証対象外です。95は対象外です。旧Windows自体のサポート終了にも注意してください。

## 音声設定

**ステレオ入出力必須。モノラルミックス不可。** 左ch：FSK 1200/2400 Hz・300 bps、右ch：3150 Hzのパイロット信号。速度変動・ワウフラッターを補正します。

- 自動選択（推奨）：Vista以降で利用できればWASAPI、旧OSはWinMM。
- 個別指定（WASAPI）：ソフト内で機器を選びます。
- 互換（WinMM）：Windowsの既定デバイスのみ使用します。グレーアウトは正常です。
- 入力と出力は別々に選択できます。方式はINIに保存されます。
- 「Windowsのサウンド設定を開く」ボタンとOS別の案内を利用してください。XPでは「サウンドとオーディオデバイス」→「オーディオ」で既定の再生・録音機器を設定します。

## 使用方法

1. PCのステレオ出力と録音機器、再生機器とPCのステレオ入力を接続します。マイク入力には必要に応じ適切な減衰・DC遮断を使用します。
2. テスト信号で録音レベルを確認し、入力モニターでL/Rを緑枠（−18～−6 dBFS）に調整します。CLIPを避けます。
3. 使用できる録音時間・調整信号秒数を設定し、文章を入力します。XPは非暗号化のみ。Vista以降ではパスワードあり／なしを選べます。
4. 書き込みを押し、5秒の待機中に録音を開始。完了後停止し、巻き戻して照合または読み出しを行います。
5. 暗号化された記録はVista以降で受信後、専用パスワードを入力し復号します。

## 暗号化と制限

AES-256-GCM、Argon2id（64 MiB、3反復、2レーン）。16文字以上のパスワードを設定してください。処理には空きメモリ80 MiB以上が必要です。暗号化なしは誰でも読み取り・改変できます。暗号化しても音声のコピーやオフライン推測を防げません。忘れたパスワードは復旧できません。旧v1暗号化直接記録は通常版を使用してください。日本語／英語対応（日本語UIはCP932環境）。MD・DATは実機未検証です。

**未監査のベータ版です。実際の秘密情報ではなくテスト文章のみ使用してください。** 媒体の上書き、劣化・紛失に備えて別途バックアップを保管してください。

## 不具合報告

[Issues](https://github.com/festice32570/TapeVaultX/issues) にOS、使用機器、選択方式、症状を記載してください。音声診断から audio-devices.txt、処理ログ audio-log.txt を取得できます。WASAPITEST.BAT（Vista以降）、SELFTEST.BAT（XP以降）などを同梱しています。ログに含まれる機器名を確認してから共有してください。

配布はコンパイル済みバイナリと説明書です。Open Watcom、Argon2、BearSSLのライセンス文書を同梱しています。


メニューの Licenses / Source からライセンス・対応ソース入手先を確認できます。[第三者ライセンス](THIRD-PARTY-LICENSES.md)


[OS別の参考画像](README.md#動作画面参考画像)
