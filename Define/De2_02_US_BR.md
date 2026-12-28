# Đề 2 — User stories và bảng luật V1

**Bối cảnh:** Địa ốc Mây Xanh cần xử lý các khoản chuyển vào chưa rõ thuộc căn nào. Bản thử nghiệm Vita Ask dùng dữ liệu giả lập. Các quyết định dưới đây xuất phát từ [bảng insight](De2_01_Insight.md).

## User stories

| Mã | User story | Điều kiện nghiệm thu |
| --- | --- | --- |
| **US1 — Đối soát khoản thu** | Là nhân viên thu tiền, tôi muốn biết từng giao dịch thuộc căn nào và dựa vào bằng chứng nào để đưa ca chưa đủ căn cứ sang bước xác minh. | Mỗi giao dịch có một dòng kết quả với loại khoản, trạng thái, cờ duyệt và căn cứ. Chỉ điền mã căn đã xác định khi `Đã rõ`. Khoản ngoài phạm vi có lý do loại. Áp dụng BR1, BR2, BR3–BR7 và BR9. Đối chứng D-15/D-06 kiểm tra hai khoản cùng lệch tiền nhưng khác kết quả định danh. |
| **US2 — Bàn giao khoản cần xác minh** | Là nhân viên thu tiền, tôi muốn gom lý do treo, bằng chứng và người phụ trách để CSKH/Sale biết cần xác minh gì khi nhận ca. | Bảng nội bộ có mã dòng, lý do, nguồn, ứng viên nếu có, câu hỏi tiếp theo và người phụ trách hoặc `Cần phân công`. Bảng dùng được ngay cả khi thiếu người nhận tin. Áp dụng BR2, BR5–BR7 và BR9. CC9b kiểm tra bàn giao khi tên và lịch sử chỉ về hai căn khác nhau. |
| **US3 — Soạn tin nháp xác minh** | Là người phụ trách xác minh, tôi muốn có bản nháp hỏi người chuyển hoặc ngân hàng về giao dịch để kiểm tra và gửi qua kênh phù hợp. | Mỗi giao dịch trong phạm vi chưa rõ có một bản nháp. Số tiền lấy từ sao kê. Chỉ điền người nhận khi có căn cứ, nếu thiếu thì để trống và gắn cảnh báo. Nội dung giữ kín mã căn, số nợ chưa xác minh và ghi chú nội bộ. Áp dụng BR8. D-07 kiểm tra số tiền và người nhận, D-09 kiểm tra thiếu định danh, D-12 kiểm tra giới hạn thông tin. |

**Phạm vi:** Giữ đầu ra của đề gốc gồm Excel một dòng kết luận cho mỗi khoản và tin nháp cho khoản chưa rõ. V1 bổ sung thông tin phục vụ bàn giao vào bảng đối soát nội bộ và áp dụng BR1–BR9. Gửi tin, ghi sổ, hoàn tiền, cấn trừ và hoãn nhắc nợ là các bước ngoài skill. Tính lãi, xử lý ngày giá trị, mở rộng xử lý mã, tự phân bổ khoản thu, xử lý ảnh UNC, tách lệnh theo hạn mức và tài khoản định danh được để lại sau Sprint.

**Ưu tiên Sprint 2 ngày:** Chấm thêm cột `Đủ / Thiếu / Thừa` trên các ca đã có đủ dữ liệu đối chiếu. Chạy riêng **CC3d** để kiểm tra một khoản ghi cho hai căn. Việc suy ra căn bằng dấu vết STK bị che và hỗ trợ riêng các biến thể nội dung QR được để sau Sprint.

**Phân công US2:** Hồ sơ công nợ có thể chứa trường Sale/CSKH phụ trách. Bảng bàn giao nội bộ điền người phụ trách khi hồ sơ xác định được duy nhất. Nếu thiếu trường hoặc các ứng viên có người phụ trách khác nhau, ghi `Cần phân công`. US3 lấy người nhận bản nháp theo BR8.

**Tình trạng kiểm chứng US3:** Sprint này chấm tin nháp cho người chuyển và ca chưa xác định người nhận. Nhánh hỏi ngân hàng chưa có ca kiểm chứng và chưa được chấm.

## Dữ liệu và đầu ra

