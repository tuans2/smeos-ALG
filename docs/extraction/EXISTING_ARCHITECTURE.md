# Thẻ chào (Greeting Card) — Kiến trúc hiện tại trong ALG

> **Trạng thái:** `DRAFT` · Giai đoạn 1 của dự án tách sản phẩm độc lập · Khảo sát ngày 14/11/2026 trên `main` @ `a799cfd5`
> **Phương pháp:** đọc mã thật (`src/`, `prisma/`, `render.yaml`, `tests/`) và đo bằng script duyệt import; tài liệu cũ chỉ dùng làm chỉ dẫn. Không sửa dòng mã nào.
> **Bộ tài liệu:** tệp này · [`DEPENDENCY_MAP.md`](DEPENDENCY_MAP.md) · [`BUSINESS_LOGIC_SPEC.md`](BUSINESS_LOGIC_SPEC.md) · [`DATABASE_MAPPING.md`](DATABASE_MAPPING.md) · [`EXTRACTION_RISK_ASSESSMENT.md`](EXTRACTION_RISK_ASSESSMENT.md)

## 1. "Greeting Card" trong ALG thực chất là gì

Tên mã `greeting-card` **không** phải công cụ thiết kế thiệp chúc mừng. Đó là **"Thẻ chào mẫu hoa" (Swipe Brochure)**: một kênh bán hàng tự phục vụ cho tiệm hoa.

- Tiệm gom sản phẩm (từ danh mục sản phẩm của ALG) thành **bộ sưu tập**, gửi khách một **link**.
- Khách mở link trên điện thoại (không đăng nhập, không cài app), vuốt xem mẫu, chọn, điền đơn, chuyển khoản qua **QR VietQR**, theo dõi đơn tới khi giao.
- Nhân viên tiệm (Sale, Điều hành, Điều phối) xử lý đơn qua quy trình 9 bước: xác nhận tiền, phân công thợ, ảnh thành phẩm, giao hàng, ảnh người nhận.

Hệ quả cho master prompt:

| Hạng mục master prompt nêu | Thực tế trong mã |
|---|---|
| Tạo và chỉnh sửa thiệp | Không có trình thiết kế thiệp. Có: tạo/sửa bộ sưu tập, chọn 1 trong 20 giao diện hiển thị, bật/tắt trường hiển thị. Lời nhắn thiệp chỉ là một ô văn bản trong đơn (`orders.card_message`). |
| Quản lý sản phẩm / thẻ mẫu | Bộ sưu tập tham chiếu bảng `products` của ALG. Module không sở hữu sản phẩm. |
| Xử lý và sinh ảnh | Ảnh ghép xem trước 1200×630 (`sharp`), ảnh OpenGraph, nén ảnh tải lên, AI thị giác đọc ảnh chuyển khoản / so ảnh thành phẩm với mẫu. Không sinh ảnh bằng AI. |
| Tải lên và lưu trữ ảnh | Ảnh chứng từ chuyển khoản, ảnh thành phẩm, ảnh người nhận, ảnh QC gia công. Lưu qua kho S3 dùng chung của ALG. |
| Xuất và tải xuống | Phiếu đơn cho khách, ảnh sơ đồ bằng chứng (`html-to-image`, `html2canvas`). |
| In ấn | Trang in hồ sơ bằng chứng đơn (`order-evidence-print.tsx`). Không in thiệp. |

Có một tính năng **khác** dễ nhầm: "Thẻ chào sản phẩm A6" (`src/modules/products/domain/sales-pitch-template.ts`), là thẻ ảnh tĩnh để in, nằm ngoài module `greeting-card`. Xem câu hỏi mở Q1 trong [`EXTRACTION_RISK_ASSESSMENT.md`](EXTRACTION_RISK_ASSESSMENT.md).

## 2. Nền tảng công nghệ

| Lớp | Hiện trạng |
|---|---|
| Web + API | Next.js 16 (App Router), React, TypeScript, một tiến trình phục vụ cả giao diện và `/api/v1` |
| CSDL | PostgreSQL qua Prisma 7 (`@prisma/adapter-pg`), 159 model trong một `schema.prisma` |
| Giao diện | Tailwind + thư viện `src/components/ui` (293 tệp bị Thẻ chào kéo theo), icon `@phosphor-icons/react`, `@base-ui/react`, `swr` |
| Kho tệp | S3-compatible (`STORAGE_*`), rơi về đĩa cục bộ khi phát triển |
| Bộ đệm / giới hạn tần suất | Redis (`ioredis`), tuỳ chọn |
| Triển khai | Render (`render.yaml`): 1 web, worker Python, 1 cron 5 phút |
| Worker Python | `workers/` **không** chứa mã Thẻ chào (grep 0 kết quả) |

## 3. Quy mô mã

