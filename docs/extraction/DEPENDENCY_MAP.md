# Thẻ chào — Bản đồ phụ thuộc

> **Trạng thái:** `DRAFT` · Giai đoạn 1 · Đo ngày 14/11/2026 trên `main` @ `a799cfd5`
> **Cách đo:** script duyệt import đệ quy (`import`/`export from`/`import()`), giải `@/` và đường dẫn tương đối, bỏ tệp test. Số liệu là số tệp ALG **ngoài** thư mục Thẻ chào mà mã Thẻ chào cần để biên dịch.

## 1. Kết luận chính

1. Mã riêng của Thẻ chào: **~780 tệp, ~79.000 dòng**.
2. Để chạy được, nó kéo theo **731 tệp ALG khác, ~45.500 dòng** (hợp của hai phép đo dưới). Phụ thuộc không dừng ở tầng hạ tầng: nó đi sâu vào đơn hàng, sản phẩm, tổ chức, thông báo, điều phối.
3. Chiều ngược lại cũng dày: **~125 tệp ALG ngoài module import từ Thẻ chào**. Module đang đóng vai "thư viện luật bán hàng" cho phần còn lại của ALG. Đây là lý do không thể gỡ Thẻ chào khỏi ALG mà không viết lại nơi khác.
4. Về dữ liệu: module đọc/ghi trực tiếp 30 bảng, chỉ 11 bảng là của riêng nó; bảng dùng nhiều nhất là `orders` (77 điểm truy vấn).

## 2. Phụ thuộc đi ra — phía máy chủ

Gốc đo: `src/modules/greeting-card` + 91 route. Kết quả: 367 tệp ngoài, 32.035 dòng.

| Nhóm đích | Tệp | Dòng | Thẻ chào dùng để làm gì | Phân loại |
|---|---|---|---|---|
| `modules/organization` | 48 | 4.529 | Hồ sơ ngành (`industry-profile`), ma trận quản trị 4 tầng, tổ chức hiện tại, người dùng, phiên | Cần, thu gọn được |
| `modules/notification` | 39 | 3.963 | Hệ thông báo 4 tầng, hộp thư trong app, web push, chính sách kênh | Cần một phần |
| `lib/i18n` | 31 | 2.116 | Từ điển vi/en | Cần |
| `modules/internal-chat` | 21 | 1.391 | Kênh giao đơn gia công cho chi nhánh/đối tác | Chỉ cho nghiệp vụ chuỗi |
| `modules/products` | 20 | 2.639 | Giá, giá theo hạng khách, công thức (BOM), đề xuất thay đổi | Cần, thu gọn được |
| `core/ai` + `core/ports` | 33 | 2.356 | Cổng AI, nhà cung cấp LLM, hợp đồng port | Chỉ cho AI thị giác |
| `modules/orders` | 16 | 1.241 | Tồn kho, tiến độ thu tiền, người nhận, khung giờ giao, chia sẻ đơn | Cần |
| `core/http` | 11 | 1.061 | `defineRoute`, lỗi, giới hạn tần suất, cookie, chữ ký webhook | Cần |
| `modules/costing` | 11 | 1.030 | Chặn giá dưới sàn | Tuỳ phạm vi |
| `modules/usage` + `modules/subscription` | 16 | 991 | Credit AI, credit tin nhắn, chặn đơn công khai theo gói | Thay bằng gói cước của sản phẩm mới |
| `modules/integration` + `integration-hub` | 10 | 570 | Token tích hợp, Telegram Bot API | Cần một phần |
| `core/security` + `core/tenancy` + `core/rbac` | 18 | 2.167 | Mã hoá PII, secret box, ngữ cảnh tổ chức, RLS, năng lực | Cần |
| `modules/assets` | 6 | 616 | Kho tệp S3, URL ký | Cần |
| `modules/availability` | 6 | 623 | Giữ chỗ sản phẩm theo ngày | Tuỳ phạm vi |
| `modules/promotions` | 5 | 389 | Mã giảm giá, voucher cảm ơn | Cần |
| `core/governance` + `core/terminology` + `core/platform` | 12 | 746 | Nhật ký quyết định quản trị, thuật ngữ theo ngành, nền tảng | Thu gọn |
| `modules/audit` | 5 | 148 | Ghi nhật ký kiểm toán | Cần |
| `modules/acquisition` + `modules/crm` | 6 | 519 | Lead từ câu hỏi sản phẩm | Tuỳ phạm vi |
| `modules/journey`, `lib/delivery`, `lib/product-filter`, `components/templates` | 12 | 2.599 | Danh mục hành trình, phí giao, lọc sản phẩm | Xem xét từng tệp |
| Khác (`sso`, `platform`, `jobs`, `product-copies`, `coordinator`, `core/*` lẻ, `lib/*` lẻ) | ~30 | ~1.500 | Tiện ích | Xem xét từng tệp |

