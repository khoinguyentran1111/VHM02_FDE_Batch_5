# Đề 2: Tìm chủ của khoản tiền lạ
## Tài liệu 2: User Story và bảng luật

| | |
|---|---|
| Người làm | Khôi |
| Khách | Địa ốc Mây Xanh (chủ đầu tư hư cấu) |
| Người dùng chính | Kế toán công nợ |
| Phiên bản | 1.4, ngày 29/12/2026 |
| Tài liệu đi kèm | `De2_01_Insight.md` |

**Trạng thái:** đã sửa BR4, BR12 và thêm BR16 theo góp ý chấm chéo của Trường Thành. Chưa có người làm đối soát nào xác nhận.

Mọi tên, mã căn và số tiền trong tài liệu này là hư cấu. Các ví dụ được viết riêng để giải thích luật, không lấy từ bộ ca thử, để người duyệt chéo vẫn tự giải được bộ ca.

## 1. User Story

> Là **kế toán công nợ của Mây Xanh**, tôi muốn **mỗi khoản tiền về trong ngày có một kết luận kèm căn cứ, và khoản chưa rõ có sẵn tin nhắn hỏi đúng người cùng danh sách căn tạm dừng nhắc nợ**, để **ghi nhận đúng căn và không nhắc nợ khách đã trả tiền**.

So với đề, US thêm hai thứ: danh sách căn tạm dừng nhắc nợ và thứ tự hỏi. Cả hai đến từ insight 2.

### Đạt khi

| # | Tiêu chí | Luật |
|---|---|---|
| 1 | Mỗi khoản có đúng một kết luận, kèm mã căn, dự án và căn cứ | BR1 đến BR7, BR16 |
| 2 | Không khoản nào được kết luận Đã rõ mà gán sai căn | BR1, BR2, BR4, BR6, BR16 |
| 3 | Phần thiếu hoặc thừa được ghi riêng, và ngày ghi nhận là ngày tiền về | BR8, BR13 |
| 4 | Khoản cần hỏi có tin nhắn nháp gửi đúng người, không lộ thông tin khách khác | BR11, BR14 |
| 5 | Có danh sách căn tạm dừng nhắc nợ kèm ngày hết hạn, và thứ tự nên hỏi | BR12, BR15 |

### Không làm

Skill không tự gửi tin, không tự ghi sổ, không quyết định hoàn tiền và không xác nhận tiền phạt. Những việc đó do kế toán làm.

## 2. Ba kết luận

| Kết luận | Nghĩa là | Kế toán làm gì |
|---|---|---|
| **Đã rõ** | Đủ căn cứ, chỉ về đúng một căn (hoặc đủ các căn được nêu) | Ghi vào căn |
| **Cần xác nhận** | Có căn nghi vấn cụ thể, nhưng còn thiếu hoặc mâu thuẫn căn cứ | Hỏi lại, tạm dừng nhắc nợ căn nghi vấn |
| **Chưa tìm ra** | Không có căn nào để nghi, hoặc tiền không phải của khách mua nhà | Tra soát, hoặc chuyển bộ phận liên quan |

**Ba căn cứ nhận diện:** tên khách, mã căn, số tiền khớp đúng số đến hạn. Tên khách trong nội dung được xét trước tên người chuyển.

Khi phân vân thì chọn Cần xác nhận, vì gán nhầm tiền tệ hơn nhiều so với hỏi thêm một câu.

## 3. Bảng luật

### Nhận diện căn

