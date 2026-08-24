# 用語

ここでは画面やログを読むための意味だけを説明します。正式な定義は [要件定義 §2](https://github.com/zawa356/sluicery/blob/main/docs/%E8%A6%81%E4%BB%B6%E5%AE%9A%E7%BE%A9.md#2-%E7%94%A8%E8%AA%9E) を参照してください。

## Playlist

定期的に確認する取得元のまとまりです。URL、表示名、保存フォルダ名、スケジュール、missing 時の方針などを持ちます。

## Item

Playlist の中で見つかった個々の動画や音声です。source ID によって同じ Item を識別します。

## Profile

取得形式と後処理をまとめた再利用可能なテンプレートです。video や music として作り、複数 Playlist で共有できます。

## Target

ある Item を、ある Profile で取得する単位です。`pending`、`downloading`、`downloaded`、`blocked`、`missing` などの状態は主に Target に表示されます。

## Artifact

取得と後処理を終えて Storage に配置されたファイルの記録です。保存先や相対パス、Item との対応を持ちます。

## Storage

完成した Artifact の置き場所です。ホスト上の local や、rclone 経由の remote などがあります。選び方は [保存先の設定](Storage-Setup) を参照してください。

## Staging

ダウンロード、検証、後処理を行うローカルの一時領域です。ネットワーク Storage を使う場合も、完成するまでは Staging で処理します。

## Run

discover、download、整合性チェック、retention など、ひとまとまりの実行記録です。開始・終了状態、件数、エラー、進捗を調べる入口になります。

## Task

Run を worker が処理できる大きさに分けた作業単位です。通常は Run 画面から状態を確認します。

## discover

Playlist の構成を読み、新しい Item や配信元から見えなくなった Item を DB に反映する処理です。メディア本体はダウンロードしません。

## download

discover 済みの Target を Staging へ取得し、検証・後処理・Storage への配置まで進める処理です。

## delisted

以前は Playlist にあった Item が、現在の discover では見つからなかったという記録です。Artifact や実ファイルの削除を意味しません。

## blocked

容量不足や HTTP 403 など、原因が解消するまで待つべき状態です。直ちに通常リトライを繰り返さず、最終エラーを確認します。

## missing

DB に記録された Artifact の場所に実ファイルが見つからない状態です。移動・リネーム後なら relink や手動リンクで解消できる場合があります。

