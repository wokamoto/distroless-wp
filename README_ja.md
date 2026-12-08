# distroless-wp

## 概要
- Docker Compose で動作するローカル WordPress 開発スタックです。
- WordPress コアは `/var/www/html/wp`、変更対象コンテンツは `/var/www/html/content` に配置されます。
- `php`、`webserver`、`wp-cli` は、`gcr.io/distroless/static-debian13` を実行イメージとして利用します。
- `wp-cli`、phpMyAdmin、Mailpit を同梱しています。

## 技術スタック
- Nginx（`bin/webserver/nginx/Dockerfile`）
- Apache HTTP Server（`bin/webserver/httpd/Dockerfile`）
- WordPress + PHP-FPM（`bin/wordpress/php83/Dockerfile` ほか）
- MySQL（`bin/database/mysql80/Dockerfile` または `bin/database/mysql84/Dockerfile`）
- phpMyAdmin（`phpmyadmin`）
- Mailpit（`axllent/mailpit`）

## 主要パス
- `.env.sample`: 環境変数、ポート、イメージ選択のテンプレートです（`.env` にコピーして使います）。
- `.env`: ローカル環境用の設定です（git 管理対象外。`.env.sample` から作成します）。
- `Makefile`: local/Fargate 向けアプリイメージのビルド補助ターゲットです。
- `docker-compose.yml`: サービス定義、マウント、ネットワークを定義します。
- `www/wp-config.php`: WordPress 実行時設定です（`/var/www/html/wp/wp-config.php` にマウントされます）。
- `www/content`: ホスト側コンテンツです（`languages` / `mu-plugins` / `plugins` / `themes` / `uploads`）。
- `config/php/php.ini`: `php` イメージおよび phpMyAdmin 用の PHP 設定です。
- `config/nginx/nginx.conf`: イメージへコピーされる Nginx 全体設定です。
- `config/nginx/conf.d/default.conf`: HTTP サーバー設定と WordPress ルーティングを定義します。
- `config/nginx/conf.d/default-ssl.conf`: 任意で使う HTTPS サーバーブロックの雛形です。
- `config/httpd/httpd.conf`: `WEBSERVER=httpd` の場合にイメージへコピーされる Apache 全体設定です。
- `config/httpd/conf.d/default.conf`: Apache の vhost 設定と PHP-FPM プロキシ設定です。
- `config/initdb`: DB 初期化 SQL/スクリプトを `/docker-entrypoint-initdb.d` にマウントする既定パスです。
- `bin/wordpress/cli/update-wordpress-languages.sh`: `wp-cli` で言語更新を1回実行するスクリプトです。

## WordPress ディレクトリ構成（コンテナ内）
```text
/var/www/html
├── index.php                # /wp/wp-blog-header.php を読み込み
├── assets
│   ├── languages
│   ├── mu-plugins
│   ├── plugins
│   ├── themes
│   └── uploads
└── wp
    ├── wp-admin
    ├── wp-includes
    ├── wp-config.php
    └── ...
```

## ローカル開発（Docker）
1. サンプルから `.env` を作成します（初回のみ）: `cp .env.sample .env`
   - `.env` は `.gitignore` に含まれています。ポート、パスワード、認証 Salt などは環境に合わせて編集し、コミットしないでください。
2. 起動します（初回、または Dockerfile/設定変更後）: `docker compose up -d --build`
3. アクセス:
   - `http://localhost:8080`（サイト）
   - `http://localhost:8080/wp/wp-admin`（WordPress 管理画面）
   - `http://localhost:9080`（phpMyAdmin）
   - `http://localhost:19980`（Mailpit UI）
4. 停止します: `docker compose stop`

永続 named volume（`dbdata`、`mailpitdata`）を初期化する場合は次を実行します。
- `docker compose down -v`
- `docker compose up -d --build`