| Luật | Nội dung | Ví dụ thường | Ví dụ bẫy |
|---|---|---|---|
| **BR1** | Đã rõ khi ít nhất hai căn cứ cùng chỉ về đúng một căn, và không căn cứ nào mâu thuẫn | Chị Hà chuyển 180 triệu, ghi "X0310 dot 2". X-0310 của chị nợ 180 triệu: Đã rõ | Chị Hà chỉ ghi "nop tien nha", không có mã căn. Tên và số tiền vẫn cùng chỉ X-0310: Đã rõ |
| **BR2** | Chỉ khớp số tiền thì không bao giờ là Đã rõ | Người lạ chuyển 500 triệu, ghi "ck". Chỉ X-1001 nợ số này: Cần xác nhận | Số tiền rất lẻ, 205.370.000 đồng, và chỉ khớp một căn. Trông như chắc chắn, nhưng vẫn Cần xác nhận |
| **BR3** | Còn căn nghi vấn cụ thể thì Cần xác nhận. Không còn căn nào thì Chưa tìm ra | Người lạ chuyển 96 triệu, hai căn cùng nợ 96 triệu: Cần xác nhận, nêu cả hai căn | Cùng khoản đó, nhưng một căn đã nhận đủ tiền trước đó trong ngày: Cần xác nhận, chỉ nêu căn còn nợ |
| **BR4** | Căn cứ mâu thuẫn, hoặc mã căn không có trong danh sách, thì Cần xác nhận và nêu mọi khả năng. Mã không có trong danh sách thì nêu sẵn căn khớp tên và số tiền. Bảng kết luận nêu đủ căn cho kế toán, nhưng chỉ nhắn khách khi còn tối đa 3 căn nghi vấn. Nhiều hơn thì nhờ ngân hàng hỏi người chuyển | Tên và số tiền chỉ X-0310, mã ghi X0412 của người khác: Cần xác nhận, nêu cả hai căn | Mã và số tiền cùng chỉ X-0412, nhưng người chuyển là chủ X-0310 và không ghi nộp hộ ai. Hai căn cứ khớp mà vẫn Cần xác nhận, vì tên mâu thuẫn. Bẫy thứ hai: năm căn cùng đứng tên Vũ Thị Hạnh, cùng nợ 75 triệu, nội dung chỉ ghi "nop tien": nêu cả năm căn, nhưng chỉ nhờ ngân hàng, không nhắn ai |
| **BR5** | Mã căn có ở nhiều dự án thì cần thêm tên, dự án hoặc số tiền để biết là căn nào | X-0203 có ở hai dự án, nội dung ghi "X0203 Garden": biết là căn ở Garden | Nội dung chỉ ghi "X0203", nhưng tên và số tiền cùng khớp căn ở Garden: vẫn Đã rõ |
| **BR6** | Người khác trả hộ mà chưa có uỷ quyền thì Cần xác nhận, dù mã căn, tên hay số tiền khớp. Ghi rõ căn, tạm dừng nhắc nợ, hỏi chủ hợp đồng. Chủ hợp đồng đã uỷ quyền cho người đó thì Đã rõ | Anh Phong ghi "nop ho vo Ninh Thu Bich Y0708", đủ 90 triệu, chưa có uỷ quyền: Cần xác nhận, hỏi chị Bích | Cùng khoản đó, nhưng danh sách công nợ đã ghi anh Phong là người được uỷ quyền của Y-0708: Đã rõ |
| **BR7** | Một khoản cho nhiều căn: Đã rõ khi nêu đủ căn và tổng khớp. Tổng lệch thì hỏi cách chia | Anh Lộc ghi "X0801 X0802", 408 triệu, bằng đúng 210 + 198: Đã rõ, tách cho từng căn | Anh Lộc chuyển 413 triệu, thừa 5 triệu: Cần xác nhận, hỏi mỗi căn bao nhiêu |
| **BR16** | Khách trùng tên: các căn đứng cùng một tên chưa chắc của cùng một người. Cần thêm mã căn, dự án hoặc số tiền để chỉ ra đúng một căn, không thì Cần xác nhận và nêu đủ các căn trùng tên. Không tự cộng nợ các căn đó khi nội dung không nêu mã căn hay số căn. Hỏi khách của từng căn cùng một câu, không nói là có khách trùng tên | X-0915 và Y-1102 cùng đứng tên Mai Thị Thảo, mỗi căn nợ 88 triệu. Nội dung ghi "Y1102": Đã rõ, căn Y-1102 | Cũng hai căn đó, tiền về 176 triệu, ghi "nop tien nha". Bằng đúng hai căn cộng lại, nhưng có thể là hai người: Cần xác nhận cả hai |

