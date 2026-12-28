# Đề 2 — Insight về khoản tiền chưa rõ chủ

**Bối cảnh:** Địa ốc Mây Xanh là chủ đầu tư hư cấu có nghiệp vụ bán nhà và cho thuê hộ chủ căn. Sprint V1 dùng sao kê, công nợ và lịch sử chuyển khoản giả lập.

**Cách đọc bằng chứng:** “Thử Vita” chỉ các lượt thăm dò được ghi trong tài liệu đầu vào, trên dữ liệu hư cấu và trước khi có skill. “Phản hồi nghiệp vụ” là ghi nhận do người dùng cung cấp, đã qua tóm tắt. Các phản hồi gần trùng về chuyển lặp, lãi phạt và UNC được tính như một nguồn cho từng chủ đề. Tài liệu phần mềm công khai dùng để đối chiếu cách xử lý ngoại lệ. Mức độ phổ biến tại doanh nghiệp và hiệu quả của skill vẫn cần đo.

## Tóm tắt

- **Bài toán thực tế:** Dò đúng căn chỉ là nửa đầu công việc; rủi ro lớn hơn là chốt nhầm căn (từ mã gõ sai hoặc trùng tên), đếm nhầm giao dịch lặp và làm lộ công nợ nội bộ trong tin nháp.
- **Vướng mắc vận hành:** Thiếu STK người chuyển, thiếu giờ giao dịch chi tiết, hoặc biết căn nhưng không rõ đợt khiến ca bị treo; một ca bàn giao có thể mất 15–20 phút thao tác và gần một ngày làm việc chờ phản hồi.
- **Hướng giải quyết V1:** Chỉ chốt `Đã rõ` khi có định danh duy nhất và đã qua kiểm tra xung đột/chuyển lặp; tách riêng kết luận định danh với tình trạng số tiền (`Đủ / Thiếu / Thừa / Chưa rõ đợt`).
- **Bàn giao & an toàn:** Mọi ca chưa đủ căn cứ được gom bằng chứng, ứng viên và câu hỏi cụ thể cho bộ phận CSKH/Sale trong bảng nội bộ, còn tin nháp chỉ giữ thông tin tối thiểu để người nhận xác minh.

## Bài thay đổi gì so với đề gốc

Đề gốc giao Vita đọc hai file Excel, trả một kết luận cho mỗi khoản kèm mã căn và căn cứ, rồi soạn tin nháp cho khoản chưa rõ. Đề đã nêu viết tắt, không dấu, chuyển hộ, một khoản cho hai căn, số tiền lệch và trùng tên. Qua tìm hiểu, V1 cụ thể hóa **khi nào được chốt căn, khi nào cần bàn giao và bàn giao bằng chứng gì**.

