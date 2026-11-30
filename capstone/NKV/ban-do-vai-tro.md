# Bản đồ vai trò · NKV

Theo [handout 06](../../docs/handouts/06-capstone-lam-quen-caseco.md), Bước 3. Dữ liệu: [Hồ sơ CaseCo](../../docs/handouts/01-ho-so-caseco.md).

| | Bảng doanh thu theo kênh | Bảng dữ liệu chuyến đi |
|---|---|---|
| Owner (một chức danh) | Trưởng khối Tài chính / CFO (đề xuất) | Trưởng khối Vận hành (đề xuất) |
| Steward | Một chuyên viên nhóm Phân tích kinh doanh được Owner chỉ định (đề xuất) | Một người thuộc khối Vận hành được Owner chỉ định, phối hợp với đội ứng dụng (đề xuất) |
| Custodian | Data Engineering (chạy khâu xử lý) | Data Engineering (lưu trong kho); đội ứng dụng chịu phần hệ thống ghi dữ liệu nguồn |
| Consumer | Ban điều hành, Marketing (qua dashboard) | Khối Vận hành, nhóm Phân tích kinh doanh. Đối tác bảo hiểm mới xin, chưa là consumer |
| Thuật ngữ Luật Dữ liệu tương ứng (chủ sở hữu, chủ quản) | Giả định CaseCo tự quyết và tự vận hành: CaseCo là **chủ sở hữu dữ liệu**, đồng thời tự làm phần việc của **chủ quản**. Owner và Data Engineering là vai nội bộ, không đồng nghĩa với hai thuật ngữ này. | Như bảng doanh thu: giả định CaseCo giữ cả hai phần. Quyền sở hữu theo Luật Dữ liệu không làm mất quyền của hành khách đối với dữ liệu cá nhân. |
| Vai trò theo Luật 91/2025, nếu là dữ liệu cá nhân | Không áp dụng nếu bảng chỉ có số tổng hợp, không xác định hoặc giúp xác định được cá nhân (cần kiểm tra). | **CaseCo:** bên kiểm soát và xử lý dữ liệu cá nhân (đề xuất, vì quyết định mục đích, phương tiện và trực tiếp xử lý). **Hành khách:** chủ thể dữ liệu, không phải vai quản trị. **Data Engineering, đội ứng dụng:** bộ phận nội bộ của CaseCo, không phải bên xử lý riêng. **Đối tác bảo hiểm:** chưa có vai khi chưa nhận dữ liệu; nếu nhận thì phân loại theo mục đích và hợp đồng (*bên xử lý* nếu làm theo yêu cầu của CaseCo qua hợp đồng; nếu không thì xét vai *bên thứ ba* hoặc *bên kiểm soát*). |
| Dữ liệu này của ai? | CaseCo. Trong nội bộ, Trưởng khối Tài chính / CFO chịu trách nhiệm giải trình. | Dữ liệu phản ánh hành khách và chuyến đi của họ. CaseCo quản lý, hành khách có quyền của chủ thể dữ liệu. Trưởng khối Vận hành chịu trách nhiệm giải trình nội bộ. |
| Ai được dùng, vào mục đích gì? | Ban điều hành: theo dõi doanh thu, quyết ngân sách. Marketing: phân bổ chi tiêu. Nhóm Phân tích: tổng hợp và kiểm tra. | Vận hành: điều hành dịch vụ. Phân tích: phân tích kinh doanh, ưu tiên dữ liệu đã bỏ tên và số điện thoại. Mỗi mục đích phải có căn cứ xử lý. Bảo hiểm: tạm chưa cung cấp cho tới khi rõ mục đích, phạm vi trường dữ liệu và căn cứ chuyển giao/cung cấp (đề xuất). |
| Thế nào là đúng? *(quy tắc đề xuất)* | (1) Có một định nghĩa doanh thu và kênh được Owner duyệt, nêu rõ cách tính hủy chuyến, hoàn tiền, khuyến mãi. (2) Đủ mọi nguồn cho từng ngày, không trùng. (3) Tổng khớp đối soát với nguồn trong ngưỡng được duyệt. (4) Biến động bất thường được xác minh trước khi dùng để quyết ngân sách. | (1) Mỗi chuyến kết thúc có đúng một bản ghi. (2) Điểm đón, trả và giá khớp với chuyến thực tế; chênh lệch so với giá báo phải giải thích được. (3) Tên, số điện thoại đúng và cập nhật được khi cần sửa. (4) Chỉ người có quyền, đúng mục đích mới xem được thông tin định danh. |
| Hỏng thì ai sửa, ai ký? | **Sửa:** Steward điều phối tìm nguyên nhân. Lỗi cách tổng hợp: nhóm Phân tích. Lỗi chạy xử lý: Data Engineering. Lỗi nguồn: đơn vị quản lý nguồn. **Ký:** Trưởng khối Tài chính / CFO, sau đó báo cho Ban điều hành và Marketing. | **Sửa:** Steward điều phối. Lỗi ghi: đội ứng dụng. Lỗi lưu trữ: Data Engineering. Sự cố dữ liệu cá nhân: báo ngay cho người phụ trách quyền riêng tư (và rà nghĩa vụ thông báo vi phạm). **Ký:** Trưởng khối Vận hành. |
| Câu nào nhóm chưa trả lời được? | (1) Ai có thẩm quyền chính thức giao Owner? (2) Doanh thu và kênh được định nghĩa thế nào, gồm những nguồn nào? (3) Mức giảm 18% là thật hay do dữ liệu hoặc cách tổng hợp? (4) Ai được quyền chặn dashboard khi số liệu nghi sai? | (1) Ai có thẩm quyền chính thức giao Owner, và vì sao không phải người phụ trách đội ứng dụng? (2) Điểm đón, trả có phải "vị trí xác định qua dịch vụ định vị" (dữ liệu nhạy cảm) không? (3) Hành khách đã được thông báo và đồng ý cho những mục đích nào, hoặc CaseCo dựa vào trường hợp luật cho phép nào? (4) Bảo hiểm cần trường nào, để làm gì, theo hợp đồng nào? (5) CaseCo đã có hồ sơ đánh giá tác động xử lý dữ liệu cá nhân chưa? (6) Lưu dữ liệu bao lâu? |

