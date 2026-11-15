# Sản phẩm Thẻ chào độc lập — Quyết định công nghệ

> **Trạng thái:** `DRAFT` · Giai đoạn 2 · 15/11/2026 · Chờ PO duyệt
> Mỗi quyết định ghi: lựa chọn, phương án đã cân nhắc, bằng chứng, điều kiện xét lại.

## 1. Tóm tắt

| # | Hạng mục | Quyết định |
|---|---|---|
| D1 | Backend và web | Giữ Next.js 16 + React 19 + TypeScript |
| D2 | CSDL | Giữ PostgreSQL + Prisma 7, đa tổ chức bằng `organization_id` + Row Level Security |
| D3 | Ứng dụng di động | **Capacitor** bọc giao diện nhân viên đóng gói sẵn trong app, kèm plugin gốc |
| D4 | Tổ chức repo | npm workspaces: 2 ứng dụng + 4 gói |
| D5 | Xác thực di động | Token phiên mờ, cùng bảng `sessions` |
| D6 | Thanh toán gói | Không bán gói trong app |
| D7 | Thông báo đẩy | APNs và FCM qua plugin Push Notifications |
| D8 | Hạ tầng | Render (web, cron, PostgreSQL, Redis) + kho S3-compatible |
| D9 | Giám sát | Sentry + nhật ký JSON |
| D10 | CI/CD | GitHub Actions; build iOS trên máy chạy macOS |

## 2. D1–D2: Giữ nền tảng backend

**Lựa chọn:** Next.js 16.4, React 19.3, Prisma 7.10, PostgreSQL, Tailwind 4, Vitest 5, Playwright — đúng phiên bản ALG đang chạy.

**Lý do:** 79.000 dòng mã và khoảng 230 tệp test của Thẻ chào viết trên nền này. Bộ test nền đo ngày 14/11/2026 xanh hoàn toàn (unit 875/875 tệp, tenant 310/310 tệp). Đổi khung nghĩa là viết lại và mất lưới an toàn đó.

**Đã cân nhắc:** tách API thành dịch vụ riêng (NestJS/Fastify). Loại: thêm một dịch vụ để vận hành mà không giải quyết vấn đề nào hiện có; 91 route đã viết theo `defineRoute` của Next.

**Xét lại khi:** API cần mở rộng độc lập với web (xem `SCALABILITY_STRATEGY.md` §5).

## 3. D3: Kiến trúc di động

### 3.1 Bằng chứng đo ngày 15/11/2026

Chạy ALG cục bộ, đăng nhập tài khoản seed, mở `/the-chao` trên iPhone 13 giả lập (390×844, Chromium) và đo năm tab quản lý:

| Chỉ số | Kết quả |
|---|---|
| Tràn ngang toàn trang | 0/6 màn hình (`scrollWidth` = 390) |
| Điều hướng | Đã có thanh tab đáy 5 mục, nút máy ảnh ở giữa, menu ẩn |
| Phần tử bấm được nhỏ hơn 44 px một chiều | 17–29 trên 29–40 phần tử mỗi màn hình |
| Phần tử bấm được nằm ngoài khung nhìn | 3 mỗi màn hình (thanh tab cuộn ngang) |
| Phần tử chữ có cỡ dưới 12 px | 17–24 mỗi màn hình |

Phân tích tĩnh `src/components/greeting-card`: 218/228 tệp là client component; dữ liệu lấy qua `swr` gọi `/api/v1`; trang `/the-chao` là client component. Chỉ 6 tệp dùng bảng, 3 tệp có thao tác chỉ hiện khi rê chuột.

Giới hạn của phép đo: CSDL seed không có đơn, nên đo trên trạng thái rỗng; chưa đo trên thiết bị thật, chưa đo hiệu năng cuộn với danh sách dài.

**Kết luận từ số liệu:** giao diện nhân viên hiện có **đã được thiết kế cho điện thoại**, không phải giao diện máy tính. Vấn đề còn lại là kích thước vùng chạm và cỡ chữ, sửa được trong `packages/staff-ui`. Điều này thay đổi nhận định sơ bộ ở Giai đoạn 1 (khi đó tôi nghiêng về Expo vì chưa đo).

### 3.2 So sánh

| Tiêu chí | Capacitor (đóng gói giao diện trong app) | Expo / React Native | PWA / TWA |
|---|---|---|---|
| Tái dùng giao diện hiện có (~250 tệp, ~31.000 dòng sau khi bỏ chuỗi và AI) | Gần như toàn bộ | Không; dựng lại mọi màn hình | Toàn bộ |
| Tái dùng `domain` và `contracts` | Có | Có | Có |
| Camera, thư viện ảnh | Plugin gốc | Gốc | Hạn chế trên iOS |
| Thông báo đẩy | APNs/FCM qua plugin | Gốc | iOS chỉ khi cài ra màn hình chính; không qua App Store |
| Liên kết sâu, vòng đời app | Plugin App | Gốc | Hạn chế |
| Cảm giác gốc (chuyển cảnh, cử chỉ, cuộn) | Trung bình; cần chỉnh tay | Tốt nhất | Thấp |
| Rủi ro Apple 4.2 (app chỉ là web bọc) | Trung bình; giảm bằng đóng gói tài nguyên trong app + tính năng gốc | Thấp | Không lên App Store được |
| Hai bản giao diện phải bảo trì | Không | Có (web và RN) | Không |
| Công sức ước lượng tới bản thử nội bộ | Thấp–trung bình | Cao | Thấp |

