# Đề 2 — User stories và bảng luật V1

**Bối cảnh:** Địa ốc Mây Xanh cần xử lý các khoản chuyển vào chưa rõ thuộc căn nào. Bản thử nghiệm Vita Ask dùng dữ liệu giả lập. Các quyết định dưới đây xuất phát từ [bảng insight](De2_01_Insight.md).

## User stories

| Mã | User story | Điều kiện nghiệm thu |
| --- | --- | --- |
| **US1 — Đối soát khoản thu** | Là nhân viên thu tiền, tôi muốn biết từng giao dịch thuộc căn nào và dựa vào bằng chứng nào để đưa ca chưa đủ căn cứ sang bước xác minh. | Mỗi giao dịch có một dòng kết quả với loại khoản, trạng thái, cờ duyệt và căn cứ. Chỉ điền mã căn đã xác định khi `Đã rõ`. Khoản ngoài phạm vi có lý do loại. Áp dụng BR1, BR2, BR3–BR7 và BR9. Đối chứng CC3c/CC7a kiểm tra hai khoản cùng lệch tiền nhưng khác kết quả định danh. |
| **US2 — Bàn giao khoản cần xác minh** | Là nhân viên thu tiền, tôi muốn gom lý do treo, bằng chứng và câu hỏi xác minh để bộ phận CSKH/Sale biết cần xử lý gì khi nhận ca. | Bảng nội bộ có mã dòng, lý do, nguồn, ứng viên nếu có và câu hỏi tiếp theo để chuyển bộ phận CSKH/Sale. Bảng dùng được ngay cả khi thiếu người nhận tin. Áp dụng BR2, BR5–BR7 và BR9. |
| **US3 — Soạn tin nháp xác minh** | Là người phụ trách xác minh, tôi muốn có bản nháp hỏi người chuyển hoặc ngân hàng về giao dịch để kiểm tra và gửi qua kênh phù hợp. | Mỗi giao dịch trong phạm vi chưa rõ có một bản nháp. Số tiền lấy từ sao kê. Chỉ điền người nhận khi có căn cứ, nếu thiếu thì để trống và gắn cảnh báo. Nội dung giữ kín mã căn, số nợ chưa xác minh và ghi chú nội bộ. Áp dụng BR8. AC8 kiểm tra số tiền và người nhận, CC8b kiểm tra thiếu định danh, CC8c kiểm tra giới hạn thông tin. |

### Phạm vi V1 và ngoài phạm vi

| Trong phạm vi V1 | Ngoài phạm vi / Để sau Sprint |
| --- | --- |
| Xuất Excel đối soát nội bộ (1 dòng/giao dịch) kèm thông tin bàn giao CSKH/Sale và bản nháp cho khoản mua nhà chưa rõ. | Gửi tin thật, ghi sổ kế toán, hoàn tiền, cấn trừ và hoãn nhắc nợ tự động. |
| Áp dụng đầy đủ `BR1`–`BR9`, gồm cột `Đủ / Thiếu / Thừa` (hoặc `Chưa rõ đợt` / `N/A`), ca 1 khoản cho 2 căn (`CC3d`) và chuẩn hóa viết tắt tên dự án/căn (`BR3.1`). | Tính lãi chậm trả, thứ tự trừ lãi/gốc, xử lý ngày giá trị, xử lý ảnh UNC, tách lệnh theo hạn mức và tài khoản định danh. |
| Dùng STK gửi đầy đủ và mã căn/số HĐ viết rõ trên sao kê; chấm tin nháp gửi người chuyển hoặc ca thiếu người nhận. | Suy ra căn từ STK bị che (`CC4c`), hỗ trợ riêng biến thể nội dung theo kênh QR (`CC3e`), tự phân bổ khoản thu và nhánh tin nháp hỏi ngân hàng. |

**Tình trạng kiểm chứng US3:** Sprint này chấm tin nháp cho người chuyển và ca chưa xác định người nhận. Nhánh hỏi ngân hàng chưa có ca kiểm chứng và chưa được chấm.

## Dữ liệu và đầu ra