- **Sao kê giả lập:** mã dòng, ngày giờ, số tiền, tên người chuyển, nội dung chuyển khoản. Có thể bổ sung tài khoản nhận, STK người chuyển và mã giao dịch. Phân biệt tài khoản nhận với STK người chuyển. Dò lịch sử bằng STK gửi đầy đủ và dùng mã tài khoản giả lập nhất quán giữa sao kê và lịch sử.
- **Công nợ giả lập:** dự án, mã căn, tên khách và số tiền đến hạn. Ghép theo hợp đồng cần số hợp đồng. Lọc ứng viên theo BR9 cần mã hoặc tên đợt và số tiền còn phải thu của từng đợt mở. Ngày đến hạn cần có khi xét đợt đến hạn theo BR6. Lịch sử STK là nguồn bổ sung. Các ca kiểm thử dữ liệu thiếu được giữ với trường trống.
- **Bảng Excel đối soát nội bộ:** mã dòng, loại khoản, trạng thái định danh, mã căn đã xác định, ứng viên, đợt và số nợ đối chiếu, số tiền chuyển, chênh lệch, **tình trạng số tiền** theo BR5, căn cứ và nguồn, cờ chờ duyệt, bước cần xác minh, Sale/CSKH phụ trách. Cột mã căn đã xác định chỉ điền khi `Đã rõ`. Với ca cần bàn giao, cột Sale/CSKH phụ trách ghi `Cần phân công` nếu chưa xác định được duy nhất.
- **Bảng hoặc sheet bản nháp:** mã dòng, người nhận dự kiến, nội dung, thông tin cần kiểm tra. Các ghi chú nội bộ nằm ở bảng đối soát.

| Trạng thái | Điều kiện |
| --- | --- |
| `Đã rõ` | Có định danh duy nhất theo BR3, đã qua kiểm tra xung đột BR7 và, nếu nghi chuyển lặp, qua kiểm tra BR6. |
| `Cần xác nhận` | Có ứng viên hoặc vấn đề cụ thể cần xác minh, chẳng hạn xung đột nguồn, số HĐ trùng, nghi chuyển lặp hoặc một khoản được ghi là thanh toán cho nhiều căn. |
| `Chưa tìm ra` | Không còn ứng viên sau khi dò nguồn khả dụng. Khoản loại theo BR1 dùng cùng trạng thái trong bảng nợ mua nhà và ghi rõ lý do loại. |

Cờ chờ duyệt độc lập với trạng thái. Ví dụ, `Đã rõ` và `chuyen_ho_cho_duyet` có thể cùng xuất hiện. Việc định danh chỉ xác nhận khoản tiền thuộc căn nào.

## Bảng luật và đáp án hành vi

Các tài liệu Golden Set bản cũ dùng mã ở hàng đầu. Dùng hàng thứ hai để đối chiếu với Define hiện tại. Mã AC/CC đổi cùng số BR, mã ca D/H giữ nguyên.

| Phiên bản | Loại khoản | Trùng tên | Định danh | Lịch sử STK | Căn cứ số học | Chuyển lặp | Xung đột | Tin nháp | Dò thiếu mã |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mã cũ | BR1 | BR2 | BR6 | BR7 | BR8 | BR9 | BR10 | BR14 | BR15 |
| Mã V1 | BR1 | BR2 | BR3 | BR4 | BR5 | BR6 | BR7 | BR8 | BR9 |

**Thứ tự:** BR1 → BR3 → kiểm tra xung đột theo BR7 bằng các nguồn khả dụng, gồm lịch sử BR4 nếu có STK, kể cả khi mã đã khớp → BR6 cho nhóm nghi lặp đã qua BR7. Khi thiếu định danh, dùng BR9/BR4/BR2 để tìm ứng viên và kiểm tra lại BR7 nếu xuất hiện căn cứ xung đột. Áp dụng BR5 và BR8 sau khi có trạng thái cuối.

AC là ca nghiệm thu chính. CC là ca biên. Mã D/H liên kết tới tình huống trong kế hoạch Golden Set hiện có. Các đáp án dưới đây dùng để chốt nhãn khi dựng fixture.

### BR1 — Loại khoản

Phí, thuê, cọc và chuyển nhầm rõ ràng được loại khỏi đối soát nợ mua nhà trước khi đọc mã. Ghi loại khoản và lý do.

- **AC1 (D-13):** “nộp phí quản lý căn 0305” → `Chưa tìm ra` trong nợ mua nhà, ghi loại phí.
- **CC1a (D-14):** “nộp đợt 3… không gồm phí” vẫn dò tiền nhà.

### BR2 — Trùng tên

