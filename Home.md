# sluicery Wiki

sluicery は、登録した動画・音楽の Playlist を定期的に確認し、新しい Item をローカルまたはネットワーク上の Storage へ保存する、単一管理者向けの自己ホスト型サーバーです。初回取得後は差分を追記していきます。

要件定義に沿った Phase 1〜20 の実装は完了しています。通常の Linux VM と `remote`（SMB）は検証済みですが、カーネル CIFS / NFS を使う `mount` Storage は実装済み・実機未検証です。

## まず読むページ

- 初めて導入する: [導入](Getting-Started) → [初期設定](First-Setup)
- 保存先を選ぶ: [保存先の設定](Storage-Setup)
- 日々の運用を整える: [スケジュール運用](Scheduling)
- 問題を調べる: [よくある質問](FAQ)

## 何ではないか

- 外部公開や複数ユーザーでの共同利用を目的としたサービスではありません。
- DRM 保護コンテンツを扱うものではありません。
- 配信元で削除・非公開化された Item に追従して、保存済みファイルを削除するものではありません。これは意図した設計です。
- Jellyfin / Navidrome との連携やトランスコードは、現在は実装されていません。

## 仕様とソースコード

Wiki は導入と運用のための読み物です。仕様の正は本体リポジトリの [`docs/`](https://github.com/zawa356/sluicery/tree/main/docs) にあります。

- [本体リポジトリ](https://github.com/zawa356/sluicery)
- [README](https://github.com/zawa356/sluicery/blob/main/README.md)
- [要件定義](https://github.com/zawa356/sluicery/blob/main/docs/%E8%A6%81%E4%BB%B6%E5%AE%9A%E7%BE%A9.md)
- [利用上の注意](https://github.com/zawa356/sluicery/blob/main/docs/legal.md)

