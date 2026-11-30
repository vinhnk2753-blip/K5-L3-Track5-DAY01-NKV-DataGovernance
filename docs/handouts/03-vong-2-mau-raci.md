# Vòng 2 · Một dòng RACI (cá nhân · 7 phút)

> **Ví dụ hư cấu.** CaseCo là công ty giả lập; mọi tên, số liệu trong tờ này là hư cấu.

Quyết định: **"Đổi công thức tính giá cước."** Điền R, A, C hoặc I. Mỗi bên một chữ, kèm một dòng lý do.

R = người làm · A = người chịu trách nhiệm giải trình và ký · C = được hỏi ý kiến trước · I = được báo sau.

| Bên | R, A, C hay I | Vì sao |
|---|---|---|
| Nhóm Định giá | R | Trực tiếp thiết kế, tính toán và soạn thảo công thức, hệ số giá cước mới (Steward).|
| Trưởng khối Vận hành | A | Là chức danh phía nghiệp vụ có thẩm quyền phê duyệt bảng giá cước và chịu trách nhiệm giải trình cuối cùng (Owner). |
| Data Engineering | C | Vận hành kho dữ liệu và job nạp bảng giá mỗi đêm (Custodian); cần được hỏi trước để đánh giá tác động kỹ thuật (cấu trúc bảng, pipeline nạp, kiểm tra lỗi) trước khi ký đổi công thức. |
| Đội ứng dụng đặt xe | I | Là bên đọc bảng giá để báo giá cho khách (Consumer); cần được thông báo sau khi chốt để theo dõi việc hiển thị giá trên ứng dụng và phối hợp kiểm thử. |

**Xong sớm:** ai là A của quyết định "đổi cách tính doanh thu của một kênh" trong bảng doanh thu theo kênh?
A của quyết định "đổi cách tính doanh thu của một kênh" trong bảng doanh thu theo kênh là CFO, đứng đầu Khối Tài chính — khối trực tiếp quản lý nhóm Phân tích kinh doanh. (Theo thông tin emails.csv và data_assets.csv).