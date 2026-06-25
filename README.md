# memberSystem

SideProject 會員系統規格工作區。

目前狀態：只建立 Speckit 規格文件，不建立 Laravel 專案，不執行 `composer`、`artisan`、`phpunit` 或 `php -l`。

## 目標

- 以去識別化方式抽象參考既有系統的會員、點數、優惠券、後台管理與事件紀錄概念。
- 建立一般會員系統 MVP，而不是來源專案特定情境或舊商務系統。
- 技術方向採 Laravel 13、Filament 5.x、PHP-FPM 8.5、nginx、MySQL、Redis、Reverb、Docker compose。
- 核心重構採 OOM/OOP 物件導向設計，避免把商業規則散落在 Controller、Filament Resource 或 Eloquent callback。
- UI 採常見會員系統公版形態，以清楚、穩定、可維護為優先。

## 規格文件

- `specs/000-base-environment/spec.md`
- `specs/000-base-environment/research.md`
- `specs/000-base-environment/plan.md`
- `specs/000-base-environment/quickstart.md`
- `specs/001-member-system-mvp/spec.md`
- `specs/001-member-system-mvp/research.md`
- `specs/001-member-system-mvp/data-model.md`
- `specs/001-member-system-mvp/plan.md`
- `specs/001-member-system-mvp/quickstart.md`
- `specs/001-member-system-mvp/contracts/api.md`
- `docs/source-deidentified-architecture.md`
- `docker/README.md`
- `.specify/memory/constitution.md`

## 執行規則

所有 PHP 指令未來都必須在 Docker `php` 容器內執行。

```bash
docker compose exec php bash
cd /var/www/html
```

目前文件階段不跑 PHP 指令。