### Số tiền và ngày

| Luật | Nội dung | Ví dụ thường | Ví dụ bẫy |
|---|---|---|---|
| **BR8** | Thiếu hoặc thừa thì ghi phần lệch riêng, dù chỉ vài nghìn đồng. Chủ khoản tiền vẫn rõ, trừ trường hợp BR7. Không tự xác nhận tiền phạt | Chị Hà ghi đúng X0310 nhưng chuyển 160 triệu: Đã rõ, còn thiếu 20 triệu | Chị Hà chuyển 179.989.000 đồng: Đã rõ, vẫn ghi thiếu 11.000 đồng, không làm tròn thành đủ |
| **BR9** | Khoản giống hệt (người chuyển, số tiền, nội dung) đến sau khi căn đã đủ tiền thì Cần xác nhận | Căn nợ 96 triệu, nhận hai khoản 96 triệu y hệt: khoản đầu Đã rõ, khoản sau Cần xác nhận | Căn nợ 90 triệu, nhận hai khoản 45 triệu y hệt: cả hai Đã rõ, vì cộng lại mới đủ |
| **BR10** | Tiền không phải của khách (lãi ngân hàng, nhà cung cấp hoàn, đặt cọc giữ chỗ) thì Chưa tìm ra và ghi loại tiền | "TRA LAI TIEN GUI KY T12": Chưa tìm ra, loại Lãi ngân hàng | "dat coc giu cho" 40 triệu, trùng đúng số một căn đang nợ: Chưa tìm ra, loại Đặt cọc, không gán vào căn đó |
| **BR13** | Ngày ghi nhận là ngày tiền về trên sao kê, không phải ngày xuất sao kê hay ngày xác nhận | Tiền về 26/12, dò trong ngày: ghi 26/12 | Tiền về 26/12, khách trả lời ngày 30/12: vẫn ghi 26/12 |

### Hỏi lại và nhắc nợ

| Luật | Nội dung | Ví dụ thường | Ví dụ bẫy |
|---|---|---|---|
| **BR11** | Tin nhắn không lộ thông tin khách khác, không hứa hoàn tiền | Tên chỉ X-0310, mã ghi X0412: tin gửi chị Hà chỉ hỏi về X-0310 | Khách chuyển hai lần: tin hỏi chuyển trùng hay nộp trước, không viết "công ty sẽ hoàn lại" |
| **BR12** | Mọi căn nghi vấn còn nợ được đề nghị tạm dừng nhắc nợ **tối đa 5 ngày làm việc**, tính từ ngày gửi câu hỏi. Ngày làm việc thứ 3 chưa ai trả lời thì hỏi lại một lần. Hết 5 ngày thì kế toán trưởng quyết: nhắc nợ lại, hoặc gia hạn một lần thêm 5 ngày làm việc khi ngân hàng còn đang tra soát. Có trả lời sớm hơn thì hết tạm dừng ngay | Hỏi thứ Hai 14/12: hỏi lại thứ Năm 17/12, tạm dừng đến hết thứ Hai 21/12 | Hai căn nghi vấn, chắc chắn chỉ một căn là chủ: vẫn tạm dừng cả hai, nhưng hết 5 ngày làm việc phải có người quyết, không để dừng mãi |
| **BR14** | Mỗi khoản cần hỏi có một tin nhắn, gửi người trả lời được: khách, người chuyển qua ngân hàng, kinh doanh hoặc mua hàng | Một căn nghi vấn: hỏi khách của căn đó, trả lời Có hoặc Không là đủ | Người lạ, số tiền khớp hai căn của hai khách: nhờ ngân hàng hỏi người chuyển, không nhắn cả hai khách |
| **BR15** | Hỏi trước khoản có căn nghi vấn trễ hạn lâu nhất, không xếp theo số tiền | Hai căn trễ 12 ngày và 1 ngày: hỏi căn trễ 12 ngày trước | 500 triệu trễ 1 ngày và 40 triệu trễ 9 ngày: hỏi khoản 40 triệu trước |

## 4. Luật đã đổi

### Ngày 29/12/2026, theo góp ý chấm chéo của Trường Thành

