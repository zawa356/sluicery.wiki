# yt-dlp の更新

配信サイトの画面や取得方式は頻繁に変わるため、昨日まで動いていた yt-dlp が突然 HTTP 403 や抽出エラーを返すことがあります。sluicery は本体を作り直さなくても yt-dlp を更新できるよう、専用 venv で管理します。

更新境界の詳細は [基本設計](https://github.com/zawa356/sluicery/blob/main/docs/%E5%9F%BA%E6%9C%AC%E8%A8%AD%E8%A8%88.md) を参照してください。

## 自動更新

既定では週に1回、最新版を確認します。「設定」の `ytdlp.update_cron` を空にすると自動更新を無効化できます。

新しい版を導入した後、すぐに利用版へ切り替えるのではなく、次のようなスモークテストを行います。

- Deno を検出できるか
- メタデータを取得できるか
- 公開 CC 素材を実際に短くダウンロードできるか
- メタデータとサムネイルの処理が通るか
- JavaScript challenge 関連の警告が出ていないか

テスト用ファイルは専用 Staging に置かれ、検査後に削除されます。Storage には保存されません。

## 失敗時の自動ロールバック

スモークテストが失敗すると、健全性を確認済みの直前版がある場合は自動的に戻ります。「yt-dlp」画面では現在版、導入状態、最終スモーク結果、更新履歴を確認できます。

直前版まで検査に失敗した場合は無理に成功扱いせず、結果を履歴へ残します。Run の失敗と [トラブルシューティング](https://github.com/zawa356/sluicery/blob/main/docs/troubleshooting.md) を確認してください。

## 手動更新・再検証

Web UI の「yt-dlp」で「手動更新・再検証」を押します。CLI では次を使えます。

```bash
docker compose exec app python3 -m sluicery.cli ytdlp update
```

配信元の一時制限が疑われる場合は、短時間に何度も実行せず、時間を置いて少数で確認します。

## 手動ロールバック

更新後に問題が見つかった場合は、「手動ロールバック」を使います。切替前に候補版のスモークテストが行われ、成功した場合だけ切り替わります。

```bash
docker compose exec app python3 -m sluicery.cli ytdlp rollback
```

## Deno の要件が変わった場合

Deno は JavaScript challenge の処理に使うランタイムで、sluicery のイメージに同梱されています。yt-dlp の venv 自動更新には含まれません。

新しい yt-dlp が別の Deno 要件を求め、スモーク結果が `deno_not_detected` や `challenge_warning` になる場合は、イメージ側の Deno 更新と rebuild が必要です。URL と checksum を組で確認する必要があるため、[トラブルシューティングの手順](https://github.com/zawa356/sluicery/blob/main/docs/troubleshooting.md#yt-dlp%E6%9B%B4%E6%96%B0%E5%BE%8C%E3%81%AE%E3%82%B9%E3%83%A2%E3%83%BC%E3%82%AF%E3%83%86%E3%82%B9%E3%83%88%E3%81%A7deno%E6%A4%9C%E5%87%BA%E3%81%AB%E5%A4%B1%E6%95%97%E3%81%99%E3%82%8B) に従ってください。

