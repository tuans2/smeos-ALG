# Thẻ chào — Đánh giá rủi ro tách và đề xuất hướng đi

> **Trạng thái:** `DRAFT` · Giai đoạn 1 · 14/11/2026 · `main` @ `a799cfd5`
> Tệp này tổng hợp kết luận khảo sát, các quyết định cần PO chốt, sổ rủi ro, chiến lược tách đề xuất và nhật ký kiểm chứng. Kiến trúc chi tiết thuộc Giai đoạn 2 (`docs/architecture/`), chỉ viết sau khi phần này được duyệt.

## 1. Kết luận khảo sát

1. **Tách được, nhưng không phải việc "bê một module".** Thẻ chào có ~79.000 dòng mã riêng và cần thêm ~45.500 dòng mã ALG để chạy. Về dữ liệu nó dùng 83/159 bảng, trong đó chỉ 11 bảng là của riêng. Sản phẩm độc lập trên thực tế là một **hệ thống bán hàng thu nhỏ**: tổ chức, người dùng, phân quyền, sản phẩm, đơn hàng, khách, thông báo, kho tệp.
2. **Tên gọi gây hiểu sai phạm vi.** Đây là kênh bán hoa qua link (Swipe Brochure), không phải ứng dụng thiết kế thiệp. Vài hạng mục trong master prompt (chỉnh sửa thiệp, in thiệp, sinh ảnh) không tồn tại trong mã.
3. **ALG không cần thay đổi để sản phẩm mới ra đời.** Cách an toàn nhất là sao chép có chọn lọc sang repo mới và để ALG nguyên trạng. Việc gỡ Thẻ chào khỏi ALG khó hơn nhiều (~125 tệp ALG khác đang dùng nó) và không nằm trong đề xuất này.
4. **Phần lõi có chất lượng đủ để tái dùng.** Lớp `domain/` thuần TypeScript, có 177 tệp unit test riêng và 51 tệp test cách ly tenant. Đây là tài sản chính cần giữ.

## 2. Quyết định cần PO chốt trước Giai đoạn 2

| # | Câu hỏi | Vì sao phải hỏi | Đề xuất của tôi |
|---|---|---|---|
| Q1 | Sản phẩm cần tách có đúng là "Thẻ chào mẫu hoa" (bán hàng qua link) không? Có gồm "Thẻ chào sản phẩm A6" để in không? | Hai tính năng trùng tên; master prompt mô tả gần với loại thứ hai | Chỉ tách Thẻ chào mẫu hoa; A6 để sau |
| Q2 | Bản đầu có gồm nghiệp vụ **chuỗi và gia công** (điều phối chi nhánh, cửa hàng đối tác, cổng chi nhánh, phí gia công) không? | Phần này kéo theo `coordinator`, `internal-chat`, `field-platform`, `organization_links`: thêm ~10–15 bảng và ~60 tệp | Không đưa vào bản đầu; giữ ranh giới để bật sau |
| Q3 | Bản đầu có gồm tính năng **AI** (đọc ảnh chuyển khoản, so ảnh thành phẩm) không? | Cần cổng AI, tính credit, khoá nhà cung cấp AI, và khai báo riêng trên cửa hàng ứng dụng | Không ở bản đầu; không ảnh hưởng luồng bán hàng |
| Q4 | Mô hình kinh doanh: SaaS nhiều tiệm tự đăng ký, hay cài riêng cho từng tiệm? Chỉ ngành hoa hay đa ngành? Thu phí thế nào? | Quyết định đa tổ chức, gói cước, và rủi ro thanh toán trong app của Apple | SaaS đa tổ chức, giữ `organization_id` + RLS; ngành hoa trước |
| Q5 | Có cần **chuyển dữ liệu** tiệm đang dùng Thẻ chào trên ALG sang sản phẩm mới không? Tiệm ALG có tiếp tục dùng bản trong ALG không? | Quyết định có phải xử lý khoá mã hoá, sao chép tệp, giữ id và chuyển hướng link cũ | Bản đầu khởi tạo trắng; công cụ chuyển dữ liệu làm sau nếu cần |
| Q6 | Ứng dụng di động phục vụ ai? | Khách mua hoa hiện không cài gì, chỉ mở link; ép cài app sẽ phá kênh bán | App dành cho **nhân viên tiệm**; khách tiếp tục dùng web |
| Q7 | Tên sản phẩm, tên miền, bundle id; tài khoản Apple Developer, Google Play, hosting, S3, SePay, Zalo OA, Telegram | Không có thì không build ký được và không nộp được | PO cung cấp trước Giai đoạn 6 |

