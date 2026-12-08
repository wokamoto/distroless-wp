# distroless-wp

## Overview
- Docker Compose stack for local WordPress development.
- WordPress core is placed under `/var/www/html/wp`, and mutable content is placed under `/var/www/html/content`.
- `php`, `webserver`, and `wp-cli` are custom multi-stage images that run on `gcr.io/distroless/static-debian13`.
- The stack includes `wp-cli`, phpMyAdmin, and Mailpit.

## Tech Stack
- Nginx (`bin/webserver/nginx/Dockerfile`)
- Apache HTTP Server (`bin/webserver/httpd/Dockerfile`)
- WordPress + PHP-FPM (`bin/wordpress/php83/Dockerfile`, `bin/wordpress/php84/Dockerfile`, `bin/wordpress/php85/Dockerfile`)
- MySQL (`bin/database/mysql80/Dockerfile` or `bin/database/mysql84/Dockerfile`)
- phpMyAdmin (`phpmyadmin`)
- Mailpit (`axllent/mailpit`)

## Key Paths
- `.env.sample`: template for environment variables, ports, and image selectors (copy to `.env`)
- `.env`: local environment settings (not tracked by git; create it from `.env.sample`)
- `Makefile`: helper targets to build local/Fargate app images
- `docker-compose.yml`: service definitions, mounts, and networking
- `www/wp-config.php`: WordPress runtime configuration (mounted to `/var/www/html/wp/wp-config.php`)
- `www/content`: host-mounted content (`languages`, `mu-plugins`, `plugins`, `themes`, `uploads`)
- `config/php/php.ini`: PHP configuration for `php` image and phpMyAdmin
- `config/nginx/nginx.conf`: top-level Nginx configuration copied into the image
- `config/nginx/conf.d/default.conf`: HTTP server rules and WordPress routing
- `config/nginx/conf.d/default-ssl.conf`: optional HTTPS server block template
- `config/httpd/httpd.conf`: Apache global configuration copied into the image when `WEBSERVER=httpd`
- `config/httpd/conf.d/default.conf`: Apache vhost rules and PHP-FPM proxy settings
- `config/initdb`: default path for DB initialization SQL/scripts mounted to `/docker-entrypoint-initdb.d`
- `bin/wordpress/cli/update-wordpress-languages.sh`: one-time language update script for `wp-cli`

## WordPress Layout (in Container)
```text
/var/www/html
├── index.php                # loads /wp/wp-blog-header.php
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

## Local Development (Docker)
1. Create `.env` from the sample (first run only): `cp .env.sample .env`
   - `.env` is listed in `.gitignore`; edit it for your environment (ports, passwords, auth salts) without committing it.
2. Start (first run, or after Dockerfile/config changes): `docker compose up -d --build`
3. Open:
   - `http://localhost:8080` (site)
   - `http://localhost:8080/wp/wp-admin` (WordPress admin)
   - `http://localhost:9080` (phpMyAdmin)
   - `http://localhost:19980` (Mailpit UI)
4. Stop: `docker compose stop`

To reset persistent named volumes (`dbdata`, `mailpitdata`):
- `docker compose down -v`
- `docker compose up -d --build`

Default ports in `.env.sample`:
- HTTP: `HOST_MACHINE_UNSECURE_HOST_PORT=8080`
- HTTPS: `HOST_MACHINE_SECURE_HOST_PORT=8443`
- phpMyAdmin HTTP/HTTPS: `HOST_MACHINE_PMA_PORT=9080`, `HOST_MACHINE_PMA_SECURE_PORT=9443`
- Mailpit UI: `HOST_MACHINE_MAILPIT_PORT=19980` (`mail:1025` is available only inside the Docker network)

Database access:
- The `database` service is exposed only inside the Compose network (`expose: 3306`).
- Use service name `database:3306` from other containers, or phpMyAdmin from the host.

### Build Images with Make
- Show available targets: `make`
- Build local app images (`DEPLOY_ENV=local`): `make build-local`
- Build Fargate app images (`DEPLOY_ENV=fargate`): `make build-fargate`
- Rebuild local images without cache: `make rebuild-local`
- Rebuild Fargate images without cache: `make rebuild-fargate`
- `build-local` uses tag suffix `-local`, `build-fargate` uses `-fargate`
- Example tags: `distroless-wp:wordpress-php84-local`, `distroless-wp:wordpress-php84-fargate`
- `build-*` targets build these app images: `php83`, `php84`, `php85`, `nginx`, `httpd`, `wp-cli`
- To limit variants: `make build-fargate PHP_VERSIONS="php84" WEBSERVERS="nginx"`
- To override suffixes: `make build-fargate IMAGE_TAG_SUFFIX_FARGATE=-ecs`
- `make` builds resolve `WP_VERSION=latest` to the newest release number via the WordPress.org API (e.g. `7.1.4`) and download that version from wordpress.org, because the `wordpress:php8.x-fpm-alpine` image can lag behind point releases. Precedence: `make ... WP_VERSION=x.y.z` > `WP_VERSION` in `.env` > latest.
- `make` builds run with `--pull` to refresh base images. To use only locally cached base images, pass `PULL=` (e.g. `make build-local PULL=`).
- Note: plain `docker compose up -d --build` with `WP_VERSION=latest` still copies WordPress from the `wordpress:php8.x-fpm-alpine` image; use `make` to get the newest point release.

