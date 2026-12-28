# Đề 2: Tìm chủ của khoản tiền lạ
## Tài liệu 2: User Story và bảng luật

| | |
|---|---|
| Người làm | Khôi |
| Khách | Địa ốc Mây Xanh (chủ đầu tư hư cấu) |
| Người dùng chính | Kế toán công nợ |
| Phiên bản | 1.2, ngày 28/12/2026 |
| Tài liệu đi kèm | `De2_01_Insight.md` |

**Trạng thái:** Khôi đã duyệt luật. Chưa có người làm đối soát nào xác nhận, và chưa ai duyệt chéo.

Mọi tên, mã căn và số tiền trong tài liệu này là hư cấu. Các ví dụ được viết riêng để giải thích luật, không lấy từ bộ ca thử, để người duyệt chéo vẫn tự giải được bộ ca.

## 1. User Story

> Là **kế toán công nợ của Mây Xanh**, tôi muốn **mỗi khoản tiền về trong ngày có một kết luận kèm căn cứ, và khoản chưa rõ có sẵn tin nhắn hỏi đúng người cùng danh sách căn tạm dừng nhắc nợ**, để **ghi nhận đúng căn và không nhắc nợ khách đã trả tiền**.

So với đề, US thêm hai thứ: danh sách căn tạm dừng nhắc nợ và thứ tự hỏi. Cả hai đến từ insight 2.

### Đạt khi

| # | Tiêu chí | Luật |
|---|---|---|
| 1 | Mỗi khoản có đúng một kết luận, kèm mã căn, dự án và căn cứ | BR1 đến BR7 |
| 2 | Không khoản nào được kết luận Đã rõ mà gán sai căn | BR1, BR2, BR4, BR6 |
| 3 | Phần thiếu hoặc thừa được ghi riêng, và ngày ghi nhận là ngày tiền về | BR8, BR13 |
| 4 | Khoản cần hỏi có tin nhắn nháp gửi đúng người, không lộ thông tin khách khác | BR11, BR14 |
| 5 | Có danh sách căn tạm dừng nhắc nợ và thứ tự nên hỏi | BR12, BR15 |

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
| **BR4** | Căn cứ mâu thuẫn, hoặc mã căn không có trong danh sách, thì Cần xác nhận và nêu mọi khả năng. Mã không có trong danh sách thì nêu sẵn căn khớp tên và số tiền | Tên và số tiền chỉ X-0310, mã ghi X0412 của người khác: Cần xác nhận, nêu cả hai căn | Mã và số tiền cùng chỉ X-0412, nhưng người chuyển là chủ X-0310 và không ghi nộp hộ ai. Hai căn cứ khớp mà vẫn Cần xác nhận, vì tên mâu thuẫn |
| **BR5** | Mã căn có ở nhiều dự án thì cần thêm tên, dự án hoặc số tiền để biết là căn nào | X-0203 có ở hai dự án, nội dung ghi "X0203 Garden": biết là căn ở Garden | Nội dung chỉ ghi "X0203", nhưng tên và số tiền cùng khớp căn ở Garden: vẫn Đã rõ |
| **BR6** | Người khác trả hộ mà chưa có uỷ quyền thì Cần xác nhận, dù mã căn, tên hay số tiền khớp. Ghi rõ căn, tạm dừng nhắc nợ, hỏi chủ hợp đồng. Chủ hợp đồng đã uỷ quyền cho người đó thì Đã rõ | Anh Phong ghi "nop ho vo Ninh Thu Bich Y0708", đủ 90 triệu, chưa có uỷ quyền: Cần xác nhận, hỏi chị Bích | Cùng khoản đó, nhưng danh sách công nợ đã ghi anh Phong là người được uỷ quyền của Y-0708: Đã rõ |
| **BR7** | Một khoản cho nhiều căn: Đã rõ khi nêu đủ căn và tổng khớp. Tổng lệch thì hỏi cách chia | Anh Lộc ghi "X0801 X0802", 408 triệu, bằng đúng 210 + 198: Đã rõ, tách cho từng căn | Anh Lộc chuyển 413 triệu, thừa 5 triệu: Cần xác nhận, hỏi mỗi căn bao nhiêu |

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
| **BR12** | Mọi căn nghi vấn còn nợ được đề nghị tạm dừng nhắc nợ cho tới khi xác nhận xong | Một căn nghi vấn: tạm dừng căn đó | Hai căn nghi vấn, chắc chắn chỉ một căn là chủ: vẫn tạm dừng cả hai |
| **BR14** | Mỗi khoản cần hỏi có một tin nhắn, gửi người trả lời được: khách, người chuyển qua ngân hàng, kinh doanh hoặc mua hàng | Một căn nghi vấn: hỏi khách của căn đó, trả lời Có hoặc Không là đủ | Người lạ, số tiền khớp hai căn của hai khách: nhờ ngân hàng hỏi người chuyển, không nhắn cả hai khách |
| **BR15** | Hỏi trước khoản có căn nghi vấn trễ hạn lâu nhất, không xếp theo số tiền | Hai căn trễ 12 ngày và 1 ngày: hỏi căn trễ 12 ngày trước | 500 triệu trễ 1 ngày và 40 triệu trễ 9 ngày: hỏi khoản 40 triệu trước |

## 4. Luật vừa đổi

BR6 trước đây cho Đã rõ khi trả hộ mà mã căn và số tiền khớp. Ngày 28/12/2026, sau khi so bài với Gấm, Khôi đổi thành Cần xác nhận khi chưa có uỷ quyền.

- **Căn cứ:** [mẫu hợp đồng của Celesta Rise](https://kll-delivery.sitecorecontenthub.cloud/api/public/content/Celesta-Rise-SPA-template-Mau-Hop-dong-mua-ban-nha-o?v=8a02ea3b), Điều 6.2(m), yêu cầu bên mua trả từ tài khoản đứng tên mình, và chỉ nhắc tới bên thứ ba khi có uỷ quyền. Nguồn này do Gấm tìm ra.
- **Cái giá:** kế toán phải hỏi nhiều hơn. Thử script với 3.000 khoản giả lập thì có thêm 517 khoản phải hỏi.

## 5. Chỗ luật chưa bao được

- Khách nợ nhiều đợt cùng lúc.
- Căn vừa sang tên.
- Một đợt chia nhiều lần mà nội dung không ghi rõ.
- Người chuyển hộ lặp lại qua các đợt mà chưa ai ghi uỷ quyền.

## 6. Nhờ người duyệt chéo xem giúp

1. Có luật nào trái nhau, hoặc hai người đọc ra hai kết luận khác nhau không?
2. BR6 có quá chặt không, nhất là khi vợ chồng trả hộ nhau và ghi rõ tên, mã căn?
3. BR12 tạm dừng nhắc nợ mọi căn nghi vấn. Như vậy có bỏ sót căn thật sự chưa trả không?
