# Thẻ chào — Đặc tả nghiệp vụ và luồng người dùng cần bảo toàn

> **Trạng thái:** `DRAFT` · Giai đoạn 1 · Đối chiếu mã ngày 14/11/2026 trên `main` @ `a799cfd5`
> **Phạm vi:** những gì sản phẩm độc lập phải làm đúng như ALG đang làm. Chi tiết từng luật đã có ở `docs/audit/greeting-card-feature-spec.md` và `docs/kien-truc/HIEN_TRANG_THE_CHAO.md`; tệp này là danh sách kiểm để nghiệm thu tách, kèm chỗ hai tài liệu đó đã lệch mã.
> **Đường dẫn tệp** tính từ `src/modules/greeting-card/` trừ khi ghi khác.

## 1. Vai và quyền

Vai hiển thị suy từ mã năng lực, không lưu riêng (`domain/internal-message.ts`): Điều hành (có F2) > Điều phối (R4 hoặc R5) > Sale (R2).

| Hành động | Mã | Tên năng lực |
|---|---|---|
| Xem bộ sưu tập | L1 | `product.read` |
| Tạo/sửa bộ sưu tập, sinh link | R2 | `order.create` |
| Xem đơn, theo dõi, nhắn nội bộ | R1 | `order.read` |
| Xác nhận tiền chuyển khoản, báo giá | **R11** | `order.transfer.confirm` (trần cứng Điều hành) |
| Phân công thợ | R4 | `order.assign` |
| Ảnh thành phẩm, duyệt đổi thông tin đơn | R3 | `order.update` |
| Giao hàng, ảnh người nhận | R5 | `delivery.manage` |
| Huỷ đơn | R6 | `order.cancel` (trần cứng Điều hành) |
| Hoàn tiền | R10 | `order.payment.refund` (trần cứng Điều hành) |
| Cấu hình tích hợp | F2 | `org.update` |

Lệch tài liệu: `greeting-card-feature-spec.md` §6.1 ghi xác nhận tiền dùng `R9`; mã hiện dùng `R11` (`domain/greeting-card-capabilities.ts`, quyết định PO 08/10/2026).

Phạm vi xem của Sale (`domain/order-visibility.ts`): `ALL` hoặc `OWN`, Điều hành đặt mặc định và đặt riêng từng người; người có R4/R5/F2 luôn thấy tất cả. Áp cho đơn, link, tin, theo dõi, thao tác tiền và phễu.

## 2. Luồng nhân viên

### 2.1 Gửi nhanh ba bước (`components/greeting-card/journey/journey-wizard.tsx`)
1. Chọn, tạo hoặc nhân bản bộ sưu tập; thêm mẫu; chọn giao diện.
2. Nhập tên và số điện thoại khách (tuỳ chọn), hạn link.
3. Sao chép link `/b/<mã>`; ghi mốc "đã sao chép".

### 2.2 Quản lý năm tab (`/the-chao`)
Bộ sưu tập · Theo dõi tiến độ (6 cách xem: Kanban, Danh sách, Lịch, Timeline, Công việc, Dashboard) · Bán hàng · Điều hành · Điều phối.

### 2.3 Xử lý đơn
Xác nhận đơn → xác nhận cọc / thu đủ / phần còn lại → (báo giá nếu mẫu chưa có giá) → phân công thợ → ảnh thành phẩm → khách duyệt ảnh (tuỳ chính sách) → giao hàng → ảnh người nhận → hoàn tất. Nhánh phụ: giảm giá theo đơn, huỷ, hoàn tiền, VAT, thay hoa / thay mẫu, khách xin đổi thông tin, giao thất bại, từ chối khoản khách báo đã chuyển.

### 2.4 Chuỗi và gia công
Điều hành chuỗi giao đơn cho chi nhánh hoặc cửa hàng đối tác: chấm điểm theo khu vực/toạ độ (`domain/chain-dispatch-engine.ts`), gửi lời mời theo vòng, chi nhánh nhận qua Telegram/Zalo hoặc cổng chi nhánh, nộp ảnh QC và ảnh giao qua `/subcontract/<mã đơn>`, phí gia công và khấu trừ (`domain/craft-fee-*`), nhắc mốc M1–M4 bằng cron.