- **Sao kê giả lập:** mã dòng, ngày giờ, số tiền, tên người chuyển, nội dung chuyển khoản. Có thể bổ sung tài khoản nhận, STK người chuyển và mã giao dịch. Phân biệt tài khoản nhận với STK người chuyển. Dò lịch sử bằng STK gửi đầy đủ và dùng mã tài khoản giả lập nhất quán giữa sao kê và lịch sử.
- **Công nợ giả lập:** dự án, mã căn, tên khách và số tiền đến hạn. Ghép theo hợp đồng cần số hợp đồng. Lọc ứng viên theo BR9 cần mã hoặc tên đợt và số tiền còn phải thu của từng đợt mở. Ngày đến hạn cần có khi xét đợt đến hạn theo BR6. Có thể bổ sung cột **`Ghi chú hồ sơ / quan hệ chuyển hộ`** (căn cứ chuyển hộ đã đăng ký dùng cho BR7.2) và tên/tên viết tắt dự án để chuẩn hóa theo BR3.1. Lịch sử STK là nguồn bổ sung. Các ca kiểm thử dữ liệu thiếu được giữ với trường trống.
- **Bảng Excel đối soát nội bộ:** mã dòng, loại khoản, trạng thái định danh, mã căn đã xác định, ứng viên, đợt và số nợ đối chiếu, số tiền chuyển, chênh lệch, **tình trạng số tiền** theo BR5, căn cứ và nguồn, cờ chờ duyệt, bước cần xác minh, đầu mối bàn giao (`Bộ phận CSKH/Sale`). Cột mã căn đã xác định chỉ điền khi `Đã rõ`.
- **Bảng hoặc sheet bản nháp:** mã dòng, người nhận dự kiến, nội dung, thông tin cần kiểm tra. Các ghi chú nội bộ nằm ở bảng đối soát.

| Trạng thái | Điều kiện | Hành động tiếp theo |
| --- | --- | --- |
| `Đã rõ` | Có định danh duy nhất theo BR3, đã qua kiểm tra xung đột BR7 và, nếu nghi chuyển lặp, qua kiểm tra BR6. | Ghi nhận căn (nếu có cờ `chuyen_ho_cho_duyet` thì duyệt nội bộ; nếu `Chưa rõ đợt` thì xác nhận đợt trước khi phân bổ). Không tạo tin nháp. |
| `Cần xác nhận` | Có ứng viên hoặc vấn đề cụ thể cần xác minh, chẳng hạn xung đột nguồn, số HĐ trùng, nghi chuyển lặp hoặc một khoản được ghi là thanh toán cho nhiều căn. | Bàn giao bảng nội bộ cho bộ phận CSKH/Sale theo câu hỏi xác minh và gửi bản nháp hỏi người chuyển (nếu đủ căn cứ người nhận). |
| `Chưa tìm ra` | Không còn ứng viên sau khi dò nguồn khả dụng. Khoản loại theo BR1 dùng cùng trạng thái trong bảng nợ mua nhà và ghi rõ lý do loại. | Nếu thuộc phạm vi mua nhà: bàn giao tra soát và dùng bản nháp kèm cảnh báo thiếu định danh (nếu thiếu người nhận). Nếu bị loại theo BR1: chuyển bộ phận liên quan, không tạo tin nháp. |

Cờ chờ duyệt độc lập với trạng thái. Ví dụ, `Đã rõ` và `chuyen_ho_cho_duyet` có thể cùng xuất hiện. Việc định danh chỉ xác nhận khoản tiền thuộc căn nào.

> **Lưu ý tạo tin nháp (BR8.1):** Chỉ tạo bản nháp khi `loại khoản` thuộc phạm vi mua nhà **VÀ** `trạng thái` là `Cần xác nhận` hoặc `Chưa tìm ra`. Khoản ngoài phạm vi bị loại theo BR1 cũng mang trạng thái `Chưa tìm ra` nhưng không tạo tin nháp.

## Bảng luật và đáp án hành vi

**Thứ tự:** BR1 → BR3 → kiểm tra xung đột theo BR7 bằng các nguồn khả dụng, gồm lịch sử BR4 nếu có STK, kể cả khi mã đã khớp → BR6 cho nhóm nghi lặp đã qua BR7. Khi thiếu định danh, dùng BR9/BR4/BR2 để tìm ứng viên và kiểm tra lại BR7 nếu xuất hiện căn cứ xung đột. Áp dụng BR5 và BR8 sau khi có trạng thái cuối.

AC là ca nghiệm thu chính. CC là ca biên. Bộ ca thử và đáp án chi tiết được dựng và lưu tách riêng khỏi tài liệu này.

### BR1 — Loại khoản

Phí, thuê, cọc và chuyển nhầm rõ ràng được loại khỏi đối soát nợ mua nhà trước khi đọc mã. Ghi loại khoản và lý do.

