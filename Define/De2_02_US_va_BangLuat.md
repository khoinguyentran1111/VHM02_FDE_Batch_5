# Đề 2: Tìm chủ của khoản tiền lạ
## Tài liệu 2: User story và bảng luật

| | |
|---|---|
| Người làm | Trường Thành chốt luật, Claude hỗ trợ soạn |
| Khách | Địa ốc Mây Xanh (chủ đầu tư hư cấu) |
| Người dùng chính | Kế toán công nợ |
| Ngày | 28/12/2026 |
| Tài liệu đi kèm | [De2_01_Insight.md](De2_01_Insight.md) |

**Trạng thái:** bản 2, đã sửa sau góp ý của Nguyễn Văn Vinh ngày 28/12/2026. Chưa có người làm công nợ nào xác nhận.

**Đã đổi so với bản 1:** BR1 và BR6 viết rõ hơn; BR3 đổi sang Cần xác nhận; BR8 và BR10 tách tiền ngân hàng giải ngân; BR10 bỏ mốc 14 ngày; BR11 có thời hạn tạm dừng; thêm BR13.

## 1. User story

- **US1, kết luận từng khoản tiền (ưu tiên cao nhất).** Là kế toán công nợ của Mây Xanh, tôi muốn mỗi khoản tiền trong sao kê có kết luận, mã căn và căn cứ, để không phải dò từng khoản trong danh sách khách. *(BR1–BR8, BR13)*
- **US2, hỏi lại cho các khoản chưa rõ.** Là kế toán công nợ, tôi muốn có sẵn tin nhắn nháp cho khách hoặc ngân hàng, để gửi hỏi ngay mà không phải tự soạn. *(BR9, BR10)*
- **US3, không nhắc nợ người có thể đã trả.** Là người phụ trách nhắc nợ, tôi muốn biết khách nào có thể đã chuyển tiền, để tạm dừng nhắc trong lúc xác minh. *(BR11)*
- **US4, tin được kết quả.** Là kế toán trưởng, tôi muốn kết quả khớp với sao kê, để chắc không khoản nào bị sót hoặc đếm hai lần. *(BR12)*

Skill không tự ghi sổ, không tự gửi tin và không quyết định hoàn tiền. Kế toán làm những việc đó.

## 2. Ba kết luận

| Kết luận | Nghĩa là |
|---|---|
| **Đã rõ** | Đủ họ tên khách và mã căn cùng chỉ về một căn duy nhất |
| **Cần xác nhận** | Có khách cụ thể để hỏi, nhưng chưa thể chọn chắc |
| **Chưa tìm ra** | Không có căn cứ để hỏi khách nào |

Tên trong nội dung được xét trước tên người chuyển. Nội dung không có tên khách thì dùng tên người chuyển. Người chuyển khác tên khách không phải là mâu thuẫn, vì có thể là chuyển hộ. Số tiền chỉ là gợi ý, không đủ để kết luận Đã rõ.

## 3. Luật kết luận

Xét theo thứ tự trong bảng, dừng ở luật đầu tiên đúng. BR13 đứng sau BR3.

| Luật | Điều kiện | Kết luận |
|---|---|---|
| **BR1** | Khoản giống hệt một khoản trước đó (người chuyển, số tiền, nội dung), và căn đã đủ tiền trước khi khoản này về | Cần xác nhận, hỏi khách có chuyển nhầm không. Căn chưa đủ tiền thì xét tiếp như bình thường |
| **BR2** | Mã căn không có trong danh sách | Cần xác nhận nếu có đủ họ tên một khách; nếu không thì Chưa tìm ra, kể cả khi số tiền khớp |
| **BR3** | Nội dung có tên khách và đúng một mã căn, nhưng tên, mã căn và tên dự án (nếu có) không cùng chỉ về một căn | Cần xác nhận, chỉ hỏi khách được nêu tên. Căn mang mã đó ghi là khả năng khác để kế toán xem, không nhắn khách căn đó |
| **BR13** | Có tên khách hoặc mã căn, nhưng nội dung cho thấy không phải tiền theo đợt (phí, cọc, bảo trì, lãi chậm trả), hoặc nhắc chuyển nhượng, sang tên | Cần xác nhận, dù tên và mã căn khớp; không trừ vào nợ của căn. Chuyển nhượng thì hỏi bộ phận hợp đồng căn đang đứng tên ai |
| **BR4** | Nội dung có từ hai mã căn hợp lệ | Đã rõ nếu có tên khách của mọi căn đó và tổng tiền đến hạn khớp đúng, kèm số tiền từng căn; nếu không thì Cần xác nhận |
| **BR5** | Đủ họ tên khách và mã căn cùng chỉ về một căn, kể cả khi người khác chuyển hộ | Đã rõ. Cộng dồn các khoản đã nhận của căn, so với tổng các đợt đến hạn, rồi ghi phần thiếu hoặc thừa |
| **BR6** | Chỉ có mã căn, hoặc chỉ có tên khách | Cần xác nhận. Có mã căn: hỏi khách của các căn mang mã đó. Có tên: nếu nhiều khách trùng tên thì lọc theo số tiền. Không ai khớp số tiền thì giữ tất cả khách trùng tên. Còn tối đa 3 khách thì hỏi; hơn 3 thì Chưa tìm ra, nhờ ngân hàng tra soát |
| **BR7** | Chỉ khớp số tiền | Chưa tìm ra, dù khớp một hay nhiều căn |
| **BR8** | Không khớp gì | Chưa tìm ra. Nếu ngân hàng trả lãi hoặc hoàn tiền cho công ty thì ghi rõ đây không phải tiền khách. Ngân hàng giải ngân khoản vay của khách thì vẫn là tiền khách |

## 4. Luật đầu ra

| Luật | Nội dung |
|---|---|
| **BR9** | Khoản Cần xác nhận: soạn tin hỏi khách. Không nêu tên, căn hoặc công nợ của người khác. Khi có nhiều khách phù hợp, không nêu số tiền |
| **BR10** | Khoản Chưa tìm ra: người chuyển là công ty thì hỏi công ty đó; là cá nhân thì nhờ ngân hàng tra soát vào ngày làm việc tiếp theo, trong lúc vẫn chờ khách liên hệ. Ngân hàng giải ngân khoản vay mà không rõ khách thì hỏi ngân hàng tên người vay. Lãi hoặc tiền hoàn của ngân hàng thì không soạn tin, chuyển kế toán đối chiếu tiền gửi của công ty |
| **BR11** | Đề xuất tạm dừng nhắc nợ cho mọi khách được hỏi ở khoản Cần xác nhận. Tìm ra chủ khoản tiền thì bỏ tạm dừng cho các khách còn lại. Sau 5 ngày làm việc chưa trả lời thì hỏi lại bằng cách khác; sau 10 ngày làm việc thì nhắc nợ lại, kèm lời nhờ gửi biên lai nếu đã chuyển. Phí, cọc, bảo trì, lãi chậm trả (BR13) không làm tạm dừng nhắc nợ. Khách đã rõ nhưng mới trả một phần thì vẫn nhắc phần còn lại; tin nhắc không nêu số tiền còn nợ |
| **BR12** | Mỗi khoản tiền xuất hiện đúng một lần; tổng tiền đầu ra bằng tổng sao kê |

## 5. Giả định cần kiểm chứng

- Hỏi tối đa 3 khách (BR6), mốc 5 và 10 ngày làm việc (BR11) đều là giả định, để thành tham số.
- Người khác trả hộ, có đủ tên khách và mã căn thì coi là Đã rõ, chưa xét giấy uỷ quyền.
