# Đề 2: Tìm chủ của khoản tiền lạ
## Tài liệu 1: Các insight tìm được, xếp từ quan trọng nhất

| | |
|---|---|
| Người làm | Khôi |
| Khách | Địa ốc Mây Xanh (chủ đầu tư hư cấu) |
| Phiên bản | 1.4, ngày 29/12/2026 |
| Tài liệu đi kèm | `De2_02_US_va_BangLuat.md` (US và bảng luật BR1 đến BR16) |

**Độ chắc:** chưa phỏng vấn được người làm đối soát. Các insight dựa trên hợp đồng và thông báo thu tiền thật, bài viết công khai, và một lần tự dò 20 khoản hư cấu. Nguồn nào là bài của hãng phần mềm thì được ghi rõ, vì họ có lý do để nói quá.

**Cách xếp:** insight đứng trước là insight làm bài thay đổi nhiều hơn, và nếu bỏ qua thì khách chịu thiệt nhiều hơn.

## Tóm tắt

| # | Insight | Bài đổi gì | Luật |
|---|---|---|---|
| 1 | Chờ người trả lời mới lâu, không phải dò danh sách | Mỗi khoản cần hỏi có sẵn tin nhắn gửi đúng người | BR14 |
| 2 | Tiền đã về mà vẫn bị coi là nợ thì khách chịu thiệt theo hợp đồng | Thêm danh sách tạm dừng nhắc nợ có thời hạn, và thứ tự hỏi | BR12, BR15 |
| 3 | Ngày tiền về mới là ngày khách trả | Giữ ngày trên sao kê | BR13 |
| 4 | Thiếu vài nghìn đồng vẫn là thiếu | Tách "tiền của ai" và "đã đủ chưa" | BR8 |
| 5 | Mã căn và tên khách có thể chỉ về hai người khác nhau | Mâu thuẫn hoặc trùng tên thì hỏi lại, không tự chọn | BR4, BR16 |
| 6 | Khách chuyển hai lần vì tưởng lần đầu chưa vào | Chỉ nghi trùng khi căn đã đủ tiền | BR9 |
| 7 | Có tiền không phải của khách, mà ba nhãn không có chỗ cho nó | Thêm cột loại tiền | BR10 |

## Chi tiết

### 1. Chờ người trả lời mới lâu, không phải dò danh sách

- **Vướng ở đâu:** ngân hàng chỉ báo tiền về, còn tiền của ai thì phải có người nói. Kế toán dò xong vẫn phải chờ.
- **Biết từ đâu:** [LopHoc.app](https://lophoc.app/blog/tien-ve-ma-khong-biet-cua-ai) (hãng phần mềm, về học phí) kể ví dụ mất khoảng ba ngày mới biết chủ một khoản đã nằm trong tài khoản, vì phụ huynh trả lời chậm. Một [người dùng Odoo](https://www.odoo.com/forum/help-1/best-practice-record-a-customer-payment-from-an-unknown-customer-and-still-reconcile-our-bank-statement-in-a-timely-mannner-280213) nói có khi mất vài tuần, với tiền chuyển quốc tế.
- **Bài khác đi:** mỗi khoản cần hỏi có sẵn tin nhắn gửi đúng người, trả lời được bằng một chữ (BR14).

### 2. Tiền đã về mà vẫn bị coi là nợ thì khách chịu thiệt theo hợp đồng

- **Vướng ở đâu:** khoản chưa rõ chủ không được ghi vào căn, nên căn đó vẫn quá hạn. Hậu quả không chỉ là một tin nhắc nợ.
- **Biết từ đâu:** [mẫu hợp đồng mua bán nhà ở của HUD](https://hud.com.vn/public/file/1753010562_M01.2%20Hop%20%C4%91ong%20mua%20ban%20nha%20o.pdf), Điều 12.1, tính lãi 10%/năm trên số chậm, và cho bên bán chấm dứt hợp đồng khi một đợt chậm quá 20 ngày.
- **Bài khác đi:** thêm danh sách căn tạm dừng nhắc nợ, tối đa 5 ngày làm việc (BR12). Hỏi trước khoản có căn nghi vấn trễ lâu nhất, không phải khoản to nhất (BR15).

### 3. Ngày tiền về mới là ngày khách trả, không phải ngày tìm ra chủ

- **Vướng ở đâu:** nếu ghi theo ngày xác nhận, khách trả đúng hạn vẫn thành trễ.
- **Biết từ đâu:** cùng mẫu hợp đồng của HUD, Điều 4.1. Thời điểm thanh toán là lúc tiền được ghi có vào tài khoản bên bán, hoặc lúc bên bán xuất giấy xác nhận.
- **Bài khác đi:** luôn giữ ngày tiền về trên sao kê (BR13).

### 4. Thiếu vài nghìn đồng vẫn là thiếu

- **Vướng ở đâu:** khoản thiếu nhỏ dễ bị bỏ qua cho nhanh, rồi thành nợ lẻ không ai giải thích được.
- **Biết từ đâu:** hợp đồng của HUD ghi phí chuyển tiền do bên mua chịu. Lần tự dò cũng gặp một khoản thiếu đúng 11.000 đồng.
- **Bài khác đi:** tách hai câu hỏi, tiền của ai và đã đủ chưa. Phần lệch luôn được ghi riêng (BR8).

### 5. Mã căn và tên khách có thể chỉ về hai người khác nhau

- **Vướng ở đâu:** khách tự gõ mã căn. Gõ nhầm vẫn có thể trúng một căn có thật, và khi đó tin vào mã là gán nhầm tiền.
- **Biết từ đâu:** lần tự dò gặp hai khoản như vậy. Chủ đầu tư có quy định cú pháp, như [thông báo thu tiền của Thiên Quân Marina Plaza](https://thienquanmarinaplaza.com/2026/04/14/thong-bao-thu-tien-dot-5/) yêu cầu ghi mã căn, tên người đứng tên căn hộ và đợt. Vì vậy tên trong nội dung đáng tin hơn tên người chuyển.
- **Bài khác đi:** mâu thuẫn thì hỏi lại, không tự chọn (BR4). Tên trong nội dung được xét trước tên người chuyển.

### 6. Khách chuyển hai lần vì tưởng lần đầu chưa vào

- **Vướng ở đâu:** hai khoản giống nhau có thể là chuyển trùng, cũng có thể là chia làm hai lần.
- **Biết từ đâu:** [một đơn vị từng đối soát học phí](https://marvelish.edu.vn/trung-tam-nho-quan-ly-hoc-phi-khong-nham-bang-tai-khoan-ao/) kể đúng tình huống này. Lần tự dò cũng gặp hai khoản y hệt cách nhau một phút.
- **Bài khác đi:** chỉ nghi trùng khi khoản giống hệt đến sau lúc căn đã đủ tiền (BR9).

### 7. Có tiền không phải của khách, mà ba nhãn không có chỗ cho nó

- **Vướng ở đâu:** lãi ngân hàng hay tiền nhà cung cấp hoàn lại có thể trùng số tiền với một căn.
- **Biết từ đâu:** lần tự dò gặp tiền lãi ngân hàng và tiền đặt cọc giữ chỗ nằm lẫn trong sao kê.
- **Bài khác đi:** thêm cột loại tiền, không ép vào căn nào (BR10).

## Còn là giả thuyết

Người chuyển hộ thường lặp lại qua các đợt. Nếu đúng thì nên lưu cặp người chuyển và mã căn đã xác nhận. Ý này chưa có nguồn nên chưa đưa vào luật.