### 3.3 Quyết định

**Capacitor**, với ba điều kiện bắt buộc để không thành "web bọc lại":

1. **Giao diện đóng gói trong app**, không trỏ WebView tới URL từ xa. `apps/mobile` dựng một SPA tĩnh từ `packages/staff-ui`, nạp từ bộ nhớ máy; mở app không cần mạng để hiện khung và dữ liệu đã lưu.
2. **Tính năng gốc thật**: Camera, thông báo đẩy, liên kết sâu, trạng thái mạng, lưu trữ bảo mật, chia sẻ hệ thống (gửi link cho khách qua Zalo), phản hồi rung, xử lý vùng an toàn và nút quay lại Android.
3. **Đạt ngưỡng chất lượng** ở Giai đoạn 4–5: mọi vùng chạm ≥ 44×44 pt, chữ ≥ 12 px, không tràn ngang, đủ bốn trạng thái (đang tải, rỗng, lỗi, thành công) trên mọi màn hình, có hành vi khi mất mạng.

**Vì sao không Expo:** phải dựng lại toàn bộ màn hình nhân viên trong khi bản web đã hợp điện thoại; master prompt yêu cầu không viết lại khi không cần. Sau đó phải bảo trì hai bản giao diện.

**Rủi ro kỹ thuật cần chứng minh sớm:** Next.js không xuất tĩnh được một ứng dụng có API và trang SSR. Vì vậy vỏ di động là một điểm vào riêng (`apps/mobile`, dựng bằng Vite) dùng chung `packages/staff-ui`; các thành phần hiện import `next/link`, `next/navigation` phải đi qua một lớp điều hướng trừu tượng. Việc đầu tiên của Giai đoạn 4 là một bản thử: ba màn hình thật (đăng nhập, theo dõi đơn, chụp ảnh thành phẩm) chạy trong vỏ Capacitor trên Android. Nếu bản thử cho thấy chi phí tách khỏi Next vượt quá chi phí dựng lại, hoặc hiệu năng WebView không đạt, quay lại so sánh với Expo và trình PO.

**Giới hạn môi trường:** bản thử và build Android làm được trong CI Linux. Build iOS cần máy macOS; mọi hạng mục iOS giữ trạng thái NOT VERIFIED cho tới khi chạy trên máy chạy macOS của GitHub Actions bằng tài khoản Apple của PO.

## 4. D4: Tổ chức repo

**Lựa chọn:** npm workspaces, `apps/web`, `apps/mobile`, `packages/{domain,contracts,staff-ui,ui}`.

**Đã cân nhắc:** (a) một ứng dụng Next duy nhất + thư mục Capacitor — loại vì vỏ di động không thể dùng chung bản dựng với API; (b) hai repo — loại vì giao diện nhân viên và hợp đồng API phải đổi cùng lúc; (c) Turborepo/Nx — hoãn, chưa có vấn đề thời gian dựng để giải.

## 5. D5: Xác thực di động

**Lựa chọn:** đăng nhập trả về token ngẫu nhiên 256 bit; máy chủ lưu băm SHA-256 trong `sessions` kèm loại thiết bị; app lưu trong Keychain/Keystore; mỗi yêu cầu gửi `Authorization: Bearer`.

**Lý do:** cookie `SameSite=Lax` và bộ kiểm `Origin` của ALG không hoạt động với nguồn `capacitor://localhost`. Token mờ tra CSDL giữ được khả năng thu hồi tức thì và "đăng xuất thiết bị khác" như hiện tại.

**Đã cân nhắc:** JWT tự chứa — loại vì không thu hồi được nếu không thêm danh sách chặn; OAuth/đăng nhập mạng xã hội — hoãn. Lưu ý: nếu sau này thêm đăng nhập bên thứ ba trên iOS thì phải có cả "Sign in with Apple" (Guideline 4.8).

## 6. D6: Thanh toán và tuân thủ cửa hàng

| Luồng tiền | Cách làm | Căn cứ |
|---|---|---|
| Khách trả tiền hoa cho tiệm | Chuyển khoản VietQR, ngoài hệ thống thanh toán của cửa hàng ứng dụng; diễn ra trên web, không trong app | Hàng hoá vật chất không dùng In-App Purchase (App Store Review Guideline 3.1.3(e); chính sách thanh toán Google Play loại trừ hàng hoá vật chất) |
| Tiệm trả phí thuê bao | Mua trên web; app không có nút mua, không dẫn link mua | Tránh yêu cầu In-App Purchase của Guideline 3.1.1; phương án dựa trên 3.1.3(c) (dịch vụ doanh nghiệp) chỉ áp dụng khi bán trực tiếp cho tổ chức — cần PO xác nhận mô hình bán trước Giai đoạn 6 |

