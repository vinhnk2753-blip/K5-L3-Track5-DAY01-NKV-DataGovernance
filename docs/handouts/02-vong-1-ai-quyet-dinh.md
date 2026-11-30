# Vòng 1 · Ai quyết định? (cá nhân, rồi so theo cặp · 7 phút)

> **Ví dụ hư cấu.** CaseCo là công ty giả lập; mọi tên, số liệu trong tờ này là hư cấu.

Với mỗi thẻ, ghi: **(a)** quyết định nằm trong việc này là gì, **(b)** governance hay management, **(c)** ai nên quyết.

Bài kiểm tra một dòng: *việc này đặt ra điều phải làm, hay thi hành điều đã được đặt ra?*

| # | Thẻ | (a) Quyết định bên trong | (b) G hay M | (c) Ai nên quyết |
|---|---|---|---|---|
| 1 | Data Engineering muốn đổi tên một cột trong bảng giá cước cho thống nhất cách đặt tên trong kho dữ liệu. | Cho phép thay đổi tên cột/cấu trúc bảng giá cước (ảnh hưởng bên dùng) | G | Owner bảng giá cước (Trưởng khối Vận hành), tham vấn Steward (Nhóm Định giá) và Đội ứng dụng đặt xe |
| 2 | Một đối tác bảo hiểm xin dữ liệu chuyến đi của khách để thiết kế gói bảo hiểm chuyến đi. | Cho phép cung cấp dữ liệu chuyến đi (có dữ liệu cá nhân) cho bên thứ ba | G | Owner bảng dữ liệu chuyến đi (phối hợp Pháp chế; cần sự đồng ý của hành khách theo Luật 91/2025 hoặc khử nhận dạng) |
| 3 | Data Engineering xóa log ứng dụng cũ hơn 2 năm để tiết kiệm dung lượng. Con số 2 năm do chính nhóm này chọn. | Ấn định chính sách thời hạn lưu giữ và hủy log là 2 năm | G | Owner dữ liệu/ứng dụng (phối hợp Pháp chế, Bảo mật/Kiểm toán; không để Data Engineering tự chọn) |
| 4 | Nhóm Định giá muốn huấn luyện lại mô hình gợi ý giá giờ cao điểm bằng dữ liệu chuyến đi 6 tháng gần nhất. | Cho phép dùng dữ liệu chuyến đi cho mục đích huấn luyện mô hình AI | G | Owner bảng dữ liệu chuyến đi (phối hợp rà soát quyền riêng tư/rủi ro AI; không để Nhóm Định giá tự duyệt) |
| 5 | Nhóm Phân tích kinh doanh muốn công bố dashboard doanh thu theo kênh bản mới cho ban điều hành. | Phê duyệt chuẩn công bố / thay đổi cách tính của dashboard bản mới (hoặc phát hành bản cập nhật) | G  | Owner bảng doanh thu theo kênh (CFO)|