## 3. Sổ rủi ro

Mức: **C** cao · **TB** trung bình · **T** thấp.

| ID | Rủi ro | Khả năng | Tác động | Giảm thiểu |
|---|---|---|---|---|
| R1 | Phạm vi phình: kéo theo gần nửa ALG, repo mới thành bản sao ALG khó bảo trì | C | C | Chốt Q2–Q4; thay `organization`, `notification`, `subscription`, `usage` bằng lớp nền tối giản thay vì sao chép; đặt trần số bảng |
| R2 | Hồi quy nghiệp vụ tiền (giá, cọc, khớp chuyển khoản, voucher) khi cắt phụ thuộc | TB | C | Mang toàn bộ test `domain/` và test tenant sang trước, chạy xanh rồi mới cắt; không sửa `domain/` trong đợt tách |
| R3 | Hai bản mã phân kỳ: lỗi sửa ở ALG không sang sản phẩm mới và ngược lại | C | TB | Ghi commit gốc `a799cfd5` vào repo mới; quy trình đối chiếu định kỳ; cân nhắc gói dùng chung cho `domain/` ở giai đoạn sau |
| R4 | Vô tình làm hỏng ALG | T | C | Không sửa mã ALG; nhánh này chỉ thêm tài liệu; mọi thay đổi ALG cần duyệt riêng và chạy đủ cổng CI |
| R5 | Lỗ hổng cách ly tổ chức khi dựng lại lớp tenancy | TB | C | Giữ nguyên `requireTenantContext`, `scopedWhere`, RLS; mang bộ test tenant; quy tắc 404 thay 403 |
| R6 | Dữ liệu cá nhân: SĐT, địa chỉ người nhận, ảnh chứng từ ngân hàng | TB | C | Giữ mã hoá PII theo tổ chức; chính sách lưu giữ; khai báo quyền riêng tư cửa hàng; luồng xoá tài khoản và dữ liệu |
| R7 | App bị Apple từ chối vì chỉ là web bọc lại (Guideline 4.2) | TB | C | Thiết kế app cho luồng nhân viên với camera, thông báo đẩy, liên kết sâu; quyết định kiến trúc ở Giai đoạn 2 dựa trên đo đạc màn hình hiện có |
| R8 | Thanh toán trong app: nếu bán gói SaaS bên trong app iOS thì phải dùng In-App Purchase (3.1.1) | TB | TB | Hàng hoá vật chất (hoa) chuyển khoản là hợp lệ (3.1.3(e)); không bán gói trong app, hoặc tính phương án IAP — phụ thuộc Q4 |
| R9 | Yêu cầu xoá tài khoản trong app (Apple 5.1.1(v), Google Play) chưa có trong ALG | C | TB | Xây ở Giai đoạn 3–4 |
| R10 | Không build và kiểm được iOS trong môi trường này (Linux, không Xcode, không chứng chỉ) | C | TB | Dùng dịch vụ build đám mây bằng tài khoản của PO; mọi hạng mục iOS chưa chạy thật ghi NOT VERIFIED |
| R11 | Bộ quét nền chạy trong tiến trình web: dịch vụ ngủ đông hoặc khởi động lại thì bỏ sót lượt quét (chạy trùng đã được chặn bằng khoá cố vấn PostgreSQL) | TB | TB | Chuyển sang cron/hàng đợi riêng ở sản phẩm mới; giữ khoá hiện có |
| R12 | SQL thô và thao tác JSONB (12 repository) vỡ khi schema thu gọn | TB | TB | Giữ nguyên tên bảng và cột; test tenant phủ các repository này |
| R13 | Tích hợp theo tài khoản nền tảng ALG (bot Telegram, Zalo OA, SePay) không dùng lại được | C | TB | Tài khoản mới cho sản phẩm; cấu hình qua môi trường; tính năng tắt mềm khi thiếu khoá (đã là hành vi hiện tại) |
| R14 | Link khách đã nhận trên tên miền ALG chết nếu chuyển tiệm sang sản phẩm mới | T (nếu Q5 = không) | C | Giữ id và mã; chuyển hướng 301 từ ALG — cần duyệt riêng vì là thay đổi ALG |
| R15 | Bảng sự kiện chỉ-ghi-thêm tăng không giới hạn | TB | T | Chính sách lưu giữ ở sản phẩm mới |
| R16 | Thư viện giao diện 293 tệp và quy tắc Design System của ALG mang sang nguyên khối, sau đó trôi | TB | T | Sao chép một lần, ghi nguồn; sản phẩm mới có bộ token thương hiệu riêng |
| R17 | Mã thử nghiệm lọt vào bản thương mại (`lib/mock-data`, 8 deck "legacy") | TB | TB | Truy nơi dùng ở Giai đoạn 3; mỗi deck phải qua test đặt đơn hoặc bị loại |