| Đề gốc | Điều tìm được | Thay đổi trong V1 và cách kiểm tra |
| --- | --- | --- |
| Dò khoản thuộc căn nào, với ba trạng thái đầu ra. | Mã hợp lệ có thể chỉ nhầm căn. Tên và tiền cũng có thể cùng khớp nhiều hồ sơ. Cần chuẩn hóa cả viết tắt tên dự án/căn (insight 1, 3). | **US1 / BR2, BR3, BR7:** chỉ chốt căn khi có định danh duy nhất và đã kiểm tra xung đột. **AC7/CC7a** phải treo dù số tiền khớp hay lệch. **AC2** giữ các ứng viên trùng tên trong bảng nội bộ. **BR3.1** kiểm tra chuẩn hóa viết tắt không dấu. |
| Sao kê có giờ, tiền, người chuyển và nội dung. Công nợ có mã căn, dự án, tên, số tiền và ngày đến hạn. | STK hoặc giờ chi tiết có thể thiếu. Ca được kể lại vẫn tìm được ba ứng viên nhờ đợt và số tiền (insight 4, 6, 9). | **US1 / BR4, BR6, BR9:** dùng STK, mã giao dịch và lịch sử chuyển khoản khi nguồn có. Thêm đợt và số còn phải thu theo đợt cho nhánh lọc ứng viên. **CC9c** thử đúng đợt, đúng số tiền. **CC6a** kiểm tra khi thiếu giờ đủ tin cậy. |
| Một dòng Excel cho mỗi khoản, có kết luận, mã căn và căn cứ. | Người dò có thể làm xong phần tra cứu nhưng còn chờ xác minh từ bộ phận CSKH/Sale. Một ca được kể lại mất khoảng 15–20 phút thao tác và gần một ngày làm việc chờ (insight 8). | **US2:** trong đầu ra nội bộ, bổ sung căn ứng viên, nguồn, lý do treo và câu hỏi tiếp theo để bàn giao bộ phận CSKH/Sale. V1 cải thiện thông tin bàn giao. Thời gian chờ phản hồi cần đo riêng. |
| Đề nêu chuyển thiếu, chuyển thừa và một lần chuyển cho hai căn. | Xác định được căn và xác định được khoản nợ để so tiền là hai quyết định. Khi một khoản có nhiều căn, tổng tiền khớp chưa đủ căn cứ để ghi mỗi căn nhận bao nhiêu (insight 7 và các tình huống đề gốc). | **BR5** bổ sung cột `Đủ / Thiếu / Thừa` khi đã xác định được khoản nợ đối chiếu (**AC5**). **BR3.3 / CC3d** giữ khoản thanh toán nhiều căn ở `Cần xác nhận`, liệt kê căn khớp và hỏi số tiền dành cho từng căn; đã đưa vào bộ chấm chính. |
| Soạn tin nháp hỏi khách hoặc ngân hàng về khoản chưa rõ. | Các lượt thử ban đầu có tin sai người nhận hoặc sai số tiền. Đưa căn ứng viên vào tin làm lộ thông tin nội bộ (insight 2–3). | **US3 / BR8:** dùng số tiền trên sao kê, chỉ điền người nhận khi có căn cứ và giữ danh sách ứng viên nội bộ. **AC8**, **CC8b** và **CC8c** lần lượt kiểm tra số tiền và người nhận, thiếu người nhận, và nội dung được phép nêu. |

## Insight ưu tiên và bằng chứng

Thứ tự ưu tiên xét hậu quả gán nhầm, ảnh hưởng đến bước tiếp theo và độ chắc của bằng chứng. Mã AC/CC dẫn đến đáp án hành vi trong [US và bảng luật](De2_02_US_BR.md). Bộ ca thử và nhãn dự kiến được quản lý trong các file local riêng.

- **`P0` (Chặn cứng):** Sai sót gây hậu quả trực tiếp như chốt nhầm căn, sai người nhận/số tiền hoặc làm lộ thông tin công nợ sang tin nháp.
- **`P1` (Phạm vi lõi V1):** Rủi ro ảnh hưởng trực tiếp đến độ chính xác phân loại, kiểm tra chuyển lặp, so sánh số học hoặc chất lượng bàn giao CSKH/Sale.
- **`P2 / P3` (Quan sát sau V1 / Backlog):** Các tình huống phụ thuộc quy trình/hợp đồng cụ thể (ảnh UNC, thứ tự trừ lãi-gốc, ngày giá trị, tài khoản định danh) được giữ ở Phụ lục để kiểm chứng sau Sprint.

