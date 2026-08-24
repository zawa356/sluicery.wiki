# 導入

このページでは、sluicery を起動して管理画面へログインするまでを案内します。設定値の全項目や環境別の注意点は [デプロイ手順](https://github.com/zawa356/sluicery/blob/main/docs/deployment.md) を参照してください。

## 前提条件

- Linux x86_64、cgroup v2
- Docker Engine と Docker Compose v2
- 外向き HTTPS 通信
- Web UI 用の空きポート（既定は 8080）
- メディアと Staging に十分なディスク容量

Docker のストレージドライバは `overlay2` を推奨します。対応環境と検証状況は [README](https://github.com/zawa356/sluicery#%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6) で確認できます。

## 先につまずきやすい点

### `MEDIA_ROOT` は起動前に作る

既定の保存先は `/mnt/media` です。Docker にディレクトリを作らせると root 所有になり、設定した `PUID` / `PGID` で書き込めず起動に失敗することがあります。`.env` で別の場所を指定する場合も、そのディレクトリを先に作り、運用ユーザーが書き込める所有者・権限にしてください。

### `SECRET_KEY` は生成後に別保管する

`SECRET_KEY` は Storage の資格情報や Playlist の Cookie を暗号化する鍵です。未設定なら起動しません。紛失・変更すると保存済みの秘密情報を復号できず、バックアップも復元できません。バックアップには鍵自体が入らないため、アーカイブとは別の安全な場所に保管してください。

## インストール

```bash
git clone https://github.com/zawa356/sluicery.git sluicery
cd sluicery
cp .env.example .env

docker run --rm python:3.12-slim sh -c \
  "pip install -q --root-user-action=ignore cryptography && python3 -c \
  'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())'"
```

表示された鍵を `.env` の `SECRET_KEY` に設定します。続けて `PUID`、`PGID`、`MEDIA_ROOT`、必要なら管理者名と初期パスワードを編集します。

```bash
$EDITOR .env

mkdir -p /mnt/media
sudo chown "$(id -u)":"$(id -g)" /mnt/media

docker compose up -d --build
```

`MEDIA_ROOT` を変更した場合は、`mkdir` と `chown` のパスも同じ値に置き換えてください。

## 起動確認

```bash
curl http://localhost:8080/healthz
docker compose exec app python3 -m sluicery.cli ytdlp status
```

health check が成功し、yt-dlp が `ready` になれば起動完了です。初回の yt-dlp 導入には数秒〜数十秒かかる場合があります。

## 初回ログイン

ブラウザで `http://localhost:8080/` を開き、`.env` の管理者情報でログインします。`ADMIN_PASSWORD` を空にした場合は、管理者を初めて作成した起動ログにランダムな初期パスワードが一度だけ表示されます。

```bash
docker compose logs app
```

ログインできたら [初期設定](First-Setup) へ進んでください。

<!-- TODO: スクリーンショット -->

## 起動できないとき

- `MEDIA_ROOT` の書き込みエラー: 所有者と `.env` の `PUID` / `PGID` を確認する
- `SECRET_KEY` のエラー: 空欄、余分な引用符、コピー時の改行を確認する
- 画面を開けない: `docker compose ps`、`docker compose logs app`、`HTTP_PORT` を確認する

既知の事例は [トラブルシューティング](https://github.com/zawa356/sluicery/blob/main/docs/troubleshooting.md) にまとめています。

