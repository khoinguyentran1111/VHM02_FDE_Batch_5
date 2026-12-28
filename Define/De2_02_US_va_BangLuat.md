# Đề 2: Tìm chủ của khoản tiền lạ
## Tài liệu 2: User story và bảng luật

| | |
|---|---|
| Người làm | Trường Thành chốt luật, Claude hỗ trợ soạn |
| Khách | Địa ốc Mây Xanh (chủ đầu tư hư cấu) |
| Người dùng chính | Kế toán công nợ |
| Ngày | 28/12/2026 |
| Tài liệu đi kèm | [De2_01_Insight.md](De2_01_Insight.md) |

**Trạng thái:** chưa có người làm công nợ nào xác nhận, và chưa ai duyệt chéo.

## 1. User story

- **US1, kết luận từng khoản tiền (ưu tiên cao nhất).** Là kế toán công nợ của Mây Xanh, tôi muốn mỗi khoản tiền trong sao kê có kết luận, mã căn và căn cứ, để không phải dò từng khoản trong danh sách khách. *(BR1–BR8)*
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

Tên trong nội dung được xét trước tên người chuyển. Số tiền chỉ là gợi ý, không đủ để kết luận Đã rõ.

## 3. Luật kết luận

Xét từ BR1 đến BR8, dừng ở luật đầu tiên đúng.

| Luật | Điều kiện | Kết luận |
|---|---|---|
| **BR1** | Khoản giống hệt một khoản trước đó (người chuyển, số tiền, nội dung), đến khi căn đã đủ tiền | Khoản đầu xét như bình thường. Khoản sau: Cần xác nhận, hỏi khách có chuyển nhầm không |
| **BR2** | Mã căn không có trong danh sách | Cần xác nhận nếu có đủ họ tên một khách; nếu không thì Chưa tìm ra, kể cả khi số tiền khớp |
| **BR3** | Nội dung có cả tên khách và mã căn, nhưng không cùng chỉ về một căn | Chưa tìm ra. Nếu tên và mã căn khớp nhau, chỉ sai tên dự án: Cần xác nhận, chỉ hỏi khách được nêu tên |
| **BR4** | Nội dung có từ hai mã căn hợp lệ | Đã rõ nếu có tên khách của mọi căn đó và tổng tiền đến hạn khớp đúng, kèm số tiền từng căn; nếu không thì Cần xác nhận |
| **BR5** | Đủ họ tên khách và mã căn cùng chỉ về một căn, kể cả khi người khác chuyển hộ | Đã rõ. Cộng dồn các khoản đã nhận của căn, so với tổng các đợt đến hạn, rồi ghi phần thiếu hoặc thừa |
| **BR6** | Chỉ có mã căn, hoặc chỉ có tên khách | Cần xác nhận. Có mã căn: hỏi khách của các căn mang mã đó. Có tên: nếu nhiều khách trùng tên thì lọc theo số tiền, hỏi tối đa 3 khách |
| **BR7** | Chỉ khớp số tiền | Chưa tìm ra, dù khớp một hay nhiều căn |
| **BR8** | Không khớp gì | Chưa tìm ra. Nếu người chuyển là chính ngân hàng thì ghi rõ đây không phải tiền khách |

## 4. Luật đầu ra

| Luật | Nội dung |
|---|---|
| **BR9** | Khoản Cần xác nhận: soạn tin hỏi khách. Không nêu tên, căn hoặc công nợ của người khác. Khi có nhiều khách phù hợp, không nêu số tiền |
| **BR10** | Khoản Chưa tìm ra: người chuyển là công ty thì hỏi công ty đó; là cá nhân thì nhờ ngân hàng tra soát. Không khớp gì (BR8) thì chờ khách liên hệ 14 ngày rồi mới nhờ ngân hàng. Tiền do chính ngân hàng trả thì không soạn tin, chuyển kế toán đối chiếu tiền gửi của công ty |
| **BR11** | Đề xuất tạm dừng nhắc nợ cho mọi khách được hỏi ở khoản Cần xác nhận, đến khi xác nhận xong. Khách đã rõ nhưng mới trả một phần thì vẫn nhắc phần còn lại; tin nhắc không nêu số tiền còn nợ |
| **BR12** | Mỗi khoản tiền xuất hiện đúng một lần; tổng tiền đầu ra bằng tổng sao kê |

## 5. Giả định cần kiểm chứng

- Hỏi tối đa 3 khách (BR6) và chờ 14 ngày (BR10) đều là giả định.
- Người khác trả hộ, có đủ tên khách và mã căn thì coi là Đã rõ, chưa xét giấy uỷ quyền.