## 3. Luồng khách

| Luồng | Điểm vào | Các bước |
|---|---|---|
| Link riêng | `/b/<sendCode>` | Mở → vuốt xem → chọn mẫu → tuỳ chọn và báo giá → form đơn → xem lại → QR chuyển khoản → báo đã chuyển / tải ảnh chứng từ → theo dõi → đặt thêm |
| Link chia sẻ có truy vết | `/s/<code>` | Trang xem trước → `/s/<code>/mo` tạo phiên riêng tính cho người sao chép → chuyển sang `/b/<mã phiên>` |
| Link chung | `/g/<id>`, `/bst/<orgSlug>/<catalogCode>` | Xem không tạo phiên; đặt đơn tạo phiên `PUB-…` giao cho người phụ trách mặc định |
| Chỉ có mã đơn | `GET /public/brochure/tracking/<code>` | Bản rút gọn; nhập 4 số cuối SĐT để xem đầy đủ |
| Hỏi về mẫu | `…/inquiry` | Tạo lead cho tiệm |

Trên trang theo dõi khách còn có thể: duyệt ảnh thành phẩm, góp ý ảnh, xin đổi thông tin đơn, trả lời đề xuất thay hoa / thay mẫu.

## 4. Luật phải giữ nguyên (bất biến nghiệm thu)

Mỗi dòng dưới đây đã có test trong ALG; khi tách, test tương ứng phải chạy xanh ở repo mới.

### 4.1 Link và phiên
- Mã gửi `<PREFIX>-<8 ký tự>` bảng chữ Crockford, regex `^[A-Z0-9]{2,6}-[A-Z0-9]{3,12}$`, tiền tố mặc định `T01` (`domain/greeting-card-rules.ts`).
- Máy trạng thái phiên (đã kiểm ở dòng 79–87): `CREATED → OPENED → BROWSING ⇄ SELECTED → ORDER_SUBMITTED ⇄ PAYMENT_REPORTED → COMPLETED`. `CREATED` được nhảy thẳng `BROWSING`/`SELECTED`; `PAYMENT_REPORTED` quay lại `ORDER_SUBMITTED` khi tiệm từ chối khoản báo.
- Hạn link mặc định 30 ngày, tối đa 365; thu hồi có hiệu lực ngay; **link đã có đơn luôn mở được**.
- "Đã mở" chỉ ghi khi trình duyệt khách gọi `POST …/open` (máy quét xem trước không tính).
- Chủ phiên: người mở đầu tiên giữ token; link bị chuyển tiếp không lộ đơn (`infra/session-owner-token.ts`).

### 4.2 Giá và tiền
- Giá luôn tính lại ở máy chủ bằng một hàm cho cả báo giá và tạo đơn (`domain/brochure-pricing.ts`); không tin số từ client.
- Không có giá mặc định: mẫu chưa niêm yết → "Liên hệ", đơn tổng 0, chờ báo giá.
- `Tổng = đơn giá × số lượng − giảm giá + phí giao`; số lượng 1–20; tối đa 30 khu vực giao; miễn phí giao theo ngưỡng.
- Mã giảm giá: phần trăm hoặc số tiền cố định, trần giảm, đơn tối thiểu, hạn, dùng một lần, dành riêng khách; huỷ đơn trả lại mã.
- Giảm giá theo đơn: Sale xin, Điều hành duyệt, trần mặc định 25%, người xin không tự duyệt.
- Cọc 0–99%; cổng tiền chặn sản xuất hoặc giao theo chính sách tiệm; trần báo giá 1 tỷ.
- Khớp chuyển khoản: dò mã đơn `DHyymmdd-XXXXXXXX` trong nội dung, chịu sai khoảng trắng và thiếu gạch; chuyển thừa chỉ ghi phần còn phải thu; idempotent theo `(tổ chức, nhà cung cấp, mã giao dịch)`.
- Xác nhận thu dùng khoá lạc quan và ghi nhật ký kiểm toán.
- Giữ đơn 5–1440 phút có đếm ngược, nhắc và tự huỷ tuỳ chọn.

