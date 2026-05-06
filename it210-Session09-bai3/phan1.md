Phần 1 – Phân tích & thiết kế
1. Nên dùng gì?

-> Chọn: Cookie

Vì sao?

Yêu cầu: lưu 30 ngày, kể cả tắt trình duyệt
Cookie được lưu trên trình duyệt (client) → vẫn còn sau khi mở lại máy
Session:
+ chết khi đóng browser (hoặc timeout)
+ không phù hợp cho preference lâu dài như theme

 Kết luận:

Theme (Light/Dark) = user preference → Cookie 

2. Nguy cơ XSS & cách chặn

Hacker có thể dùng:

<script>document.cookie</script>

 Để đọc hoặc sửa cookie

 Cách phòng chống chuẩn:

Bật các flag bảo mật cho Cookie:

HttpOnly → JavaScript KHÔNG đọc được cookie
Secure → chỉ gửi qua HTTPS
Max-Age → set thời gian sống (30 ngày)
(optional) SameSite → chống CSRF

Quan trọng nhất trong case này:
HttpOnly = true → chặn XSS đọc cookie