### Push Images
- `-local` images go to Docker Hub, `-fargate` images go to Amazon ECR.
- Images are pushed to one repository with the same tags as the local images.
- Build the images first (`make build-local` / `make build-fargate`). If any target image is missing locally, the push stops before pushing anything.
- `PHP_VERSIONS` / `WEBSERVERS` narrow the pushed variants in the same way as the build targets.
- Tags are overwritten on every push (the ECR repository must allow mutable tags).

Docker Hub (`-local` images):
- Log in with an account that can push to the `DOCKERHUB_NAMESPACE` namespace: `docker login`
- Push: `make push-local`
- Example: `distroless-wp:wordpress-php84-local` → `dockerhubcolsis/distroless-wp:wordpress-php84-local`
- Override the destination with `DOCKERHUB_NAMESPACE=...` / `DOCKERHUB_REPOSITORY=...` (defaults: `dockerhubcolsis` / `distroless-wp`).

Amazon ECR (`-fargate` images):
- Prerequisites: AWS CLI with credentials that can push to ECR, and an existing ECR repository (e.g. `aws ecr create-repository --repository-name distroless-wp`).
- Log in: `make ecr-login ECR_REGISTRY=123456789012.dkr.ecr.ap-northeast-1.amazonaws.com`
- Push: `make push-fargate ECR_REGISTRY=123456789012.dkr.ecr.ap-northeast-1.amazonaws.com`
- Example: `distroless-wp:wordpress-php84-fargate` → `<ECR_REGISTRY>/distroless-wp:wordpress-php84-fargate`
- Change the repository name with `ECR_REPOSITORY=...` (default: `distroless-wp`). `AWS_REGION` is taken from `ECR_REGISTRY` and can be overridden.

### Run WP-CLI (via Docker Compose)
- Command format: `docker compose exec wp-cli wp <command>`
- Examples:
  - `docker compose exec wp-cli wp core version`
  - `docker compose exec wp-cli wp plugin list`
  - `docker compose exec wp-cli wp core update-db`
  - `docker compose exec -T wp-cli wp option get home`

### Image and Version Selection
- `PHPVERSION` selects the PHP image Dockerfile (`php83`, `php84`, `php85`), default: `php84`
- `DATABASE` selects the database Dockerfile (`mysql80`, `mysql84`), default: `mysql84`
- `WEBSERVER` selects the web server image Dockerfile (`httpd`, `nginx`), default: `nginx`
- `WP_VERSION` controls WordPress core source for the PHP build, default: `latest`
- `DEPLOY_ENV` switches image runtime tuning (`local` or `fargate`), default: `local`
- `IMAGE_TAG_SUFFIX` appends to image tags (default: empty, example: `-local`)
- After changing these values in `.env`, rebuild with `docker compose up -d --build`
- Container names are prefixed by `COMPOSE_PROJECT_NAME` (default: `wp`), so the web server is `${COMPOSE_PROJECT_NAME}-httpd` or `${COMPOSE_PROJECT_NAME}-nginx`
- For Fargate-compatible images, set `DEPLOY_ENV=fargate` before build.

### Mail Testing with Mailpit (FluentSMTP)
To send mail to the bundled Mailpit service from WordPress:
1. Activate `FluentSMTP`.
2. Configure SMTP settings:
   - Host: `mail`
   - Port: `1025`
   - Authentication: `disable`
   - Encryption: `none`
   - Auto TLS: `disable`

### HTTPS (optional)
- Put `cert.pem` and `cert-key.pem` in `config/ssl`.
- If using Nginx, uncomment the HTTPS server block in `config/nginx/conf.d/default-ssl.conf`.
- Access `https://localhost:8443`.

## Environment Notes
- `STAGE` controls WordPress debug-related constants in `www/wp-config.php` (`production` disables debug flags).
- `DEPLOY_ENV=fargate` applies these image-level settings:
  - Web server -> PHP-FPM upstream: `127.0.0.1:9000`
  - Nginx/Apache access and error logs: `STDOUT`/`STDERR`
  - PHP-FPM access and error logs: `STDOUT`/`STDERR`
- DB credentials and auth salts are injected through Compose environment variables.
- WordPress content is mounted from `${WP_CONTENT_DIR-./www/content}` (bind mount), while MySQL and Mailpit data are stored in named volumes (`dbdata`, `mailpitdata`).
- Log mount directories are configurable via `.env` (`NGINX_LOG_DIR`, `HTTPD_LOG_DIR`, `PHP_FPM_LOG_DIR`, `MYSQL_LOG_DIR`).
- Replace placeholder auth salts in `.env` before any non-local use.
- On startup, `wp-cli` runs language updates once and writes `/var/www/html/.wp-language-updated`.