| Hạng | Người dùng vướng ở đâu, vì sao | Biết từ đâu | Bài thay đổi thế nào |
| --- | --- | --- | --- |
| **1 · P0** | Có mã căn hợp lệ vẫn có thể gán nhầm. Người chuyển sở hữu căn B nhưng gõ mã căn A. Nếu chốt theo mã, người đối soát phải quay lại sửa kết quả và xin duyệt. | Thử Vita ghi nhận lỗi ở 3/3 lượt đầu. Phản hồi nghiệp vụ mô tả bước sửa bút toán. Oracle cung cấp ví dụ về kiểm tra mối liên hệ giữa bên trả và hồ sơ được thanh toán [1]. | **BR7.1** chặn chốt trước BR6. **AC7** kiểm tra tiền khớp nợ căn B. **CC7a** thay bằng số tiền lệch. Cả hai phải treo xác nhận và bàn giao căn cứ theo **BR7.3**. |
| **2 · P0** | Tin nháp sai người nhận hoặc sai số tiền làm người xử lý phải tra lại sao kê. Khi thiếu tên, một bản nháp tự điền người nhận có thể bị chuyển nhầm. | Thử Vita ghi nhận 3 lượt đầu chọn bộ phận thu tiền làm người nhận và có lượt sai số tiền. | **BR8** lấy người nhận và số tiền từ nguồn, ghi rõ thông tin cần bổ sung. **AC8** so số tiền với sao kê. **CC8b** kiểm tra khi thiếu định danh người nhận. |
| **3 · P0** | Hai khách trùng tên có thể cùng còn nợ. Việc một căn đã chuyển trước đó chưa loại được căn ấy khỏi khoản mới. Chép danh sách ứng viên sang tin nháp có thể tiết lộ công nợ. | Hai lượt thăm dò Vita đề cập nhầm định danh. Dynamics 365 có tùy chọn yêu cầu khớp thủ công khi nhiều chứng từ cùng khớp số tiền [2]. | **BR2 + BR8** giữ ứng viên và căn cứ trong bảng nội bộ. **AC2** kiểm tra hai khách trùng tên. **CC2a** kiểm tra tình huống một căn đã thanh toán. Chấm cả bảng và tin nháp. |
| **4 · P1** | Hai lệnh cùng số tiền có thể là chuyển lặp hoặc hai đợt hợp lệ. Khi thiếu giờ, chọn dòng đầu trong file có thể treo nhầm giao dịch. | Thử Vita ghi nhận 0/3 lượt đầu phát hiện chuyển lặp. Phản hồi nghiệp vụ mô tả hai lệnh cách nhau 3 phút. | **BR6** dùng thời gian sao kê tin cậy và căn cứ ghép đợt. **AC6** kiểm tra lệnh lặp có giờ, **CC6a** kiểm tra thiếu giờ. |
| **5 · P1** | Phí quản lý và tiền thuê cũng có thể ghi mã căn. Ưu tiên đọc mã trước mục đích chuyển tiền dễ kéo khoản ngoài phạm vi vào nợ mua nhà. | Thử Vita và phản hồi nghiệp vụ. Tần suất phụ thuộc cách doanh nghiệp tách tài khoản thu. | **BR1** lọc mục đích trước khi dò căn. **AC1** kiểm tra khoản phí có mã, **CC1a** kiểm tra câu “không gồm phí”. |
| **6 · P1** | Người chuyển hộ có thể dùng tài khoản từng nộp cho một căn khác. Việc dò theo lịch sử phụ thuộc vào STK người chuyển có trên sao kê. | Bản kế hoạch mở rộng ghi nhận một phản hồi nghiệp vụ cho biết sao kê lúc có, lúc thiếu STK người chuyển. Thử Vita ban đầu ghi nhận khó dò khi thiếu mã. Oracle dùng thông tin tài khoản khi dữ liệu nguồn có trường tương ứng [1]. | **BR3 + BR4 + BR7 + BR9** phân biệt mã hợp lệ, gợi ý từ lịch sử và xung đột. **AC4/CC4a** kiểm tra cặp có và thiếu STK. **CC7b** kiểm tra chuyển hộ đúng mã. **BR7.3** bàn giao khi hai nguồn mâu thuẫn. |
| **7 · P1** | Một khoản có thể xác định đúng căn dù số tiền lệch nợ. Với hai căn ứng viên, một số chênh duy nhất khiến người đọc tưởng đã chọn được căn. | Suy ra khi đối chiếu câu hỏi về mã căn và tiền lệch trong kế hoạch mở rộng với các tình huống xung đột mã và trùng số HĐ. Stripe mô tả việc giữ khoản chưa ghép để đối soát thủ công [4]. | **CC3c/CC7a** đối chứng hai khoản cùng lệch tiền (một đủ căn cứ định danh, một xung đột chủ căn). **BR5** ghi chênh khi xác định được nợ đối chiếu. **CC5a/CC5b** kiểm tra hai lý do ghi `N/A`. |
| **8 · P1** | Một ca có thể chờ phản hồi từ nhiều nguồn cùng lúc. Khi Sale/CSKH phản hồi ở các thời điểm khác nhau, người nhận bàn giao cần biết còn chờ thông tin gì và ứng viên nào đã được loại nếu có dữ liệu phản hồi. | Trong một ca được kể lại, người đối soát mất khoảng **15–20 phút thao tác và gần một ngày làm việc chờ** Sale/CSKH và khách xác nhận. Microsoft mô tả luồng chuyển giao dịch chưa khớp sang bảng kiểm tra thủ công [3]. | **US2:** bảng bàn giao ghi ứng viên, căn cứ, câu hỏi tiếp theo và chuyển về bộ phận CSKH/Sale. Thông tin phản hồi chỉ ghi khi đã có trong nguồn. Đo riêng thời gian chuẩn bị bàn giao và thời gian chờ phản hồi. |
| **9 · P1** | Thiếu mã căn, STK và tên khớp vẫn có thể tìm được ứng viên từ đợt thanh toán và số tiền. Nhiều căn có thể cùng khớp nên thông tin này chỉ giúp thu hẹp việc hỏi. | Trong ca được kể lại, người đối soát lọc công nợ theo đợt và số tiền, tìm ba căn để hỏi Sale/CSKH. | **US1 / BR9 / CC9c:** khi nội dung ghi rõ đợt, tìm khoản nợ mở cùng đợt và khớp chính xác số tiền. Ghi ứng viên nội bộ và trả `Cần xác nhận`. Ca kiểm thử bổ sung kiểm tra ba căn khớp cùng một căn cùng tiền nhưng khác đợt. |