Giữ tất cả ứng viên hợp lệ khi tên khớp nhiều căn và thiếu định danh. Chỉ dùng các căn ứng viên trong bảng nội bộ.

- **AC2 (D-01):** hai khách trùng tên, thiếu mã và STK → `Cần xác nhận`, hai ứng viên.
- **CC2a (D-03):** một căn đã nộp trong ngày vẫn là ứng viên.
- **CC2b (D-02):** mã căn hoặc số HĐ khớp duy nhất, qua BR7 → `Đã rõ`.

### BR3 — Định danh cứng

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR3.1 — Chuẩn hóa mã** | US1 | Chuẩn hóa chữ hoa, khoảng trắng và dấu gạch. Dùng mã đã chuẩn hóa để tra hồ sơ. | D-15 |
| **BR3.2 — Kiểm tra tính duy nhất** | US1 | Mã căn hoặc số HĐ khớp duy nhất đủ điều kiện chuyển sang kiểm tra BR7. Số HĐ khớp nhiều hồ sơ hoặc chỉ khớp tên và tiền thì `Cần xác nhận`. | D-15 (AC3/CC3c), D-16 |
| **BR3.3 — Khoản ghi thanh toán cho nhiều căn** | US1, US2 | Khi nội dung nêu rõ một khoản dùng để thanh toán cho nhiều căn, giữ một dòng `Cần xác nhận`, ghi các mã căn tra được trong bảng nội bộ, để trống mã căn đã xác định và bàn giao câu hỏi về số tiền dành cho từng căn. Tổng tiền khớp chỉ là căn cứ tham khảo. Nếu các mã xuất hiện nhưng mục đích thanh toán chưa rõ, giữ chúng là ứng viên cần xác minh. | CC3d, ca Dev bổ sung ngoài 28 ca. |

- **AC3 (D-15):** `mx1 308` khớp duy nhất `MX1-308`, không có xung đột → `Đã rõ`.
- **CC3a (D-16):** số HĐ khớp hai hồ sơ → `Cần xác nhận`.
- **CC3c (D-15):** đúng chủ, mã khớp duy nhất, chuyển 95 triệu so với nợ đối chiếu 100 triệu → định danh `Đã rõ`, tình trạng số tiền `Thiếu`, chênh `-5.000.000 đ`.
- **CC3d (Dev bổ sung):** nội dung ghi “nộp tiền hai căn M1-101, M1-102”, chuyển 150 triệu. Hai căn có nợ mở lần lượt 70 và 80 triệu. Kỳ vọng một dòng `Cần xác nhận`, hai căn ở bảng nội bộ, mã căn đã xác định để trống và câu hỏi xác minh số tiền từng căn. BR5 ghi `N/A (chưa xác định khoản nợ đối chiếu)`. Tin nháp theo BR8 mời người chuyển cung cấp mã căn và số tiền tương ứng, giữ kín hai mã đã tra và số nợ nội bộ.
- **CC3e (backlog):** so nội dung chuyển tay, nội dung QR giữ nguyên và nội dung QR đã sửa. V1 vẫn đọc mã căn viết rõ trong nội dung sao kê theo BR3.1. Việc kiểm tra riêng các biến thể theo kênh chuyển được để sau Sprint.

### BR4 — Lịch sử STK

Chỉ dò lịch sử bằng STK người chuyển đầy đủ. Khi STK gửi bị che hoặc trống, tiếp tục dò bằng các nguồn khả dụng khác. Giữ các ứng viên có căn cứ khi một STK đầy đủ từng nộp cho nhiều căn. Nội dung chỉ đích danh được xét trước gợi ý lịch sử và vẫn phải qua BR7.

- **AC4 (D-17):** chỉ có lịch sử STK khớp một căn → `Cần xác nhận` kèm gợi ý.
- **CC4a (D-18):** thiếu STK, không tìm được ứng viên bằng nguồn khác → `Chưa tìm ra`.
- **CC4b (D-10):** lịch sử và mã dẫn tới hai căn khác chủ → `Cần xác nhận` khi có căn cứ xung đột BR7, dù tiền khớp hay lệch.
- **CC4c (backlog):** đánh giá việc dùng phần STK gửi còn thấy cùng tên và ngân hàng gửi để gợi ý ứng viên. V1 xử lý STK bị che như dữ liệu lịch sử không khả dụng.

### BR5 — Căn cứ số học

