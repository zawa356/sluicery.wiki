# バックアップと復元

バックアップは、設定と管理状態を復旧するためのものです。コマンドの詳細と検証内容は [デプロイ手順](https://github.com/zawa356/sluicery/blob/main/docs/deployment.md#5-%E3%83%90%E3%83%83%E3%82%AF%E3%82%A2%E3%83%83%E3%83%97%E3%81%A8%E3%83%AA%E3%82%B9%E3%83%88%E3%82%A2) を参照してください。

## バックアップに含まれるもの

- 稼働中 DB の一貫した SQLite snapshot
- `config/` の設定ファイル
- オプション指定時のみログ
- DB 内に暗号化された Storage 資格情報と Playlist Cookie

## 含まれないもの

- メディア本体
- Staging の中間ファイル
- yt-dlp の venv
- `.env`
- `SECRET_KEY`

特に `SECRET_KEY` はバックアップに含まれません。アーカイブとは別の安全な場所に同じ鍵を保管してください。鍵とアーカイブを同じ場所へ無制限に共有しないでください。

## バックアップする

```bash
make backup
```

ログも必要な場合だけ次を使います。

```bash
make backup INCLUDE_LOGS=1
```

作成後は出力されたアーカイブを、アクセスを制限した別媒体へコピーします。メディア本体は含まれないため、必要なら Storage 側も別の方法でバックアップしてください。

## 復元する

1. 復元先の `.env` に、バックアップ作成時と同じ `SECRET_KEY` を設定します。
2. 対象アーカイブを `backups/` へ置きます。
3. 次のコマンドを実行します。
4. 表示される上書き対象と「メディアを操作しない」旨を読み、問題なければ確認します。
5. 完了後に service 状態、ログ、Web UI、migration head を確認します。

```bash
make restore FILE=backups/sluicery-<timestamp>.tar.gz
docker compose ps
docker compose logs app worker-network worker-compute
```

復元前の現在状態は `pre-restore` バックアップとして自動保存されます。復元処理は全 service を止め、アーカイブと SQLite を検証してから DB と config を置き換え、migration 適用後に service を起動します。

## 鍵が一致しない場合

鍵指紋が一致しない復元は中止されます。検証を省略する override はありません。元の `SECRET_KEY` を紛失すると、DB 内の Storage 資格情報と Playlist Cookie を復号できず、アーカイブ全体の認証もできないため、全面復元はできません。

エラー別の確認点は [トラブルシューティング](https://github.com/zawa356/sluicery/blob/main/docs/troubleshooting.md) を参照してください。