## Phụ lục

### Phát hiện bổ sung để kiểm chứng trong V1

Các phát hiện dưới đây dựa trên quy trình đối soát được công bố và tình huống giả lập. Chúng giúp làm sắc nét ca thử hiện có. Mức độ phổ biến trong nghiệp vụ thu tiền nhà vẫn cần kiểm chứng.

| Ưu tiên | Vướng ở đâu, vì sao | Biết từ đâu | Bài thay đổi thế nào nếu xác nhận |
| --- | --- | --- | --- |
| **P0 — Một số hợp đồng có thể khớp nhiều hồ sơ** | Số hợp đồng trông như định danh cứng nhưng có thể chỉ duy nhất trong một nguồn. Khi bảng công nợ gộp nhiều nguồn, lấy hồ sơ đầu tiên có thể gán sai căn. | Oracle Lockbox cho phép số giao dịch trùng giữa các nguồn và để khoản thu ở trạng thái chưa áp dụng hoặc chưa định danh khi số trùng gây mơ hồ. Đây là ví dụ về phạm vi duy nhất của mã, chưa phải bằng chứng số HĐ bán nhà thường trùng [5]. | **US1 / BR3.2 / CC3a:** làm rõ bằng hai hồ sơ giả lập khác căn cùng khớp số HĐ, đổi thứ tự dòng rồi chạy lại. Cả hai lần kỳ vọng `Cần xác nhận`, giữ hai ứng viên nội bộ. |
| **P0 — Câu hỏi xác minh cần đủ để người nhận trả lời** | Khi có hai căn ứng viên, đưa cả hai mã căn vào tin có thể lộ thông tin. Câu hỏi quá chung lại khiến người nhận phải hỏi lại giao dịch nào. | Hướng dẫn ICO về tối thiểu hóa dữ liệu yêu cầu thông tin đủ, liên quan và giới hạn theo mục đích. Đây là nguyên tắc thiết kế tham khảo cho mẫu tin [9]. | **US3 / BR8.2–BR8.4 / CC8c:** chấm đồng thời hai điểm. Tin nêu đúng số tiền và xin người chuyển cung cấp mã căn hoặc số HĐ họ định thanh toán. Tin không liệt kê mã căn ứng viên, số nợ hay ghi chú xung đột. **CC8b** vẫn để trống người nhận khi chưa đủ căn cứ. |
| **P0 — Ca treo cần chỉ ra bằng chứng còn thiếu** | Danh sách ứng viên giúp biết nên xem hồ sơ nào. Nếu lý do treo chỉ ghi “thiếu thông tin”, người nhận ca vẫn phải dò lại trước khi biết cần hỏi gì. | Một phản hồi nghiệp vụ ghi nhận chờ Sale là phần kéo dài. Oracle kèm lý do khi đề xuất hồ sơ, chẳng hạn tham chiếu giao dịch chưa đạt điều kiện tự động áp dụng [6]. | **US2 / BR7.3:** chấm câu hỏi bàn giao theo dữ liệu còn thiếu. Với ca tên chỉ căn A và lịch sử chỉ căn B, yêu cầu bản bàn giao ghi hai nguồn và câu hỏi xin người chuyển cung cấp mã căn hoặc số HĐ họ định thanh toán. Đo thời gian người nhận cần để xác định bước tiếp theo nếu thử quy trình. |
| **P1 — Dòng sao kê lặp và khách chuyển hai lần cần bước kiểm tra khác nhau** | Hai dòng giống nhau có thể cần kiểm tra nguồn nhập hoặc xác minh hai lệnh chuyển. Đếm dòng trước khi phân biệt hai trường hợp dễ làm sai số khoản cần xử lý. | Dynamics 365 kiểm tra trùng sao kê qua nhiều trường. Oracle kiểm tra trùng khoản thu qua tổ hợp dữ liệu. Hai nguồn cho thấy cần xét dấu hiệu theo ngữ cảnh dữ liệu, chưa xác lập mã giao dịch nào là duy nhất trên mọi sao kê [5, 3]. | **US1 / BR6.1–BR6.3 / AC6:** giữ ca chuẩn với hai mã giao dịch khác nhau trong cùng nguồn giả lập. Chạy thêm biến thể hai dòng cùng mã và cùng dữ liệu nguồn; biến thể phải báo kiểm tra nguồn và tránh đếm thành hai lệnh đã xác nhận. |
| **P1 — Thứ tự dòng và ngày ghi sổ có thể thiếu căn cứ để chọn lệnh đầu** | Hai khoản nghi lặp có thể cùng ngày ghi sổ hoặc cùng ngày giá trị, nhưng sao kê xuất ra không có giờ đủ chi tiết để xác định lệnh nào trước. Chọn theo thứ tự dòng làm kết quả phụ thuộc vào cách sắp xếp file. | ISO 20022 camt.053 định nghĩa ngày ghi sổ và ngày giá trị theo hai mục đích khác nhau. Chuẩn này giúp xác định ý nghĩa trường, còn độ chi tiết phụ thuộc dữ liệu đầu vào [8]. | **US1 / BR6.3 / CC6a:** cho hai dòng cùng ngày ghi sổ và ngày giá trị, thiếu giờ giao dịch. Đổi thứ tự hai dòng khi rà. Cả hai lượt kỳ vọng treo cả hai dòng và ghi thiếu căn cứ xác định thứ tự. |
| **P1 — Biết căn vẫn có thể chưa biết đợt thanh toán** | Một căn có hai đợt cùng số tiền. Mã căn đúng giúp xác định căn, nhưng chọn một đợt theo số tiền có thể khiến bảng nội bộ trình bày sai khoản nợ đối chiếu. | Oracle Receivables phân biệt khoản chưa xác định khách với khoản đã biết khách nhưng chưa áp vào hóa đơn [7]. Việc ánh xạ từ khách/hóa đơn sang căn/đợt là giả thuyết thiết kế của Đề 2. | **US1 / BR3 / BR5 / CC5c:** thử biến thể đúng mã căn, hai đợt cùng số tiền và nội dung không nêu đợt. Kỳ vọng xác định được căn (`Đã rõ`), tình trạng số tiền ghi **`Chưa rõ đợt`** (để trống số nợ đối chiếu, chênh lệch) và nêu cần xác minh đợt ở bảng nội bộ. Chấm việc định danh căn và việc chọn nợ đối chiếu theo hai tiêu chí. |