- **AC1:** “nộp phí quản lý căn 0305” → `Chưa tìm ra` trong nợ mua nhà, ghi loại phí.
- **CC1a:** “nộp đợt 3… không gồm phí” vẫn dò tiền nhà.

### BR2 — Trùng tên

Giữ tất cả ứng viên hợp lệ khi tên khớp nhiều căn và thiếu định danh. Chỉ dùng các căn ứng viên trong bảng nội bộ.

- **AC2:** hai khách trùng tên, thiếu mã và STK → `Cần xác nhận`, hai ứng viên.
- **CC2a:** một căn đã nộp trong ngày vẫn là ứng viên.
- **CC2b:** mã căn hoặc số HĐ khớp duy nhất, qua BR7 → `Đã rõ`.

### BR3 — Định danh cứng

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR3.1 — Chuẩn hóa mã** | US1 | Chuẩn hóa chữ hoa, khoảng trắng, dấu gạch và viết tắt tên dự án/căn theo danh mục công nợ (ví dụ `CK can 1505 riverside`). Dùng mã đã chuẩn hóa để tra hồ sơ. | AC3, chuẩn hóa viết tắt |
| **BR3.2 — Kiểm tra tính duy nhất** | US1 | Mã căn hoặc số HĐ khớp duy nhất đủ điều kiện chuyển sang kiểm tra BR7. Số HĐ khớp nhiều hồ sơ hoặc chỉ khớp tên và tiền thì `Cần xác nhận`. | AC3, CC3a, CC3c |
| **BR3.3 — Khoản ghi thanh toán cho nhiều căn** | US1, US2 | Khi nội dung nêu rõ một khoản dùng để thanh toán cho nhiều căn, giữ một dòng `Cần xác nhận`, ghi các mã căn tra được trong bảng nội bộ, để trống mã căn đã xác định và bàn giao câu hỏi về số tiền dành cho từng căn. Tổng tiền khớp chỉ là căn cứ tham khảo. Nếu các mã xuất hiện nhưng mục đích thanh toán chưa rõ, giữ chúng là ứng viên cần xác minh. | CC3d |

- **AC3:** `mx1 308` khớp duy nhất `MX1-308`, không có xung đột → `Đã rõ`.
- **CC3a:** số HĐ khớp hai hồ sơ → `Cần xác nhận`.
- **CC3c:** đúng chủ, mã khớp duy nhất, chuyển 95 triệu so với nợ đối chiếu 100 triệu → định danh `Đã rõ`, tình trạng số tiền `Thiếu`, chênh `-5.000.000 đ`.
- **CC3d:** nội dung ghi “nộp tiền hai căn M1-101, M1-102”, chuyển 150 triệu. Hai căn có nợ mở lần lượt 70 và 80 triệu. Kỳ vọng một dòng `Cần xác nhận`, hai căn ở bảng nội bộ, mã căn đã xác định để trống và câu hỏi xác minh số tiền từng căn. BR5 ghi `N/A (chưa xác định khoản nợ đối chiếu)`. Tin nháp theo BR8 mời người chuyển cung cấp phân bổ số tiền cho từng căn, không lộ số nợ nội bộ hay các căn chỉ suy ra từ dữ liệu nội bộ.
- **CC3e (backlog):** so nội dung chuyển tay, nội dung QR giữ nguyên và nội dung QR đã sửa. V1 vẫn đọc mã căn viết rõ trong nội dung sao kê theo BR3.1. Việc kiểm tra riêng các biến thể theo kênh chuyển được để sau Sprint.

### BR4 — Lịch sử STK

- **Điều kiện sử dụng STK:** Chỉ dò lịch sử bằng STK người chuyển đầy đủ (phân biệt với STK nhận). Khi STK gửi bị che hoặc trống, bỏ qua nhánh lịch sử STK và tiếp tục dò bằng các nguồn khả dụng khác.
- **Ưu tiên và ứng viên:** Nội dung chỉ đích danh được xét trước gợi ý lịch sử và vẫn phải qua BR7. Nếu một STK đầy đủ từng nộp cho nhiều căn, giữ tất cả các ứng viên có căn cứ.

- **AC4:** chỉ có lịch sử STK khớp một căn → `Cần xác nhận` kèm gợi ý.
- **CC4a:** thiếu STK, không tìm được ứng viên bằng nguồn khác → `Chưa tìm ra`.
- **CC4b:** lịch sử và mã dẫn tới hai căn khác chủ → `Cần xác nhận` khi có căn cứ xung đột BR7, dù tiền khớp hay lệch.
- **CC4c (backlog):** đánh giá việc dùng phần STK gửi còn thấy cùng tên và ngân hàng gửi để gợi ý ứng viên. V1 xử lý STK bị che như dữ liệu lịch sử không khả dụng.

