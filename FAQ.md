# よくある質問

ここでは判断の入口だけを案内します。エラー別の詳しい対処は [トラブルシューティング](https://github.com/zawa356/sluicery/blob/main/docs/troubleshooting.md) を参照してください。

## 配信元で消えた動画がローカルに残っているのはなぜ？

意図した設計です。配信元の Playlist から見えなくなった Item は `delisted` として記録しますが、保存済みファイルは削除しません。誤判定や一時的な非公開化が手元のデータ損失につながらないよう、取得元と保存済みファイルを分けて扱っています。

## HTTP 403 が出る

まずアクセス頻度や並列度を上げず、時間を置いて少数で試します。「yt-dlp」画面で現在版とスモーク結果を確認し、Profile のフォーマット検査で format 不一致も切り分けます。

Deno はイメージに同梱されていますが、取得対象によっては Deno が正常でも Cookie なしで HTTP 403 になることがあります。それでも Cookie は常用せず、必要性を確認した Playlist だけで [Cookie を使う場合](Using-Cookies) の注意に従って有効化してください。

## Web UI にログインできない

- `.env` の `ADMIN_USERNAME` を確認する
- `ADMIN_PASSWORD` を空にした場合は、初回管理者を作成したときの `app` ログを確認する
- 短時間に繰り返し失敗した場合は、一時ロックの解除を待つ
- HTTPS のリバースプロキシ利用時は `AUTH_COOKIE_SECURE` とアクセス方法の組み合わせを確認する

既に DB に管理者がいる場合、`.env` の管理者値を変えてもそのユーザーは作り直されません。ログイン後の「設定」からパスワードを変更します。

## worker が何もしていないように見える

scheduler は `app` の中だけで動くため、worker に scheduler のログがないのは正常です。次の順に確認します。

1. Playlist が有効で、一時停止されていないか
2. Playlist 詳細に次回予定があるか
3. discover 済みの取得対象があるか
4. download の実行可能時間帯か
5. `docker compose ps` で両 worker が稼働しているか
6. Run が `skipped`、`blocked`、`failed` になっていないか

worker 関連設定を変更した場合は、両 worker を再起動してください。

## ダウンロードが `blocked` で止まっている

`blocked` は、空き容量不足、HTTP 403、一時的な外部要因など、今すぐ再試行すべきでない状態です。通常の失敗と違い、待って再試行する前提で記録されます。

Target の最終エラーと Run を確認し、容量不足なら空きを確保、HTTP 403 なら負荷を増やさず時間を置く、Storage 障害なら接続テストを行います。原因を解消してから明示的に再試行できます。

## Staging の容量が足りない

Staging にはダウンロード中のファイル、後処理中の元・処理後ファイル、中断後の再開用ファイルが置かれます。必要量は最大ファイルサイズと並列度だけでなく、中断分を調査する余裕も含めて見積もります。

ダッシュボードで使用率を確認し、まず不要な孤立ファイルの一覧と進行中 Task を調査します。再開に必要な中間ファイルを手当たり次第に削除しないでください。[デプロイ手順の容量見積もり](https://github.com/zawa356/sluicery/blob/main/docs/deployment.md#3-staging-%E5%AE%B9%E9%87%8F%E3%81%AE%E8%A6%8B%E7%A9%8D%E3%82%82%E3%82%8A%E6%96%B9) も参照してください。

## 同じ動画が複数のフォルダにある

Playlist × Profile ごとに独立した Target と保存先を持つため、同じ source ID を複数 Playlist や複数 Profile で取得すると、それぞれの割当先にファイルができます。映像版と音声版なら別成果物です。

同じ filesystem 内の完全な重複を hardlink で再利用する設定もありますが、既定では無効です。remote や別 filesystem では通常 copy になります。意図しない割当がないか Playlist 詳細を確認してください。

## ファイル名に `[xxxxx]` が付いているのはなぜ？

角括弧内は取得元の Item を識別する source ID です。ファイルを移動・リネームした後、整合性チェックが元の記録と結び直すために使います。

タイトル部分は変更できますが、`[<source_id>]` は拡張子の直前に残してください。消すと自動 relink できず、整合性レポートで手動リンクが必要になります。詳しくは [ファイル整理と relink](File-Management) を参照してください。

## Playlist を削除したらファイルも消える？

消えません。Playlist を無効化して関連レコードを保持する方法と、関連 DB レコードを削除する方法がありますが、どちらもメディアファイルを削除・移動しません。

保存済みファイルを削除する機能は [古いファイルの削除](Retention) で、別途 dry-run と明示確認が必要です。

## 複数の Profile を1つの Playlist に割り当てたい

Playlist 詳細の「Profile割当」で、Profile、Storage、subpath の組を追加します。割当ごとに独立した Target ができるため、たとえば同じ Item の video 版と music 版を別の場所へ保存できます。

取得回数、Staging 使用量、保存容量も増えるので、最初は1つずつ追加して手動 discover / download で確認してください。[Profile の作り方](Profile-Guide) も参照してください。

## Jellyfin / Navidrome と連携したい

Jellyfin / Navidrome の外部アダプタは未実装です。トランスコード機能もありません。

将来の連携に使える Hook の拡張点とコメント付き設定例はありますが、現在それだけでメディアサーバー更新が実行されるわけではありません。未実装の連携を有効化済みとみなさないでください。実装状況は [基本設計](https://github.com/zawa356/sluicery/blob/main/docs/%E5%9F%BA%E6%9C%AC%E8%A8%AD%E8%A8%88.md) を参照してください。

