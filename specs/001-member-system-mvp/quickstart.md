# Member System MVP Quickstart

## Current Stage

目前只建立 Speckit 規格文件，不建立實際 Laravel 專案，不執行 `composer`，不執行 `artisan`，不執行任何 PHP 指令。

建立實際 Laravel 專案時，才開始執行 Docker 與 PHP 相關指令。

## Expected Local Development Flow

### 1. 啟動 Docker Compose

預期使用 Docker compose 啟動以下服務：

- `nginx`
- `php`
- `mysql`
- `redis`
- `reverb`

啟動服務：

```bash
docker compose up -d
```

檢查服務狀態：

```bash
docker compose ps
```

### 2. 進入 PHP 容器

所有 PHP 指令都必須在 `php` 容器內執行。

```bash
docker compose exec php bash
```

進入容器後，切換到 Laravel 專案目錄：

```bash
cd /var/www/html
```

若未來專案放在子目錄，需依實際 compose volume 與容器路徑調整。

### 3. 建立 Laravel 專案

只有在正式開始建立實際 Laravel 專案時，才執行 Composer。

```bash
composer create-project laravel/laravel .
```

確認 Laravel 版本符合 Laravel 13 預期。

### 4. 設定環境變數

預期設定項目：

- App name
- App URL
- Database connection
- Redis connection
- Queue connection
- Cache driver
- Session driver
- Mail driver
- Reverb 設定
- Filament 後台路徑與 domain 設定

`.env` 應依 Docker compose service name 設定，例如 database host 使用 `mysql`，Redis host 使用 `redis`。

### 5. 安裝 Filament

只有在 Laravel 專案建立完成後，才安裝 Filament。

所有指令仍須在 `php` 容器內執行。

```bash
composer require filament/filament
php artisan filament:install
```

實際指令需以當時最新版 Filament 官方文件為準。

### 6. 執行 Migration

所有 artisan 指令都在 `php` 容器內執行。

```bash
php artisan migrate
```

### 7. 建立後台管理員

可依 Filament 官方建議建立 admin user。

```bash
php artisan make:filament-user
```

實際指令需以當時最新版 Filament 官方文件為準。

### 8. 啟動前台與後台

預期入口：

- 前台會員系統：`http://localhost`
- 後台管理：`http://localhost/admin`

實際 port 依 Docker compose 設定為準。

### 9. Queue / Redis / Reverb

MVP 階段 Redis 可用於：

- cache
- session
- queue
- rate limit

Reverb 可預留給：

- 後台會員狀態變更通知
- 會員註冊事件通知
- 系統活動事件推播

若需要 worker，預期仍在 `php` 容器內執行：

```bash
php artisan queue:work
```

若需要 Reverb server，預期仍在 `php` 容器內執行：

```bash
php artisan reverb:start
```

實際啟動方式需依 Laravel 13 與 Reverb 版本文件確認。

## Testing

所有測試都必須在 `php` 容器內執行。

```bash
php artisan test
```

或：

```bash
vendor/bin/phpunit
```

不可在本機直接執行 PHP 測試指令。

## Docker Commands

啟動：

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

重啟 PHP 容器：

```bash
docker compose restart php
```

查看 log：

```bash
docker compose logs -f nginx
docker compose logs -f php
docker compose logs -f mysql
docker compose logs -f redis
docker compose logs -f reverb
```

## Important Rules

- 目前只建立規格文件。
- 不在規格階段執行 PHP 指令。
- 不在本機直接執行 PHP 指令。
- `composer`、`artisan`、`phpunit`、`php -l` 一律只在 `php` 容器內執行。
- 實際 Laravel 專案建立時，才開始安裝 Laravel、Filament 與相關套件。
