# Sản phẩm Thẻ chào độc lập — Ranh giới tích hợp

> **Trạng thái:** `DRAFT` · Giai đoạn 2 · 15/11/2026 · Chờ PO duyệt
> Tệp này xác định: sản phẩm mới nói chuyện với ai, qua hợp đồng nào; ranh giới với ALG; và các điểm mở rộng để lại cho phần đã hoãn.

## 1. Ranh giới với ALG

**Lúc chạy: không có kết nối nào.** Sản phẩm mới không gọi API của ALG, không đọc CSDL của ALG, không dùng chung kho tệp, cookie, khoá mã hoá hay tài khoản nhà cung cấp.

| Khía cạnh | ALG | Sản phẩm mới |
|---|---|---|
| Repo | `tuans2/smeos-ALG` | `tuans2/TheChaoSP` |
| CSDL | Của ALG | Riêng |
| Tên miền, cookie | `floraos_session`, `floraos_sso` | Tên miền và tên cookie riêng |
| Khoá `SESSION_SECRET`, `PII_ENCRYPTION_KEY`, `INTEGRATION_TOKEN_SECRET` | Của ALG | Sinh mới, không dùng lại |
| Tài khoản SePay, Zalo, Sentry, APNs/FCM | Của ALG | Riêng |
| Thẻ chào trong ALG | Tiếp tục hoạt động nguyên trạng | — |

**Lúc phát triển: quan hệ nguồn gốc một chiều.** Mã được sao chép từ ALG tại commit `a799cfd5`. Repo mới ghi tệp `docs/PROVENANCE.md` liệt kê từng thư mục nguồn và commit gốc, để khi ALG sửa lỗi trong một luật đã sao chép có thể đối chiếu và mang sang có chủ đích. Không có submodule, không có gói dùng chung.

**Thay đổi trong ALG do dự án này:** chỉ các tệp tài liệu ở `docs/extraction/` và `docs/architecture/` cùng mục đăng ký tài liệu, trên nhánh `Standalone_app_Greetingcard`. Không tệp mã, schema, CI hay cấu hình nào của ALG bị sửa.

**Điểm tích hợp tuỳ chọn về sau** (không làm ở dự án này, mỗi mục cần PO duyệt riêng):

1. Công cụ xuất dữ liệu một tiệm từ ALG và nhập vào sản phẩm mới (xem `DATABASE_MAPPING.md` §7).
2. Chuyển hướng link `/b`, `/s`, `/g`, `/bst` từ tên miền ALG sang sản phẩm mới cho tiệm đã chuyển.
3. Gỡ Thẻ chào khỏi ALG.

## 2. Hợp đồng API của sản phẩm mới

Một API `/api/v1`, bốn nhóm, mỗi nhóm một cơ chế xác thực:

| Nhóm | Đường dẫn | Ai gọi | Xác thực |
|---|---|---|---|
| Nhân viên | `/api/v1/{catalogs,send-links,orders,tracking,messages,inbox,stats,settings,products,members,…}` | Web quản trị, ứng dụng di động | Cookie phiên hoặc `Authorization: Bearer` |
| Khách công khai | `/api/v1/public/brochure/*`, `/api/v1/public/catalog/*` | Trình duyệt của khách | Mã gửi + token chủ phiên; giới hạn theo IP |
| Webhook vào | `/api/v1/public/payments/sepay` | SePay | Khoá băm theo tổ chức |
| Nội bộ | `/api/v1/internal/{sweep,health}` | Cron | `CRON_SECRET` |

Quy tắc hợp đồng:

- Hợp đồng zod nằm ở `packages/contracts`, là nguồn duy nhất cho kiểm đầu vào ở máy chủ, kiểu ở client và tài liệu OpenAPI 3.1 sinh tự động (kế thừa cách ALG đang làm).
- Khoá JSON `snake_case`; danh sách phân trang dạng `{ data, next_cursor, total }`; lỗi dạng `{ error: { code, message } }` với mã ổn định.
- Đường dẫn giữ tiền tố `/api/v1`. Đường dẫn nội bộ bỏ đoạn `greeting-card/` của ALG; route công khai giữ nguyên hình dạng để mã trang khách mang sang không đổi.
- Thay đổi phá vỡ chỉ qua `/api/v2`. Ứng dụng di động đã phát hành không cập nhật cùng lúc với máy chủ, nên máy chủ phải tương thích ngược ít nhất hai bản phát hành di động; app gửi header phiên bản và máy chủ có thể trả "cần cập nhật".
- Mọi route khai báo năng lực cần có; một test kiến trúc liệt kê route không có gác cổng (giữ `route-capability-guard.test.ts`).

## 3. Dịch vụ bên ngoài

Mỗi dịch vụ đứng sau một port trong `apps/web/src/core/ports`, cài đặt ở `adapters/`. Thiếu cấu hình thì tính năng tắt mềm và giao diện nói rõ, ứng dụng vẫn chạy (đây là hành vi hiện có của ALG).