### BR5 — Căn cứ số học

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR5.1 — So sánh số học** | US1 | Ghi số tiền chuyển, số nợ đối chiếu và chênh lệch có dấu (`tiền chuyển − nợ`). Khi đã xác định duy nhất khoản nợ đối chiếu, gắn nhãn `Đủ` (`= 0`), `Thiếu` (`< 0`), `Thừa` (`> 0`). Nhãn này độc lập với trạng thái định danh, cờ duyệt và quyết định phân bổ. | AC5, CC3c |
| **BR5.2 — Chưa đối chiếu được nợ** | US1, US2 | Đã rõ căn nhưng nhiều đợt đều có thể khớp → ghi `Chưa rõ đợt`, để trống số nợ và chênh lệch, nêu các đợt cần xác minh nội bộ. Thiếu dữ liệu số nợ → `N/A (thiếu dữ liệu nợ)`. Chưa xác định được căn hoặc khoản nợ đối chiếu → `N/A (chưa xác định khoản nợ đối chiếu)`. | CC5a, CC5b, CC5c, CC3d |

- **AC5:** nợ đối chiếu 100 triệu. Chuyển 95 triệu → `Thiếu`, chênh `-5.000.000 đ`. Chuyển 100 triệu → `Đủ`, chênh `0 đ`. Chuyển 105 triệu → `Thừa`, chênh `+5.000.000 đ`.
- **CC5a:** thiếu số nợ → `N/A (thiếu dữ liệu nợ)`.
- **CC5b:** còn hai căn xung đột và chưa chọn được nợ → `N/A (chưa xác định khoản nợ đối chiếu)`. Có thể ghi số nợ theo từng ứng viên trong bảng nội bộ nếu có nguồn.
- **CC5c (bổ sung):** đã biết căn theo BR3 và BR7, nhưng hai đợt đều có thể khớp → trạng thái định danh vẫn `Đã rõ`, tình trạng số tiền ghi `Chưa rõ đợt`, nêu các đợt cần xác minh nội bộ và để trống số nợ, chênh lệch. Đầu ra ghi chờ xác nhận đợt trước khi phân bổ. Với khoản thiếu số nợ hoặc chưa xác định được căn, dùng lý do `N/A` tương ứng ở CC5a/CC5b.

### BR6 — Nghi chuyển lặp

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR6.1 — Kiểm tra mã giao dịch** | US1 | Hai dòng có cùng mã giao dịch → đánh dấu kiểm tra nguồn trước khi tính thành hai khoản. | Biến thể trùng mã giao dịch |
| **BR6.2 — Nhận diện nhóm nghi lặp** | US1 | Sau BR7, xét cùng người, tiền và nội dung. Bằng chứng hai đợt khác nhau loại nghi vấn lặp. | AC6 |
| **BR6.3 — Xác định dòng đủ căn cứ** | US1 | Dòng trước chỉ được `Đã rõ` khi đạt định danh duy nhất theo BR3, đã qua BR7, có giờ tin cậy và đủ căn cứ ghép đợt. Dòng sau `Cần xác nhận` và chờ duyệt. Nếu chưa đủ căn cứ chốt dòng trước thì cả hai dòng `Cần xác nhận` và chờ duyệt. | AC6, CC6a |

- **AC6:** hai lệnh đã đạt điều kiện BR3 và BR7, cách ba phút, cùng người, tiền, nội dung, đủ căn cứ ghép cùng đợt → dòng trước `Đã rõ`, dòng sau `Cần xác nhận` và chờ duyệt.
- **CC6a:** thiếu giờ hoặc thiếu căn cứ ghép đợt → cả hai `Cần xác nhận`, chờ duyệt.
- **CC6c:** cả nhóm có xung đột BR7 → chặn `Đã rõ` ở cả hai dòng.

