# Choco Bits

Choco Bits は、自分のWebサイトで運用できるマイクロブログアプリケーションです。

このリポジトリでは、Choco Bits の配布パッケージとリリース情報を公開します。アプリケーションの開発ソースコードは含みません。

## ダウンロード

配布ファイルは [Releases（リリース一覧）](https://github.com/chocolabo/choco-bits-releases/releases) からダウンロードしてください。

| ファイル | 用途 |
| --- | --- |
| `choco-bits-v<バージョン>.zip` | 新規インストール用パッケージ |
| `choco-bits-update-v<バージョン>.zip` | 既存サイトのアップデート用パッケージ |
| `emergency-recovery-v<バージョン>.zip` | 緊急時のアクセス復旧用パッケージ |

各ZIPファイルには、対応するSHA-256チェックサムファイル（ファイル名の末尾が `.zip.sha256`）を添付します。ダウンロード後、使用する前にチェックサムを検証してください。

## 配布ファイルの構成と命名規則

配布ファイルは、バージョンごとのGitHub Releaseにまとめて掲載します。ZIPファイルをこのGitリポジトリへ直接コミットすることはありません。

1つのリリースには、次の6ファイルを掲載します。

- `choco-bits-v<バージョン>.zip`
- `choco-bits-v<バージョン>.zip.sha256`
- `choco-bits-update-v<バージョン>.zip`
- `choco-bits-update-v<バージョン>.zip.sha256`
- `emergency-recovery-v<バージョン>.zip`
- `emergency-recovery-v<バージョン>.zip.sha256`

バージョン番号は3種類のパッケージで統一します。GitHub Releaseのタグにも同じバージョンを使用し、先頭に `v` を付けます。

例：バージョン `0.1.0` の場合、タグは `v0.1.0`、ZIPファイル名は次のとおりです。

- `choco-bits-v0.1.0.zip`
- `choco-bits-update-v0.1.0.zip`
- `emergency-recovery-v0.1.0.zip`

正式リリースでは `-dev` などの開発用識別子を付けません。公開テスト版を配布する場合は、リリース候補などのバージョンを使用し、GitHub Releaseをプレリリースとして登録します。

## インストールとアップデート

各パッケージに同梱されている `README.txt` を読み、記載された手順に従ってください。

アップデートを行う前に、必ずサイト全体をバックアップしてください。既存サイトの `.env`、`storage/`、`uploads/` は保持する必要があります。

アップデート用ZIPに含まれる `README.txt` は、手元のPCで手順を確認するための案内です。Webサーバーにはアップロードしないでください。

## ライセンス

Choco Bitsの利用・再配布条件は、各配布パッケージに同梱されている `LICENSE.txt` を確認してください。

## 開発

アプリケーションの開発は、次の別リポジトリで行っています。

- [Choco Bits PHP（開発用リポジトリ）](https://github.com/chocolabo/choco-bits-php)

このリポジトリは、配布パッケージ、チェックサム、リリース情報の公開専用です。
