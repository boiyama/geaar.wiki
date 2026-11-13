# geaar のセットアップ

geaar を新しい Linux 環境に入れる手順。読み手はエージェント。上から順に進め、各ステップの「確認」が通ってから次へ進む。

## 終わりの条件

- `systemctl --user is-active geaar` が `active` を返す
- `journalctl --user -u geaar` に `として動きます` と `待ち受け中` が出ている
- 対象リポジトリのコメントに、App の名前（`<slug>[bot]`）で返信が付く

## 人に頼むこと

エージェントにはできない。人に頼み、終わるまで待つ。

- H1. GitHub App を作り、使いたいリポジトリにインストールする（設定は下の表）。インストールしたリポジトリすべてが対象になる。動くのは private のリポジトリだけ
- H2. App の秘密鍵（`.pem`）を作り、VM に置く
- H3. `http://127.0.0.1:8787/webhook` に届く公開 URL を用意し、App の Webhook URL と Secret に入れる
- H4. VM で `claude` にログインする。または `claude setup-token` で長期トークンを作り、手順 3 の `env` に入れてもらう

| App の設定 | 値 |
|---|---|
| Where can this GitHub App be installed? | Only on this account |
| Repository permissions | Contents、Issues、Pull requests：Read and write（Metadata：Read-only は自動で付く） |
| 付けない権限 | Workflows |
| Subscribe to events | Issues、Issue comment、Pull request、Pull request review |
| Webhook URL | `https://<公開ホスト>/webhook` |

## 人から受け取る値

| 名前 | 中身 |
|---|---|
| `APP_ID` | App の ID（数字） |
| `WEBHOOK_SECRET` | App の Webhook の Secret |
| 秘密鍵 | `-----BEGIN RSA PRIVATE KEY-----` で始まるファイル |

`WEBHOOK_SECRET`、秘密鍵、Claude のトークンの中身は、ログ、チャット、コマンドの引数に出さない。

## 手順

### 1. 前提

```sh
uname -m                          # x86_64 か aarch64
command -v git curl claude        # 3 つとも見つかること
systemctl --user show-environment >/dev/null && echo systemd-user-ok
```

足りないものは入れる。対象リポジトリの `/go` で使う道具（ビルドやテストのコマンド。mise を使うリポジトリなら mise と、`mise.toml` のツール）も入れる。geaar はサービスの PATH（`~/.local/share/mise/shims`、`~/.local/bin`、`/usr/local/bin`、`/usr/bin`、`/bin`）でそれらを探す。リポジトリに要る道具がなければ、エージェントが mise と言語のパッケージマネージャーで入れる（普段の返信でも `/go` でも）。そのため mise は入れておく。

Web の画面を `/go` で確かめるためのブラウザも入れておく（エージェントは Playwright でスクショを撮って見る）。OS のライブラリとフォントは sudo が要り、`/go` からは入れないので、ここで入れる。

```sh
sudo apt-get install -y fonts-noto-cjk
node_bin=$(mise exec node@lts -- sh -c 'dirname "$(command -v node)"')
sudo env PATH="$node_bin:$PATH" npx -y playwright install-deps chromium webkit
mise exec node@lts -- npx -y playwright install chromium webkit
```

確認：`cd "$(mktemp -d)" && mise exec node@lts -- npx -y playwright screenshot --browser webkit "data:text/html,<meta charset=utf-8><p>日本語</p>" ok.png` が成功する（`chromium` でも同じ）

### 2. バイナリ

```sh
target=$(uname -m)-unknown-linux-musl
base=https://github.com/boiyama/geaar/releases/latest/download
cd "$(mktemp -d)"
curl -fsSLO "$base/geaar-$target.tar.gz" -O "$base/geaar-$target.tar.gz.sha256"
sha256sum -c "geaar-$target.tar.gz.sha256" && tar -xzf "geaar-$target.tar.gz"
install -Dm 755 geaar ~/.local/bin/geaar
```

確認：`~/.local/bin/geaar --version` が `geaar <バージョン>` を返す

### 3. 秘密鍵と設定

```sh
install -d -m 700 ~/.config/geaar
# 秘密鍵を ~/.config/geaar/app.pem に置き、chmod 600 する
```

`~/.config/geaar/env`（600）：

```sh
GEAAR_WEBHOOK_SECRET=<WEBHOOK_SECRET>
GEAAR_APP_ID=<APP_ID>
```

H4 で長期トークンを使うときは、人に次の 1 行を足してもらう。

```sh
CLAUDE_CODE_OAUTH_TOKEN=<トークン>
```

`env` には、geaar の設定のほかに、エージェントの認証や、対象リポジトリの道具が使う変数も書ける。書いた変数は、geaar から動くコマンド（エージェントや、`/go` のビルドやテスト）すべてに渡る。

確認：
- `head -1 ~/.config/geaar/app.pem` が `-----BEGIN RSA PRIVATE KEY-----` を返す
- `sed 's/=.*//' ~/.config/geaar/env` の結果に `GEAAR_WEBHOOK_SECRET` と `GEAAR_APP_ID` が含まれる（値は表示しない）

### 4. 起動

```sh
~/.local/bin/geaar install
systemctl --user daemon-reload
systemctl --user enable --now geaar
loginctl enable-linger "$USER"
```

確認：「終わりの条件」の 1 と 2

### 5. 動作確認

人に、対象リポジトリの issue にコメントしてもらい、「終わりの条件」の 3 を確かめる。

## うまくいかないとき

| ログ | 原因と対処 |
|---|---|
| `環境変数 GEAAR_… が設定されていません` | `env` の変数名か値の書き漏れ |
| `PKCS#8 の秘密鍵には対応していません` / `RSA の秘密鍵の PEM ではありません` | GitHub の App の画面で作った鍵ではない。H2 をやり直す |
| `GitHub App の情報を GitHub から取得できません`（30 秒おきに出る） | `APP_ID` の誤り、App をどこにもインストールしていない（`App のインストールがありません` が続く）、またはネットワーク |
| `署名が一致しないリクエストを拒否` | `WEBHOOK_SECRET` が App の Secret と違う |
| `Failed to connect to bus`（`systemctl --user` で） | ssh でコマンドを 1 回ずつ送ると出る。先に `export XDG_RUNTIME_DIR=/run/user/$(id -u)` |
| `待ち受け中` のあと、コメントしても何もログに出ない | 公開 URL か App の Webhook URL の誤り、または App の Webhook が Active でない |