| Dịch vụ | Chiều | Port | Bản đầu | Khi lỗi |
|---|---|---|---|---|
| VietQR | Ra | `PaymentQrProvider` | Có | Hiện số tài khoản và nội dung chuyển khoản dạng chữ |
| SePay | Vào (webhook) | `BankFeedProvider` | Có | Giao dịch vào hàng chờ khớp tay; idempotent theo mã giao dịch |
| Zalo ZNS | Ra | `CustomerMessageProvider` | Có | Ghi `FAILED`, bộ quét gửi lại; ngắt mạch khi lỗi liên tiếp |
| eSMS | Ra | `CustomerMessageProvider` | Có | Như trên |
| APNs, FCM | Ra | `PushProvider` | Có | Ghi nhật ký; token hỏng bị xoá |
| Email giao dịch | Ra | `EmailProvider` | Có (xác minh email, đặt lại mật khẩu) | Thử lại có giới hạn |
| Kho S3 | Ra | `StorageProvider` | Có | Lỗi tải lên trả về cho người dùng; không ghi đĩa cục bộ ở production |
| Redis | Ra | (giới hạn tần suất) | Tuỳ chọn | Rơi về bộ đếm trong tiến trình |
| Sentry | Ra | — | Có | Không ảnh hưởng luồng |
| Google Drive (ảnh thu nhỏ) | Ra | `RemoteImageProxy` | Có, qua proxy chống SSRF | Ảnh thay thế |
| Telegram, Zalo OA, WhatsApp, Messenger | Ra | `StaffChannelProvider` | **Không** (thay bằng thông báo đẩy) | — |
| Goong | Ra | `Geocoder` | **Không** (thuộc điều phối chuỗi) | — |
| LLM thị giác | Ra | `VisionProvider` | **Không** | — |

Mọi lời gọi ra có thời hạn, số lần thử lại có giới hạn, và không ghi bí mật hay dữ liệu cá nhân vào nhật ký.

## 4. Điểm mở rộng cho phần đã hoãn

Mục tiêu: bật lại chuỗi/gia công hoặc AI sau này mà không phải sửa luồng bán hàng lõi.

| Phần hoãn | Điểm nối trong lõi | Cách để ngỏ |
|---|---|---|
| Chuỗi và gia công | Sau bước "xác nhận tiền", đơn đi vào xưởng | Lõi phát sự kiện miền `order.ready_for_production`; bản đầu chỉ có trình xử lý "xưởng của chính tiệm". Module chuỗi sau này đăng ký thêm trình xử lý. Cột `orders.branch_id` giữ nguyên |
| AI đọc chứng từ | Sau khi khách tải ảnh chuyển khoản | Port `PaymentProofAnalyzer`; bản đầu cài đặt rỗng trả "chưa phân tích", nhân viên xác nhận tay như hiện tại |
| AI so ảnh thành phẩm | Sau khi tải ảnh thành phẩm | Port `PhotoMatcher`; cài đặt rỗng |
| Kênh báo nhân viên khác | `notifyStaff()` | Port `StaffChannelProvider` có sẵn; bản đầu đăng ký hộp thư trong app và thông báo đẩy |
| Ngành khác ngoài hoa | Nhãn và trường hiển thị | Giữ khoá `organizations.settings.industry`; bản đầu chỉ có hồ sơ ngành hoa |
| Cổng thu phí thuê bao | `billing` | Port `SubscriptionGateway`; bản đầu kích hoạt thủ công |

Sự kiện miền bản đầu là hàm gọi trực tiếp trong cùng tiến trình (không hàng đợi, không bus). Chỉ nâng lên hàng đợi khi có nhu cầu đo được.

Mã của phần hoãn **không** được sao chép sang repo mới ở Giai đoạn 3. Danh sách 137 tệp bị loại được ghi trong `docs/PROVENANCE.md` để lấy lại sau.

## 5. Ranh giới giữa các gói và ứng dụng

| Từ → Đến | Được phép | Cấm |
|---|---|---|
| `apps/mobile` → máy chủ | HTTPS tới `/api/v1` qua client sinh từ `contracts` | Truy cập CSDL, chứa luật tính tiền, chứa bí mật ngoài token phiên |
| `packages/staff-ui` → dữ liệu | Client API được tiêm | `fetch` trực tiếp tới URL gắn cứng; import `next/*` ngoài lớp điều hướng trừu tượng |
| Trang khách → máy chủ | Route công khai | Route nhân viên |
| `apps/web` use-case → nhà cung cấp | Qua port | Import SDK trực tiếp |
| Mọi nơi → `organization_id` | Từ `requireTenantContext()` | Từ thân yêu cầu, tham số truy vấn, header |

Luật tính tiền chỉ chạy ở máy chủ. Client (web và di động) có thể dùng `packages/domain` để hiển thị ước tính, nhưng số ghi vào đơn luôn do máy chủ tính lại.

## 6. Liên kết sâu

| Liên kết | Mở ở đâu |
|---|---|
| `https://<tên miền>/b/…`, `/s/…`, `/g/…`, `/bst/…` | Luôn mở web. Khách không có app |
| `https://<tên miền>/app/orders/<id>`, `/app/inbox` | Universal Links (iOS) và App Links (Android) mở ứng dụng nhân viên; không có app thì mở web quản trị |
| Thông báo đẩy | Mang đường dẫn `/app/…`; app điều hướng sau khi kiểm phiên |

Tệp `apple-app-site-association` và `assetlinks.json` do `apps/web` phục vụ; chỉ khai các đường dẫn `/app/*` để link của khách không bao giờ bị app bắt.

## 7. Dữ liệu ra khỏi hệ thống

| Đích | Dữ liệu | Căn cứ |
|---|---|---|
| Zalo ZNS, eSMS | Số điện thoại khách, nội dung theo mẫu | Khách cung cấp số để nhận thông tin đơn |
| SePay | Không gửi; chỉ nhận | — |
| APNs, FCM | Mã thiết bị, tiêu đề thông báo không chứa dữ liệu cá nhân của khách | — |
| Sentry | Lỗi đã lọc dữ liệu cá nhân | — |
| VietQR | Số tài khoản của tiệm, số tiền, mã đơn (trong URL ảnh) | — |

Bảng này là đầu vào cho nhãn quyền riêng tư của Apple và biểu mẫu Data Safety của Google ở Giai đoạn 6.
