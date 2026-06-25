# Docker Compose 服務設計說明

## Current Stage

本文件只描述 Docker compose 服務設計，不產生實際 `docker-compose.yml`。

目前只建立 Speckit 規格文件，不建立 Laravel 專案，不執行 `composer`，不執行 `artisan`，不執行 PHP 指令。

所有 PHP 指令未來都必須在 `php` 容器內執行。

基礎環境的正式規格以 `specs/000-base-environment/` 為準；本文件保留為 Docker 服務設計說明。

## Services

預期服務：

- `nginx`
- `php`
- `mysql`
- `redis`
- `reverb`

## nginx

用途：

- 作為 HTTP 入口。
- 將 PHP 請求轉發給 `php` service 的 PHP-FPM。
- 提供 Laravel public 目錄靜態檔案。
- 作為前台會員與後台 Filament 的共同入口。

注意事項：

- Nginx 設定需避免錯誤 fallback 造成 redirect loop。
- `try_files` 規則需符合 Laravel 前端控制器模式。
- 若後台使用 `/admin`，應交由 Laravel / Filament 處理，不應由 Nginx 硬切不同 app。

## php

用途：

- 執行 PHP-FPM 8.5。
- 承載 Laravel 13 應用程式。
- 執行所有 PHP 相關 CLI 指令。

重要規則：

- 所有 PHP 指令一律在 `php` 容器內執行。
- 不在本機直接執行 `composer`。
- 不在本機直接執行 `php artisan`。
- 不在本機直接執行 `phpunit`。
- 不在本機直接執行 `php -l`。

預期容器路徑：

- Laravel 專案根目錄：`/var/www/html`

## mysql

用途：

- 作為 Laravel 主要資料庫。
- 儲存會員、管理員、權限、點數、優惠券、通知、操作紀錄等資料。

注意事項：

- 本機開發需使用 volume 保存資料。
- service name 可作為 Laravel `.env` 的 database host。
- migration 只能透過 `php` 容器內 artisan 執行。

## redis

用途：

- cache
- session
- queue
- rate limit
- broadcast metadata 預留

注意事項：

- Redis 不應作為唯一永久資料來源。
- 重要會員資料仍以 MySQL 為主。
- 若使用 Redis session，需確認 session lifetime 與清除策略。

## reverb

用途：

- Laravel Reverb 即時事件服務。
- MVP 階段以預留與基礎通知為主，不做過度複雜化。

預期用途：

- 後台即時提示新會員註冊。
- 後台即時提示會員狀態變更。
- 未來會員通知中心預留。

## Network

所有服務預期在同一個 Docker compose network 內互通。

Laravel `.env` 內部 host 預期使用 service name：

- DB host：`mysql`
- Redis host：`redis`
- Reverb host：依 compose service name 與實際設定決定

## Volume

預期 volume 類型：

- Laravel 專案程式碼掛載到 `php` 與 `nginx`。
- MySQL data volume 保存資料庫。
- Redis data volume 可依需求設定。
- Composer cache 可選擇性掛載以加速安裝。

## Port

注意事項：

- 若本機已有其他 SideProject，需避免 port 衝突。
- 實作 compose 前應先確認目前 Docker 全域 port 使用狀態。
- 本文件不指定固定 port，實作時再依本機環境決定。

## Local Operation Rules

啟動服務：

```bash
docker compose up -d
```

查看服務：

```bash
docker compose ps
```

進入 PHP 容器：

```bash
docker compose exec php bash
```

在容器內進入 Laravel 專案：

```bash
cd /var/www/html
```

PHP 相關指令只能在容器內執行，例如：

```bash
composer install
php artisan migrate
php artisan test
php artisan queue:work
```

## Project Creation Timing

目前不建立實際 Laravel 專案。

建立實際 Laravel 專案時，才執行：

- `composer create-project`
- Filament 安裝
- Laravel migration
- admin user 建立
- queue / Reverb / scheduler 設定

## Design Goals

- 本機環境可重建。
- PHP runtime 與本機隔離。
- 前台會員與後台管理共用同一 Laravel app。
- MySQL 負責永久資料。
- Redis 負責快取、session、queue、rate limit。
- Reverb 預留即時事件能力。
- Compose 設計保持簡單，不為 MVP 過度抽象化。
