<div align="center">

# comigo-omarchy

[English](README.md) | [中文](README_ZH.md) | [日本語](README_JP.md)

</div>

![Comigo Omarchy プラグインのプレビュー](https://www.yumenaka.net/wp-content/uploads/2026/09/screenshot-comigo-omarchy-plugin.png)

漫画・画像リーダー [Comigo](https://github.com/yumenaka/comigo) の Omarchy ステータスバープラグインです。日本語・英語・中国語に対応しています。

## インストールと接続

プラグイン **1.4.1** は Omarchy 4.6.2 の標準バー、Qt 6.12.1、curl 8.23.0 で動作を確認しました。curl 8.4 以降と、`/api/info` を提供する稼働中の Comigo v1.3.10 以降が必要です。別の端末のサーバーにも接続でき、プラグイン側に `comi` は不要です。サードパーティー製のバーでは必要なサービス API が利用できない場合があります。

```bash
omarchy plugin add https://github.com/yumenaka/comigo-omarchy --enable
```

1. [GitHub](https://github.com/yumenaka/comigo) または [comigo.xyz](https://comigo.xyz/)（中国本土向けに推奨）から Comigo を入手し、プラグインの外で起動します。
2. バーの Comigo アイコンをクリックします。未接続時は「設定」が開きます。`http://127.0.0.1:1234/` や `https://reader.example/books/` のようにパスを含む最終 URL を入力し、「接続」を押します。リダイレクトには追従しません。
3. 認証を求められたらログインします。キャンセルした場合はパネルを開き直すか「接続」を押してください。パスワードは送信時とダイアログを閉じた時に消去し、トークンは URL ごとにメモリ内だけで保持します。「設定」からログアウトできます。

## パネルの使い方

| ページ | 機能 |
| --- | --- |
| 1 概要 | 閲覧リンクを開く、コピーする、または QR コードを読み取ります。LAN 共有が有効なら、矢印で元のアドレスとサーバーの IP を切り替えられます。IP が 1 つでも元に戻せます。QR コードも連動し、ポートとパスを維持します。 |
| 2 状態 | バージョン、書籍数、オンラインユーザー、接続数、転送速度と累計を確認します。 |
| 3 サービス | 待ち受けアドレスとダウンロード先を確認します。LAN 共有スイッチは `127.0.0.1` または `localhost` への接続時のみ表示され、読み取り専用時は変更できません。 |
| 4 設定 | URL の変更、接続・切断、設定ファイル情報の確認、ウェブ設定への移動ができます。 |

- `1`～`4` または左右キーでページを切り替え、`r` で更新します。`Tab` でリンクを選び、Enter またはスペースで開きます。`Esc` で編集を終えるか、ダイアログやパネルを閉じます。言語は既定でシステムに従い、サイドバーで日本語・英語・中国語に変更できます。URL と言語は Omarchy に保存されます。
- 暗くなったアイコンもクリックできます。接続できない場合はサーバー、パス、認証情報を確認してください。通信が途切れても表示中のページは維持されます。「接続」で前のリクエストを取り消して再試行し、「切断」で再接続までポーリングを停止します。
- 状態は 30 秒ごと、通信量はパネルを開いている間に 2 秒ごとに更新します。REST と QR コードの取得には curl を使用し、タイムアウトは 15 秒、応答上限は 1 MiB です。URL と認証情報は標準入力で渡します。

## 更新と削除

インストール済みのプラグインを更新する場合

```bash
omarchy plugin update yumenaka.comigo
```

プラグインを削除する場合

```bash
omarchy plugin remove yumenaka.comigo
```

切断、パネルの終了、プラグインの削除によって Comigo が停止したり書庫が削除されたりすることはありません。プラグインはサーバーのインストールや起動・停止、systemd やファイアウォールの管理を行いません。Linux のログイン時自動起動は既定で無効です。ウェブ設定のサービス制御または CLI で管理できます。

詳しくは [Comigo マニュアル](https://comigo.xyz/manual/comigo-omarchy)をご覧ください。[MIT ライセンス](LICENSE)を採用し、画面は [omarchy-mihomo-plugin](https://github.com/lijiawei0305-pixel/omarchy-mihomo-plugin) を参考にしています。[第三者のライセンス](THIRD_PARTY_NOTICES.md)もご確認ください。
