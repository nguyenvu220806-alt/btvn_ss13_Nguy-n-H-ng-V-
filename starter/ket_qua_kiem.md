# Phiếu kết quả đo trang cũ

Họ tên: Nguyễn Hồng Vũ
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | Số hiện ra (thường khoảng 980) |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | Số đó và tên khối thò ra mép phải |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Hai chiều cao (số thứ hai trong rộng × cao) |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | Hai số (đạt thì thường cùng là 390) |

