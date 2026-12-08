# PickScope 2.0

## Mở ngay
Mở `index.html` bằng Chrome/Edge để xem bản lưu 08/12/2026. Ngày mặc định là ngày đăng pick theo GMT+7. Có thể chuyển sang ngày thi đấu. 6 tab gồm ngày hiện tại và 5 ngày trước.

Bản lưu chứa 22 picks từ lần chạy Apify J23Nl98dzxF66Vasf (dataset PYmZkcm8Yofa34VjD). 3 pick UFC được đối chiếu thủ công với https://www.ufc.com/news/ufc-saudi-arabia-official-scorecards-adesanya-vs-kopylov (2 đúng, 1 sai). Các pick còn lại chưa diễn ra tại thời điểm lưu. Không có lịch sử đầy đủ từ Apify; ngày thiếu dữ liệu không được coi là không có picks.

## Chạy với API
Cài Node.js 22 hoặc mới hơn. Mở PowerShell tại thư mục đã giải nén. Không gửi khóa vào chat hoặc đưa lên frontend/GitHub.

```powershell
$env:APIFY_TOKEN = Read-Host 'Apify API Token'
$env:NINJAS_API_KEY = Read-Host 'API Ninjas Key'
node server.js
```

Mở http://localhost:3000 và bấm Cập nhật. Không cần npm install. Lấy khóa ở trang tài khoản Apify và API Ninjas; nếu đã lộ key, hãy đổi key. Lần chạy Apify có thể phát sinh phí. Server chỉ lắng nghe localhost, không phải cấu hình triển khai công khai. Cập nhật bằng nút, chưa có lịch tự động. Có thể chỉ cấu hình một khóa. Dữ liệu lưu trong archive.json, không ghi đè pick có cùng ID (giữ bản đầu tiên đã thu thập); sao lưu file này để giữ lịch sử. Dữ liệu chỉ được thu thập kể từ lúc chạy và phần lịch sử nguồn còn trả về. Các trận quá 14 ngày chưa xác minh cần xử lý riêng. Kết quả UFC mới cần nguồn riêng, 3 kết quả có sẵn được nhập thủ công. Những thị trường chưa có quy tắc chắc chắn được để chưa xác minh. Kết quả đối chiếu không phải kết quả thanh toán chính thức của nhà cái. Các API REST chưa được kiểm thử với khóa riêng của bạn. Không mở server ra Internet khi chưa có xác thực, giới hạn phí, HTTPS và kiểm tra quyền tái sử dụng nội dung nguồn.