| Khu vực | Tệp | Dòng | Tệp test |
|---|---|---|---|
| `src/modules/greeting-card` (domain 185 · use-cases 137 · infra 58 · adapters 23 · contracts 3) | 407 | 40.332 | 118 |
| `src/components/greeting-card` | 282 | 35.876 | 12 |
| `src/app/api/v1/greeting-card` | 67 | 1.992 | 0 |
| `src/app/api/v1/public/brochure` | 20 | 525 | 0 |
| `src/app/api/v1/public/greeting-catalog` | 5 | 132 | 0 |
| `tests/unit/greeting-card` | 47 | — | 47 |
| `tests/tenant` (tên chứa greeting/brochure) | 51 | — | 51 |
| `tests/e2e` (có nhắc brochure/the-chao) | 6 | — | 6 |

91 tệp `route.ts`, 111 handler HTTP. Lịch sử git: 36 commit chạm `src/modules/greeting-card`, mới nhất 12/11/2026 (repo đã được dựng lại baseline, lịch sử trước đó không còn).

## 4. Phân lớp bên trong module

Module tuân theo quy tắc ALG: `domain/` thuần TypeScript, Prisma chỉ ở `infra/`, SDK nhà cung cấp chỉ ở `adapters/`.

- **domain/** (~110 tệp luật): mã gửi và máy trạng thái phiên, giá và báo giá, chính sách thanh toán, khớp chuyển khoản, lịch giao, địa chỉ, quy trình 9 bước và SLA, phạm vi xem đơn, tin nhắn nội bộ, 20 giao diện, điều phối chuỗi và gia công.
- **use-cases/** (~105 tệp): điều phối nghiệp vụ; gọi sang 15 module ALG khác.
- **infra/** (55 repository): truy vấn Prisma vào 30 bảng, trong đó chỉ 11 bảng là `greeting_*`.
- **adapters/**: VietQR, Zalo ZNS, eSMS, Telegram, Zalo OA, WhatsApp, Messenger, Goong (toạ độ), Google Drive (ảnh thu nhỏ), AI thị giác.

## 5. Bề mặt người dùng

### 5.1 Trang

| Đường dẫn | Ai dùng | Đăng nhập |
|---|---|---|
| `/the-chao` | Nhân viên: Gửi nhanh 3 bước + 5 tab quản lý | Có |
| `/don-hang`, `/dieu-phoi`, `/cua-hang`, `/cai-dat`, `/san-pham/*` | Nhúng tab/thẻ Thẻ chào vào màn hình ALG khác | Có |
| `/b/<sendCode>` | Khách: link riêng | Không |
| `/s/<code>` → `/s/<code>/mo` | Khách: link chia sẻ có truy vết người gửi | Không |
| `/g/<id>`, `/bst/<orgSlug>/<catalogCode>` | Khách: link bộ sưu tập chung | Không |
| `/subcontract/<orderCode>` | Chi nhánh/đối tác gia công | Không (token trong link) |

Bốn tuyến khách có `opengraph-image.tsx` để hiện ảnh xem trước khi dán link vào Zalo/Facebook.

### 5.2 API

- **Nội bộ** `/api/v1/greeting-card/*`: 66 route (bộ sưu tập, link gửi, đơn và 20 thao tác trên đơn, theo dõi, tin nhắn, hộp việc, thống kê, tích hợp, chi nhánh chuỗi, yêu cầu huỷ/đổi/giảm giá).
- **Công khai** `/api/v1/public/brochure/*` (20 route) và `/api/v1/public/greeting-catalog/*` (5 route).
- **Route ALG khác gọi vào module** (31 tệp): `coordinator/orders/*`, `public/subcontract/*`, `branch-portal/orders`, `internal/chain-dispatch-sweep`, `members/*/chain-branch`, `public/payments/sepay`, webhook Zalo, proxy ảnh Google Drive, `public/catalog/*`.

Hợp đồng zod nằm ngoài module, trong `src/app/api/v1/_contracts/*greeting*` (9 tệp) và `public/_contracts/*greeting*` (5 tệp); OpenAPI sinh ở `docs/spec/contracts/openapi/`.

## 6. Xác thực, phân quyền, cách ly dữ liệu

| Cơ chế | Vị trí | Ghi chú |
|---|---|---|
| Đăng nhập email + mật khẩu, cookie phiên tra CSDL (`sessions`) | `modules/organization/use-cases/log-in`, `core/http/cookies` | Kèm cookie SSO JWT cho LocalBudd/SocialFlow — không cần ở sản phẩm độc lập |
| Ngữ cảnh tổ chức | `requireTenantContext()` → `TenantContext` | `organization_id` không bao giờ nhận từ client |
| Phân quyền theo mã năng lực | `core/rbac`, bảng `roles`, `role_capabilities`, `capability_overrides` | Thẻ chào dùng 10 mã (L1, R1–R6, R10, R11, F2); vai hiển thị suy từ năng lực |
| Cách ly tầng CSDL | Row Level Security, `DB_RLS_MODE` | Migration RLS có 33 dòng cho bảng `greeting_*` |
| Mã hoá dữ liệu cá nhân | `core/security/pii-*`, bảng `tenant_data_keys` | `greeting_sessions.customer_phone` mã hoá + cột băm + 4 số cuối |
| Bí mật tích hợp | `core/security/secret-box` (AES-256-GCM) | Cấu hình ZNS/Telegram lưu mã hoá trong `greeting_integrations` |
| Khách công khai | Mã gửi không đoán được, token chủ phiên ký bằng `SESSION_SECRET`, giới hạn theo IP, ô bẫy, 5 đơn/giờ/SĐT | Chưa có captcha |

## 7. Tác vụ nền

| Tác vụ | Cách chạy | Tệp |
|---|---|---|
| Bộ quét Thẻ chào: gửi lại tin lỗi, nhắc chuyển khoản, tự huỷ đơn quá hạn giữ, dọn | `setInterval` trong tiến trình web, khởi động ở `src/instrumentation.ts`, khoá cố vấn PostgreSQL (`core/runtime/infra/cluster-lock.ts`) để chỉ một tiến trình chạy | `use-cases/background-sweep-scheduler.ts` |
| Nhắc mốc gia công chuỗi M1–M4 | Cron Render 5 phút gọi `POST /api/v1/internal/chain-dispatch-sweep` kèm `CRON_SECRET` | `infra/chain-dispatch-sweep-query.ts` |
| Đọc ảnh chứng từ chuyển khoản bằng AI | Job nền qua `core/runtime/background` | `use-cases/process-payment-proof-job.ts` |

Cờ `GREETING_CARD_ENABLED=false` chỉ tắt bộ quét, không ẩn menu hay API (nợ đã ghi trong ALG).

## 8. Tích hợp bên ngoài

| Dịch vụ | Mục đích | Cấu hình |
|---|---|---|
| VietQR (`img.vietqr.io`) | Ảnh QR chuyển khoản | Tài khoản nhận ở `organizations.settings.brochure_payment` |
| SePay | Webhook báo có ngân hàng, tự khớp đơn | Khoá băm SHA-256 theo tổ chức + `SEPAY_PLATFORM_API_KEY` |
| Zalo ZNS, eSMS | Báo khách theo mốc đơn | Theo tổ chức, mã hoá |
| Telegram, Zalo OA, WhatsApp, Messenger, SMS | Báo nhân viên và chi nhánh | `TELEGRAM_*_BOT_TOKEN`, `ZALO_OA_*` (cấp nền tảng) + theo tổ chức |
| Goong | Toạ độ địa chỉ giao để xếp chi nhánh | `GOONG_API_KEY` |
| Google Drive / `lh3.googleusercontent.com` | Ảnh sản phẩm lưu trên Drive | Không khoá; qua proxy có chống SSRF |
| LLM thị giác qua `core/ai/gateway` (đa nhà cung cấp; đồ thị import có `@anthropic-ai/sdk`) | Đọc ảnh chuyển khoản, so ảnh thành phẩm, kiểm ảnh giao | Khoá nhà cung cấp AI cấp nền tảng, tính credit qua `modules/usage` |

## 9. Kiểm thử hiện có

- Unit: 118 tệp trong module + 12 trong components + 47 trong `tests/unit/greeting-card`.
- Cách ly tenant: 51 tệp trong `tests/tenant` chạy trên CSDL `*_test` thật.
- E2E Playwright: 6 tệp có luồng brochure.
- Baseline của lượt khảo sát này: xem mục "Nhật ký kiểm chứng" trong [`EXTRACTION_RISK_ASSESSMENT.md`](EXTRACTION_RISK_ASSESSMENT.md).

## 10. Tài liệu ALG liên quan (đã đối chiếu)

`docs/kien-truc/HIEN_TRANG_THE_CHAO.md`, `docs/audit/greeting-card-feature-spec.md`, `docs/kien-truc/THE_CHAO_HANH_TRINH_KHACH.md`, `docs/kien-truc/KE_HOACH_MA_TRAN_QUY_TRINH_THE_CHAO.md`, `docs/kien-truc/KIEN_TRUC_SSOT_DON_HANG_DA_NGUON.md`.

Các tài liệu này lệch mã ở vài con số (ví dụ ghi "30+ route", "14 repository"; mã hiện có 91 route, 55 repository) vì module đã lớn thêm sau khi tài liệu được viết: điều phối chuỗi, gia công, cổng chi nhánh, thay hoa, yêu cầu đổi/huỷ đơn, VAT.
