# 保存先の設定

Storage は完成したファイルの置き場所です。初回は `local`、ネットワーク共有へ保存する場合は特権を必要としない `remote`（rclone / SMB）を推奨します。方式ごとの仕様と安全境界は [Storage 設計](https://github.com/zawa356/sluicery/blob/main/docs/storage.md) を参照してください。

## local を使う

1. ホスト側で `.env` の `MEDIA_ROOT` を作成します。
2. `id -u` と `id -g` を確認し、`.env` の `PUID` / `PGID` と合わせます。
3. `MEDIA_ROOT` の所有者をその UID / GID に合わせます。
4. Web UI の「Storage」→「作成」で `local` を選びます。
5. path には `/mnt/media` 基準の相対パス、またはその配下の絶対パスを指定します。
6. 保存後に4段階テストを実行します。

ホスト上の `MEDIA_ROOT` は、コンテナ内では `/mnt/media` に見えます。コンテナから境界外へ書き込む設定は拒否されます。

書き込みテストだけ失敗する場合は、次を確認します。

- ホスト側ディレクトリが事前作成されているか
- 所有者と `PUID` / `PGID` が一致しているか
- 読み取り専用でマウントされていないか
- 空き容量や quota が不足していないか

## remote（SMB）を使う

1. 「Storage」→「作成」で `remote (SMB)` を選びます。
2. host、share、必要なら remote path と port を入力します。
3. user、domain、password を入力して保存します。
4. 4段階テストを実行します。

資格情報は保存後に平文表示されません。編集時に変更しない場合は資格情報欄を空欄のまま保存します。実装・実機検証済みの remote protocol は SMB です。別 protocol を対応済みとみなさないでください。

SMB 側では、指定ユーザーが share と remote path に対して一覧取得・作成・読み戻し・削除を行える必要があります。テスト用ファイルの後始末に失敗した場合は警告が表示されるため、表示された場所を確認してください。

## 4段階テストの読み方

テストは前の段階を通過してから次へ進みます。最初に失敗した段階から確認してください。

1. `connectivity`（疎通）: 保存先に到達できるか。失敗時は host、port、DNS、経路、サービス稼働を確認します。
2. `authentication`（認証）: 資格情報が受け入れられるか。失敗時は user、password、domain、共有側の権限を確認します。`local` では該当しません。
3. `listing`（一覧取得）: share と path を開いて一覧を取得できるか。失敗時は share 名、path、読み取り権限を確認します。
4. `write`（書き込み）: 一時ファイルを作成・読み戻し・削除できるか。失敗時は書き込み・削除権限、空き容量、quota を確認します。

空き容量が「取得不可」でも、backend が容量照会に対応していないだけの場合があります。段階別結果とエラー分類を先に確認してください。

<!-- TODO: スクリーンショット -->

## mount（CIFS / NFS）について

`mount` は Phase 19 で実装済みですが、実際の CIFS / NFS サーバーを使った mount、読み書き、再接続は未検証です。強い権限とホスト側の shared mount 設定が必要で、通常構成では UI に表示されません。

コンテナの隔離を大幅に弱め、強制終了時にホスト側へ mount が残る可能性があります。通常は `remote`（rclone / SMB）を選んでください。どうしても必要な場合だけ、[Storage 設計の mount 節](https://github.com/zawa356/sluicery/blob/main/docs/storage.md#mount%E3%82%AA%E3%83%97%E3%83%88%E3%82%A4%E3%83%B3%E9%9D%9E%E6%8E%A8%E5%A5%A8) と [デプロイ手順](https://github.com/zawa356/sluicery/blob/main/docs/deployment.md) を読み、未検証であることを理解して有効化してください。

