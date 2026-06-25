# Research: Member System MVP

## Technical Context

本專案是一個 SideProject 會員系統 MVP，目標是建立可維護、可擴充、可本地部署的會員管理基礎。技術選型以 Laravel 13、Filament 5.x、MySQL、Redis、Reverb、Docker compose、nginx + php-fpm 8.5 為主。核心重構方向採 OOM/OOP，避免把商業邏輯集中在 Controller、Filament Page 或表單回呼中。

目前只建立 Speckit 規格，不建立實際 Laravel 專案，不跑 `composer`、`artisan`、`phpunit` 或 `php -l`。

## Verified Version Baseline

- Laravel 官方文件目前指向 13.x。
- Filament 官方文件目前顯示 5.x。
- PHP 官方支援表顯示 8.5 初始釋出於 2025-11-20，Active Support Until 2027-12-31。

實作前仍需再次確認套件相容性，尤其是 Filament、Laravel Reverb、PHP 8.5 image 與 Docker base image。

## Decisions

### Decision 1: Laravel 13 as Application Framework

**Decision**: 使用 Laravel 13 作為主要後端框架。

**Rationale**: Laravel 生態成熟，適合快速建立會員、認證、後台、Queue、Cache、Event、Broadcasting 與資料庫操作。

**Alternatives Considered**

- 純 PHP：開發速度慢，缺少一致架構。
- Node.js 後端：可行，但與 Filament 後台目標不一致。
- 微服務：MVP 階段複雜度過高。

### Decision 2: Filament 5.x for Admin Panel

**Decision**: 使用 Filament 5.x 建立管理後台，實作前鎖定具體版本。

**Rationale**: Filament 適合 Laravel 後台 CRUD、表單、列表、篩選、Action、通知、Widget 與 Resource 管理，可快速支援會員、等級、點數、優惠券、獎勵與稽核紀錄管理。

**Alternatives Considered**

- 自製後台：可客製但成本較高。
- Laravel Nova：成熟但授權與成本需考量。
- 前後端分離後台：MVP 階段會增加 API 與前端維護成本。

### Decision 3: Public Member Frontend Uses Common Template Layout

**Decision**: 會員前台採常見會員中心公版設計。

**Rationale**: MVP 目標是驗證功能完整性，不是打造高客製視覺；公版布局可降低設計與實作成本。

**Alternatives Considered**

- 高度客製 UI：不符合 MVP 範圍。
- 完全依賴後台給會員使用：角色體驗不清楚，也不利於前台擴充。
- SPA 前端：可行，但初期成本較高。

### Decision 4: MySQL as Primary Persistent Store

**Decision**: 使用 MySQL 儲存會員、等級、點數、優惠券、獎勵、通知與稽核資料。

**Rationale**: 會員系統需要關聯式資料、一致性、交易、查詢與報表基礎；MySQL 適合 MVP 與一般部署環境。

**Alternatives Considered**

- PostgreSQL：功能完整，但本專案未特別需要其進階特性。
- SQLite：適合測試，但不適合作為目標部署資料庫。
- NoSQL：不利於點數流水與稽核資料一致性。

### Decision 5: Redis for Cache, Queue, and Temporary State

**Decision**: 使用 Redis 作為快取、Queue backend 或短期狀態儲存。

**Rationale**: 會員系統常見需求包含通知佇列、後台列表快取、登入節流、短期狀態與背景任務。Redis 可提升可擴充性。

**Alternatives Considered**

- 只用資料庫 Queue：簡單但效能與擴充性較弱。
- 不使用快取：MVP 可行，但不利於後續成長。
- Redis 儲存核心資料：不採用，核心資料需落在 MySQL。

### Decision 6: Reverb for Future Real-Time Notifications

**Decision**: 使用 Reverb 作為 Laravel 即時廣播基礎。

**Rationale**: MVP 可先以通知紀錄為主，Reverb 保留未來站內即時通知、後台事件提示、會員狀態更新的擴充能力。

**Alternatives Considered**

- 第三方 WebSocket 服務：部署依賴較高。
- 輪詢：簡單但效率較低。
- MVP 完全不規劃即時能力：會讓後續通知功能重構成本增加。

### Decision 7: nginx + PHP-FPM 8.5 Deployment Shape

**Decision**: 使用 nginx 作為 Web server，PHP-FPM 8.5 作為 PHP runtime。

**Rationale**: 這是 Laravel 常見部署拓樸，適合 Docker compose 本地環境與日後部署。

**Alternatives Considered**

- Apache + mod_php：可行但不符合目標拓樸。
- Laravel Octane：效能潛力高，但 MVP 階段引入額外複雜度。
- 單容器全部包入：簡單但不利於服務邊界與部署一致性。

### Decision 8: Docker Compose for Local Development

**Decision**: 使用 Docker compose 管理 nginx、php-fpm、MySQL、Redis、Reverb 等服務。

**Rationale**: 可降低本機環境差異，讓開發、測試、部署拓樸更一致。

**Alternatives Considered**

- 本機直接安裝 PHP/MySQL/Redis：環境漂移風險高。
- Kubernetes：MVP 階段過重。
- SaaS 資料庫與快取：初期成本與設定較高。

### Decision 9: OOM/OOP Core Design

**Decision**: 核心會員邏輯採物件導向設計，將會員、等級、點數、優惠券、獎勵與通知規則封裝在明確邊界中。

**Rationale**: 會員系統容易隨需求增加而膨脹；若規則散落在頁面、Controller 或 ORM callback，後續重構成本高。

**Alternatives Considered**

- 快速 CRUD 為主：初期快，但商業規則會難以測試。
- 全面 DDD：結構清楚但 MVP 可能過重。
- Service-only 架構：可行，但仍需避免服務變成大型程序腳本。

## MVP Assumptions

- 會員註冊第一版只支援 Email + 密碼，手機為選填 Profile 欄位。
- 點數第一版保留到期欄位，但不做複雜批次到期排程。
- 優惠券第一版支援會員帳戶內領取與使用狀態，不要求公開兌換碼。
- Reverb 第一版建立事件契約與服務邊界，不要求完整即時 UI。
- 後台權限第一版只分 `admin` 與 `super_admin`，保留擴充到細權限的界面。