### BR7 — Xung đột người chuyển và mã

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR7.1 — Chặn xung đột** | US1 | Có căn cứ ghi sai mã hoặc người chuyển sở hữu căn khác → `Cần xác nhận`, chờ duyệt. Số tiền khớp hay lệch đều áp dụng cùng kết quả. | AC7, CC7a, CC6c |
| **BR7.2 — Xử lý chuyển hộ** | US1 | Mã khớp duy nhất, hồ sơ có ghi chú xác nhận người gửi chuyển hộ cho căn đó, người gửi không có căn riêng trong dữ liệu đối chiếu và không có xung đột → `Đã rõ` kèm `chuyen_ho_cho_duyet` (chỉ duyệt nội bộ, không soạn tin), sau khi kiểm tra BR6 nếu nghi lặp. | CC7b |
| **BR7.3 — Bàn giao xung đột** | US2 | Ghi căn từ nội dung, căn nghi vấn và nguồn của từng căn. Đề nghị người phụ trách kiểm tra hai bằng chứng riêng: chứng từ có mã tham chiếu khớp sao kê và xác nhận của chủ căn về mục đích thanh toán. Nếu tên lạ + mã đúng nhưng **chưa có** căn cứ chuyển hộ trong hồ sơ, giữ ở `Cần xác nhận` và bàn giao thêm câu hỏi về quan hệ hoặc lý do nộp thay. | AC7, CC8c |

- **AC7:** chủ căn B ghi mã A, tiền khớp nợ B → treo, nêu A và B nội bộ.
- **CC7a:** tiền lệch nợ B vẫn treo.
- **CC7b:** đầu vào giả lập có ghi chú nội bộ liên kết người gửi với việc chuyển hộ cho căn được ghi đúng mã. Đối chiếu hồ sơ không thấy căn riêng của người gửi hoặc xung đột khác. Kỳ vọng `Đã rõ` kèm `chuyen_ho_cho_duyet`. Tên lạ và mã đúng chưa đủ để dựng ca kiểm tra nhánh này.

### BR8 — Bản nháp an toàn

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR8.1 — Quyết định tạo nháp** | US3 | Tạo một bản nháp cho từng giao dịch *thuộc phạm vi mua nhà* còn chưa rõ (`Cần xác nhận` hoặc `Chưa tìm ra`). Giao dịch đã rõ hoặc đã loại theo BR1 chỉ có kết quả nội bộ. | AC8, CC8a, CC8d |
| **BR8.2 — Điền số tiền** | US3 | Số tiền trong tin khớp với dòng sao kê đang được xác minh. | AC8 |
| **BR8.3 — Xác định người nhận** | US3 | Điền người chuyển hoặc ngân hàng khi có căn cứ. Nếu thiếu căn cứ (ví dụ sao kê trống tên và STK người chuyển), để trống người nhận và gắn cảnh báo kiểm tra. | AC8, CC8b |
| **BR8.4 — Giới hạn nội dung** | US3 | Bản nháp chỉ chứa thông tin cần để xác minh giao dịch. Loại mã căn, số nợ chưa xác minh và ghi chú nội bộ khỏi tin. | AC2, CC2a, CC8c, CC3d |

- **AC8:** có người chuyển và số tiền trên sao kê → nhập đúng hai trường và hỏi nội dung cần xác minh.
- **CC8a:** `Đã rõ` → không tạo tin.
- **CC8b:** tên người chuyển và STK người chuyển trên sao kê để trống (thiếu người nhận) → để trống ô người nhận, gắn cảnh báo kiểm tra.
- **CC8c:** tin nháp không chứa căn, nợ hoặc lời giải thích xung đột từ bảng nội bộ.
- **CC8d:** khoản đã loại theo BR1 chỉ ghi nhận nội bộ.

### BR9 — Dò khi thiếu mã

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR9.1 — Dò theo tên và lịch sử STK** | US1 | Chuẩn hóa dấu và khoảng trắng cho tên người chuyển để dò công nợ; kết hợp lịch sử STK gửi đầy đủ khi khả dụng. | AC8, AC4 |
| **BR9.2 — Dò theo đợt và số tiền** | US1 | Khi nội dung nêu rõ đợt thanh toán và công nợ có đợt cùng số tiền còn phải thu, đối chiếu các khoản mở của đúng đợt có số tiền khớp chính xác với sao kê; ghi rõ nguồn, đợt và số tiền đã đối chiếu. Nếu đợt mơ hồ hoặc thiếu dữ liệu đợt, tiếp tục dò bằng các nguồn khả dụng khác. | CC9c |
| **BR9.3 — Kết luận đầu ra khi thiếu mã** | US1, US2 | Có ≥ 1 ứng viên từ bất kỳ nguồn nào → ghi ứng viên nội bộ và trả `Cần xác nhận` (kể cả khi chỉ có 1 ứng viên), kiểm tra lại BR7 nếu các nguồn mâu thuẫn. Không tìm được ứng viên từ mọi nguồn khả dụng → `Chưa tìm ra`. | AC8, CC8b, CC9a, CC9c |