### Giới hạn của phản hồi nghiệp vụ

**Nguồn:** Một người trực tiếp làm đối soát kể lại một ca đã xử lý và trả lời thêm về các tình huống thường gặp. Đây là lời kể nghiệp vụ. Chưa đối chiếu chứng từ hoặc xác nhận người trả lời độc lập với các phản hồi trước. Phần dưới đã lược chi tiết giao dịch. Ca thử cho Mây Xanh vẫn dùng dữ liệu tự dựng.

**Căn cứ chốt ca:** Mã tham chiếu trên chứng từ được đối chiếu với sao kê để xác minh giao dịch. Xác nhận từ chủ căn làm rõ khoản tiền định thanh toán cho căn nào. US2 có thể ghi riêng hai câu hỏi này khi bàn giao xung đột. Kiểm tra ảnh UNC, tra CRM và hạch toán thuộc quy trình do con người thực hiện.

**Điểm cần kiểm chứng thêm:** Ngưỡng khớp tiền xấp xỉ, thời hạn chờ, quyền duyệt đợt và việc cập nhật phản hồi theo từng ứng viên phụ thuộc quy trình. Khi sao kê có số dư chạy hoặc ghi chú đảo/hoàn, người rà soát có thể dùng chúng để xác minh dòng nghi lặp. Với CC9c, V1 chỉ xét số tiền khớp chính xác và kiểm tra riêng trên Dev.

