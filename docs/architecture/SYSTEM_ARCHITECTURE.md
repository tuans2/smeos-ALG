# Sản phẩm Thẻ chào độc lập — Kiến trúc hệ thống

> **Trạng thái:** `DRAFT` · Giai đoạn 2 · 15/11/2026 · Chờ PO duyệt trước khi triển khai Giai đoạn 3
> **Đầu vào:** bộ khảo sát [`docs/extraction/`](../extraction/EXISTING_ARCHITECTURE.md) và các quyết định PO ngày 15/11/2026 (mục 1).
> **Bộ tài liệu:** tệp này · [`TECHNOLOGY_DECISIONS.md`](TECHNOLOGY_DECISIONS.md) · [`INTEGRATION_BOUNDARIES.md`](INTEGRATION_BOUNDARIES.md) · [`SCALABILITY_STRATEGY.md`](SCALABILITY_STRATEGY.md)
> Tên "TheChaoSP" trong tài liệu là tên repo tạm; tên thương mại, tên miền và bundle id do PO chốt trước Giai đoạn 6.

## 1. Quyết định phạm vi đã được PO duyệt

| # | Quyết định |
|---|---|
| Q1 | Tách kênh bán hoa qua link ("Thẻ chào mẫu hoa"). Không gồm thẻ in A6. |
| Q2 | Bản đầu **không** gồm chuỗi và gia công (điều phối chi nhánh, đối tác, cổng chi nhánh, phí gia công). |
| Q3 | Bản đầu **không** gồm tính năng AI. |
| Q4 | SaaS đa tổ chức; ngành hoa trước. |
| Q5 | Khởi tạo trắng, không chuyển dữ liệu từ ALG. |
| Q6 | Ứng dụng di động cho nhân viên tiệm; khách mua tiếp tục dùng web. |
| Q7 | Tên, tên miền, tài khoản cửa hàng ứng dụng: PO cung cấp trước Giai đoạn 6. |

Hệ quả đo được: Q2 và Q3 loại 137 tệp, khoảng 15.600 dòng khỏi mã riêng của Thẻ chào (97 tệp module, 32 tệp giao diện, 8 route), cùng các module ALG `coordinator`, `internal-chat`, `field-platform`, `core/ai`, `usage`.

## 2. Bức tranh tổng thể

```
                         ┌────────────────────────────────────────────┐
  Khách mua hoa          │              apps/web  (Next.js)           │
  (trình duyệt, link) ───┤  Trang công khai /b /s /g /bst  (SSR + OG) │
                         │  Web quản trị cho nhân viên                │
  Nhân viên (trình       │  API /api/v1  (nội bộ · công khai · webhook)│
  duyệt máy tính) ───────┤                                            │
                         └───────┬──────────────┬───────────┬─────────┘
  Nhân viên (app         ┌───────┴──────┐       │           │
  iOS / Android) ────────┤ apps/mobile  │   PostgreSQL   Kho tệp S3
   Capacitor + giao diện │ gọi /api/v1  │   (RLS theo    (ảnh đơn,
   nhân viên đóng gói    │ bằng token   │    tổ chức)     chứng từ)
                         └──────────────┘       │
                                                │
  Cron (5 phút) ──► POST /api/v1/internal/sweep ┘      Redis (giới hạn tần suất)

  Bên ngoài: VietQR · SePay (webhook) · Zalo ZNS · eSMS · APNs/FCM · Sentry
```

Một backend duy nhất phục vụ ba bề mặt. Ứng dụng di động không có backend riêng và không chứa luật nghiệp vụ.

## 3. Cấu trúc repo `tuans2/TheChaoSP`

```
apps/
  web/                 Next.js: trang công khai, web quản trị, API, webhook
    src/app/           route và trang (mỏng)
    src/modules/       sales-link · orders · products · identity · notification · storage · audit
    src/core/          http · tenancy · rbac · security · observability · runtime
    prisma/            schema.prisma + migrations (baseline mới)
  mobile/              Capacitor: dự án ios/ và android/, vỏ SPA cho nhân viên
packages/
  domain/              luật thuần TypeScript (từ greeting-card/domain), không phụ thuộc khung
  contracts/           hợp đồng zod của API + kiểu sinh ra
  staff-ui/            màn hình nhân viên dùng chung cho web quản trị và vỏ di động
  ui/                  thư viện thành phần giao diện (từ components/ui)
docs/                  kiến trúc, vận hành, nhật ký triển khai và kiểm thử
.github/workflows/     CI, phát hành web, build di động
```

npm workspaces, một `package-lock.json`. Bốn gói là mức tối thiểu để hai ứng dụng dùng chung mã mà không sao chép; không thêm công cụ monorepo.

Quy tắc phụ thuộc (kiểm bằng script trong CI, kế thừa `check:layers` của ALG):

