# Tăng ca Toyo Denso v10

## Cập nhật trên GitHub Pages bằng iPhone
1. Giải nén ZIP.
2. Trong repository `appovertime`, tải lên và thay thế `index.html` và `sw.js` ở thư mục gốc.
3. Commit changes.
4. Mở lại ứng dụng đã thêm vào Màn hình chính khi có mạng. Ứng dụng sẽ kiểm tra service worker mới và tải lại khi phiên bản mới được kích hoạt.

## Lưu dữ liệu
- Giữ nguyên khóa lưu trữ `toyo-overtime-v3` để đọc dữ liệu từ các bản trước.
- Lưu lại kỳ công/tháng đang xem và ngày đang chọn.
- Tạo thêm bản sao cục bộ `toyo-overtime-safety-v1` trên cùng thiết bị.
- Không xóa dữ liệu website hoặc gỡ ứng dụng web khỏi Màn hình chính nếu chưa xuất file sao lưu JSON.

Lưu ý: dữ liệu vẫn được lưu cục bộ trên thiết bị, không tự đồng bộ giữa các thiết bị. Hãy dùng chức năng sao lưu JSON định kỳ để có bản dự phòng ngoài thiết bị.