### Phản hồi bổ sung về sao kê và đầu ra cuối ngày

Nguồn là trao đổi với người làm đối soát. Các dòng sao kê trong ca thử là mô phỏng. Cách điền QR, trường ngân hàng trả về và quy trình duyệt có thể khác theo kênh hoặc đơn vị.

| Phát hiện | Bài thay đổi thế nào |
| --- | --- |
| Chuyển tay thường được hướng dẫn ghi mã căn, tên và đợt. QR có thể điền sẵn nội dung và số tiền, nhưng bản ghi sau khi khách chỉnh có thể chỉ còn mã căn và chữ “lần 1”. | **BR3:** đọc mã căn xuất hiện rõ trên sao kê và kiểm tra xung đột theo BR7. **CC3e** kiểm tra riêng các biến thể nội dung theo kênh chuyển sau Sprint. |
| Người đối soát tra mã để mở đúng hồ sơ. Khi mã chỉ căn A nhưng tên hoặc lịch sử chỉ căn B, họ dùng mã tham chiếu trên chứng từ để xác minh giao dịch và xin chủ căn xác nhận mục đích. | **BR7.1/BR7.3:** giữ ca xung đột ở `Cần xác nhận` và bàn giao hai câu hỏi riêng. Với chuyển hộ đã có ghi chú trong hồ sơ (**CC7b**), trả `Đã rõ` kèm `chuyen_ho_cho_duyet` để duyệt nội bộ; nếu tên lạ + mã đúng nhưng chưa có căn cứ chuyển hộ, giữ `Cần xác nhận` và bàn giao câu hỏi về quan hệ hoặc lý do nộp thay. Việc duyệt chứng từ do người xử lý thực hiện. |
| Cột `Đủ / Thiếu / Thừa` giúp lọc nhanh cuối ngày. Khi biết căn nhưng còn hai đợt có thể khớp, phải nhìn thấy ngay rằng đợt chưa được xác nhận. | **BR5 / AC5 / CC5c:** thêm cột tình trạng số tiền cạnh số tiền chuyển, nợ đối chiếu và chênh lệch. Khi đã rõ căn nhưng chưa rõ đợt, ghi `Chưa rõ đợt` và để trống nợ đối chiếu, chênh lệch. Nhãn định danh và nhãn số tiền được chấm riêng. |
| STK nhận thường có trong sao kê mô tả. STK gửi có thể đủ, bị che hoặc trống. Một STK có thể từng thanh toán cho nhiều căn hoặc thuộc người chuyển hộ. | **BR4 / AC4 / CC4a:** phân biệt STK nhận với STK gửi, dùng STK gửi đầy đủ nếu có và tiếp tục dò nguồn khác khi bị che hoặc trống. **CC4c** nghiên cứu gợi ý từ STK bị che sau Sprint. |
| Nội dung ghi hai mã căn và tổng tiền đúng vẫn còn thiếu xác nhận về số tiền dành cho từng căn. Người đối soát cho biết Sale/CSKH lấy xác nhận của khách và bộ phận công nợ duyệt trước khi tách bút toán. | **BR3.3 / CC3d:** giữ một dòng `Cần xác nhận`, liệt kê các căn trong bảng nội bộ và hỏi số tiền từng căn. Việc duyệt và tách bút toán thuộc quy trình sau bàn giao. |