### 4.3 Sản xuất và giao
- Bốn tác vụ theo thứ tự, sai thứ tự bị chặn: phân công thợ → ảnh thành phẩm (1–5 ảnh, 0–2 video ≤ 15 giây) → giao → ảnh người nhận.
- Lịch giao: 4 khung giờ, giờ chốt trong ngày, thời gian chuẩn bị, ngày lễ và sức chứa theo khung (`domain/delivery-schedule.ts`, `holiday-policy.ts`, `slot-capacity.ts`).
- Địa chỉ 5 ô; máy chủ tự ghép dòng đầy đủ.
- Quy trình theo dõi 9 bước, thời gian chuẩn từng bước, phát hiện đơn kẹt (`domain/tracking-pipeline-types.ts`, `step-sla.ts`).

### 4.4 Thông báo
- Khách: mỗi mốc gửi một lần theo `unique(tổ chức, đơn, mốc)`; số điện thoại lưu dạng che; tin kẹt được bộ quét gửi lại cách 30 phút trong 6 giờ.
- Nhân viên: ma trận sự kiện × kênh (`domain/staff-notification-matrix.ts`), tôn trọng khoá cứng tầng trên.

### 4.5 Chống lạm dụng và riêng tư
- Giới hạn theo IP trên mọi route công khai, ô bẫy `website`, 5 đơn/giờ/SĐT, chống đơn trùng 10 phút trên link chung.
- Phễu theo kênh dùng `visitor_hash`, không lưu IP.
- Trang theo dõi công khai chỉ trả bản rút gọn khi chưa xác minh 4 số cuối (`domain/tracking-privacy.ts`).
- Truy cập chéo tổ chức trả 404, không phải 403.

## 5. Giao diện khách

20 giao diện (`domain/greeting-template-catalog.ts`): 12 kiểu vuốt dùng chung một engine + 8 deck tương tác. Luôn hiện mã, tên, giá; 7 trường tuỳ chọn bật/tắt theo giao diện. Giao diện mặc định `editorial-luxury`.

## 6. Chức năng có AI

| Chức năng | Tệp | Bắt buộc để bán hàng? |
|---|---|---|
| Đọc ảnh chứng từ chuyển khoản | `adapters/payment-proof-vision-adapter.ts` | Không — tiệm vẫn xác nhận tay |
| So ảnh thành phẩm với mẫu | `adapters/photo-match-vision-adapter.ts`, `use-cases/run-photo-match.ts` | Không |
| Kiểm ảnh QC và ảnh giao của đối tác | `use-cases/verify-qc-photo-ai.ts`, `verify-pod-photo-ai.ts` | Không |
| Gợi ý phí gia công | `use-cases/suggest-craft-fee.ts` | Không |

Mọi lời gọi đi qua `core/ai/gateway` và trừ credit. Sản phẩm độc lập có thể phát hành không có AI rồi bật sau.

## 7. Điểm chưa rõ hoặc chưa hoàn chỉnh trong ALG

| # | Hiện trạng | Nguồn |
|---|---|---|
| 1 | Bộ quét nền chạy trong tiến trình web, chưa có hàng đợi riêng | `src/instrumentation.ts`; nợ ALG #179e |
| 2 | Chưa có captcha trên trang khách | `HIEN_TRANG_THE_CHAO.md` §3.13 |
| 3 | Đối soát ngân hàng chỉ có SePay | nợ ALG #173d |
| 4 | `GREETING_CARD_ENABLED=false` không ẩn menu và API | nợ ALG #179a |
| 5 | 8 deck tương tác được tài liệu cũ xếp "legacy/exploratory"; chưa xác minh từng deck chạy đủ luồng đặt đơn | `greeting-card-feature-spec.md` §4.1 — **chưa kiểm chứng trong lượt này** |
| 6 | `lib/mock-data` nằm trong đồ thị import giao diện | `DEPENDENCY_MAP.md` §3 — cần truy nơi dùng |
| 7 | Kênh WhatsApp và Messenger cho nhân viên có adapter; chưa xác minh hoạt động thật | **chưa kiểm chứng** |
