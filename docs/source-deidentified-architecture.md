# 來源專案去識別化架構分析

## Source Scope

分析來源為本機既有系統，文件只抽象架構與會員系統可借鑑概念，不複製程式碼、路由、資料表命名、第三方整合或真實商業資料。

已觀察的入口：

- `routes/web.php`
- `routes/api.php`
- `composer.json`
- `app/Models`
- `app/Services`
- `app/GraphQL`
- `database/migrations`

## Architecture Observations

- 來源專案是 Laravel 9 專案，主要入口包含 web routes、api routes、GraphQL、Model、Service、Event、Listener、Observer。
- `routes/web.php` 偏 SPA / 前台入口，包含會員登入綁定、QRCode / Barcode 與管理頁入口。
- `routes/api.php` 偏外部 API，使用 middleware 保護會員、獎勵、優惠券與兌換相關操作。
- `app/Models` 是主要資料映射層，但大量沿用舊系統資料表與商務領域命名。
- `app/GraphQL` 承擔前台或後台查詢面，將會員資料、點數、優惠券、等級描述包成 read API。
- `Events`、`Listeners`、`Observers` 可抽象為狀態歷程與副作用處理模式。
- `Services` 內有輸入映射、訊息、個人化、預載與代碼產生等流程，適合在新專案重切為 application use case。

## Reusable Abstract Ideas

- 會員核心：抽象成 `Member`、`MemberProfile`、`MemberExternalAccount`、`ContactMethod`。
- 會員等級：抽象成 `MembershipTier`、`TierBenefit`、`TierRule`。
- 點數：抽象成 `PointLedger`、點數狀態與點數歷程，保留 append-only 與對帳概念。
- 優惠券：抽象成 `Coupon`、`MemberCoupon`、`CouponRedemption`，保留有效期、狀態、會員持有紀錄。
- 權限：保留 member、admin、api client 三類角色概念，但 endpoint 與 guard 設計需重寫。
- 報表：保留 read model 思路，但 MVP 先不導入 SQL view 報表。
- 事件：保留會員註冊、資料更新、點數變更、狀態變更事件。

## Must Not Copy

- 不複製真實商業名稱、舊資料庫 schema 名稱、舊表前綴、第三方專案命名。
- 不把手機、身分證字號、email、生日、外部平台識別碼、profile image、外部會員編號當可公開識別碼。
- QRCode / Barcode 不直接塞手機、Email 或外部會員編號；若未來需要，使用短效 token 或 opaque member code。
- 不原樣複製 header 分派 API；新專案使用明確路由或 command 名稱。
- 不直接搬舊平台整合、來源專案特定流程或舊 webservice permission。
- 舊報表 view 內含商業 DB/schema 名稱與商業規則，適合重寫，不適合複製。

## MVP Cut

### Keep In MVP

- 會員註冊與登入。
- 會員 Profile。
- 會員等級。
- 點數 ledger。
- 簡單優惠券與獎勵。
- 後台會員管理。
- AuditLog。
- 通知紀錄。

### Defer

- 外部平台選單與嵌入式頁面。
- 複雜 QRCode / Barcode。
- SQL view 報表。
- Redis 同步與複雜排程。
- 排程發券。
- 複雜多店鋪 / 多語系。
- 實際第三方登入與外部關係管理系統串接。

## New Project Direction

`memberSystem` 應是乾淨會員系統：

- 單一 Laravel 13 app。
- Filament 5.x 後台。
- 前台會員中心採常見公版 UI。
- Domain/Application/Infrastructure/Interface 分層。
- OOM/OOP 封裝核心商業規則。
- Docker compose 管理 nginx、php-fpm 8.5、MySQL、Redis、Reverb。