Các yêu cầu khác đã xác định, xử lý ở Giai đoạn 4–6: xoá tài khoản trong app (5.1.1(v) và chính sách xoá tài khoản của Google Play); chuỗi mô tả quyền camera và thư viện ảnh; nhãn quyền riêng tư và biểu mẫu Data Safety (số điện thoại, địa chỉ, ảnh, mã thiết bị); tài khoản dùng thử cho người duyệt app. Nội dung các điều khoản sẽ được đối chiếu lại với văn bản hiện hành của Apple và Google ở Giai đoạn 6; tài liệu này chưa làm việc đó.

## 7. D7: Thông báo đẩy

**Lựa chọn:** plugin Push Notifications của Capacitor; máy chủ gửi thẳng tới APNs (HTTP/2, khoá `.p8`) và FCM (HTTP v1). Bảng `device_tokens` theo người dùng và tổ chức. Web push hiện có của ALG không mang sang bản đầu.

**Lý do:** nhân viên ALG hiện nhận việc qua Telegram/Zalo; hai kênh đó thuộc phạm vi chuỗi đã hoãn hoặc cần tài khoản nền tảng. Thông báo đẩy gốc thay thế trực tiếp và là lý do chính để có app.

**Phụ thuộc mới:** không thêm SDK bên thứ ba cho việc gửi; ký JWT cho APNs và gọi HTTP bằng thư viện chuẩn của Node.

## 8. D8: Hạ tầng

**Lựa chọn:** Render cho web, cron, PostgreSQL và Redis; kho tệp S3-compatible (Cloudflare R2 hoặc tương đương); khu vực Singapore.

**Lý do:** đội đã vận hành ALG trên Render với cùng dạng `render.yaml`; không có lý do kỹ thuật để học nền khác cho bản đầu. Ứng dụng không dùng API riêng của Render ngoài biến `RENDER_EXTERNAL_URL`, sẽ được trừu tượng thành `PUBLIC_APP_URL`.

**Cần PO xác nhận:** đây là dịch vụ trả phí và tài khoản do PO sở hữu. Nếu PO chọn nền khác, phần thay đổi giới hạn ở tệp hạ tầng và pipeline.

## 9. D9–D10: Giám sát và CI/CD

- **Sentry**: `@sentry/nextjs` (ALG đang dùng bản 11.10) cho web và API; `@sentry/capacitor` cho di động. Lọc dữ liệu cá nhân trước khi gửi.
- **GitHub Actions**: kiểm kiểu, lint, unit, test tenant trên PostgreSQL dịch vụ, kiểm migration khớp schema, quét bí mật (gitleaks), `npm audit`, build web; build Android (AAB) trên Linux; build iOS trên máy chạy macOS với khoá App Store Connect API. Chi tiết ở Giai đoạn 7.

## 10. Phụ thuộc mới so với phần mã mang từ ALG

| Gói | Dùng cho | Ghi chú |
|---|---|---|
| `@capacitor/core`, `cli`, `ios`, `android` | Vỏ di động | Bắt buộc theo D3 |
| `@capacitor/camera`, `push-notifications`, `app`, `network`, `share`, `haptics`, `status-bar`, `splash-screen` | Tính năng gốc | Plugin chính thức |
| Một plugin lưu trữ bảo mật (Keychain/Keystore) | Token phiên | Chọn ở bản thử Giai đoạn 4 sau khi kiểm tình trạng bảo trì |
| `vite`, `@vitejs/plugin-react`, một bộ định tuyến SPA | Dựng vỏ di động | Chỉ trong `apps/mobile` |
| `@sentry/capacitor` | Báo lỗi di động | |

Gói bỏ đi so với đồ thị hiện tại: `@anthropic-ai/sdk` (AI hoãn), `nodemailer` nếu email giao dịch dùng API nhà cung cấp, một trong hai `html-to-image` / `html2canvas` sau khi kiểm nơi dùng.

## 11. Quyết định có chủ đích hoãn

| Hạng mục | Lý do hoãn | Điều kiện làm |
|---|---|---|
| Chuỗi và gia công | Q2 | PO yêu cầu; ranh giới ở `INTEGRATION_BOUNDARIES.md` §4 |
| AI thị giác | Q3 | PO yêu cầu; cần cổng AI và khai báo cửa hàng |
| Cổng thu phí thuê bao tự động | Chưa chốt mô hình giá | Sau Q4 chi tiết |
| Chế độ ngoại tuyến đầy đủ (ghi khi mất mạng) | Rủi ro xung đột dữ liệu tiền | Bản đầu: đọc dữ liệu đã lưu + hàng chờ tải ảnh |
| Đa ngôn ngữ ngoài vi/en | Chưa có nhu cầu | — |