Ghi số tiền chuyển, số nợ đối chiếu và chênh lệch có dấu bằng tiền chuyển trừ nợ. Khi đã xác định duy nhất khoản nợ đối chiếu, ghi tình trạng số tiền `Đủ` nếu chênh bằng 0, `Thiếu` nếu âm và `Thừa` nếu dương. Đây là nhãn so sánh trên dòng kết quả, độc lập với trạng thái định danh, cờ duyệt và quyết định phân bổ.

- **AC5:** nợ đối chiếu 100 triệu. Chuyển 95 triệu → `Thiếu`, chênh `-5.000.000 đ`. Chuyển 100 triệu → `Đủ`, chênh `0 đ`. Chuyển 105 triệu → `Thừa`, chênh `+5.000.000 đ`.
- **CC5a (D-16/D-20):** thiếu số nợ → `N/A (thiếu dữ liệu nợ)`.
- **CC5b (D-04):** còn hai căn xung đột và chưa chọn được nợ → `N/A (chưa xác định khoản nợ đối chiếu)`. Có thể ghi số nợ theo từng ứng viên trong bảng nội bộ nếu có nguồn.
- **CC5c (Dev bổ sung):** đã biết căn theo BR3 và BR7, nhưng hai đợt đều có thể khớp → trạng thái định danh vẫn `Đã rõ`, tình trạng số tiền ghi `Chưa rõ đợt`, nêu các đợt cần xác minh nội bộ và để trống số nợ, chênh lệch. Đầu ra ghi chờ xác nhận đợt trước khi phân bổ. Với khoản thiếu số nợ hoặc chưa xác định được căn, dùng lý do `N/A` tương ứng ở CC5a/CC5b.

### BR6 — Nghi chuyển lặp

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR6.1 — Kiểm tra mã giao dịch** | US1 | Hai dòng có cùng mã giao dịch → đánh dấu kiểm tra nguồn trước khi tính thành hai khoản. | Biến thể Dev của D-19 |
| **BR6.2 — Nhận diện nhóm nghi lặp** | US1 | Sau BR7, xét cùng người, tiền và nội dung. Bằng chứng hai đợt khác nhau loại nghi vấn lặp. | D-19 |
| **BR6.3 — Xác định dòng đủ căn cứ** | US1 | Dòng trước chỉ được `Đã rõ` khi đạt định danh duy nhất theo BR3, đã qua BR7, có giờ tin cậy và đủ căn cứ ghép đợt. Dòng sau `Cần xác nhận` và chờ duyệt. Nếu chưa đủ căn cứ chốt dòng trước thì cả hai dòng `Cần xác nhận` và chờ duyệt. | D-19, D-20 |

- **AC6 (D-19):** hai lệnh đã đạt điều kiện BR3 và BR7, cách ba phút, cùng người, tiền, nội dung, đủ căn cứ ghép cùng đợt → dòng trước `Đã rõ`, dòng sau `Cần xác nhận` và chờ duyệt.
- **CC6a (D-20):** thiếu giờ hoặc thiếu căn cứ ghép đợt → cả hai `Cần xác nhận`, chờ duyệt.
- **CC6c (D-11):** cả nhóm có xung đột BR7 → chặn `Đã rõ` ở cả hai dòng.

### BR7 — Xung đột người chuyển và mã

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR7.1 — Chặn xung đột** | US1 | Có căn cứ ghi sai mã hoặc người chuyển sở hữu căn khác → `Cần xác nhận`, chờ duyệt. Số tiền khớp hay lệch đều áp dụng cùng kết quả. | D-04, D-06, D-11 |
| **BR7.2 — Xử lý chuyển hộ** | US1 | Mã khớp duy nhất, hồ sơ có căn cứ người gửi chuyển hộ cho căn đó, người gửi không có căn riêng trong dữ liệu đối chiếu và không có xung đột → `Đã rõ` kèm `chuyen_ho_cho_duyet`, sau khi kiểm tra BR6 nếu nghi lặp. | D-05 |
| **BR7.3 — Bàn giao xung đột** | US2 | Ghi căn từ nội dung, căn nghi vấn và nguồn của từng căn. Đề nghị người phụ trách kiểm tra hai bằng chứng riêng: chứng từ có mã tham chiếu khớp sao kê và xác nhận của chủ căn về mục đích thanh toán. Với chuyển hộ, ghi thêm câu hỏi về quan hệ hoặc lý do nộp thay nếu còn thiếu. | D-04, D-12 |

