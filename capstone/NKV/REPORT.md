# Báo cáo nhóm · Mổ xẻ một sự cố

- **Nhóm:** NKV
- **Thành viên:** Nguyễn Khánh Vinh - 03390
- **Ca được giao:** Mars Climate Orbiter (NASA, 1999)

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

- **Kết luận:** Sự cố mất tàu Mars Climate Orbiter (23/9/1999) xảy ra không chỉ vì lỗi kỹ thuật file AMD ghi `lbf·s` thay vì `N·s` (lệch 4,45 lần), mà vì không có quyết định chính thức mở và giữ ISA cho sai lệch dẫn đường thấy từ tháng 4/1999 khi vị trí Steward (*Mission Assurance Manager* của MSOP) bị bỏ trống.
- **Con số đáng chú ý nhất:** Độ trễ phát hiện kéo dài khoảng 5 tháng từ lúc thấy dữ liệu bất thường (tháng 4/1999) đến lúc mất tàu (23/9/1999, xác định nguyên nhân ngày 29/9/1999), gây thiệt hại trực tiếp khoảng 125 triệu USD riêng con tàu (*Nature*, 30/9/1999) và chi phí làm lại ước đoán 0,3–1,5 triệu USD *(giả định 20–61 người-tháng × 15–25 nghìn USD, độ tin cậy thấp)*.
- **Đề nghị:** Đề nghị **Project Manager của MCO** phê duyệt ưu tiên kiểm soát tự động mở ISA (Thẻ 2, ~30 nghìn USD) và bổ nhiệm **Mission Assurance Manager của MSOP** trước khi phóng sứ mệnh kế tiếp, đồng thời triển khai Thẻ 1 (~50 nghìn USD) trước kiểm thử tích hợp phần mềm mặt đất và Thẻ 3 (~80 nghìn USD) trước khi khóa kịch bản MOI.

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| Trước khi phóng (lúc viết phần mềm) | Lỗi bắt đầu: phần mềm mặt đất `SM_FORCES` xuất file `AMD` theo `lbf·s` thay vì `N·s` như `SIS` yêu cầu | Nhà thầu phần mềm mặt đất *(vị trí Mission Assurance Manager của MSOP bỏ trống)* | NASA MCO MIB Phase I Report (10/11/1999), tr. 16, 17, 25, 28–29 |
| Tháng 4/1999 | Thấy triệu chứng dữ liệu bất thường, lời giải dẫn đường lệch | Nhóm dẫn đường vận hành (*operations navigation team*) của JPL | NASA MCO MIB Phase I Report (10/11/1999), tr. 18 |
| Xuân–hè 1999 | Nêu mối lo không chính thức, trao đổi qua email thay vì mở ISA | Nhóm dẫn đường vận hành của JPL | NASA MCO MIB Phase I Report (10/11/1999), tr. 13, 22 |
| 8–15/9/1999 | Tính và thực hiện hiệu chỉnh quỹ đạo TCM-4; độ cao ước tính tụt còn 150–170 km | Nhóm dẫn đường vận hành của JPL | NASA MCO MIB Phase I Report (10/11/1999), tr. 13, 18 |
| 23/9/1999 | Một giờ trước MOI ước tính độ cao 110 km (TCM-5 chỉ bàn miệng, không có tiêu chí); mất tín hiệu lúc 09:04:52 UTC | Nhóm dẫn đường vận hành / Flight Operations Manager | NASA MCO MIB Phase I Report (10/11/1999), tr. 6, 13, 18, 19, 27 |
| 29/9/1999 | Được phát hiện (nguyên nhân gốc): phát hiện sai lệch hệ số 4,45 lần giữa `lbf·s` và `N·s` | Nhóm điều tra / kỹ sư JPL | NASA MCO MIB Phase I Report (10/11/1999), tr. 14, 16 |
| 18–22/10/1999 & 10/11/1999 | Được xử lý: họp điều tra, công bố Báo cáo MIB Giai đoạn I và triển khai biện pháp cho MPL (kiểm toán SIS, xác minh đơn vị, huấn luyện, thêm người dẫn đường thứ ba) | Hội đồng điều tra sự cố NASA (MIB) & quản lý chương trình MPL | NASA MCO MIB Phase I Report (10/11/1999), tr. 3, 4, 7–8, 15, 24 |

