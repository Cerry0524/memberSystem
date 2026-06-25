# Member System MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 建立會員系統 SideProject MVP，先完成規格與架構邊界，再進入 Laravel / Filament 實作。  
**Architecture:** 以 `.specify/memory/constitution.md` 的 MVP Architecture Constitution 為準。單一 Laravel 13 app 承載前台會員與 Filament 後台，並依 Interface / Application / Domain / Infrastructure 分層。  
**Tech Stack:** Docker compose、nginx、PHP-FPM 8.5、Laravel 13、Filament 5.x、MySQL、Redis、Reverb。

---

## Current Phase

目前只建立 Speckit 規格文件，不建立實際 Laravel 專案，不執行 PHP 指令。

所有 PHP 指令未來都必須在 Docker `php` 容器內執行，包括：

- `composer`
- `php artisan`
- `phpunit`
- `php -l`

## Architecture Boundaries

本節只保留 `001-member-system-mvp` 的讀取摘要；正式邊界以 `.specify/memory/constitution.md` 的 MVP Architecture Constitution 為準。

### Frontend Member Boundary

前台會員只負責自己的帳號與個人資料操作。不得讀取其他會員資料，也不得操作後台管理資源。

### Admin Boundary

後台管理由 Filament 提供。管理者可以依權限檢視、搜尋、更新會員狀態，但不應直接繞過 domain/application 層修改核心狀態。

### Domain / Application / Infrastructure / Interface

- Domain：會員狀態、會員資料規則、帳號狀態轉換、點數與優惠券不變條件。
- Application：註冊、登入、更新資料、停用會員、調整點數、領取優惠券等 use case。
- Infrastructure：資料庫、Redis、Email、Reverb、未來第三方 adapter。
- Interface：前台 HTTP API、Filament 後台頁面、事件訂閱入口。

## Phases

### Phase 0: Speckit Specification

- [x] 建立 `specs/001-member-system-mvp/spec.md`。
- [x] 建立 `specs/001-member-system-mvp/research.md`。
- [x] 建立 `specs/001-member-system-mvp/data-model.md`。
- [x] 建立 `specs/001-member-system-mvp/contracts/api.md`。
- [x] 建立 `specs/001-member-system-mvp/quickstart.md`。
- [x] 建立 `docker/README.md`。
- [x] 建立 `.specify/memory/constitution.md`。

### Phase 1: Base Project Scaffold

- [ ] 完成並驗證 `specs/000-base-environment`。
- [ ] 確認 Docker compose、Laravel 13、Filament 5.x、MySQL、Redis、Reverb baseline 已可用。
- [ ] 確認所有 PHP 指令仍只在 Docker `php` 容器內執行。
- [ ] 從已驗證的 base environment 進入會員 domain 實作。

### Phase 2: Core Domain Model

- [ ] 建立 Member、MemberProfile、MembershipTier、TierBenefit。
- [ ] 建立 PointLedger 與點數調整 use case。
- [ ] 建立 Coupon、MemberCoupon、Reward。
- [ ] 建立 Notification 與 AuditLog。
- [ ] 將狀態轉換與不可變條件放入 domain/application 物件。

### Phase 3: Member Frontend

- [ ] 註冊。
- [ ] 登入與登出。
- [ ] 忘記密碼與重設密碼。
- [ ] 會員中心首頁。
- [ ] 個人資料檢視與更新。
- [ ] 點數流水與優惠券列表。

### Phase 4: Filament Admin

- [ ] Admin 登入。
- [ ] Member Resource。
- [ ] MembershipTier Resource。
- [ ] PointLedger Resource。
- [ ] Coupon / Reward Resource。
- [ ] Notification / AuditLog Resource。
- [ ] Dashboard 指標。

### Phase 5: Events, Queue, Reverb

- [ ] 會員註冊事件。
- [ ] 會員資料更新事件。
- [ ] 點數調整事件。
- [ ] 會員狀態變更事件。
- [ ] 站內通知紀錄。
- [ ] Reverb 即時通知預留。

### Phase 6: Tests & Verification

- [ ] Unit tests：會員狀態、點數流水、優惠券狀態。
- [ ] Feature tests：註冊、登入、會員資料更新。
- [ ] Admin tests：Filament resource 權限與操作。
- [ ] Contract tests：API input/output 與權限規則。
- [ ] Docker verification：compose 啟動、php 容器內測試指令。

## Risks

- Laravel 13、Filament 5.x、PHP 8.5 的套件相容性需在實作前再次確認。
- 前台會員 guard 與後台 admin guard 必須清楚分離。
- Reverb 不應在 MVP 過早變成複雜即時 UI。
- Domain 規則不得外洩到 Controller、Filament Resource、Model observer。
- Docker port 需避開其他 SideProject。