## 4. Chiến lược tách

| Phương án | Mô tả | Đánh giá |
|---|---|---|
| **A. Sao chép theo lát dọc rồi cắt tỉa** | Chép mã riêng + phần ALG cần thiết sang repo mới; thay các module nặng bằng lớp nền tối giản; test dẫn đường | **Đề xuất.** Giữ nghiệp vụ đã kiểm chứng, không đụng ALG, độc lập hoàn toàn lúc chạy |
| B. Sản phẩm mới gọi API của ALG | Chỉ tách giao diện, dữ liệu vẫn ở ALG | Loại: vi phạm yêu cầu không phụ thuộc ALG lúc chạy |
| C. Viết lại từ đầu | Dựng mới theo đặc tả | Loại: bỏ ~230 tệp test và hàng trăm luật đã chỉnh qua sự cố thật |
| D. Gói dùng chung | Tách `domain/` thành gói, ALG và sản phẩm mới cùng dùng | Hoãn: tốt để chống phân kỳ (R3) nhưng buộc sửa ALG và ràng buộc lịch phát hành hai bên |

### Trình tự đề xuất cho phương án A

1. Repo mới `tuans2/TheChaoSP`: khung Next.js + Prisma + CI, lịch sử git riêng, ghi commit gốc ALG.
2. Chép `domain/` và test của nó; chạy xanh (chưa cần CSDL).
3. Dựng schema thu gọn và migration baseline; chép RLS và ràng buộc CHECK.
4. Lớp nền: đăng nhập, phiên, tổ chức, phân quyền theo năng lực, kho tệp, nhật ký, giới hạn tần suất — lấy từ `core/` của ALG, bỏ SSO và 4 tầng quản trị.
5. Chép `infra/`, `use-cases/`, route và hợp đồng; chạy bộ test tenant.
6. Chép giao diện khách (20 giao diện) rồi giao diện nhân viên.
7. Tác vụ nền chuyển sang cron riêng.
8. API cho di động (xác thực bằng token) và ứng dụng di động.
9. Kiểm định, CI/CD, chuẩn bị cửa hàng ứng dụng.

Mỗi bước kết thúc bằng một cổng kiểm chứng có số liệu, ghi vào nhật ký triển khai của repo mới.

## 5. Kiến trúc đề xuất (sơ bộ, chờ duyệt để viết chi tiết ở Giai đoạn 2)

- **Một backend** Next.js + PostgreSQL riêng, phục vụ web quản trị, trang khách công khai và API `/api/v1` cho di động. Giữ nền tảng hiện có để không viết lại nghiệp vụ.
- **Đa tổ chức** bằng `organization_id` + RLS như hiện tại (phụ thuộc Q4).
- **Khách mua hàng tiếp tục dùng web** qua link; không yêu cầu cài app.
- **Ứng dụng di động cho nhân viên**: nhận thông báo đơn, xác nhận tiền, chụp ảnh thành phẩm và ảnh giao, gửi link, theo dõi. Hai hướng sẽ được so sánh bằng số liệu ở Giai đoạn 2:
  - *Expo / React Native*: trải nghiệm gốc, dùng lại `domain/` và hợp đồng zod, phải dựng lại màn hình (giới hạn ở luồng nhân viên cốt lõi).
  - *Capacitor*: dùng lại giao diện web hiện có, rẻ hơn, nhưng phụ thuộc mức độ phù hợp di động của 282 thành phần hiện tại và chịu rủi ro R7.
  - Nghiêng sơ bộ về Expo cho app nhân viên gọn, vì luồng dùng nhiều camera và thông báo đẩy; **chưa phải quyết định**.
  - **Cập nhật 15/11/2026:** sau khi đo giao diện nhân viên trên điện thoại giả lập, Giai đoạn 2 chọn Capacitor. Xem [`../architecture/TECHNOLOGY_DECISIONS.md`](../architecture/TECHNOLOGY_DECISIONS.md) §3.
