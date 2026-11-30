# Vòng 3 · Ca nào thiếu gì? (theo nhóm · 7 phút)

> Ba ca dưới đây là **sự kiện có thật**, tóm tắt từ báo cáo công khai. Nguồn và chi tiết: [ho-so-ca/](../ho-so-ca/).

Với mỗi thẻ, ghi: thiếu **một người, một quy tắc hay một bước kiểm tra**; chuỗi ba bước (lỗi tồn tại → có người thấy → quyết định chính thức) đứt ở đâu; dẫn một chi tiết trong thẻ làm bằng chứng.

**Tàu Mars Climate Orbiter, NASA, 1999.** Phần mềm mặt đất của nhà thầu xuất dữ liệu xung lực theo đơn vị Anh (lbf·s), trong khi đặc tả giao tiếp yêu cầu hệ mét (N·s). Theo báo cáo điều tra, sai lệch đã được nhận thấy từ tháng 4/1999. Những người thấy trao đổi qua email; vấn đề không vào quy trình xử lý bất thường chính thức. Tàu bị mất khi tiến vào quỹ đạo sao Hỏa.

**London Whale, JPMorgan, 2012.** Một mô hình đo rủi ro mới được phê duyệt kèm điều kiện phải xây cơ sở dữ liệu nạp tự động. Mô hình được đưa vào dùng khi điều kiện chưa xong; dữ liệu được nhập tay vào bảng tính có lỗi công thức, và mức rủi ro hiện ra thấp hơn thực tế. Ngân hàng lỗ ít nhất 6,2 tỷ USD.

**Robodebt, Úc, 2015–2019.** Hệ thống tự động tính nợ trợ cấp bằng cách lấy trung bình thu nhập, trong khi luật tính theo thu nhập thực của từng kỳ. Cách tính này chạy nhiều năm trước khi bị dừng. Theo báo cáo Ủy ban Hoàng gia, nhà nước hoàn 746 triệu đô la Úc cho khoảng 381.000 người; tổng nợ bị xóa hoặc giảm là 1,751 tỷ đô la Úc (đã gồm khoản hoàn).

| Ca | Thiếu gì | Chuỗi đứt ở đâu | Bằng chứng trong thẻ |
|---|---|---|---|
| Tàu sao Hỏa | Thiếu một bước kiểm tra đối chiếu đơn vị, quy tắc leo thang bất thường bắt buộc và một người chịu trách nhiệm chốt xử lý. | Đứt ở mắt xích `có người thấy → quyết định chính thức`. | Sai lệch đơn vị (lbf·s vs N·s) đã được nhận thấy từ tháng 4/1999, nhưng chỉ trao đổi qua email và không vào quy trình xử lý bất thường chính thức; tàu bị mất khi tiến vào quỹ đạo sao Hỏa. |
| London Whale | Thiếu một bước kiểm tra (cổng chặn trước khi đưa vào dùng) xác nhận điều kiện phê duyệt đã xong, và một người có quyền chặn/dừng triển khai. | Đứt ở điểm kiểm soát điều kiện → `quyết định chính thức` (điều kiện chưa xong vẫn đưa vào dùng; nhập tay bảng tính lỗi công thức không bị chặn). | Mô hình được duyệt kèm điều kiện xây CSDL nạp tự động nhưng vẫn dùng khi điều kiện chưa xong; nhập tay vào bảng tính có lỗi công thức làm rủi ro hiện ra thấp hơn thực tế; lỗ ít nhất 6,2 tỷ USD. |
| Robodebt | Thiếu một bước kiểm tra/thẩm định tính hợp pháp của công thức tự động với luật, và một người chịu trách nhiệm ký duyệt/dừng hệ thống. | Đứt ở mắt xích `lỗi tồn tại → có người thấy → quyết định chính thức` (cách tính trái luật chạy nhiều năm trước khi có quyết định dừng chính thức). | Hệ thống tự động lấy trung bình thu nhập trong khi luật tính theo thu nhập thực từng kỳ, chạy nhiều năm trước khi bị dừng; hoàn 746 triệu đô la Úc cho ~381.000 người, tổng nợ xóa/giảm 1,751 tỷ đô la Úc. |