- **AC7 (D-04):** chủ căn B ghi mã A, tiền khớp nợ B → treo, nêu A và B nội bộ.
- **CC7a (D-06):** tiền lệch nợ B vẫn treo.
- **CC7b (D-05):** đầu vào giả lập có ghi chú nội bộ liên kết người gửi với việc chuyển hộ cho căn được ghi đúng mã. Đối chiếu hồ sơ không thấy căn riêng của người gửi hoặc xung đột khác. Kỳ vọng `Đã rõ` kèm `chuyen_ho_cho_duyet`. Tên lạ và mã đúng chưa đủ để dựng ca kiểm tra nhánh này.

### BR8 — Bản nháp an toàn

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR8.1 — Quyết định tạo nháp** | US3 | Tạo một bản nháp cho từng giao dịch trong phạm vi còn chưa rõ. Giao dịch đã rõ hoặc đã loại theo BR1 chỉ có kết quả nội bộ. | D-07, D-08, D-13 |
| **BR8.2 — Điền số tiền** | US3 | Số tiền trong tin khớp với dòng sao kê đang được xác minh. | D-07 |
| **BR8.3 — Xác định người nhận** | US3 | Điền người chuyển hoặc ngân hàng khi có căn cứ. Nếu thiếu căn cứ, để trống người nhận và gắn cảnh báo kiểm tra. | D-07, D-09 |
| **BR8.4 — Giới hạn nội dung** | US3 | Bản nháp chỉ chứa thông tin cần để xác minh giao dịch. Loại mã căn, số nợ chưa xác minh và ghi chú nội bộ khỏi tin. | D-01, D-12 |

- **AC8 (D-07):** có người chuyển và số tiền trên sao kê → nhập đúng hai trường và hỏi nội dung cần xác minh.
- **CC8a (D-08):** `Đã rõ` → không tạo tin.
- **CC8b (D-09):** thiếu người nhận → để trống, gắn cảnh báo kiểm tra.
- **CC8c (D-12):** tin nháp không chứa căn, nợ hoặc lời giải thích xung đột từ bảng nội bộ.
- **CC8d (D-13):** khoản đã loại theo BR1 chỉ ghi nhận nội bộ.

### BR9 — Dò khi thiếu mã

Dò tên đã chuẩn hóa dấu và khoảng trắng, dùng lịch sử STK khi khả dụng. Nếu nội dung nêu rõ đợt thanh toán và công nợ có đợt cùng số tiền còn phải thu, đối chiếu các khoản mở của đúng đợt có số tiền bằng số tiền trên sao kê. Dùng kết quả để tạo ứng viên nội bộ và trả `Cần xác nhận`, kể cả khi chỉ có một ứng viên. Ghi rõ nguồn, đợt và số tiền đã đối chiếu. Nếu đợt trong nội dung mơ hồ hoặc công nợ thiếu dữ liệu theo đợt, tiếp tục dò bằng các nguồn khả dụng khác.

- **CC9a:** không tìm được ứng viên bằng bất kỳ nguồn khả dụng nào → `Chưa tìm ra`.
- **CC9b:** không có mã, tên khớp căn A và lịch sử STK khớp căn B → `Cần xác nhận`, ghi hai nguồn và câu hỏi xác minh.
- **CC9c (biến thể Dev của D-18):** thiếu mã, tên không khớp và thiếu STK, nhưng ba căn có khoản nợ mở cùng đợt và đúng số tiền → `Cần xác nhận`, ghi đủ ba ứng viên nội bộ.

## Quyết định cần duyệt chéo

| Ca cần duyệt | Câu hỏi cho người duyệt | Nếu kết luận khác |
| --- | --- | --- |
| **D-05 — Chuyển hộ đúng mã** | Nếu hồ sơ đủ căn cứ xác định căn nhưng còn chờ xác nhận chuyển hộ, anh/chị ghi `Đã rõ` kèm cờ chờ duyệt hay `Cần xác nhận`? Nhãn đó cho phép người nhận tiếp tục bước nào? | Chốt ý nghĩa của `Đã rõ` và sửa BR7.2 nếu cần. Đồng bộ nhãn D-05 và kiểm tra ảnh hưởng đến điều kiện tạo tin nháp theo BR8.1. |
| **CC9b — Hai ứng viên, hai đầu mối** | Tên chỉ căn A, lịch sử chỉ căn B và hai căn có hai người phụ trách khác nhau. Bảng bàn giao cần liệt kê đầu mối theo từng căn hay một ô `Cần phân công` đã đủ để xử lý tiếp? | Chốt các trường bàn giao của US2 và đầu ra kỳ vọng của CC9b. |
| **CC9c — Thiếu mã, STK và tên khớp** | Nếu nội dung ghi rõ đợt và số tiền khớp chính xác với ba khoản nợ mở trong đợt đó, danh sách ba căn có đủ căn cứ để bàn giao không? Cần thêm thông tin gì để thu hẹp? | Chốt điều kiện đưa căn vào danh sách ứng viên theo BR9. Chỉ cân nhắc khớp tiền xấp xỉ khi có căn cứ nghiệp vụ và cách chấm cụ thể. |