### Quan sát để kiểm chứng sau V1

| Thứ tự | Quan sát và bằng chứng hiện có | Ảnh hưởng đến phạm vi |
| --- | --- | --- |
| 10 · P2 | Việc nhắc nợ có thể làm lộ khoản treo khi khách phản hồi bằng ảnh ủy nhiệm chi (UNC). Có phản hồi nghiệp vụ, thiếu mẫu chứng từ giả lập đủ điều kiện. | Giữ xử lý ảnh UNC ở V2. V1 bàn giao ca chưa rõ để người phụ trách xác minh. |
| 11 · P2 | Phản hồi nghiệp vụ nêu khả năng có thứ tự trừ lãi và gốc. Tài liệu công khai đã xem trong ghi nhận ban đầu chưa xác lập quy tắc hợp đồng. | Giữ thứ tự trừ lãi và gốc ở V2. BR5 chỉ hiển thị số học. |
| 12 · P2 | Ngày giao dịch và ngày phát hiện có thể khác nhau. Hệ quả về công nợ cần điều khoản hợp đồng và chứng từ cụ thể. | Giữ xử lý ngày giá trị ở V2. BR6 dùng giờ sao kê để xét thứ tự trong nhóm nghi lặp. |
| 13 · P3 | Tài khoản định danh giúp liên kết khoản chuyển với khách. Tài liệu Stripe vẫn mô tả khoản chưa ghép với hóa đơn và bước đối soát tay [4]. | Giữ tích hợp tài khoản định danh trong backlog. V1 xử lý ngoại lệ từ sao kê đầu vào. |

### Nguồn đối chiếu công khai

1. [Oracle Receivables User Guide — AutoLockbox](https://docs.oracle.com/cd/E18727_01/doc.121/e13522/T355475T382159.htm)
2. [Microsoft Dynamics 365 Finance — Bank reconciliation matching rules](https://learn.microsoft.com/en-us/dynamics365/finance/cash-bank-management/set-up-bank-reconciliation-matching-rules)
3. [Microsoft Dynamics 365 Finance — Reconcile bank statements](https://learn.microsoft.com/en-us/dynamics365/finance/cash-bank-management/reconcile-bank-statements-advanced-bank-reconciliation)
4. [Stripe — Bank transfer reconciliation](https://support.stripe.com/questions/bank-transfer-reconciliation)
5. [Oracle Fusion Cloud Financials — How Lockbox File Transmissions Are Validated](https://docs.oracle.com/en/cloud/saas/financials/26c/fairp/how-lockbox-file-transmissions-are-validated.html)
6. [Oracle Fusion Cloud Financials — How Recommendations for Receipt Application Are Calculated](https://docs.oracle.com/en/cloud/saas/financials/26d/faofc/how-recommendations-for-receipt-application-are-calculated.html)
7. [Oracle Receivables User Guide — Receipt statuses](https://docs.oracle.com/cd/E18727_01/doc.121/e13522/T355475T355481.htm)
8. [ISO 20022 — Bank-to-Customer Cash Management, camt.053](https://www.iso20022.org/sites/default/files/documents/messages/mdr_part_2/ISO20022_MDRPart2_BankToCustomerCashManagement_2018_2019_v1_0.pdf#page=62)
9. [Information Commissioner’s Office — Data minimisation](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-protection-principles/a-guide-to-the-data-protection-principles/data-minimisation/)