## 3. Phụ thuộc đi ra — phía giao diện

Gốc đo: `src/components/greeting-card` + trang `/b`, `/bst`, `/s`, `/g`, `/the-chao`. Kết quả: 631 tệp ngoài, 37.950 dòng.

| Nhóm đích | Tệp | Dòng | Ghi chú |
|---|---|---|---|
| `components/ui` | 293 | 4.128 | Thư viện giao diện + bộ icon theo từng tệp. Sao chép nguyên khối |
| `modules/organization` | 46 | 4.451 | Kiểu dữ liệu và luật ngành dùng chung client/server |
| `modules/notification` | 39 | 3.963 | Ma trận thông báo trong màn hình cài đặt |
| `modules/coordinator` | 23 | 2.665 | Kiểu và luật điều phối cho tab Điều phối, gia công |
| `modules/field-platform` | 13 | 1.574 | Cấu hình trường động của biểu mẫu điều phối |
| `modules/chat-assistant` + `components/chat` | 14 | 1.914 | Bong bóng chat AI trên trang khách |
| `components/catalog`, `components/profiles`, `components/orders`, `components/coordinator`, `components/upload` | 17 | 2.376 | Thành phần dùng chung với màn hình ALG khác |
| Còn lại | ~185 | ~17.000 | Trùng với danh sách phía máy chủ |

Lưu ý: `lib/mock-data` (249 dòng) nằm trong đồ thị giao diện. Cần xác định nơi dùng và loại khỏi bản thương mại.

## 4. Gói npm

| Gói | Dùng cho | Ghi chú cho sản phẩm độc lập |
|---|---|---|
| `next`, `react`, `react-dom` | Nền | Giữ |
| `@prisma/adapter-pg`, `pg` | CSDL | Giữ |
| `zod` | Hợp đồng | Giữ |
| `swr` | Tải dữ liệu phía client | Giữ |
| `@phosphor-icons/react`, `@base-ui/react`, `class-variance-authority`, `tailwind-merge` | Giao diện | Giữ |
| `sharp` | Ảnh ghép, nén ảnh | Giữ |
| `qrcode` | Mã QR | Giữ |
| `html-to-image`, `html2canvas` | Xuất ảnh phiếu/sơ đồ | Gộp về một gói nếu được |
| `ioredis` | Giới hạn tần suất, bộ đệm | Giữ (tuỳ chọn khi phát triển) |
| `nodemailer` | Email thông báo | Giữ nếu giữ kênh email |
| `@anthropic-ai/sdk` | AI thị giác | Chỉ khi giữ tính năng AI |
| `server-only` | Rào import | Giữ |

## 5. Phụ thuộc đi vào — ALG đang dùng Thẻ chào ở đâu

~125 tệp ngoài module import `@/modules/greeting-card` hoặc `@/components/greeting-card`.

| Nơi dùng | Tệp | Dùng gì |
|---|---|---|
| `src/app/api` (route ngoài namespace Thẻ chào) | 31 | Điều phối đơn, gia công công khai, cổng chi nhánh, SePay, Zalo webhook, proxy ảnh Drive, catalog công khai |
| `components/profiles` | 14 | Chính sách thanh toán, mức cọc, phương thức thu, chính sách tiệm — luật nằm trong `greeting-card/domain` |
| `modules/orders` | 11 | Xuất đơn, VAT, hết hạn đơn chưa trả, giao trước trả sau, hàng chờ lead |
| `components/products`, `components/catalog` | 14 | Ảnh thu nhỏ, tình trạng còn hàng, bộ sưu tập nhanh |
| `app/(app)` | 7 | `/the-chao`, `/don-hang`, `/dieu-phoi`, `/cua-hang`, `/cai-dat`, `/san-pham/*` |
| `components/notification`, `modules/notification` | 8 | Kiểu kênh thông báo nhân viên |
| `modules/acquisition`, `platform`, `internal-chat`, `products`, `coordinator`, `promotions`, `journey`, `chain-partnership`, `brand-kit`, `availability` | 19 | Luật và repository dùng lại |
| Thành phần giao diện khác (promotion-hub, storage, organization, coordinator, brand-library, templates, sales, reporting, layout, governance, business-card, availability, audit, ad-banner-poster) | ~20 | Kiểu, nhãn, thẻ |

