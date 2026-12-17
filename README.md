# Choco Bits

Choco Bits は、一般的な PHP レンタルサーバーでの利用で運用できるマイクロブログアプリケーションです。

<img width="1200" height="630" alt="choco-bits" src="https://github.com/user-attachments/assets/a1854f93-0051-44fa-803b-1af7952f51b5" />


## 動作要件
- PHP 8.3 以降
- PHP の JSON 拡張
- 画像配信では `fileinfo` を使用します。
- 日本語の文字列処理には `mbstring` の利用を推奨します。

## ダウンロード

Choco Bits の配布ファイルは [最新リリース](https://github.com/chocolabo/choco-bits-releases/releases/latest) からダウンロードしてください。

### v1.0.0 の配布ファイル

初回正式リリースでは、新規インストール用と緊急復旧用のパッケージを提供しています。アップデート用パッケージは含まれていません。

| ファイル | 用途 |
| --- | --- |
| `choco-bits-v1.0.0.zip` | 新規インストール用パッケージ |
| `choco-bits-v1.0.0.zip.sha256` | 新規インストール用パッケージのSHA-256チェックサム |
| `emergency-recovery-v1.0.0.zip` | 緊急時のアクセス復旧用パッケージ |
| `emergency-recovery-v1.0.0.zip.sha256` | 緊急復旧用パッケージのSHA-256チェックサム |

ダウンロード後、使用する前に必ずSHA-256チェックサムを検証してください。インストール手順と注意事項は、新規インストール用ZIPに同梱されている `README.txt` を確認してください。緊急復旧用ZIPは、管理者パスワードと復旧キーの両方を失った場合など、必要なときだけ使用してください。

今後のリリースで提供するパッケージの種類は、各リリースの添付ファイルとリリースノートを確認してください。

## 関連アプリ・連携ツール

Choco Bits のNow Playing機能や外部アプリ連携には、次のアプリを利用できます。

### ChocoTune

Windows向けのデスクトップアプリです。再生中の曲名・アーティスト名・アルバム名・ジャケット画像を表示し、Choco BitsへのNow Playing投稿にも対応しています。

- [ChocoTune 最新版をダウンロード](https://github.com/chocolabo/chocotune-releases/releases/latest)
- [ChocoTune 配布リポジトリ](https://github.com/chocolabo/chocotune-releases)

### Choco Bits Companion

Windows・macOS・Linux向けの連携プログラムです。PCで再生中のSpotifyの情報を取得し、Choco Bitsへ送信します。

- [Choco Bits Companion 最新版をダウンロード](https://github.com/chocolabo/choco-bits-companion-releases/releases/latest)
- [Choco Bits Companion 配布リポジトリ](https://github.com/chocolabo/choco-bits-companion-releases)

各アプリのインストール方法と利用条件は、それぞれの配布ページおよび同梱ドキュメントを確認してください。

## インストールと運用

Choco Bits は、利用者本人が管理するWebサイトに設置して使用します。動作要件、インストール手順、初期設定、バックアップ、復旧方法は、配布パッケージに同梱されている `README.txt` を参照してください。

アップデート用パッケージが提供される場合は、アップデート前に必ずサイト全体をバックアップしてください。既存サイトの `.env`、`storage/`、`uploads/` は、手順に従って保持する必要があります。

## ライセンス

Choco Bitsの利用条件は、各配布パッケージに同梱されている `LICENSE.txt` を確認してください。個人・商用サイトでの利用および自分用の改変は許可されていますが、ソフトウェア本体や改変版の再配布・販売・第三者への提供は禁止されています。
