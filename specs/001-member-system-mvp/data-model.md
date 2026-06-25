# Data Model: Member System MVP

## Overview

本資料模型描述會員系統 MVP 的概念模型，不限定資料表名稱或 ORM 實作方式。核心目標是支援註冊登入、會員資料、會員等級、點數流水、優惠券、獎勵、通知紀錄、後台管理與稽核紀錄。

模型命名刻意去識別化，不保留來源專案特定業務、第三方平台、舊表前綴、外部商務系統或商業資料命名。

## Entity: Member

代表前台會員帳號。

**Fields**

- `id`: 唯一識別。
- `email`: Email，需唯一。
- `password_hash`: 密碼雜湊。
- `status`: 會員狀態，例如 `active`、`inactive`、`locked`。
- `membership_tier_id`: 目前會員等級。
- `points_balance`: 目前點數餘額，可由流水對帳。
- `registered_at`: 註冊時間。
- `last_login_at`: 最近登入時間。
- `created_at`, `updated_at`: 建立與更新時間。

**Relationships**

- Member has one MemberProfile.
- Member belongs to MembershipTier.
- Member has many MemberExternalAccounts.
- Member has many PointLedger records.
- Member has many MemberCoupons.
- Member has many Notifications.
- Member has many AuditLogs as target.

## Entity: MemberProfile

代表會員個人資料。

**Fields**

- `id`: 唯一識別。
- `member_id`: 所屬會員。
- `display_name`: 顯示名稱。
- `full_name`: 真實姓名，選用。
- `phone`: 電話，選用。
- `birthday`: 生日，選用。
- `gender`: 性別，選用。
- `address_summary`: 地址摘要，選用，不存放非必要完整敏感資訊。
- `marketing_opt_in`: 是否同意行銷通知。
- `created_at`, `updated_at`: 建立與更新時間。

**Relationships**

- MemberProfile belongs to Member.

## Entity: MemberExternalAccount

代表未來可擴充的外部身分綁定，但 MVP 不接真實第三方登入。

**Fields**

- `id`: 唯一識別。
- `member_id`: 所屬會員。
- `provider`: 外部提供者代碼，例如 `demo_provider`。
- `external_subject`: 去識別化外部識別碼，不可存真實平台 user id。
- `linked_at`: 綁定時間。
- `created_at`, `updated_at`: 建立與更新時間。

**Relationships**

- MemberExternalAccount belongs to Member.

## Entity: MembershipTier

代表會員等級。

**Fields**

- `id`: 唯一識別。
- `name`: 等級名稱。
- `code`: 等級代碼。
- `rank`: 等級排序。
- `description`: 等級說明。
- `qualification_summary`: 升級或維持條件摘要。
- `is_active`: 是否啟用。
- `created_at`, `updated_at`: 建立與更新時間。

**Relationships**

- MembershipTier has many Members.
- MembershipTier has many TierBenefits.

## Entity: TierBenefit

代表會員等級權益。

**Fields**

- `id`: 唯一識別。
- `membership_tier_id`: 所屬會員等級。
- `name`: 權益名稱。
- `description`: 權益說明。
- `benefit_type`: 權益類型，例如 `points_multiplier`、`coupon_access`、`display_only`。
- `value`: 權益值，選用。
- `is_active`: 是否啟用。
- `created_at`, `updated_at`: 建立與更新時間。

**Relationships**

- TierBenefit belongs to MembershipTier.

## Entity: PointLedger

代表點數流水，不只代表目前餘額。

**Fields**

- `id`: 唯一識別。
- `member_id`: 所屬會員。
- `type`: 流水類型，例如 `earn`、`redeem`、`adjust`、`expire`、`reverse`。
- `points`: 點數變動值，可正可負。
- `balance_after`: 異動後餘額。
- `reason`: 異動原因。
- `reference_type`: 來源類型，例如 `reward`、`coupon`、`admin_adjustment`。
- `reference_id`: 來源識別。
- `expires_at`: 點數到期時間，選用。
- `created_by_admin_user_id`: 後台操作者，選用。
- `created_at`: 建立時間。

**Relationships**

- PointLedger belongs to Member.
- PointLedger optionally belongs to AdminUser as creator.

## Entity: Reward

代表可兌換或可發放的獎勵。

**Fields**