## Lý do chọn Owner *(để bảo vệ bài)*

Hồ sơ CaseCo cố ý không ghi owner của hai bảng này, nên đây là đề xuất của nhóm:

- **Bảng doanh thu theo kênh — Trưởng khối Tài chính / CFO:** Nhóm Phân tích kinh doanh (nơi viết cách tổng hợp) thuộc Khối Tài chính. Bảng tổng hợp từ nhiều nguồn nên cần chức danh đủ thẩm quyền chốt định nghĩa doanh thu. Ban điều hành và Marketing là bên tiêu thụ (*Consumer*).
- **Bảng dữ liệu chuyến đi — Trưởng khối Vận hành:** Khối Vận hành dùng dữ liệu này và chịu trách nhiệm về nghiệp vụ chuyến đi. Đội ứng dụng ghi dữ liệu tự động nhưng việc đó chưa đủ để kết luận họ là owner.
- **Data Engineering:** Vận hành xử lý và lưu trữ trong kho dữ liệu, nên giữ vai **Custodian**, không phải Owner.

## Căn cứ pháp lý

- **Luật Dữ liệu số 60/2024/QH15:** Điều 3 (k.12: chủ thể dữ liệu; k.13: chủ quản dữ liệu; k.14: chủ sở hữu dữ liệu) và Điều 15 (k.1, k.2, k.4: quản trị và quản lý dữ liệu của doanh nghiệp) — đối chiếu [handout 08](../../docs/handouts/08-trich-luat-du-lieu-60-2024.md).
- **Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15:** Điều 2 (dữ liệu cá nhân, các bên kiểm soát/xử lý/bên thứ ba), Điều 4 (quyền và nghĩa vụ của chủ thể dữ liệu), Điều 9 (sự đồng ý hợp lệ), Điều 14 (xóa, hủy, khử nhận dạng), Điều 15 k.2 (cung cấp dữ liệu cá nhân cho bên khác khi được chủ thể đồng ý), Điều 17 (chuyển giao dữ liệu cá nhân), Điều 19 (xử lý không cần đồng ý), Điều 21 (đánh giá tác động xử lý dữ liệu cá nhân), Điều 23 (thông báo vi phạm), Điều 31 k.1 & k.3(b) (dữ liệu vị trí cá nhân trên nền tảng ứng dụng di động) — đối chiếu [handout 09](../../docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md).
- **Nghị định số 356/2025/NĐ-CP** *(hiệu lực từ 01/01/2026)*: Điều 3 (danh mục dữ liệu cá nhân cơ bản, gồm họ tên ở k.1 và số điện thoại ở k.7) và Điều 4 (danh mục dữ liệu cá nhân nhạy cảm, gồm vị trí cá nhân xác định qua dịch vụ định vị ở k.8).

## Tự kiểm trước khi nộp

- [x] Không ô owner nào ghi tên một phòng ban.
- [x] Data Engineering không là owner của bảng nào.
- [x] Bảng chuyến đi có ghi vai trò theo Luật 91/2025.
- [x] Hành khách (chủ thể dữ liệu) không bị ghi là một vai trò quản trị.
- [x] Dòng cuối có ít nhất một câu: câu chưa trả lời được là chỗ cần governance.
