UNO TẾT 2027 — BẢN ĐÃ SỬA ĐỒNG BỘ AVATAR VÀ PHÒNG

Yêu cầu chạy:
- Node.js 18 trở lên
- npm install
- npm start

Railway:
1. Đưa toàn bộ nội dung thư mục Uno2027kk-main lên thư mục gốc repository GitHub (cùng cấp package.json và server.js).
2. Railway Build/Start command có thể để mặc định; Start command là npm start.
3. PORT do Railway tự cấp; server.js đã đọc process.env.PORT.
4. DATABASE_URL là tùy chọn. Có DATABASE_URL (PostgreSQL) thì bảng vinh danh được lưu lâu dài; không có thì game vẫn chạy nhưng bảng vinh danh không lưu qua lần khởi động lại.
5. Dùng một replica cho phiên bản này vì dữ liệu phòng đang lưu trong RAM của một tiến trình Node.js.

Kiểm tra:
- GET /api/health trả JSON {"ok":true,...}
- Tạo phòng bằng nút TẠO PHÒNG MỚI trên trang chủ.
- Chủ phòng sẽ được tự động vào phòng và xuất hiện avatar đã chọn.
- Người chơi khác nhập mã phòng hoặc quét QR để tham gia.

Các sửa đổi chính:
- Thêm luồng tạo phòng ngay trên trang chủ; không phụ thuộc /admin.html.
- API tạo phòng nhận tên, avatar 12 con giáp và giới tính của chủ phòng.
- Sửa layout điện thoại dạng dọc: 6 ghế xếp 3 cột x 2 hàng phía trên bàn, không dùng vị trí tuyệt đối gây trôi/mất avatar.
- Avatar là ảnh PNG 12 con giáp, không thay bằng emoji; người tới lượt được phóng to và phát sáng.
- Bong bóng chat nhanh hiển thị dưới avatar trong khoảng 3 giây.
- Giữ các hiệu ứng, nhạc nền, bàn, bài, chat, pháo hoa và bảng xếp hạng sẵn có.
