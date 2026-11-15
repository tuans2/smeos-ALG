# Sản phẩm Thẻ chào độc lập — Chiến lược mở rộng

> **Trạng thái:** `DRAFT` · Giai đoạn 2 · 15/11/2026 · Chờ PO duyệt
> Nguyên tắc: bản đầu chạy trên cấu hình đơn giản nhất còn đúng; mỗi bước mở rộng gắn với một ngưỡng đo được. Chưa có số đo tải thật — mọi ngưỡng dưới đây là giả định thiết kế, sẽ được thay bằng số đo ở Giai đoạn 5.

## 1. Hình dạng tải

| Bề mặt | Đặc điểm | Ai tạo tải |
|---|---|---|
| Trang khách `/b`, `/s`, `/g`, `/bst` | Đọc nhiều, tăng vọt khi tiệm gửi link hàng loạt và vào ngày lễ (14/2, 8/3, 20/10, 20/11) | Khách, và máy quét xem trước của Zalo/Facebook |
| Sự kiện hành trình (mở, vuốt, chọn) | Ghi nhiều, nhỏ, chỉ thêm | Khách |
| Thao tác nhân viên | Ít, cần đúng tuyệt đối (tiền) | Nhân viên |
| Ảnh | Tải lên vài MB mỗi đơn; tải xuống nhiều ở trang theo dõi | Cả hai |
| Webhook ngân hàng | Theo đợt, phải idempotent | SePay |
| Bộ quét | Định kỳ 5 phút, quét mọi tổ chức | Cron |

Kết luận thiết kế: điểm nóng là trang khách và bảng sự kiện, không phải nghiệp vụ nhân viên.

## 2. Bản đầu

- 1 dịch vụ web (2 bản sao để phát hành không gián đoạn), 1 PostgreSQL, 1 Redis, 1 cron, 1 bucket.
- Ứng dụng không giữ trạng thái trong tiến trình: phiên ở CSDL, giới hạn tần suất ở Redis, tệp ở S3, bộ quét ở cron có khoá cố vấn. Vì vậy thêm bản sao web không cần sửa mã. Đây là khác biệt so với ALG, nơi bộ quét sống trong tiến trình web.
- Hồ kết nối: `DATABASE_POOL_MAX` mỗi bản sao × số bản sao phải nhỏ hơn giới hạn kết nối của CSDL; thêm PgBouncer khi vượt.

## 3. Đa tổ chức

- Một CSDL, một schema, cách ly bằng `organization_id` + Row Level Security. Mọi bảng thuộc tổ chức có index bắt đầu bằng `organization_id`.
- Giới hạn tần suất và hạn mức theo tổ chức (số link, số đơn công khai mỗi giờ) để một tiệm không làm nghẽn tiệm khác; điểm chặn `public-order-guard` đã có.
- Bộ quét duyệt theo lô tổ chức có con trỏ, mỗi lượt có trần thời gian; không quét toàn bảng.
- Khoá mã hoá dữ liệu cá nhân theo tổ chức (`tenant_data_keys`) cho phép xoá mật mã khi tiệm rời đi.
- Chưa cần tách CSDL theo tổ chức. Xét khi một khách hàng lớn yêu cầu cách ly vật lý hoặc khi một tổ chức chiếm phần lớn tải.

## 4. Trang khách

| Biện pháp | Bản đầu | Khi cần |
|---|---|---|
| Dựng phía máy chủ, dữ liệu bộ sưu tập đệm ngắn hạn theo mã bộ sưu tập, làm mất hiệu lực khi tiệm sửa | Có | — |
| Ảnh qua URL công khai có băm nội dung, đệm dài hạn ở CDN của kho tệp | Có | — |
| Ảnh OpenGraph sinh một lần rồi lưu kho tệp | Có | — |
| Phân biệt máy quét xem trước với khách thật (đã có: "đã mở" chỉ ghi khi trình duyệt gọi `…/open`) | Có | — |
| CDN trước toàn bộ trang khách | Không | p95 thời gian phản hồi trang khách > 800 ms ở tải thật |
| Sự kiện hành trình ghi theo lô | Không | Ghi sự kiện chiếm > 20% thời gian CSDL |

ALG ghi nhận "cache trang khách" là việc còn mở; sản phẩm mới làm từ đầu vì đây là bề mặt chịu tải chính.

## 5. API và tiến trình

Trình tự mở rộng, mỗi bước chỉ làm khi bước trước không đủ:

1. Tăng số bản sao web (không sửa mã).
2. Tối ưu truy vấn theo số đo (mục 6).
3. Bản sao chỉ đọc của PostgreSQL cho thống kê và bảng theo dõi.
4. Tách tác vụ nặng (ảnh ghép, gửi tin hàng loạt) sang hàng đợi + worker. Bản đầu chạy trong yêu cầu hoặc trong lượt cron vì khối lượng nhỏ.
5. Tách trang khách và API nhân viên thành hai dịch vụ triển khai từ cùng mã.