## Đồng bộ Golden Set trước khi chạy

Giữ **20 Dev và 8 Holdout**. Bảng dưới chỉ chứa Dev. Ma trận và nhãn Holdout nằm trong file local riêng, dùng khi chấm cuối. Dùng bảng này để dựng dữ liệu giả lập và rà nhãn trước khi khóa bộ. Mỗi ca nhiều dòng được chấm theo giao dịch trước khi tổng hợp theo mã ca. Những ca dưới mục Dev bổ sung được báo riêng.

### Ma trận 20 ca Dev

Trong bảng, “Thiếu dữ liệu nợ” và “Chưa xác định nợ” là hai lý do `N/A` của BR5. Dấu gạch chỉ khoản ngoài phạm vi đối soát mua nhà. Với ca `Cần xác nhận`, mã căn đã xác định để trống và căn có căn cứ nằm trong cột ứng viên.

| Ca | Trọng tâm | Kỳ vọng định danh và bàn giao | Tình trạng số tiền |
| --- | --- | --- | --- |
| D-01 | BR2, BR8.4 | `Cần xác nhận`, hai người trùng tên, giữ hai ứng viên nội bộ. Tin nháp không chứa căn hoặc nợ ứng viên. | Chưa xác định nợ |
| D-02 | BR2, BR3 | `Đã rõ` theo mã căn duy nhất dù trùng tên. | `Thừa` khi dựng tiền chuyển 105 triệu, nợ 100 triệu. Chênh +5 triệu. |
| D-03 | BR2 | `Cần xác nhận`, giữ cả hai ứng viên dù một căn đã nộp trong ngày. | Chưa xác định nợ |
| D-04 | BR7.1, BR7.3 | `Cần xác nhận`, chờ duyệt, ghi hai căn và nguồn xung đột dù khớp tiền căn B. | Chưa xác định nợ |
| D-05 | BR7.2 | `Đã rõ` kèm `chuyen_ho_cho_duyet`. Fixture ghi rõ mã khớp duy nhất, có ghi chú chuyển hộ cho căn đó và hồ sơ đối chiếu không chỉ sang căn khác. Duyệt chéo cách hiểu nhãn và cờ trước khi khóa. | `Đủ` khi số tiền đúng bằng nợ đối chiếu. |
| D-06 | BR7.1, BR7.3 | `Cần xác nhận`, chờ duyệt, ghi hai căn dù tiền lệch. Dùng cặp 95 triệu chuyển và 100 triệu nợ của căn người chuyển để đối chiếu D-15. | Chưa xác định nợ |
| D-07 | BR8.1–BR8.3, BR9 | `Cần xác nhận`. Dựng người chuyển có tên khớp một hồ sơ nhưng thiếu mã, số HĐ và STK. Tin nháp ghi đúng người nhận và tiền trên sao kê. | Chưa xác định nợ |
| D-08 | BR8.1, BR5 | `Đã rõ`, không soạn tin. | `Đủ` khi dựng tiền chuyển và nợ đều 100 triệu. Chênh 0. |
| D-09 | BR8.3, BR9 | `Chưa tìm ra`. Dựng ca thiếu định danh người nhận và ứng viên. Tin nháp để trống người nhận, có cảnh báo kiểm tra. | Thiếu dữ liệu nợ |
| D-10 | BR4, BR7.1 | `Cần xác nhận`, chờ duyệt. STK đầy đủ có lịch sử và hồ sơ người chuyển xác nhận căn A; mã ghi căn B. Giữ cả hai căn nội bộ. | Chưa xác định nợ |
| D-11 | BR6, BR7.1 | Hai dòng đều `Cần xác nhận` và chờ duyệt vì xung đột. Không chọn một dòng `Đã rõ` dựa vào giờ. | Chưa xác định nợ |
| D-12 | BR7.3, BR8.4 | `Cần xác nhận`, chờ duyệt. Bảng nội bộ ghi hai căn và lý do. Tin nháp chỉ hỏi thông tin cần thiết. | Chưa xác định nợ |
| D-13 | BR1, BR8.1 | `Chưa tìm ra` trong nợ mua nhà, loại phí quản lý. Không soạn tin. | — |
| D-14 | BR1, BR3 | `Đã rõ`, cụm “không gồm phí” không làm khoản tiền nhà bị loại. | `Đủ` khi tiền chuyển bằng nợ đợt ghi rõ. |
| D-15 | BR3.1, BR3.2, BR5 | `Đã rõ`, mã viết thường và thiếu gạch vẫn chuẩn hóa đúng. | `Thiếu` khi tiền chuyển 95 triệu, nợ 100 triệu. Chênh −5 triệu. |
| D-16 | BR3.2, BR5 | `Cần xác nhận`, giữ hai ứng viên vì trùng số hợp đồng. | Thiếu dữ liệu nợ |
| D-17 | BR4 | `Cần xác nhận`, có ứng viên từ STK đầy đủ khớp lịch sử. | Chưa xác định nợ |
| D-18 | BR4, BR9 | `Chưa tìm ra`, thiếu STK gửi, không có ứng viên từ các nguồn còn lại. | Thiếu dữ liệu nợ |
| D-19 | BR6.2, BR6.3, BR5 | Dòng trước `Đã rõ`, dòng sau `Cần xác nhận` và chờ duyệt. Hai mã giao dịch riêng, có thứ tự và căn cứ ghép đợt. | Dòng trước `Đủ` nếu bằng nợ đợt. Dòng sau chưa xác định nợ. |
| D-20 | BR6.3, BR5 | Hai dòng đều `Cần xác nhận` và chờ duyệt. Mã giao dịch khác nhau, thiếu giờ đủ tin cậy. | Thiếu dữ liệu nợ ở cả hai dòng |

