# Tăng ca Toyo Denso v8

## Cập nhật v8
- Giữ nguyên chu kỳ công từ ngày 26 tháng trước đến ngày 25 tháng hiện tại.
- Ghi nhận ca 0, ca 1 hoặc ca 2 cho từng ngày. Ca 1 và ca 2 được tính phụ cấp 20.000đ/ngày; ca 0 không có phụ cấp ca.
- Phụ cấp chuyên cần mặc định 350.000đ/kỳ và phụ cấp đi lại mặc định 400.000đ/kỳ. Có thể chỉnh số tiền và bật/tắt quyền hưởng cho từng kỳ.
- Tổng kết từng kỳ bao gồm tiền tăng ca, phụ cấp ca, chuyên cần, đi lại, BHXH 10,5% lương cơ bản và lương thực nhận ước tính.
- Giữ nguyên khóa lưu trữ `toyo-overtime-v3` để đọc dữ liệu v7 trên cùng thiết bị.

## Cập nhật GitHub Pages
Thay thế `index.html` và `sw.js` trong repository bằng hai tệp v8, sau đó Commit changes. Giữ nguyên `manifest.webmanifest` và `icon.svg`.

## Công thức
Lương trước khấu trừ = lương cơ bản + tiền tăng ca ×1,5/×2 + phụ cấp ca + phụ cấp chuyên cần (nếu đủ điều kiện) + phụ cấp đi lại (nếu đủ điều kiện).

BHXH = 10,5% × lương cơ bản.

Lương thực nhận ước tính = lương trước khấu trừ − BHXH.

Dữ liệu lưu trên thiết bị bằng Local Storage. Hãy sao lưu định kỳ.