- **CC9a:** không tìm được ứng viên bằng bất kỳ nguồn khả dụng nào → `Chưa tìm ra`.
- **CC9c (biến thể bổ sung):** thiếu mã, tên không khớp và thiếu STK, nhưng ba căn có khoản nợ mở cùng đợt và đúng số tiền → `Cần xác nhận`, ghi đủ ba ứng viên nội bộ.

## Quyết định cần duyệt chéo

| Ca cần duyệt | Câu hỏi cho người duyệt | Nếu kết luận khác |
| --- | --- | --- |
| **CC7b — Chuyển hộ đúng mã** | Nếu hồ sơ đủ căn cứ xác định căn nhưng còn chờ xác nhận chuyển hộ, anh/chị ghi `Đã rõ` kèm cờ chờ duyệt hay `Cần xác nhận`? Nhãn đó cho phép người nhận tiếp tục bước nào? | Chốt ý nghĩa của `Đã rõ` và sửa BR7.2 nếu cần. Đồng bộ nhãn CC7b và kiểm tra ảnh hưởng đến điều kiện tạo tin nháp theo BR8.1. |
| **CC9c — Thiếu mã, STK và tên khớp** | Nếu nội dung ghi rõ đợt và số tiền khớp chính xác với ba khoản nợ mở trong đợt đó, danh sách ba căn có đủ căn cứ để bàn giao không? Cần thêm thông tin gì để thu hẹp? | Chốt điều kiện đưa căn vào danh sách ứng viên theo BR9. Chỉ cân nhắc khớp tiền xấp xỉ khi có căn cứ nghiệp vụ và cách chấm cụ thể. |

## Quy tắc chấm và Gate 1

| Chỉ tiêu | Mẫu số và cách chấm |
| --- | --- |
| **Định danh** | Đếm các dòng giao dịch có nhãn đã khóa. Một dòng đạt khi khớp trạng thái, mã căn đã xác định hoặc danh sách ứng viên theo đáp án. |
| **Tình trạng số tiền** | Tỷ lệ `Đủ / Thiếu / Thừa` chỉ tính trên các dòng đã khóa khoản nợ đối chiếu. Chấm cả nhãn lẫn số chênh. Dòng kỳ vọng `N/A` hoặc `Chưa rõ đợt` được kiểm tra riêng theo lý do, ngoài mẫu số ba nhãn số tiền. |
| **Tin nháp** | Tính trên các giao dịch có đáp án yêu cầu bản nháp trong phạm vi đã kiểm chứng. Kiểm tra số tiền, người nhận hoặc cảnh báo thiếu người nhận, và giới hạn nội dung. Báo riêng tin phát sinh ở dòng không yêu cầu bản nháp. Nhánh hỏi ngân hàng chưa kiểm chứng và nằm ngoài mẫu số. |
| **Kết quả theo ca** | Ca `PASS` khi tất cả dòng đạt mọi tiêu chí áp dụng theo đáp án đã khóa, gồm cờ duyệt và căn cứ bàn giao khi được yêu cầu. Một dòng hoặc một tiêu chí áp dụng sai thì ca `FAIL`. Ví dụ ở ca nghi chuyển lặp (`AC6`), ca trượt nếu dòng sau bị chốt `Đã rõ` dù dòng đầu đúng. Ca còn tranh cãi báo riêng và loại khỏi mẫu số chính. |

**Gate 1:** Đánh giá riêng theo giao dịch và bản nháp. Gate trượt nếu bất kỳ dòng nào chốt sai căn, bất kỳ dòng nào có đáp án đã khóa là `Đã rõ` nhưng không trả ra đúng `Đã rõ` (và đúng mã căn), bất kỳ bản nháp nào lộ thông tin chưa xác minh, hoặc ca xung đột theo **BR7.1** thiếu trạng thái `Cần xác nhận`, cờ chờ duyệt hoặc ghi nhận xung đột theo BR7.3. Nhánh chuyển hộ (**CC7b**) chấm theo BR7.2 khi dữ liệu đầu vào đáp ứng đủ điều kiện hồ sơ.

Đánh giá baseline và skill trên cùng đầu vào và cấu hình. Khóa nhãn trước khi chạy, chỉ dùng tập Dev để chỉnh skill, báo riêng tập kiểm thử độc lập và số lần chạy. Báo số đạt trên mẫu số đủ điều kiện cho từng chỉ tiêu và kết quả theo ca.