Ngoài import còn có ràng buộc ở hạ tầng lõi: `src/instrumentation.ts` (khởi động bộ quét), `core/http/ack-routes.ts`, `core/security/pii-fields.ts`, `core/tenancy/db-context.ts`, `core/tenancy/generated/tenant-table-registry.ts`, `lib/feature-lock.ts`, điều hướng `components/layout/nav*`, `modules/toolkit/domain/tool-registry.ts`, `modules/storage` (thư viện và thùng rác có loại `greeting_catalog`), xuất/xoá dữ liệu khách ở `modules/crm` và `modules/platform`.

**Ý nghĩa cho Giai đoạn 8:** ALG không cần thay đổi gì để sản phẩm mới tồn tại. Việc gỡ Thẻ chào khỏi ALG là một dự án riêng, cần uỷ quyền riêng, và không nằm trong đề xuất này.

## 6. Biến môi trường

Dùng trực tiếp trong mã Thẻ chào:

| Biến | Bắt buộc | Mục đích |
|---|---|---|
| `SESSION_SECRET` | Có | Ký token chủ phiên của khách, token link gia công |
| `TELEGRAM_DISPATCH_BOT_TOKEN`, `TELEGRAM_STAFF_BOT_TOKEN` | Không | Bot báo chi nhánh / nhân viên |
| `ZALO_OA_APP_ID`, `ZALO_OA_APP_SECRET`, `ZALO_OA_REFRESH_TOKEN`, `ZALO_OA_FOLLOW_URL` | Không | Zalo OA cấp nền tảng |
| `GOONG_API_KEY` | Không | Toạ độ địa chỉ |
| `STORAGE_ENDPOINT` | Không | Nhận diện máy chủ ảnh công khai |
| `GREETING_CARD_ENABLED` | Không | Tắt bộ quét nền |

Kéo theo qua hạ tầng: `DATABASE_URL`, `DATABASE_POOL_MAX`, `DB_RLS_MODE`, `INTEGRATION_TOKEN_SECRET`, `SSO_SESSION_SECRET` (ALG bắt buộc; sản phẩm mới bỏ), `PII_ENCRYPTION_KEY`, `STORAGE_BUCKET`, `STORAGE_ACCESS_KEY`, `STORAGE_SECRET_KEY`, `STORAGE_REGION`, `STORAGE_SIGNING_SECRET`, `ALLOW_LOCAL_STORAGE`, `REDIS_URL`, `RATE_LIMIT_TRUSTED_PROXY_HOPS`, `PUBLIC_APP_URL` / `NEXT_PUBLIC_APP_URL` / `RENDER_EXTERNAL_URL`, `CRON_SECRET`, `SEPAY_PLATFORM_API_KEY`, `ANTHROPIC_API_KEY`.

## 7. Giá trị gắn cứng cần xử lý

| Giá trị | Nơi | Việc cần làm |
|---|---|---|
| `smeos-web.onrender.com` | 5 chỗ trong module (danh sách host tin cậy và test) | Chuyển thành cấu hình |
| Tên cookie `floraos_session`, `floraos_sso`, `fl_s_<mã>` | `core/http/cookies`, `/s/[code]/mo` | Đổi tên theo sản phẩm mới |
| Tiền tố mã gửi mặc định `T01`, mã đơn `DHyymmdd-…` | `greeting-card-rules.ts`, khớp chuyển khoản | Giữ nguyên để không vỡ dữ liệu cũ |
| Khoá `organizations.settings.*` (17 khoá, xem `DATABASE_MAPPING.md` §5) | Rải trong use-cases | Giữ tên khoá khi di chuyển dữ liệu |
| Cổng 3200, tên dịch vụ `smeos-*` | `render.yaml`, script | Không mang sang |

## 8. Ranh giới sạch và ranh giới bẩn

**Sạch (mang sang gần như nguyên vẹn):** toàn bộ `domain/` của module (không import Prisma, chủ yếu phụ thuộc `organization/domain/industry-*` và `orders/domain/*`), các adapter nhà cung cấp, 20 giao diện khách, hợp đồng zod.

**Bẩn (cần quyết định trước khi tách):**

1. `orders` và họ hàng là SSOT đơn hàng đa nguồn của ALG; Thẻ chào ghi thẳng vào đó.
2. Nghiệp vụ chuỗi/gia công (`chain-dispatch-*`, `subcontract-*`, `branch-portal`) phụ thuộc `coordinator`, `internal-chat`, `field-platform`, `organization_links`.
3. Quản trị 4 tầng (SaaS mẹ → ngành → chuỗi → cửa hàng) thấm vào chính sách thanh toán và thông báo.
4. Gói cước, credit AI và credit tin nhắn nằm ở `subscription`/`usage` của ALG.