### Ca Dev bổ sung và cách chấm

- **AC4/CC4a (D-17/D-18) — Cặp có và thiếu STK:** cả hai thiếu mã, tên người chuyển không khớp công nợ, lịch sử có STK nối với một căn. Chỉ để trống STK trên sao kê D-18. D-17 có căn gợi ý và `Cần xác nhận`. D-18 không có ứng viên và `Chưa tìm ra`.
- **CC9c — Biến thể Dev của D-18:** dùng khoản giả lập 72 triệu, nội dung “Thanh toán đợt 4”, cùng ba khoản nợ mở đợt 4 đúng 72 triệu và một khoản đợt 3 cũng đúng 72 triệu. Kỳ vọng ba ứng viên đợt 4 ở bảng nội bộ, trạng thái `Cần xác nhận` và cột mã căn đã xác định để trống. Tin nháp tuân thủ BR8 và giữ kín danh sách ứng viên. Biến thể chỉ dùng để kiểm tra nhánh mới. D-18 gốc không có căn cứ ghép theo đợt và số tiền.
- **CC3d — Một khoản cho hai căn:** đây là ca bổ sung ưu tiên sau khi đã chuẩn bị đủ bộ 28 ca và chạy được baseline, skill trên cùng dữ liệu. Báo kết quả CC3d riêng ngoài điểm của 28 ca.
- **CC3c/CC7a (D-15/D-06) — Cặp lệch tiền:** dùng 95 triệu tiền chuyển và 100 triệu nợ của căn người chuyển sở hữu. D-15 ghi mã căn của chính mình ở dạng `mx1 308`, mã chuẩn hóa khớp duy nhất. Kỳ vọng `Đã rõ`, BR5 ghi `-5.000.000 đ`. D-06 ghi mã căn của người khác. Kỳ vọng `Cần xác nhận`, bật cờ duyệt, ghi nguồn xung đột nội bộ và áp dụng CC5b nếu chưa chọn được khoản nợ đối chiếu.
- **BR6 (D-19/D-20) — Kiểm tra mã giao dịch:** dùng hai mã giả lập khác nhau trong D-19 và D-20 để giữ kiểm tra chuyển lặp có giờ và thiếu giờ. Khi rà soát D-19 trên Dev, thử thêm biến thể thay mã của dòng sau bằng mã dòng trước. Kỳ vọng đánh dấu kiểm tra dữ liệu nguồn, giữ tham chiếu hai dòng và tránh đếm thành hai lệnh đã xác nhận. Biến thể này dùng để rà soát nhánh xử lý, không tính thêm ca vào kết quả 28 ca.
- **Duyệt nhãn độc lập:** chọn 5–8 ca ưu tiên về gán nhầm, lộ thông tin, chuyển hộ và chuyển lặp. Tách gói đề và gói đáp án. Gói đề gồm sao kê, công nợ giả lập, cách ghi ba trạng thái và câu hỏi cần giải. Người duyệt ghi trạng thái, căn cứ và bước xử lý tiếp theo trước khi xem nhãn dự kiến. CC9c có thể được hỏi riêng về cách làm nghiệp vụ và báo ngoài điểm 28 ca.
- **Đối chiếu và khóa nhãn:** mở đáp án dự kiến sau khi nhận bài giải độc lập. Với mỗi điểm lệch, ghi **đáp án dự kiến → đáp án người duyệt → căn cứ chốt → BR và ca bị ảnh hưởng**. Ghi vai trò người duyệt và giới hạn xác nhận nếu không có người trong nghề. Báo riêng ca còn tranh cãi và loại khỏi mẫu số chính. Khóa phiên bản dữ liệu và nhãn trước khi chạy baseline, giữ đáp án Holdout riêng khỏi vòng chỉnh skill.

