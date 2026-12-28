# Đề 2: Tìm chủ của khoản tiền lạ
## Tài liệu 1: Các insight, xếp từ quan trọng nhất

| | |
|---|---|
| Người làm | Trường Thành (Claude hỗ trợ soạn) |
| Khách | Địa ốc Mây Xanh (chủ đầu tư hư cấu) |
| Ngày | 28/12/2026 |
| Tài liệu đi kèm | [De2_02_US_va_BangLuat.md](De2_02_US_va_BangLuat.md) |

**Độ chắc:** chưa phỏng vấn được người làm công nợ. Insight 1–5 rút ra khi tự dò tay 20 khoản tiền hư cấu với 40 khoản nợ, mất 28,5 phút. Dữ liệu dò tay là tự tạo, có Claude hỗ trợ soạn, nên khó đại diện cho mọi lỗi thật. Insight 6–8 dựa trên quy trình và hướng dẫn công khai.

| # | Kế toán vướng ở đâu, vì sao | Biết từ đâu | Bài thay đổi ở đâu |
|---|---|---|---|
| 1 | **Thứ tự dò có thể che mất lỗi gán nhầm.** Khách ghi nhầm mã căn của người khác; nếu căn đó chưa khớp với khoản nào thì rất dễ gán nhầm | Dò tay: chỉ nghi ngờ một khoản vì căn đó đã khớp với khoản trước. Đổi thứ tự thì có thể đã gán nhầm | BR3: luôn so mã căn với tên khách, không dựa vào thứ tự dò |
| 2 | **Mã căn và tên khách trùng nhau, người dò dừng ở kết quả đầu tiên.** Một mã có ở nhiều dự án, một tên có ở nhiều căn | Dò tay: chọn nhầm dự án khi một mã có ở cả ba dự án; kết luận Đã rõ dù có hai khách trùng tên | BR6: xét mọi căn phù hợp |
| 3 | **Chuyển hộ mà không ghi tên khách thì vẫn là đoán,** kể cả khi mã căn và số tiền đều khớp. Có thể người nhà chỉ chuyển một phần cho căn khác | Dò tay: so khoản không ghi tên khách với khoản có ghi rõ tên khách | BR5 bắt buộc có đủ họ tên khách và mã căn mới được Đã rõ |
| 4 | **Một căn có thể nợ nhiều đợt.** So với từng dòng công nợ thì thấy lệch tiền, cộng các đợt lại mới khớp | Dò tay: một khoản bằng đúng hai đợt của cùng một căn cộng lại | BR5: so với tổng các đợt của cùng một căn |
| 5 | **Khách ghi số hợp đồng, nhưng danh sách công nợ không có cột này,** nên có thông tin mà không dùng được | Dò tay: một khoản chỉ ghi số hợp đồng. Căn cứ còn yếu, cần hỏi người làm công nợ xem khách có hay ghi như vậy không | Đề xuất Mây Xanh thêm cột số hợp đồng |
| 6 | **Khớp đúng số tiền vẫn chưa dám chốt.** Nhiều căn có thể cùng một mức tiền đến hạn | Quy trình của phần mềm PiHome: đúng tiền nhưng sai nội dung thì vẫn phải [xác nhận với cư dân](https://wiki.pihome.asia/huong-dan-su-dung/doi-soat-mo-rong). PiHome thu phí cư dân, khác bối cảnh thu tiền mua nhà, nên chỉ để tham khảo. Dò tay cũng gặp ba căn cùng một số nợ | BR7: chỉ khớp số tiền thì luôn là Chưa tìm ra |
| 7 | **Biết ai trả chưa có nghĩa là biết trả cho khoản nào.** Khách chuyển thiếu thì chủ đã rõ, nhưng cách ghi nhận thì chưa | Cũng ở PiHome (khác bối cảnh, để tham khảo): thiếu tiền thì tiền vào ví của đúng căn, rồi quản lý [xác nhận khoản muốn trả](https://wiki.pihome.asia/huong-dan-su-dung/doi-soat-mo-rong) | Tách cột "Kết luận" và cột "Chênh lệch" |
| 8 | **Gán nhầm tốn công hơn để treo.** Phải sửa công nợ của cả hai khách | MISA hướng dẫn [điều chỉnh cả hai khách](https://helpact.misa.vn/kb/mot-so-cau-hoi-thuong-gap-lien-quan-den-cong-no-khach-hang/) khi thu nhầm. MISA không so với việc để treo; "tốn công hơn" là suy luận của mình | BR1 và BR3: có mâu thuẫn thì không chốt, hỏi lại |

## Giả thuyết, chưa tính là insight

- Tin nhắn hỏi khách có thể làm lộ thông tin khách khác, hoặc khiến người không chuyển nhận nhầm (BR9).
- Nên dò khoản của khách sắp đến hạn trước, vì họ sẽ bị nhắc nợ sớm nhất.