`.env.sample` の既定ポートは次のとおりです。
- HTTP: `HOST_MACHINE_UNSECURE_HOST_PORT=8080`
- HTTPS: `HOST_MACHINE_SECURE_HOST_PORT=8443`
- phpMyAdmin HTTP/HTTPS: `HOST_MACHINE_PMA_PORT=9080`、`HOST_MACHINE_PMA_SECURE_PORT=9443`
- Mailpit UI: `HOST_MACHINE_MAILPIT_PORT=19980`（`mail:1025` は Docker ネットワーク内のみ利用可能）

データベース接続。
- `database` サービスは Compose 内部ネットワークのみ公開（`expose: 3306`）です。
- 他コンテナからは `database:3306` で接続し、ホストからは phpMyAdmin を利用します。

### Make でイメージをビルド
- 利用可能なターゲットを表示: `make`
- local 向けアプリイメージをビルド（`DEPLOY_ENV=local`）: `make build-local`
- Fargate 向けアプリイメージをビルド（`DEPLOY_ENV=fargate`）: `make build-fargate`
- local 向けをキャッシュなしで再ビルド: `make rebuild-local`
- Fargate 向けをキャッシュなしで再ビルド: `make rebuild-fargate`
- `build-local` はタグ接尾辞 `-local`、`build-fargate` は `-fargate` を使用します。
- タグ例: `distroless-wp:wordpress-php84-local`、`distroless-wp:wordpress-php84-fargate`
- `build-*` は次のアプリイメージをビルドします: `php83`, `php84`, `php85`, `nginx`, `httpd`, `wp-cli`
- 対象バリアントを絞る場合: `make build-fargate PHP_VERSIONS="php84" WEBSERVERS="nginx"`
- 接尾辞を上書きする場合: `make build-fargate IMAGE_TAG_SUFFIX_FARGATE=-ecs`
- `make` のビルドでは、`WP_VERSION=latest` を WordPress.org API で最新のバージョン番号（例: `7.1.4`）に解決し、そのバージョンを wordpress.org から取得します。`wordpress:php8.x-fpm-alpine` イメージはマイナーリリースへの追従が遅れることがあるためです。優先順位は `make ... WP_VERSION=x.y.z` > `.env` の `WP_VERSION` > latest です。
- `make` のビルドは `--pull` でベースイメージを取得し直します。ローカルのキャッシュだけで済ませる場合は `PULL=` を指定します（例: `make build-local PULL=`）。
- 補足: `WP_VERSION=latest` のまま `docker compose up -d --build` を直接実行した場合は、引き続き `wordpress:php8.x-fpm-alpine` イメージから WordPress をコピーします。最新のマイナーリリースを入れる場合は `make` を使用してください。

### イメージを push
- `-local` のイメージは Docker Hub に、`-fargate` のイメージは Amazon ECR に push します。
- 1つのリポジトリに、ローカルと同じタグで push します。
- 先に `make build-local` / `make build-fargate` でイメージをビルドしてください。対象イメージが1つでもローカルにない場合は、何も push せずに停止します。
- `PHP_VERSIONS` / `WEBSERVERS` で、ビルドと同じように push 対象を絞り込めます。
- push のたびにタグを上書きします（ECR リポジトリはタグの上書きを許可する設定（mutable）にしてください）。

Docker Hub（`-local` のイメージ）:
- `DOCKERHUB_NAMESPACE` に push できるアカウントでログインします: `docker login`
- push: `make push-local`
- 例: `distroless-wp:wordpress-php84-local` → `dockerhubcolsis/distroless-wp:wordpress-php84-local`
- push 先は `DOCKERHUB_NAMESPACE=...` / `DOCKERHUB_REPOSITORY=...` で変更できます（既定: `dockerhubcolsis` / `distroless-wp`）。