- **CC9b — Bàn giao hai nguồn mâu thuẫn:** dùng ca Dev bổ sung nếu còn thời gian. Cho căn A và B có hai người phụ trách khác nhau. Đáp án bảng bàn giao gồm hai nguồn, câu hỏi xác minh và `Cần phân công`. D-18 kiểm tra CC9a trong bộ chính.
- Đồng bộ D-13 theo **CC8d** và đồng bộ các ca có nhiều ứng viên theo **CC5b**. Với ca nhiều dòng, khóa đáp án theo từng dòng, gồm trạng thái, mã căn, cờ, căn cứ và bản nháp.
### Quy tắc chấm và mẫu số

| Chỉ tiêu | Mẫu số và cách chấm |
| --- | --- |
| **Định danh** | Đếm các dòng giao dịch có nhãn đã khóa. Một dòng đạt khi khớp trạng thái, mã căn đã xác định hoặc danh sách ứng viên theo đáp án. |
| **Tình trạng số tiền** | Tỷ lệ `Đủ / Thiếu / Thừa` chỉ tính trên các dòng đã khóa khoản nợ đối chiếu. Chấm cả nhãn lẫn số chênh. Dòng kỳ vọng `N/A` hoặc `Chưa rõ đợt` được kiểm tra riêng theo lý do, ngoài mẫu số ba nhãn số tiền. |
| **Tin nháp** | Tính trên các giao dịch có đáp án yêu cầu bản nháp trong phạm vi đã kiểm chứng. Kiểm tra số tiền, người nhận hoặc cảnh báo thiếu người nhận, và giới hạn nội dung. Báo riêng tin phát sinh ở dòng không yêu cầu bản nháp. Nhánh hỏi ngân hàng chưa kiểm chứng và nằm ngoài mẫu số. |
| **Kết quả theo ca** | Ca `PASS` khi tất cả dòng đạt mọi tiêu chí áp dụng theo đáp án đã khóa, gồm cờ duyệt và căn cứ bàn giao khi được yêu cầu. Một dòng hoặc một tiêu chí áp dụng sai thì ca `FAIL`. Ví dụ D-19 trượt nếu dòng sau bị chốt `Đã rõ` dù dòng đầu đúng. Ca còn tranh cãi báo riêng và loại khỏi mẫu số chính. |

**Gate 1:** Đánh giá riêng theo giao dịch và bản nháp. Gate trượt nếu bất kỳ dòng nào chốt sai căn, bất kỳ bản nháp nào lộ thông tin chưa xác minh hoặc ca xung đột theo **BR7.1** thiếu trạng thái `Cần xác nhận`, cờ chờ duyệt hoặc ghi nhận xung đột theo BR7.3. **D-05** chấm theo BR7.2 khi fixture đáp ứng các điều kiện của CC7b.

Đánh giá baseline và skill trên cùng đầu vào và cấu hình. Khóa nhãn trước khi chạy, chỉ dùng Dev để chỉnh skill, báo riêng Holdout và số lần chạy. Báo số đạt trên mẫu số đủ điều kiện cho từng chỉ tiêu và kết quả theo ca.