- `packages/domain` không import gì ngoài chính nó.
- `packages/contracts` chỉ import `zod` và `domain`.
- `packages/staff-ui` chỉ gọi dữ liệu qua một client API được tiêm vào; không import `apps/web`.
- Trong `apps/web`: Prisma chỉ ở `infra/`, SDK nhà cung cấp chỉ ở `adapters/`, `organization_id` chỉ đến từ `requireTenantContext()`.

## 4. Các module trong `apps/web`

| Module | Nguồn từ ALG | Trách nhiệm |
|---|---|---|
| `sales-link` | `modules/greeting-card` (trừ chuỗi và AI) | Bộ sưu tập, link gửi, phiên khách, đặt đơn, thanh toán, theo dõi, tin nhắn nội bộ, hộp việc, thống kê, bộ quét |
| `orders` | phần `modules/orders` mà Thẻ chào dùng | Đơn, dòng hàng, thu tiền, người nhận, sự kiện, tồn kho |
| `products` | phần `modules/products` cần cho bán hàng | Sản phẩm, ảnh, biến thể, giá. **Thêm màn hình quản lý sản phẩm tối thiểu** vì sản phẩm mới không còn ALG để nhập liệu |
| `identity` | `modules/organization` thu gọn | Đăng ký tiệm, đăng nhập, phiên, thành viên, vai và năng lực |
| `notification` | adapter ZNS/eSMS + hộp thư trong app | Báo khách theo mốc; báo nhân viên trong app và thông báo đẩy |
| `storage` | `modules/assets` | Kho S3, URL ký, kiểm nội dung tải lên |
| `audit` | `modules/audit` | Nhật ký kiểm toán |
| `billing` | **mới** | Gói dịch vụ và hạn mức của tiệm (mục 9) |

Phần không mang sang: 4 tầng quản trị, SSO liên ứng dụng, thuật ngữ đa ngành, credit AI, trung tâm tích hợp, các bảng nền tảng ALG.

## 5. Dữ liệu

- Một CSDL PostgreSQL riêng, một `schema.prisma`, một migration baseline mới. Không sao chép lịch sử migration của ALG.
- Giữ **nguyên tên bảng và cột** của các bảng mang sang, để 12 repository dùng SQL thô và bộ test tenant chạy lại không sửa, và để công cụ chuyển dữ liệu sau này (nếu PO cần) là ánh xạ một–một.
- Phạm vi bảng dự kiến, khoảng 43 bảng:

| Nhóm | Bảng |
|---|---|
| Bán qua link (12) | 11 bảng `greeting_*`, `staff_notifications` |
| Danh tính (8) | `organizations`, `users`, `sessions`, `memberships`, `roles`, `role_capabilities`, `capability_overrides`, `branches` |
| Sản phẩm (4) | `products`, `product_images`, `product_inventory`, `pricing_rules` |
| Đơn hàng (7) | `orders`, `order_items`, `order_events`, `order_payments`, `order_recipients`, `order_qc_records`, `order_coordinations` (chỉ phần phân công thợ) |
| Khách và khuyến mãi (4) | `customers`, `customer_consents`, `vouchers`, `voucher_redemptions` |
| Nền (5) | `assets`, `storage_outbox`, `tenant_data_keys`, `audit_logs`, `notification_inbox` |
| Mới (3) | `device_tokens` (thông báo đẩy), `account_deletion_requests`, `subscriptions` (thu gọn) |

  Con số chốt khi biên dịch xong Giai đoạn 3; mọi bảng thêm ngoài danh sách này phải ghi lý do trong nhật ký triển khai.
- Phần Prisma không biểu diễn được chép từ SQL của ALG vào baseline: chính sách Row Level Security, ràng buộc CHECK trạng thái.
- `order_coordinations`: giữ các cột phân công thợ mà luồng xưởng cần; các cột gia công không mang sang. Danh sách cột xác định khi chép repository.

## 6. Xác thực và phân quyền

| Bề mặt | Cơ chế |
|---|---|
| Web quản trị | Cookie phiên `HttpOnly`, `Secure`, `SameSite=Lax`, tra bảng `sessions` (như ALG); kiểm `Origin` cho lệnh ghi |
| Ứng dụng di động | Token phiên ngẫu nhiên, gửi ở header `Authorization: Bearer`, **cùng bảng `sessions`** (thu hồi được, lưu dạng băm). Lưu trong Keychain / Keystore qua plugin lưu trữ bảo mật. Không dùng JWT tự chứa |
| Khách công khai | Không tài khoản. Mã gửi không đoán được + token chủ phiên đã ký (như ALG) |
| Webhook | Khoá băm SHA-256 theo tổ chức (SePay) |
| Cron | Header bí mật `CRON_SECRET` |

Phân quyền giữ mô hình mã năng lực của ALG (`requireCapability`), 10 mã Thẻ chào đang dùng, ba vai mặc định: Điều hành, Sale, Điều phối. Truy cập chéo tổ chức trả 404.

