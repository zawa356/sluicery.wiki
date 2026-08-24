# スケジュール運用

sluicery は `app` 内の scheduler が Playlist ごとの予定を管理します。ホストの cron や systemd timer、worker 側への追加設定は不要です。挙動の詳細は [デプロイ手順の定期同期](https://github.com/zawa356/sluicery/blob/main/docs/deployment.md#%E5%AE%9A%E6%9C%9F%E5%90%8C%E6%9C%9F) を参照してください。

## discover と download を分ける

- discover: Playlist の構成を確認し、新しい Item を検出します。メディア本体は取得しません。
- download: 検出済み Target のメディアを Staging 経由で取得します。

分けることで、たとえば discover は数時間ごと、帯域とディスク I/O を使う download は夜間だけ、という運用ができます。検出頻度を上げても、download の並列度まで上げる必要はありません。

## cron 式の例

cron は「分 時 日 月 曜日」の5項目で、`.env` の `TZ` に従います。

```text
0 */6 * * *    6時間ごと
15 2 * * *     毎日 02:15
0 4 * * 0      毎週日曜 04:00
30 23 * * 1-5  平日 23:30
```

Playlist の cron を空欄にすると「設定」画面のグローバル既定を使います。入力後は Playlist 詳細またはダッシュボードで次回予定を確認してください。

## download の実行可能時間帯

「設定」の `schedule.download_window` で、自動 download を許可する時間帯を設定できます。日をまたぐ夜間帯も指定できます。時間帯外の自動 download は待機 Task を残さず、`skipped` Run として理由を記録します。

この制限は自動 download だけに適用されます。discover と明示的な手動 download は制限されません。

## ジッター

`schedule.jitter_minutes` は、予定を前後に少しずらして実行時刻を分散する設定です。複数 Playlist が同時刻に集中するのを避けられます。表示される次回予定にはジッターが反映されます。

時刻を厳密に固定したい場合は 0 にします。ジッターを増やす場合は、download の実行可能時間帯との関係も確認してください。

## 一時停止

Playlist 編集で「一時停止」を有効にすると、自動予定と Playlist 詳細の手動実行が停止します。URL や割当を残したまま、調査や Storage メンテナンスの間だけ止めたい場合に使います。

再開後に次回予定が表示されない場合は、「有効」もオンになっているか、cron が正しいか、`app` が稼働しているかを確認します。

## 設定反映の違い

- scheduler 関連の設定や Playlist の変更: `app` が60秒以内に反映します。通常は再起動不要です。
- worker の動作設定: worker プロセスが起動時に読むものがあるため、変更後に `worker-network` と `worker-compute` を再起動します。

```bash
docker compose restart worker-network worker-compute
```

worker が何もしていないように見えるときは [FAQ](FAQ) も参照してください。

