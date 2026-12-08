# LIFE OS 3.2 — Auto Scan
Sao lưu dữ liệu bằng nút Sao lưu trước khi cập nhật. Giữ cùng URL GitHub Pages để giữ localStorage.
1. Cloudflare life-os-extract > Edit code: thay toàn bộ bằng backend/worker.js. Deploy. Giữ binding AI, APP_TOKEN, APP_ORIGIN. Kiểm tra URL gốc trả version 4.1 và auto:true.
2. GitHub life-os: upload nội dung thư mục này (không upload ZIP), commit vào main. Đợi Pages triển khai, Ctrl+F5. Không đưa token/key vào GitHub.
3. Smart Scan > Tự nhận diện > chọn ảnh > nhập APP_TOKEN > phân tích. URL Worker đã điền sẵn. Kiểm tra bảng kết quả, bổ sung ngày học kỳ/giờ thiếu, xác nhận lưu. Dữ liệu được hợp nhất; lịch giống hệt bỏ qua; mã môn trùng được cập nhật. Lịch tuần hiển thị toàn bộ các lịch đã lưu, có ngày hiệu lực. Nhắc nhở qua ICS như trước.
PDF chưa hỗ trợ; chuyển trang thành ảnh. Không tự xóa nhiệm vụ cũ lưu nhầm. Không đồng bộ cloud. AI cần kiểm thử tài liệu thật; lịch học kỳ không suy đoán. 