Không có bước nào yêu cầu viết lại: các module đã tách theo lớp và mọi nhà cung cấp đứng sau port.

## 6. CSDL

- **Chỉ mục:** mang nguyên bộ index của ALG cho các bảng giữ lại (đã phủ mọi khoá ngoại). Ở Giai đoạn 5 chạy `EXPLAIN ANALYZE` cho các truy vấn bảng theo dõi, hộp việc và thống kê trên dữ liệu giả lập 100 tiệm × 5.000 đơn; kết quả ghi vào báo cáo hiệu năng.
- **Bảng chỉ-thêm** (`greeting_journey_events`, `greeting_catalog_events`, `order_events`, `audit_logs`): chính sách lưu giữ ngay từ đầu — sự kiện hành trình thô giữ 180 ngày, số liệu phễu tổng hợp theo ngày giữ lâu dài. Phân vùng theo tháng khi một bảng vượt khoảng 50 triệu dòng.
- **Phân trang:** con trỏ, không `OFFSET` (ALG đã làm cho bảng theo dõi).
- **Giao dịch tiền:** khoá lạc quan và ràng buộc duy nhất (`unique(tổ chức, nhà cung cấp, mã giao dịch)`) là hàng rào chống ghi trùng; không dựa vào khoá ở tầng ứng dụng.
- **Migration:** theo quy ước mở rộng–thu hẹp của ALG (không xoá cột trong cùng bản phát hành với mã ngừng dùng nó), vì ứng dụng di động cũ vẫn gọi API trong lúc triển khai.

## 7. Tệp

- Tải lên: giới hạn kích thước và số lượng theo `media-limits`; nén ảnh ở thiết bị trước khi gửi.
- Khi lưu lượng tải lên qua máy chủ thành nút cổ chai: chuyển sang tải thẳng lên kho tệp bằng URL ký trước (port `StorageProvider` đã có ký URL), máy chủ chỉ xác nhận sau.
- Vòng đời: tệp của đơn đã huỷ và phiên hết hạn không có đơn bị dọn theo lịch; xoá vĩnh viễn qua `storage_outbox`.

## 8. Ứng dụng di động

- Giao diện đóng gói trong app nên khởi động không phụ thuộc mạng; dữ liệu danh sách dùng `swr` với bộ đệm lưu trên máy để hiện ngay bản gần nhất.
- Danh sách dài (theo dõi đơn, hộp việc) dùng phân trang con trỏ và cuộn ảo hoá.
- Cập nhật: sửa lỗi giao diện đi theo bản phát hành cửa hàng. Chưa dùng cập nhật qua mạng cho mã giao diện; xét sau khi đối chiếu chính sách cửa hàng ở Giai đoạn 6.
- Tương thích ngược API tối thiểu hai bản phát hành; có cơ chế buộc cập nhật.

## 9. Thông báo

- Tin cho khách: mỗi mốc một lần nhờ ràng buộc duy nhất; gửi lại qua bộ quét. Khi khối lượng tăng, chuyển gửi sang hàng đợi có giới hạn tốc độ theo nhà cung cấp.
- Thông báo đẩy: gửi theo lô tới APNs/FCM; token hỏng bị xoá ngay.

## 10. Ngưỡng theo dõi

| Chỉ số | Mục tiêu bản đầu | Hành động khi vượt |
|---|---|---|
| p95 trang khách (TTFB) | ≤ 800 ms | Mục 4 |
| p95 API nhân viên | ≤ 500 ms | Mục 5 bước 1–2 |
| LCP trang khách trên di động | ≤ 2,5 giây | Tối ưu ảnh, giảm JS |
| Tỷ lệ lỗi 5xx | < 0,5% | Điều tra qua Sentry |
| Kết nối CSDL đang dùng | < 70% giới hạn | PgBouncer |
| Thời gian một lượt quét | < 60 giây | Chia lô nhỏ hơn, tách worker |
| Tin khách ở trạng thái lỗi quá 6 giờ | 0 | Cảnh báo |
| Tỷ lệ phiên di động không gặp sự cố | ≥ 99,5% | Điều tra qua Sentry |

Các mục tiêu này là tiêu chí nghiệm thu của báo cáo hiệu năng Giai đoạn 5. Hạng mục nào chưa đo được sẽ ghi NOT VERIFIED.

## 11. Mở rộng tổ chức phát triển

- Ranh giới gói cho phép giao việc độc lập: nghiệp vụ (`domain`), API (`apps/web`), giao diện nhân viên (`staff-ui`), vỏ di động (`apps/mobile`).
- Hợp đồng API là điểm phối hợp duy nhất giữa máy chủ và client; thay đổi hợp đồng làm đỏ kiểm kiểu ở cả hai phía trong cùng một PR.
