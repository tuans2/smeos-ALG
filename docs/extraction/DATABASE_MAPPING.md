# Thẻ chào — Ánh xạ cơ sở dữ liệu

> **Trạng thái:** `DRAFT` · Giai đoạn 1 · Đối chiếu `prisma/schema.prisma` và truy vấn trong mã ngày 14/11/2026 trên `main` @ `a799cfd5`
> ALG có 159 model trong một schema. Tệp này xác định bảng nào thuộc Thẻ chào, bảng nào Thẻ chào mượn, và khoá ngoại nào phải xử lý khi tách.

## 1. Mười một bảng `greeting_*` (sở hữu riêng)

| Bảng | Vai trò | Ràng buộc đáng chú ý |
|---|---|---|
| `greeting_catalogs` | Bộ sưu tập (`STANDARD` / `CLIENT`); `filters` JSON chứa `templateId` và bộ lọc; có thùng rác (`trashed_at`, `purge_after`) | `unique(organization_id, code)` |
| `greeting_catalog_products` | Sản phẩm trong bộ sưu tập | `unique(catalog_id, product_id)`; FK ghép `(product_id, organization_id)` → `products` |
| `greeting_sessions` | Một link gửi = một phiên khách; trạng thái, mẫu đã chọn, ảnh chụp mẫu, ảnh chứng từ | `unique(organization_id, send_code)`; `unique(id, organization_id)`; PII mã hoá ở `customer_phone` |
| `greeting_journey_events` | Sự kiện hành trình của phiên | FK ghép `(session_id, organization_id)` |
| `greeting_share_links` | Link `/s/<code>` theo người sao chép | `code` unique toàn hệ thống |
| `greeting_catalog_events` | Phễu link chung theo kênh, thả tim | `visitor_hash`, không lưu IP |
| `greeting_integrations` | Một dòng mỗi tổ chức: webhook ngân hàng, kênh báo khách, kênh báo nhân viên | `organization_id` unique; `payment_webhook_key_hash` unique; hai cột cấu hình mã hoá |
| `greeting_payment_events` | Giao dịch ngân hàng nhận từ webhook | `unique(organization_id, provider, external_id)` |
| `greeting_notifications` | Nhật ký tin gửi khách | `unique(organization_id, order_id, event_key)` |
| `greeting_messages` | Tin nhắn nội bộ theo đơn hoặc link | Tự tham chiếu `reply_to_id` |
| `greeting_message_reads` | Đã đọc | `unique(message_id, user_id)` |

Mọi bảng có `organization_id` + index và `onDelete: Cascade` về `organizations`. Tất cả nằm trong chính sách Row Level Security và trong `tenant-table-registry.ts`.

Tài liệu cũ ghi "12 bảng"; đếm thực tế là 11 bảng mang tiền tố `greeting_`. `staff_notifications` nằm xen giữa trong schema và do module ghi, nhưng không mang tiền tố.

## 2. Khoá ngoại qua ranh giới

### 2.1 Từ `greeting_*` trỏ ra bảng ALG

| Từ | Đến | Khi xoá |
|---|---|---|
| mọi bảng `greeting_*` | `organizations` | Cascade |
| `greeting_catalog_products.product_id` | `products` | Cascade |
| `greeting_sessions.selected_product_id` | `products` | SetNull |
| `greeting_sessions.order_id` | `orders` | SetNull |
| `greeting_sessions.customer_id` | `customers` | SetNull |
| `greeting_payment_events.order_id` | `orders` | SetNull |
| `greeting_notifications.(order_id, organization_id)` | `orders` | Cascade |
| `greeting_messages.order_id` | `orders` | SetNull |
| `greeting_catalog_events.order_id` / `product_id` | `orders` / `products` | SetNull |

Tham chiếu không có khoá ngoại (chỉ lưu id): `sale_id`, `created_by`, `revoked_by`, `owner_id`, `sender_id`, `to_user_id`, `user_id` → `users`; `payment_proof_asset_id`, `payment_proof_balance_asset_id` → `assets`; `payment_id` → `order_payments`.

### 2.2 Từ bảng ALG trỏ vào `greeting_*`

| Từ | Đến | Ý nghĩa |
|---|---|---|
| `orders.source_session_id` | `greeting_sessions` (SetNull) | Đơn sinh từ phiên nào |

Đây là khoá ngoại duy nhất khiến ALG "biết" tới bảng Thẻ chào ở mức schema (các model `organizations`, `products`, `orders`, `customers` chỉ khai quan hệ ngược của Prisma, không có cột). **Giữ nguyên trong ALG**; đề xuất tách không đụng tới.

