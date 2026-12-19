# Theo dõi tăng ca Toyo Denso 2026–2028 (v4)

Ứng dụng theo dõi giờ tăng ca trên lịch công ty từ tháng 11/2026 đến hết kỳ công tháng 03/2028. Để ghi đủ kỳ công đầu tiên (26/10–25/11/2026), lịch cho phép mở tháng 10/2026 và nhập từ ngày 26/10.

## Tính năng
- Chạm vào ngày trên lịch để nhập giờ tăng ca thường (x1,5), làm thêm ngày nghỉ (x2) và ghi chú.
- Chu kỳ công từ ngày 26 tháng trước đến ngày 25 tháng đang xem.
- Gợi ý ngày công theo lịch công ty, có thể sửa thủ công từng kỳ.
- Lưu lương cơ bản riêng theo từng kỳ công; mức khởi điểm 8.013.000 VNĐ.
- Tính tiền tăng ca ước tính, tổng kết kỳ và xuất CSV.
- Sao lưu/khôi phục JSON; lưu dữ liệu cục bộ trên thiết bị.

## Ngày làm việc theo lịch công ty đã nhập
- 10/2026: 24; 11/2026: 22; 12/2026: 24; 01/2027: 22; 02/2027: 15; 03/2027: 24.
- 04/2027: 21; 05/2027: 21; 06/2027: 22; 07/2027: 23; 08/2027: 23; 09/2027: 21; 10/2027: 23; 11/2027: 21; 12/2027: 23; 01/2028: 17; 02/2028: 21; 03/2028: 23.

Các ngày công theo tháng được phân bổ theo tỷ lệ ngày lịch vào kỳ 26–25 để tạo số gợi ý. Do lịch kỳ công cắt qua hai tháng và có thể có điều chỉnh thực tế, hãy kiểm tra và sửa số ngày công ở phần Thiết lập kỳ công.

## Cập nhật repository GitHub đang có
1. Giải nén ZIP.
2. Trong repository GitHub, tải lên và thay thế các tệp `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg` ở thư mục gốc.
3. Commit changes.
4. Mở lại website GitHub Pages. Nếu iPhone vẫn hiện bản cũ, đóng hẳn web app rồi mở lại; service worker dùng cache phiên bản mới.

## Cài trên iPhone
Mở website HTTPS bằng Safari → Chia sẻ → Thêm vào Màn hình chính → bật Mở dưới dạng ứng dụng web (nếu có) → Thêm.

## Lưu ý dữ liệu
Bản này dùng cùng khóa lưu trữ `toyo-overtime-v3` để giữ dữ liệu đã nhập ở v3 trên cùng thiết bị/trình duyệt. Tuy nhiên, trước khi cập nhật, hãy dùng Sao lưu dữ liệu trong ứng dụng. Dữ liệu không tự đồng bộ giữa các thiết bị.


## Phiên bản 5 - màu ngày theo lịch công ty
- Chủ nhật: chữ đỏ.
- Ngày nghỉ theo lịch có nền xanh trong ảnh: chữ xanh dương.
- Ngày lễ quốc gia: ô nền đỏ, chữ trắng.
- Ngày nghỉ phép cố định: viền tròn quanh số ngày.
- Giữ nguyên khóa dữ liệu `toyo-overtime-v3` để tiếp tục đọc dữ liệu v4.
- Sau khi thay tệp trên GitHub Pages, mở lại website với `?refresh=5` và tải lại để nhận phiên bản mới.