**Thời gian phát hiện:** ~9 tháng kể từ khi phóng tàu với lỗi sẵn trong phần mềm đến khi tìm ra nguyên nhân (29/9/1999); riêng từ lúc thấy triệu chứng (tháng 4/1999) đến lúc mất tàu (23/9/1999) là ~5 tháng và đến lúc tìm ra nguyên nhân (29/9/1999) là gần 6 tháng *(báo cáo chỉ ghi "tháng 4" nên không tính chính xác theo ngày)*.

## Phần A · Phiếu mổ xẻ


| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Phần mềm mặt đất của nhà thầu Lockheed Martin Astronautics xuất dữ liệu xung lực của tàu Mars Climate Orbiter theo lbf·s thay vì N·s như đặc tả giao tiếp yêu cầu, khiến nhóm dẫn đường tính sai quỹ đạo suốt hành trình 9 tháng, và tàu bị mất khi vào quỹ đạo sao Hỏa ngày 23/9/1999. | NASA MCO MIB Phase I Report (10/11/1999), tr. 6, 14 (23/9/1999 mất tín hiệu lúc 09:04:52 UTC; 29/9/1999 phát hiện lệch 4,45 lần). |
| 2 | Lỗi gì tồn tại? | File dữ liệu AMD do phần mềm mặt đất tạo ra có sai đơn vị so với đặc tả giao tiếp (SIS): đặc tả yêu cầu xung lực tính bằng N·s, nhưng file ghi bằng lbf·s. | NASA MCO MIB Phase I Report (10/11/1999), tr. 16, 17, 25 (lỗi có từ khi viết phần mềm mặt đất; xác định nguyên nhân sau 29/9/1999). |
| 3 | Ai đã thấy, khi nào? | Nhóm dẫn đường vận hành (*operations navigation team*) của JPL ở cấp thực thi. Họ thấy triệu chứng (dữ liệu bất thường, lời giải lệch) từ tháng 4/1999 và nêu mối lo không chính thức trong xuân–hè 1999 (8–15/9 tính và thực hiện TCM-4; 23/9 một giờ trước MOI ước tính độ cao 110 km), nhưng chưa thấy nguyên nhân là sai đơn vị; nguyên nhân chỉ được tìm ra sau khi mất tàu (29/9/1999). | NASA MCO MIB Phase I Report (10/11/1999), tr. 18 (tháng 4/1999; xuân–hè 1999; 8–15/9/1999; 23/9/1999). |
| 4 | Quyết định nào đã không được ra? | Quyết định coi sai lệch dẫn đường được nhận thấy từ tháng 4/1999 là một sự cố cần xử lý chính thức (mở ISA — Incident, Surprise, Anomaly) và giữ trạng thái chưa đóng cho tới khi tìm ra nguyên nhân. | NASA MCO MIB Phase I Report (10/11/1999), tr. 22 (từ tháng 4/1999 đến trước 23/9/1999, xử lý bằng email thay vì mở ISA); phụ: TCM-5, tr. 19, 27. |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | **Steward** — chức danh: **Mission Assurance Manager** (Quản lý đảm bảo sứ mệnh) của MSOP. Lý do: báo cáo nêu người này lẽ ra phải bảo đảm file AMD đáp ứng SIS và theo dõi việc giải quyết các ISA (giữ vấn đề mở cho tới khi xử lý và đóng dứt điểm), nhưng vị trí này bị bỏ trống. *(Quyền mở ISA được báo cáo yêu cầu mọi thành viên đều làm được; phần thuộc vai Steward là giữ và đóng.)* | NASA MCO MIB Phase I Report (10/11/1999), tr. 28–29 (vị trí bỏ trống tính đến thời điểm điều tra 22/10/1999); quyền mở ISA: tr. 23–24. |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | **Chính sách không ai thực thi** (quy trình ISA có sẵn nhưng không ai dùng cho vấn đề này). **Dấu hiệu đo được:** số ISA chính thức mở cho sai lệch AMD và dẫn đường trong khoảng ~5 tháng (tháng 4/1999 – 23/9/1999) — hồ sơ gợi ý bằng 0 (chỉ trao đổi email và báo cáo không chính thức, nhưng báo cáo không nêu số đếm nên cần xác minh trong nhật ký ISA nếu có), cùng chuỗi độ cao ước tính tụt dần `226 → 150–170 → 110 km` so với ngưỡng `80 km`. **Ngưỡng đề xuất (tự đặt, không phải của báo cáo):** có ít nhất 1 ISA trong vòng 1 tuần kể từ lần đầu thấy dữ liệu bất thường (đầu tháng 4/1999). | NASA MCO MIB Phase I Report (10/11/1999), tr. 13, 21 (chỉ báo cáo không chính thức; chuỗi độ cao ước tính từ tháng 4 đến 23/9/1999 so với ngưỡng 80 km). |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | **Trực tiếp:** Khoảng 125 triệu USD cho riêng con tàu *(con số báo chí đưa trước báo cáo MIB, không phải kết luận của báo cáo MIB)*. **Làm lại:** Báo cáo không nêu số tiền; tự ước đoán **0,3–1,5 triệu USD** (xem bảng giả định chi tiết bên dưới; độ tin cậy thấp, chỉ mang ý nghĩa cỡ độ lớn; chưa tính chi phí dời lịch MPL hay thời gian đội vận hành bị kéo khỏi việc chính). **Cơ hội bị lỡ:** Báo cáo không nêu số liệu định lượng nên không tự ước đoán. | Trực tiếp: *Nature*, tập 401, 30/9/1999, tr. 415, *"Mars bosses 'rejected trajectory revision'"* ([PDF](https://www.nature.com/articles/46633.pdf)). Làm lại: NASA MCO MIB Phase I Report (10/11/1999), tr. 3, 4, 7–8, 15, 24. |

### Bảng giả định ước tính chi phí làm lại (Câu 7)

Đơn giá giả định: **15–25 nghìn USD / người-tháng** ⇒ Khoảng thấp: `20 × 15k = 0,3 triệu USD`; khoảng cao: `61 × 25k ≈ 1,5 triệu USD`.

| Hạng mục | Cơ sở trong báo cáo | Thấp (người-tháng) | Cao (người-tháng) |
|---|---|---:|---:|
| Hội đồng điều tra Giai đoạn I | 9 thành viên (tr. 3) + 8 chuyên gia (tr. 4) = 17 người; họp 18–22/10/1999 (tr. 15) | 6 | 17 (17 người × 1 tháng) |
| Hai nhóm điều tra riêng của JPL | *Navigation Failure Assessment Team* và *JPL Mishap Investigation Board* (tr. 15) | 6 (2 nhóm × 3 người × 1 tháng) | 20 (2 nhóm × 5 người × 2 tháng) |
| Việc bổ sung cho MPL | Kiểm toán SIS, xác minh đơn vị, huấn luyện, thêm người dẫn đường thứ ba (tr. 7–8, 24) | 8 (4 người × 2 tháng) | 24 (6 người × 4 tháng) |
| **Tổng** | | **20** | **61** |

## Phần B · Thẻ kiểm soát (mỗi nhóm 3 thẻ)

### Thẻ 1 · Chặn file AMD sai đơn vị tại giao diện

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Chặn nạp file AMD vào dẫn đường khi sai đơn vị so với SIS hoặc lệch so với dữ liệu tàu tự tính |
| Đặt ở đâu | Điểm giao dữ liệu giữa phần mềm mặt đất SM_FORCES (nhà thầu) và phần mềm dẫn đường, ngay sau khi sinh file AMD và trước khi file được đưa vào tính quỹ đạo (tr. 16–17) |
| Ngưỡng hoặc điều kiện | 100% bản ghi xung lực phải có đơn vị `N·s` đúng như SIS quy định, và độ lớn so với ΔV do tàu tự tính và gửi về nằm trong `[-10%, +10%]`. Chỉ cần `>= 1` sự kiện AMD vi phạm → chặn, không dùng file đó. Sai đơn vị `lbf·s` so với `N·s` tạo chênh 4,45 lần, vượt ngưỡng ngay (tr. 14, 17, 22). |
| Người ký (một chức danh) | Mission Assurance Manager của MSOP (duyệt ngoại lệ nếu chênh lệch là có chủ đích, tr. 28–29) |
| Tự động thế nào | Bước kiểm tra chạy tự động trong chuỗi xử lý file AMD; nếu vi phạm thì dừng việc nạp và tự mở ISA chờ duyệt. |
| Bằng chứng để lại | Nhật ký mỗi file AMD (dấu thời gian, số sự kiện đạt/lỗi, tỉ lệ mặt đất/tàu) và mã ISA kèm chữ ký điện tử khi mở chặn. |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | **Chi phí cả nhiệm vụ:** dựng và kiểm thử 2 người × 1 tháng × 20 nghìn USD = 40 nghìn; cảnh báo giả 10 lần × 1 người-ngày × 1 nghìn USD = 10 nghìn. Tổng ≈ 50 nghìn USD.<br>**Rủi ro kỳ vọng tránh được:** giả định xác suất sai đơn vị lọt qua giao diện là 1–3% mỗi nhiệm vụ, thiệt hại ≈ 125 triệu USD (chỉ tính tàu, *Nature* 30/9/1999, tr. 415) ⇒ `0,01–0,03 × 125 = 1,25–3,75 triệu USD`.<br>**Kết luận:** `0,05 triệu < 1,25–3,75 triệu` ⇒ **Đáng làm**. *(Giả định: chi phí chạy tự động coi như không đáng kể; xác suất là ước đoán.)* |

### Thẻ 2 · Tự mở ISA khi lời giải dẫn đường lệch nhau

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Tự động mở ISA khi các lời giải dẫn đường lệch nhau hoặc độ cao cận hành tinh tụt |
| Đặt ở đâu | Bước so sánh lời giải quỹ đạo (Doppler-only với Doppler+range) sau mỗi chu kỳ xử lý dẫn đường, trước khi chốt lời giải cho từng lần chỉnh quỹ đạo (tr. 13) |
| Ngưỡng hoặc điều kiện | Mở ISA nếu độ cao điểm cận hành tinh giữa hai loại lời giải lệch `>= 10 km`, hoặc ước tính thấp hơn kế hoạch `>= 20%` (kế hoạch 226 km thì dưới 181 km). ISA chỉ đóng khi đã tìm ra nguyên nhân. Mốc thực tế đã vượt ngưỡng từ lâu: 150–170 km sau TCM-4, 110 km một giờ trước MOI, ngưỡng sống sót 80 km (tr. 13). Hai ngưỡng này cần hiệu chuẩn lại. |
| Người ký (một chức danh) | Project Manager của MCO (ký đóng ISA hoặc ký chấp nhận rủi ro tồn dư, tr. 47) |
| Tự động thế nào | Bước so sánh chạy tự động sau mỗi lời giải; vi phạm thì tự tạo ISA trong hệ thống theo dõi vấn đề và chặn trạng thái "đã chốt lời giải" cho tới khi có chữ ký. Trao đổi qua email không thay được bước này (tr. 22). |
| Bằng chứng để lại | Mã ISA (dấu thời gian mở/đóng, giá trị lệch, nguyên nhân kết luận) và chữ ký điện tử của Project Manager. |
| Đáng làm không | **Chi phí cả nhiệm vụ:** dựng 1 người × 1 tháng × 20 nghìn USD = 20 nghìn; cảnh báo giả 20 lần × 0,5 người-ngày × 1 nghìn USD = 10 nghìn. Tổng ≈ 30 nghìn USD.<br>**Rủi ro kỳ vọng tránh được:** giả định xác suất một mối lo thật bị bỏ sót vì không vào quy trình chính thức là 1–3% mỗi nhiệm vụ, thiệt hại 125 triệu USD ⇒ `1,25–3,75 triệu USD`.<br>**Kết luận:** `0,03 triệu < 1,25–3,75 triệu` ⇒ **Đáng làm**. *(Giả định: bước so sánh vốn đã có, chỉ thêm ngưỡng và tạo ISA tự động.)* |

### Thẻ 3 · Không khóa lệnh vào quỹ đạo khi chưa có quyết định TCM-5

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Chỉ chuyển "sẵn sàng MOI" khi TCM-5 đã có tiêu chí Go/No-Go ký sẵn |
| Đặt ở đâu | Danh sách kiểm tra sẵn sàng trước thời điểm khóa kịch bản MOI trên tàu, vì kịch bản này không chừa thời gian nạp và xác minh TCM-5 (tr. 19) |
| Ngưỡng hoặc điều kiện | 100% hạng mục contingency TCM-5 có: tiêu chí Go/No-Go bằng số, quy trình đã mô phỏng, đủ thời gian nạp lệnh; và nếu độ cao cận hành tinh ước tính `<= 120 km` (1,5 × ngưỡng sống sót 80 km) thì bắt buộc có quyết định Go hoặc No-Go bằng văn bản. Thiếu `>= 1` hạng mục → không chuyển trạng thái. Thực tế lúc đó là 110 km (tr. 13), còn TCM-5 chỉ được bàn miệng, không có phân tích hay tiêu chí (tr. 19, 27). |
| Người ký (một chức danh) | Flight Operations Manager (người điểm danh các chủ nhiệm phân hệ trước sự kiện, tr. 27) |
| Tự động thế nào | Trạng thái "Sẵn sàng MOI" trong hệ thống chỉ chuyển xanh khi các chủ nhiệm phân hệ đã xác nhận đủ hạng mục đầu vào, có quyết định TCM-5 và có chữ ký điện tử chốt cuối cùng của Flight Operations Manager; ngưỡng 120 km tự tính từ lời giải mới nhất. |
| Bằng chứng để lại | Biên bản điểm danh điện tử, tiêu chí đã ký, dấu thời gian quyết định và độ cao ước tính tại thời điểm đó. |
| Đáng làm không | **Chi phí cả nhiệm vụ:** dựng tiêu chí và mô phỏng 3 người × 1 tháng × 20 nghìn USD = 60 nghìn; một lần diễn tập 20 nghìn. Tổng ≈ 80 nghìn USD.<br>**Rủi ro kỳ vọng tránh được:** giả định xác suất thiếu phương án ứng phó dẫn tới mất tàu là 2% mỗi nhiệm vụ, TCM-5 kịp thời cứu được 50% số ca đó, thiệt hại 125 triệu USD ⇒ `0,02 × 0,5 × 125 = 1,25 triệu USD`.<br>**Kết luận:** `0,08 triệu < 1,25 triệu` ⇒ **Đáng làm**. *(Giả định: tỉ lệ 50% là ước đoán thô, vì báo cáo không nói TCM-5 chắc chắn cứu được tàu.)* |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

Nhóm đề cử **Thẻ 2 — Tự động mở ISA khi các lời giải dẫn đường lệch nhau** là kiểm soát rẻ nhất mà vẫn chặn được sự cố. Với chi phí ước tính khoảng **30 nghìn USD** (thấp hơn Thẻ 1 là 50 nghìn USD và Thẻ 3 là 80 nghìn USD), Thẻ 2 tận dụng bước so sánh lời giải sẵn có và **đánh thẳng vào quyết định bị bỏ lỡ** (*đưa sai lệch vào quy trình ISA chính thức và giữ trạng thái mở tới khi tìm ra nguyên nhân*), thay vì chỉ chặn một lỗi kỹ thuật đơn lẻ như sai đơn vị. Để Thẻ 2 phát huy hiệu quả, cần đồng thời lấp vị trí *Mission Assurance Manager* của MSOP nhằm đảm bảo luôn có người theo dõi và đóng ISA.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Bổ nhiệm / lấp vị trí Mission Assurance Manager của MSOP để theo dõi SIS và ISA | Project Manager của MCO | Trước khi phóng sứ mệnh kế tiếp | cao |
| Hiệu chuẩn ngưỡng lệch lời giải và triển khai tự động mở ISA (Thẻ 2) | Project Manager của MCO | Trước giai đoạn dẫn đường / trước TCM-1 | cao |
| Tích hợp bước kiểm tra đơn vị và chặn file AMD lệch ngưỡng tại giao diện (Thẻ 1) | Mission Assurance Manager của MSOP | Trước kiểm thử tích hợp phần mềm mặt đất | cao |
| Hoàn thiện tiêu chí số Go/No-Go cho TCM-5 và cổng trạng thái "Sẵn sàng MOI" (Thẻ 3) | Flight Operations Manager | Trước khi khóa kịch bản MOI | vừa |