## 3. Bảng ALG mà module đọc/ghi trực tiếp

Đếm điểm truy vấn Prisma trong `src/modules/greeting-card` (không tính test):

| Bảng | Điểm truy vấn | Thẻ chào dùng thế nào |
|---|---|---|
| `orders` | 77 | Tạo đơn `source = BROCHURE`, cập nhật trạng thái, tiền, lịch giao |
| `branches` | 23 | Chi nhánh nhận đơn, điều phối chuỗi |
| `organizations` | 14 | Đọc/ghi `settings` JSON (xem §5) |
| `assets` | 13 | Ảnh chứng từ, ảnh thành phẩm, ảnh giao |
| `order_events` | 11 | Dòng thời gian đơn |
| `order_coordinations` | 11 (+3 SQL thô) | Phân công, gia công, bước nhắc |
| `memberships` | 11 | Tìm nhân viên theo vai, người phụ trách |
| `customers` | 11 | Gắn hoặc tạo khách theo SĐT băm |
| `products` | 7 | Tên, ảnh, giá, biến thể |
| `order_qc_records` | 5 | Ảnh QC |
| `order_payments` | 4 | Ghi thu |
| `staff_notifications` | 2 | Nhật ký báo nhân viên |
| `roles` | 2 | Suy vai |
| `platform_secrets` | 2 (+2 SQL thô) | Khoá nền tảng (bot dùng chung) |
| `order_items` | 2 | Dòng hàng |
| `vouchers`, `pricing_rules`, `product_bookings`, `organization_links` | 1 mỗi bảng | Mã giảm giá, quy tắc giá, giữ chỗ, liên kết chuỗi |

Cột của `orders` do Thẻ chào ghi khi tạo đơn (`infra/brochure-checkout-repository.ts`): `organization_id`, `branch_id`, `customer_id`, `code`, `source`, `source_session_id`, `status`, `production_status`, `delivery_status`, `total_vnd`, `paid_vnd`, `balance_vnd`, `voucher_id`, `pricing_rule_ref`, `card_message`, `internal_note`, `delivery_window`, `date`, `delivery_address`, `created_by`, cùng `order_items` lồng.

12 repository dùng SQL thô (`$queryRaw` / `$executeRaw`), chủ yếu trên `order_coordinations`, `organizations`, `branches`, `platform_secrets` với thao tác JSONB. Những câu này phụ thuộc đúng tên cột và phải được kiểm lại trên schema mới.

## 4. Bảng kéo theo qua các module phụ thuộc

Duyệt toàn bộ đồ thị import phía máy chủ cho thấy mã chạm **83 trong 159 bảng**. Phân nhóm để quyết định schema của sản phẩm độc lập:

| Nhóm | Bảng | Đề xuất |
|---|---|---|
| A. Riêng của Thẻ chào | 11 bảng `greeting_*`, `staff_notifications` | Mang sang nguyên |
| B. Danh tính và phân quyền | `organizations`, `users`, `sessions`, `memberships`, `roles`, `role_capabilities`, `capability_overrides`, `workspaces`, `branches` | Mang sang, bỏ cột chỉ phục vụ ALG |
| C. Sản phẩm | `products`, `product_images`, `product_inventory`, `product_bookings`, `pricing_rules` | Mang sang |
| D. Đơn hàng | `orders`, `order_items`, `order_events`, `order_payments`, `order_recipients`, `order_coordinations`, `order_qc_records`, `order_info_requests`, `shared_order_access` | Mang sang |
| E. Khách và khuyến mãi | `customers`, `customer_consents`, `leads`, `vouchers`, `voucher_redemptions`, `voucher_batches` | Mang sang |
| F. Tệp và bảo mật | `assets`, `storage_outbox`, `tenant_data_keys`, `audit_logs`, `integration_tokens` | Mang sang |
| G. Thông báo | `notification_inbox`, `notification_user_preferences`, `notification_store_defaults`, `notification_org_policies`, `notification_channel_activations`, `push_subscriptions` | Thu gọn: sản phẩm độc lập không có 4 tầng quản trị |
| H. Chuỗi và gia công | `organization_links`, `internal_chat_conversations`, `internal_chat_messages`, `internal_chat_participants` | Chỉ khi giữ nghiệp vụ chuỗi (câu hỏi Q2) |
| I. Công thức và giá vốn | `materials`, `material_price_history`, `product_recipes`, `product_recipe_items`, `product_revisions`, `product_change_requests`, `product_import_batches` | Chỉ khi giữ chặn giá sàn và phí gia công theo công thức |
| J. Gói cước và AI | `subscriptions`, `subscription_invoices`, `usage_limits`, `credit_transactions`, `provider_cost_entries`, `ai_requests`, `ai_policies`, `ai_models`, `ai_capabilities`, `ai_evaluations` | Thiết kế lại cho mô hình kinh doanh mới |
| K. Nền tảng ALG | `platform_settings`, `platform_secrets`, `platform_operators`, `platform_role_capabilities`, `governance_decisions`, `chat_conversations`, `chat_messages`, `messages`, `listeners` | Không mang; thay bằng cấu hình môi trường hoặc bảng quản trị tối giản |

