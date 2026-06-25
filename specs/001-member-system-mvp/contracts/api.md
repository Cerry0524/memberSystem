# Member System MVP API 與事件契約

## 契約原則

本文件描述前台會員與後台管理的 API / Event 契約，不包含具體 Laravel 程式碼。

所有 endpoint、input、output、權限與事件名稱皆為 MVP 規格草案。實作時需依 Laravel 13、Filament、認證 guard 與 policy 設計落地。

## Roles

### Guest

未登入使用者。

可執行：

- 註冊
- 登入
- 忘記密碼
- 重設密碼
- Email 驗證連結存取

### Member

已登入前台會員。

可執行：

- 查看自己的會員資料
- 更新自己的會員資料
- 修改自己的密碼
- 登出
- 查看自己的點數、優惠券與通知紀錄

不可執行：

- 查看其他會員資料
- 存取後台管理 API
- 變更自己的系統狀態，例如停用或解鎖

### Admin

已登入後台管理員。

可執行：

- 查看會員列表
- 搜尋與篩選會員
- 查看會員詳情
- 更新會員狀態
- 編輯會員管理備註
- 查看操作紀錄

不可執行：

- 取得會員明文密碼
- 繞過 domain/application 層直接改變會員核心狀態
- 在缺少權限時操作高風險管理功能

## Frontend Member API

### POST /api/member/register

用途：會員註冊。

權限：Guest。

Input：

- `email`
- `password`
- `password_confirmation`
- `display_name`
- `phone`
- `terms_accepted`

Output：

- `member_id`
- `email`
- `display_name`
- `status`
- `email_verification_required`
- `created_at`

失敗情境：

- Email 已存在。
- 密碼不符合規則。
- 未同意服務條款。
- 驗證欄位錯誤。

事件：

- `member.registered`

### POST /api/member/login

用途：會員登入。

權限：Guest。

Input：

- `email`
- `password`
- `remember`

Output：

- `member_id`
- `display_name`
- `email`
- `status`
- `authenticated_at`

失敗情境：

- 帳密錯誤。
- 會員停用。
- 會員鎖定。
- Email 尚未驗證且系統要求驗證。

事件：

- `member.logged_in`

### POST /api/member/logout

用途：會員登出。

權限：Member。

Input：

- 無必要欄位。

Output：

- `success`

事件：

- `member.logged_out`

### GET /api/member/me

用途：取得目前登入會員資料。

權限：Member。

Output：

- `member_id`
- `display_name`
- `email`
- `phone`
- `birthday`
- `address_summary`
- `status`
- `tier`
- `points_balance`
- `email_verified_at`
- `created_at`
- `updated_at`

失敗情境：

- 未登入。
- 帳號已停用。

### PATCH /api/member/me

用途：更新目前登入會員資料。

權限：Member。

Input：

- `display_name`
- `phone`
- `birthday`
- `address_summary`
- `marketing_opt_in`

Output：

- `member_id`
- `display_name`
- `phone`
- `birthday`
- `address_summary`
- `marketing_opt_in`
- `updated_at`

失敗情境：

- 未登入。
- 欄位格式錯誤。
- 帳號已停用。

事件：

- `member.profile_updated`

### GET /api/member/points

用途：取得會員點數餘額與流水。

權限：Member。

Input：

- `type`
- `page`
- `per_page`

Output：

- `points_balance`
- `ledger`
- `pagination`

### GET /api/member/coupons

用途：取得會員優惠券。

權限：Member。

Input：

- `status`
- `page`
- `per_page`

Output：

- `coupons`
- `pagination`

### GET /api/member/notifications

用途：取得會員通知。

權限：Member。

Input：

- `status`
- `page`
- `per_page`

Output：

- `notifications`
- `pagination`

### PATCH /api/member/password

用途：會員修改密碼。

權限：Member。

Input：

- `current_password`
- `new_password`
- `new_password_confirmation`

Output：

- `success`
- `updated_at`

失敗情境：

- 目前密碼錯誤。
- 新密碼不符合規則。
- 新密碼與確認密碼不一致。

事件：

- `member.password_changed`

## Admin API

後台管理主要由 Filament 頁面與 Resource 提供。若需要 API，應套用 admin guard、policy、permission middleware。

### GET /admin/api/members

用途：取得會員列表。

權限：Admin。

Input：

- `keyword`
- `status`
- `tier`
- `email_verified`
- `created_from`
- `created_to`
- `sort`
- `page`
- `per_page`

Output：

- `members`
- `pagination`

### GET /admin/api/members/{member_id}

用途：取得會員詳情。

權限：Admin。

Output：

- `member`
- `profile`
- `tier`
- `points_summary`
- `recent_activities`

### PATCH /admin/api/members/{member_id}/status

用途：更新會員狀態。

權限：Admin，需要 member status update 權限。

Input：

- `status`
- `reason`

可接受狀態：

- `active`
- `inactive`
- `locked`

Output：

- `member_id`
- `previous_status`
- `current_status`
- `changed_by_admin_id`
- `changed_at`

事件：

- `admin.member_status_changed`
- `member.status_changed`

### POST /admin/api/members/{member_id}/points/adjust

用途：管理者手動調整會員點數。

權限：Admin，需要 point adjustment 權限。

Input：

- `points`
- `reason`
- `reference_note`

Output：

- `member_id`
- `ledger_id`
- `points`
- `balance_after`
- `created_by_admin_id`
- `created_at`

事件：

- `admin.member_points_adjusted`
- `member.points_changed`

## Event Contracts

### member.registered

Payload：

- `member_id`
- `email`
- `display_name`
- `status`
- `registered_at`

用途：

- 寄送 Email 驗證信。
- 建立會員活動紀錄。
- 後台通知預留。

### member.profile_updated

Payload：

- `member_id`
- `changed_fields`
- `updated_at`

用途：

- 建立會員活動紀錄。
- 後台稽核預留。

### member.status_changed

Payload：

- `member_id`
- `previous_status`
- `current_status`
- `reason`
- `changed_by_admin_id`
- `changed_at`

用途：

- 建立會員活動紀錄。
- 通知會員預留。
- 後台即時通知預留。

### member.points_changed

Payload：

- `member_id`
- `ledger_id`
- `points`
- `balance_after`
- `reason`
- `changed_at`

用途：

- 更新會員中心點數顯示。
- 建立通知紀錄。
- 後台即時通知預留。

## Security Requirements

- 前台會員 API 使用 member guard。
- 後台管理 API 使用 admin guard。
- 後台權限需透過 policy 或 permission middleware 控制。
- 所有敏感操作需記錄操作者、時間、原因。
- 密碼不得出現在任何 output。
- 停用、鎖定會員不得登入前台。
- API 錯誤訊息不得洩漏敏感資訊。
- 登入、忘記密碼、Email 驗證需有 rate limit。
