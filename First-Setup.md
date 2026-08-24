# 初期設定

最初は小さな Playlist と `local` Storage で1件だけ取得し、経路全体が動くことを確認するのが安全です。各画面の項目定義は [README](https://github.com/zawa356/sluicery#%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A) と本体の `docs/` を参照してください。

## 1. 管理者としてログインする

Web UI を開き、初期管理者でログインします。成功するとダッシュボードに yt-dlp、Staging、注意が必要な Item、Storage、直近の Run が表示されます。

うまくいかない場合は、ユーザー名・パスワードと `app` の起動ログを確認します。繰り返し失敗すると一時ロックされるため、連打せず [FAQ](FAQ) のログイン項目を確認してください。

## 2. Storage を登録する

上部メニューの「Storage」から作成します。初回は `local` を選び、`/mnt/media` 配下の相対パスを指定します。

保存すると、ファイルの最終配置先が登録されます。ここではメディアの移動や削除は起きません。

失敗する場合は、コンテナ内の `/mnt/media` から外れたパスを指定していないか、ホスト側の `MEDIA_ROOT` に `PUID` / `PGID` で書き込めるかを確認します。詳しくは [保存先の設定](Storage-Setup) を参照してください。

## 3. 接続テストを実行する

作成した Storage の編集画面で「4段階テストを実行」を押します。疎通、認証、一覧取得、書き込みの順に確認され、最後に空き容量が表示されます。

失敗した最初の段階が原因の切り分けになります。`local` では認証は「該当なし」です。書き込みだけ失敗する場合は、所有者・権限・空き容量を確認します。

<!-- TODO: スクリーンショット -->

## 4. Profile を作る

上部メニューの「Profile」から作成します。映像を保存するなら `video`、音声ファイルとして保存するなら `music` を選びます。最初は既定値を継承し、必要な項目だけ変えると原因を切り分けやすくなります。

Profile は取得・後処理のテンプレートです。同じ Profile を複数の Playlist で共有できます。保存できない場合は、自由引数に拒否対象のオプションがないか確認してください。詳しくは [Profile の作り方](Profile-Guide) を参照してください。

## 5. Playlist を登録する

「Playlist」から名前、フォルダ名、取得元 URL、種別を入力して作成します。初回確認では、負荷と待ち時間を抑えるため、少数の Item を持つ Playlist を使ってください。

保存すると Playlist が scheduler の管理対象になります。URL の内容をまだ取得するわけではありません。

登録できない場合は URL が HTTP(S) 形式か、フォルダ名が安全な文字列かを確認します。認証が必要な取得元でも、まず Cookie なしの少量試験を行います。

## 6. Profile と保存先を割り当てる

Playlist 詳細の「Profile割当」で、作成した Profile、Storage、subpath を選びます。

この割当によって、Playlist × Profile ごとの Target と保存先が決まります。割当がない Playlist は取得先を決められません。

一覧に候補が出ない場合は、Profile と Storage が作成済み・有効であることを確認します。ひとつの Playlist に複数 Profile を割り当てる場合の挙動は [Profile の作り方](Profile-Guide) を参照してください。

## 7. 手動で discover を実行する

Playlist 詳細の「discover」を押し、Run 画面で完了を待ちます。discover は Playlist の構成だけを読み取り、新しい Item と Target を DB に登録します。この時点ではメディア本体をダウンロードしません。

Playlist 詳細に Item / Target が現れれば成功です。何も現れない場合は Run のエラー、yt-dlp の状態、URL、外向き通信を確認します。空の取得結果では既存 Item を誤って `delisted` にしないため、差分適用を停止します。

## 8. 手動で download を実行する

discover が成功したら「download」を押します。Run と Playlist 詳細を確認し、まず1件が `downloaded` になり、Storage にファイルが作られることを確認します。

download は Staging で取得・検証・後処理を行ってから Storage へ配置します。`blocked` なら容量や HTTP 403 などの一時的な阻害要因、`unavailable` なら選択 format、`failed` なら Run の最終エラーを確認します。いきなり並列度を上げないでください。

## 9. スケジュールを設定する

手動確認が終わったら、Playlist 編集画面で個別 cron を設定するか、空欄のままグローバル既定を使います。「設定」画面では共通 cron、ジッター、download の実行可能時間帯を調整できます。

ダッシュボードまたは Playlist 詳細に次回予定が表示されれば設定完了です。予定がない場合は、Playlist が「有効」で「一時停止」になっていないか、cron 式が正しいかを確認してください。

[スケジュール運用](Scheduling) では、discover と download の分け方や cron の例を紹介しています。