Ước lượng schema độc lập: **khoảng 45–55 bảng** nếu giữ nghiệp vụ chuỗi, **khoảng 35–40 bảng** nếu không. Con số chốt ở Giai đoạn 2 sau khi PO trả lời Q2–Q4.

## 5. Cấu hình lưu trong `organizations.settings` (JSON)

Thẻ chào không có bảng cấu hình riêng; nó đọc 17 khoá trong cột JSON của `organizations`:

`brochure_payment` (tài khoản nhận tiền), `brochure_payment_plans`, `brochure_policy` (cọc, cổng tiền, giữ đơn), `brochure_shipping` (khu vực và phí giao), `brochure_holidays`, `brochure_step_sla`, `brochure_visibility` (phạm vi xem của sale), `step_timeout_policy`, `craft_fee_policy`, `greetingCardPricing`, `greetingCardThankYou`, `greetingCardDisplay`, `telegram_linked_chat_ids`, `allowed_notification_channels`, `governance_matrix`, `pending_language_unlock`, `industry`.

Các khoá này không có ràng buộc ở tầng CSDL; hình dạng do mã `domain/` kiểm. Khi di chuyển dữ liệu phải giữ đúng tên khoá, kể cả hai kiểu đặt tên lẫn nhau (`snake_case` và `camelCase`).

## 6. Migration liên quan trong ALG

13 migration nhắc tới bảng `greeting_*`: baseline `20261022000000_smeos_baseline`, rồi các đợt khoá ngoại lõi, `timestamptz`, cột kiểm toán thời gian, khoá ghép tenant, ràng buộc CHECK trạng thái, cột thùng rác, index khoá ngoại, Row Level Security, khách tiềm năng, và ba bước mã hoá PII (mở rộng → hợp đồng → dọn).

Sản phẩm độc lập **không** sao chép lịch sử này. Nó cần một migration baseline mới sinh từ schema đã thu gọn, cộng các phần không biểu diễn được bằng Prisma và phải chép tay từ SQL của ALG: chính sách RLS, ràng buộc CHECK trạng thái, hàm/trigger liên quan PII nếu có.

## 7. Di chuyển dữ liệu từ ALG sang sản phẩm mới

Chưa quyết định có cần hay không (câu hỏi Q5). Nếu cần, những điểm sau quyết định độ khó:

1. **Khoá mã hoá PII.** `customer_phone` và các trường người nhận được mã hoá bằng khoá theo tổ chức trong `tenant_data_keys`, bọc bởi `PII_ENCRYPTION_KEY`. Phải giải mã–mã hoá lại hoặc chuyển khoá an toàn.
2. **Bí mật tích hợp** trong `greeting_integrations` mã hoá bằng `INTEGRATION_TOKEN_SECRET`; cùng vấn đề.
3. **Tệp.** `assets` lưu khoá đối tượng dạng `org/<org>/…` trong bucket của ALG; phải sao chép đối tượng sang bucket mới.
4. **Giữ nguyên id.** Mã gửi, mã đơn và id đang nằm trong link khách đã nhận; đổi id làm chết link.
5. **Tham chiếu người dùng không có khoá ngoại** (`sale_id`, `sender_id`…) phải ánh xạ theo cùng id người dùng.

## 8. Chỉ mục và hiệu năng (ghi nhận, chưa đo)

Bảng `greeting_*` đã có index cho mọi khoá ngoại (đợt ADR-015). `greeting_journey_events` và `greeting_catalog_events` là bảng chỉ-ghi-thêm, tăng theo lượt xem, chưa có chính sách lưu giữ hay phân vùng. Chưa đo kế hoạch truy vấn trong lượt này; việc đó thuộc Giai đoạn 5.
