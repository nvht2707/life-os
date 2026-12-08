# LIFE OS V2 — Student Intelligence

## Chạy và triển khai
- Giải nén. Mở index.html trên laptop để thử CSV/JSON. Excel cần Internet để tải thư viện CDN.
- Upload index.html, academic.js, academic.css, manifest.json, sw.js, icon.png, icon-512.png vào thư mục gốc repo life-os. Không cần upload backend để chạy frontend.
- GitHub Settings → Pages → Deploy from a branch → main / root. PWA/offline cần HTTPS. iPhone: Safari → Chia sẻ → Thêm vào màn hình chính.
- Dữ liệu lưu riêng từng trình duyệt, không đồng bộ. Sao lưu JSON trước khi thay bản cũ. Không commit bảng điểm, lịch học cá nhân, token, API key.

## Ba chức năng học vụ
- Mỗi module có mẫu CSV và nút xem dữ liệu mẫu. Dùng mẫu để thử, không coi là dữ liệu thật. CSV/Excel yêu cầu đúng cột chuẩn; JSON là mảng object. Kiểm tra và xác nhận sẽ thay dữ liệu module tương ứng.
- Thời khóa biểu: day 2–8 (thứ hai–chủ nhật); giờ HH:mm; ngày YYYY-MM-DD. Mỗi dòng lặp hằng tuần trong khoảng ngày (tối đa 730 ngày được duyệt). Chưa hỗ trợ tuần lẻ/chẵn hoặc ngày nghỉ; tách dòng theo khoảng phù hợp. Xuất ICS, nhập vào lịch điện thoại/Google Calendar và kiểm tra nhắc nhở. Không có push nền từ web.
- Bảng điểm: mã môn duy nhất, tín chỉ dương, GPA hệ 4 chính thức, status pass/fail/excluded. Chọn điểm chính thức cho môn học lại theo quy chế. GPA tính trung bình có trọng số tín chỉ, không tự quy đổi hệ 10. excluded không tính GPA và không tính tín chỉ đã qua trong bản này.
- Đào tạo: prereq chứa mã tiên quyết ngăn bởi |; term 1/2/both/unknown; group required/elective. Chỉ lập lịch môn bắt buộc, giả định các môn đề xuất sẽ qua. Không xếp term unknown, không suy diễn lịch mở lớp. Chưa xét điều kiện học trước/song hành, nhóm tự chọn, giới hạn trường, lịch trùng lớp thực tế; không phải kế hoạch đăng ký chính thức. Kiểm tra với trường.

## Backend ảnh/PDF (tùy chọn)
Worker mẫu nằm trong backend/. Chưa triển khai hoặc thử với API thật. Cài Wrangler, đăng nhập Cloudflare, vào backend, sửa GEMINI_MODEL thành tên model Gemini hỗ trợ ảnh/PDF hiện có trong tài khoản, rồi chạy:
```
npx wrangler secret put GEMINI_API_KEY
npx wrangler secret put APP_TOKEN
npx wrangler deploy
```
APP_TOKEN là mật khẩu ngẫu nhiên dài do bạn tự đặt, không phải API key. Nhập URL Worker HTTPS kết thúc /extract và APP_TOKEN trong app. Backend giới hạn origin GitHub Pages và yêu cầu token; token không được lưu bởi frontend. Không công khai token. Dữ liệu gửi Google Gemini khi dùng chức năng này; cân nhắc quyền riêng tư, che MSSV/họ tên trước khi gửi. API có thể phát sinh phí hoặc giới hạn. Nếu lỗi, dùng CSV. Backend hỗ trợ JPEG/PNG/WebP/PDF tối đa 8 MB. Dữ liệu AI cần kiểm tra thủ công, sửa JSON rồi xác nhận.

## V3 — Smart Scan
- Upload thêm scan.js vào thư mục gốc cùng các file frontend kể trên. Dùng Worker V3 thay Worker V2 (cùng cấu hình secrets). Dashboard có nút Tải ảnh / PDF ngay.
- Chọn loại tài liệu, chọn ảnh, nhập URL Worker và APP_TOKEN, bấm phân tích. Mục thông báo tự phân loại nhiệm vụ/lịch/chi tiêu. Kiểm tra từng mục, bỏ chọn mục không cần, rồi xác nhận. Ngày không rõ phải bổ sung nếu là lịch hoặc chi tiêu. Dữ liệu mẫu chỉ để thử.
- Thời khóa biểu/bảng điểm/đào tạo: chỉnh JSON rồi kiểm tra và xác nhận thay dữ liệu tương ứng. Các giới hạn V2 vẫn áp dụng.
- Xuất lịch ICS cho nhiệm vụ có hạn và sự kiện, nhắc trước 30 phút; với ngày không có giờ là sự kiện cả ngày. Nhập vào ứng dụng lịch và kiểm tra thông báo. Không có push nền riêng.
- Worker chỉ chấp nhận origin đã cấu hình; chạy file local chỉ thử dữ liệu mẫu. Không commit secrets. Chưa kiểm thử với Gemini thật hay Safari iPhone.