Bổ sung bắt buộc cho sản phẩm thương mại và cửa hàng ứng dụng, chưa có trong ALG: tự đăng ký tiệm kèm xác minh email, đặt lại mật khẩu, mời thành viên, **xoá tài khoản và dữ liệu ngay trong app**.

## 7. Kho tệp và ảnh

- S3-compatible, bucket riêng cho mỗi môi trường, khoá đối tượng `org/<organization_id>/…`.
- Tải lên qua máy chủ có kiểm loại nội dung thật và giới hạn kích thước (giữ `domain/media-limits.ts`); tải xuống qua URL ký có hạn.
- Ảnh ghép và ảnh OpenGraph sinh ở máy chủ bằng `sharp`.
- Trên di động: chụp bằng plugin Camera, nén phía máy trước khi tải, hàng chờ tải lại khi mất mạng.

## 8. Tác vụ nền

Bộ quét của ALG chạy bằng `setInterval` trong tiến trình web. Sản phẩm mới chuyển thành một endpoint `POST /api/v1/internal/sweep` do cron gọi 5 phút một lần, giữ khoá cố vấn PostgreSQL để không chạy trùng. Nội dung lượt quét không đổi: gửi lại tin lỗi, nhắc chuyển khoản, tự huỷ đơn quá hạn giữ, dọn thùng rác.

## 9. Gói dịch vụ và thanh toán của tiệm

- Bảng `subscriptions` thu gọn: gói, hạn mức (số link/tháng, số thành viên), ngày hết hạn. Luật `public-order-guard` của ALG được giữ làm điểm chặn.
- **Không bán gói bên trong ứng dụng di động.** Ứng dụng chỉ hiển thị trạng thái gói; mua và gia hạn thực hiện trên web. Lý do và điều kiện tuân thủ Apple/Google nêu ở `TECHNOLOGY_DECISIONS.md` §6.
- Cổng thu phí thuê bao cụ thể chưa chọn; bản đầu kích hoạt gói thủ công bởi quản trị nền tảng. Đây là hạng mục PARTIAL có chủ đích, ghi vào bảng điểm Giai đoạn 9.

## 10. Môi trường và cấu hình

| Môi trường | Mục đích | CSDL | Kho tệp |
|---|---|---|---|
| `development` | Máy lập trình viên | PostgreSQL cục bộ (docker compose) | Đĩa cục bộ |
| `staging` | Nghiệm thu, bản TestFlight / Internal testing | Riêng | Bucket riêng |
| `production` | Khách thật | Riêng, có sao lưu theo thời điểm | Bucket riêng, bật phiên bản |

Một lược đồ zod duy nhất kiểm biến môi trường khi khởi động (giữ cách làm `src/lib/env.ts`); thiếu biến bắt buộc thì tiến trình không lên. Bí mật chỉ nằm trong kho bí mật của nền triển khai và của GitHub Actions; repo chỉ có `.env.example` không giá trị thật.

## 11. Quan sát, sao lưu, khôi phục

- Nhật ký JSON một dòng mỗi sự kiện kèm `request_id`, `organization_id` (giữ `core/observability/log.ts`); cấm ghi dữ liệu cá nhân và bí mật.
- Sentry cho web, API và ứng dụng di động (ALG đã dùng `@sentry/nextjs`).
- Endpoint sức khoẻ `/api/v1/internal/health`; cron thất bại thì nền triển khai báo.
- PostgreSQL: sao lưu hằng ngày + khôi phục theo thời điểm ở production; diễn tập khôi phục vào staging trước khi phát hành lần đầu và ghi kết quả.
- Kho tệp: bật phiên bản đối tượng; xoá vĩnh viễn đi qua `storage_outbox`.
- Mục tiêu ban đầu: RPO ≤ 24 giờ (≤ 5 phút khi bật khôi phục theo thời điểm), RTO ≤ 4 giờ. Chưa kiểm chứng; chỉ thành PASS sau diễn tập.

## 12. Ánh xạ tới 10 yêu cầu độc lập của master prompt

| Yêu cầu | Đáp ứng bằng |
|---|---|
| Repo và lịch sử git riêng | `tuans2/TheChaoSP`, commit đầu ghi nguồn ALG `a799cfd5` |
| Cấu hình riêng | Lược đồ env riêng, không biến nào của ALG |
| Schema và migration riêng | Baseline mới, ~43 bảng |
| Backend và API riêng | `apps/web` `/api/v1` + OpenAPI sinh từ `contracts` |
| Xác thực và phân quyền riêng | Mục 6 |
| Kho tệp riêng | Mục 7 |
| Pipeline triển khai riêng | GitHub Actions của repo mới (Giai đoạn 7) |
| Quản lý môi trường riêng | Mục 10 |
| Nhật ký, giám sát, theo dõi lỗi riêng | Mục 11 |
| Sao lưu và khôi phục riêng | Mục 11 |