- **Hạ tầng riêng**: kho S3, Redis, cron, giám sát lỗi, sao lưu CSDL, ba môi trường dev / staging / production.

## 6. Bảo vệ ALG (Giai đoạn 8)

- Nhánh `Standalone_app_Greetingcard` chỉ thêm tệp trong `docs/extraction/` (và sau này `docs/architecture/`) cùng mục đăng ký tài liệu. Không tệp mã, schema, CI hay cấu hình nào của ALG bị sửa.
- Mọi mã sản phẩm mới nằm ở repo `tuans2/TheChaoSP`.
- Nếu về sau PO muốn gỡ Thẻ chào khỏi ALG hoặc chuyển hướng link, đó là yêu cầu riêng, cần danh sách thay đổi và hồi quy riêng.

## 7. Giới hạn của lượt khảo sát này

- Chưa chạy ứng dụng, chưa mở trình duyệt, chưa có CSDL: mọi nhận định về hành vi dựa trên đọc mã và test.
- Chưa chạy `test:platform` và E2E.
- Chưa kiểm từng trong 20 giao diện khách và 8 deck.
- Chưa đo hiệu năng, chưa quét lỗ hổng phụ thuộc.
- Số tệp và dòng phụ thuộc đo bằng script regex trên câu lệnh import; có thể lệch vài tệp so với trình biên dịch (52 import tới `@/generated/prisma/*` không giải được trước khi sinh client và không tính vào số liệu).

## 8. Nhật ký kiểm chứng

| Thời điểm | Việc | Kết quả |
|---|---|---|
| 14/11/2026 | Đếm tệp, dòng, route, handler, bảng (lệnh `git ls-files`, `grep`, `wc`) | Số liệu ở `EXISTING_ARCHITECTURE.md` §3 |
| 14/11/2026 | Duyệt đồ thị import phía máy chủ và giao diện | 367 và 631 tệp ngoài; hợp 731 tệp, 45.451 dòng |
| 14/11/2026 | Đếm điểm truy vấn Prisma theo bảng | `DATABASE_MAPPING.md` §3–4 |
| 14/11/2026 | `node scripts/check-docs.mjs` trước khi thêm tài liệu | Đạt ("Tài liệu khớp mã") |
| 14/11/2026 | `npm ci`, `npx prisma generate` | Đạt |
| 14/11/2026 | `npm test` lần 1, không có biến môi trường | 701 tệp đạt, 174 tệp không nạp được do thiếu `DATABASE_URL`, `SESSION_SECRET`, `INTEGRATION_TOKEN_SECRET`, `SSO_SESSION_SECRET`; 4.240 ca đã chạy đều đạt. Lỗi môi trường, không phải lỗi mã |
| 14/11/2026 | `npm test` lần 2, biến giả giống CI, chưa có PostgreSQL | 864/875 tệp đạt; 11 tệp (35 ca) đỏ vì các ca này truy vấn CSDL thật |
| 14/11/2026 | Dựng PostgreSQL 16 cục bộ như CI: `npm run db:deploy` trên `alg`, `prisma db push` trên `alg_test`, `npm run db:seed` | Đạt; mọi migration áp được |
| 14/11/2026 | `npm test` lần 3, có CSDL cục bộ — **số liệu nền chính thức** | **875/875 tệp, 5.276/5.276 ca đạt** |
| 14/11/2026 | `npm run test:tenant` trên `alg_test` — **số liệu nền chính thức** | **310/310 tệp, 1.325/1.325 ca đạt** (41 phút 32 giây) |
| 14/11/2026 | `node scripts/check-docs.mjs` sau khi thêm 5 tài liệu và mục đăng ký | Đạt |

Các cổng không áp dụng cho thay đổi chỉ-tài-liệu này và chưa chạy: typecheck, lint ratchet, UX lint, `test:platform`, build, E2E.