- `id`: 唯一識別。
- `name`: 獎勵名稱。
- `description`: 獎勵說明。
- `points_required`: 兌換所需點數，選用。
- `stock_quantity`: 庫存數量，選用。
- `status`: 狀態，例如 `draft`、`active`、`inactive`、`archived`。
- `starts_at`: 開始時間。
- `ends_at`: 結束時間。
- `created_at`, `updated_at`: 建立與更新時間。

**Relationships**

- Reward may generate PointLedger records.
- Reward may be associated with Coupons.

## Entity: Coupon

代表優惠券或會員可用權益。

**Fields**

- `id`: 唯一識別。
- `name`: 優惠券名稱。
- `description`: 優惠券說明。
- `discount_type`: 折扣類型，例如 `fixed`、`percentage`、`custom`。
- `discount_value`: 折扣值，選用。
- `usage_limit`: 總使用限制，選用。
- `per_member_limit`: 單會員限制，選用。
- `status`: 狀態，例如 `draft`、`active`、`inactive`、`expired`。
- `starts_at`: 開始時間。
- `ends_at`: 結束時間。
- `created_at`, `updated_at`: 建立與更新時間。

**Relationships**

- Coupon can be assigned to many Members through MemberCoupon.

## Entity: MemberCoupon

代表會員持有或使用優惠券的狀態紀錄。

**Fields**

- `id`: 唯一識別。
- `member_id`: 所屬會員。
- `coupon_id`: 所屬優惠券。
- `status`: 狀態，例如 `available`、`used`、`expired`、`revoked`。
- `claimed_at`: 領取時間。
- `used_at`: 使用時間，選用。
- `expires_at`: 到期時間。
- `created_at`, `updated_at`: 建立與更新時間。

**Relationships**

- MemberCoupon belongs to Member.
- MemberCoupon belongs to Coupon.

## Entity: Notification

代表站內通知或未來外部通知的紀錄。

**Fields**

- `id`: 唯一識別。
- `member_id`: 接收會員，選用。
- `title`: 通知標題。
- `body`: 通知內容。
- `channel`: 通知渠道，例如 `in_app`、`email`、`websocket`。
- `status`: 狀態，例如 `pending`、`sent`、`read`、`failed`.
- `read_at`: 已讀時間，選用。
- `sent_at`: 發送時間，選用。
- `created_at`, `updated_at`: 建立與更新時間。

**Relationships**

- Notification belongs to Member when sent to a specific member.

## Entity: AdminUser

代表後台管理者。

**Fields**

- `id`: 唯一識別。
- `name`: 管理者名稱。
- `email`: Email，需唯一。
- `password_hash`: 密碼雜湊。
- `role`: 角色，例如 `admin`、`super_admin`。
- `status`: 狀態，例如 `active`、`inactive`、`locked`。
- `last_login_at`: 最近登入時間。
- `created_at`, `updated_at`: 建立與更新時間。

**Relationships**

- AdminUser has many AuditLogs as actor.
- AdminUser may create PointLedger adjustment records.

## Entity: AuditLog

代表重要操作稽核紀錄。

**Fields**

- `id`: 唯一識別。
- `actor_type`: 操作者類型，例如 `admin_user`、`system`、`member`。
- `actor_id`: 操作者識別。
- `target_type`: 目標類型，例如 `member`、`coupon`、`reward`、`point_ledger`。
- `target_id`: 目標識別。
- `action`: 操作名稱，例如 `create`、`update`、`delete`、`adjust_points`、`change_status`。
- `before_summary`: 異動前摘要。
- `after_summary`: 異動後摘要。
- `ip_address`: 操作者 IP，選用。
- `user_agent`: 操作者 User-Agent，選用。
- `created_at`: 建立時間。

**Relationships**

- AuditLog belongs to an actor by polymorphic reference.
- AuditLog belongs to a target by polymorphic reference.

## Core Invariants

- Member email must be unique.
- PointLedger records are append-only by default; 修正應使用 `reverse` 或 `adjust` 類型。
- Member points balance must not become negative unless explicitly allowed by business rule.
- Coupon can only be used when active, within valid period, and within usage limits.
- MemberCoupon status transitions must be traceable.
- Important admin actions must create AuditLog.
- Redis must not be the only source of truth for member, point, coupon, reward, notification, or audit data.
- De-identified MVP model must not include source-project-specific entities, platform identifiers, or old business-system concepts.