Amazon ECR（`-fargate` のイメージ）:
- 前提: ECR へ push できる認証情報を設定した AWS CLI と、作成済みの ECR リポジトリが必要です（例: `aws ecr create-repository --repository-name distroless-wp`）。
- ログイン: `make ecr-login ECR_REGISTRY=123456789012.dkr.ecr.ap-northeast-1.amazonaws.com`
- push: `make push-fargate ECR_REGISTRY=123456789012.dkr.ecr.ap-northeast-1.amazonaws.com`
- 例: `distroless-wp:wordpress-php84-fargate` → `<ECR_REGISTRY>/distroless-wp:wordpress-php84-fargate`
- リポジトリ名は `ECR_REPOSITORY=...` で変更できます（既定: `distroless-wp`）。`AWS_REGION` は `ECR_REGISTRY` から自動で取り出し、指定して上書きすることもできます。

### WP-CLI 実行手順（Docker Compose 経由）
- コマンド形式: `docker compose exec wp-cli wp <command>`
- 実行例:
  - `docker compose exec wp-cli wp core version`
  - `docker compose exec wp-cli wp plugin list`
  - `docker compose exec wp-cli wp core update-db`
  - `docker compose exec -T wp-cli wp option get home`

### イメージとバージョンの選択
- `PHPVERSION` は PHP イメージ Dockerfile を選択します（`php83`、`php84`、`php85`）。既定値は `php84` です。
- `DATABASE` は DB イメージ Dockerfile を選択します（`mysql80`、`mysql84`）。既定値は `mysql84` です。
- `WEBSERVER` は Web サーバーイメージ Dockerfile を選択します（`httpd`、`nginx`）。既定値は `nginx` です。
- `WP_VERSION` は PHP ビルド時の WordPress コア取得元を指定します。既定値は `latest` です。
- `DEPLOY_ENV` は実行環境向けのイメージ調整を切り替えます（`local` または `fargate`）。既定値は `local` です。
- `IMAGE_TAG_SUFFIX` はイメージタグ末尾に付与する文字列です（既定: 空文字、例: `-local`）。
- `.env` のこれらを変更した後は、`docker compose up -d --build` で再ビルドします。
- コンテナ名には `COMPOSE_PROJECT_NAME`（既定: `wp`）が接頭辞として付与されます。
- Web サーバーのコンテナ名は `${COMPOSE_PROJECT_NAME}-httpd` または `${COMPOSE_PROJECT_NAME}-nginx` になります。
- Fargate 対応イメージを作る場合は、ビルド前に `DEPLOY_ENV=fargate` を指定します。

### Mailpit を使ったメール送信テスト（FluentSMTP）
WordPress から同梱 Mailpit に送信する設定手順です。
1. `FluentSMTP` を有効化します。
2. SMTP は次の値で設定します。
   - Host: `mail`
   - Port: `1025`
   - Authentication: `disable`
   - Encryption: `none`
   - Auto TLS: `disable`

### HTTPS（任意）
- `config/ssl` に `cert.pem` と `cert-key.pem` を配置します。
- Nginx を使う場合は `config/nginx/conf.d/default-ssl.conf` の HTTPS サーバーブロックを有効化します。
- `https://localhost:8443` にアクセスします。

## 環境変数メモ
- `STAGE` に応じて `www/wp-config.php` のデバッグ系定数が切り替わります（`production` で無効化されます）。
- `DEPLOY_ENV=fargate` のとき、イメージ内設定は次の値に切り替わります。
  - Web サーバー -> PHP-FPM の upstream: `127.0.0.1:9000`
  - Nginx/Apache の access/error ログ: `STDOUT`/`STDERR`
  - PHP-FPM の access/error ログ: `STDOUT`/`STDERR`
- DB 認証情報と Salt は Compose 環境変数として注入されます。
- WordPress コンテンツは `${WP_CONTENT_DIR-./www/content}` の bind mount で保持されます。
- MySQL と Mailpit のデータは named volume（`dbdata`、`mailpitdata`）に保存されます。
- ログのマウント先は `.env` で変更できます（`NGINX_LOG_DIR`、`HTTPD_LOG_DIR`、`PHP_FPM_LOG_DIR`、`MYSQL_LOG_DIR`）。
- ローカル以外で利用する場合は `.env` の Salt プレースホルダーを置き換えてください。
- `wp-cli` 起動時に言語更新を1回実行し、`/var/www/html/.wp-language-updated` を作成します。