| Góp ý | Cách xử lý |
|---|---|
| BR12 chưa có thời hạn tạm dừng | **Đã sửa:** tối đa 5 ngày làm việc, hỏi lại ở ngày thứ 3, hết hạn thì kế toán trưởng quyết |
| Chưa có luật riêng cho khách trùng tên | **Đã thêm** BR16, kèm ba ca thử |
| BR4 chưa giới hạn số khách được hỏi | **Đã sửa:** quá 3 căn nghi vấn thì chỉ nhờ ngân hàng. Con số 3 lấy theo đề xuất của Thành, chưa có nguồn |
| BR1 cho Đã rõ khi khớp tên và số tiền mà thiếu mã căn | **Giữ nguyên:** chỉ Đã rõ khi hai căn cứ cùng chỉ về đúng một căn. Kế toán vẫn nên kiểm nhóm này trước khi ghi |
| BR6 hơi chặt với người trả hộ | **Tạm giữ**, cần hỏi mentor: chưa có uỷ quyền thì Mây Xanh có được ghi nhận khoản tiền không? |

**Vì sao là 5 ngày làm việc:**

- **Ngân hàng cần 4 ngày.** [Thông tư 15/2024/TT-NHNN](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/7/75-vbhn-nhnn.signed.pdf), Điều 6 khoản 7, cho ngân hàng nhận yêu cầu tra soát 4 ngày làm việc để trả lời, với ủy nhiệm chi và ủy nhiệm thu. Thêm 1 ngày cho kế toán xử lý là 5.
- **Vẫn ngắn hơn mốc rủi ro của khách.** [Mẫu hợp đồng của HUD](https://hud.com.vn/public/file/1753010562_M01.2%20Hop%20%C4%91ong%20mua%20ban%20nha%20o.pdf) cho bên bán chấm dứt khi một đợt trễ quá 20 ngày. Năm ngày làm việc thường là 7 ngày lịch.
- **Có thể phải gia hạn.** Cùng Thông tư đó cho phép xử lý khiếu nại tới 30 ngày làm việc, nên có khoản sẽ chưa xong sau 5 ngày.

Mốc 4 ngày có nguồn. Con số 5, mốc hỏi lại ngày thứ 3 và việc chọn kế toán trưởng làm người quyết là đề xuất của nhóm làm bài, Mây Xanh có thể đổi.

### Ngày 28/12/2026, sau khi so bài với Gấm

BR6 trước đây cho Đã rõ khi trả hộ mà mã căn và số tiền khớp. Khôi đổi thành Cần xác nhận khi chưa có uỷ quyền.

- **Căn cứ:** [mẫu hợp đồng của Celesta Rise](https://kll-delivery.sitecorecontenthub.cloud/api/public/content/Celesta-Rise-SPA-template-Mau-Hop-dong-mua-ban-nha-o?v=8a02ea3b), Điều 6.2(m), yêu cầu bên mua trả từ tài khoản đứng tên mình, và chỉ nhắc tới bên thứ ba khi có uỷ quyền. Nguồn này do Gấm tìm ra.
- **Cái giá:** kế toán phải hỏi nhiều hơn. Thử script với 3.000 khoản giả lập thì có thêm 517 khoản phải hỏi.

## 5. Chỗ luật chưa bao được

- Khách nợ nhiều đợt cùng lúc.
- Căn vừa sang tên.
- Một đợt chia nhiều lần mà nội dung không ghi rõ.
- Tết, Giỗ Tổ và ngày nghỉ bù: script chưa tự bỏ các ngày này khi tính hạn tạm dừng.
- Người chuyển hộ lặp lại qua các đợt mà chưa ai ghi uỷ quyền.

## 6. Nhờ người duyệt chéo xem giúp

1. Tạm dừng nhắc nợ 5 ngày làm việc có hợp lý không? Ở công ty bạn, ai quyết khi hết hạn?
2. BR16 đã đủ rõ cho khách trùng tên chưa?
3. BR6: chưa có uỷ quyền thì có được ghi nhận khoản tiền không?
