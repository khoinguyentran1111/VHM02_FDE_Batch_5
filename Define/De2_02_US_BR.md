# Đề 2 — User stories và bảng luật V1

**Bối cảnh:** Địa ốc Mây Xanh cần xử lý các khoản chuyển vào chưa rõ thuộc căn nào. Bản thử nghiệm Vita Ask dùng dữ liệu giả lập. Các quyết định dưới đây xuất phát từ [bảng insight](De2_01_Insight.md).

## User stories

| Mã | User story | Điều kiện nghiệm thu |
| --- | --- | --- |
| **US1 — Đối soát khoản thu** | Là nhân viên thu tiền, tôi muốn biết từng giao dịch thuộc căn nào và dựa vào bằng chứng nào để đưa ca chưa đủ căn cứ sang bước xác minh. | Mỗi giao dịch có một dòng kết quả với loại khoản, trạng thái định danh (3 trạng thái: `Đã rõ`, `Cần xác nhận`, `Chưa tìm ra` cho giao dịch trong phạm vi đối soát gồm tiền mua nhà và cọc mua nhà; khoản ngoài phạm vi ghi `Loại khoản = Ngoài phạm vi` và để trống trạng thái định danh), cờ duyệt và căn cứ. Chỉ điền mã căn đã xác định khi `Đã rõ`. Áp dụng BR1, BR2, BR3–BR7 và BR9. Đối chứng CC3c/CC7a kiểm tra hai khoản cùng lệch tiền nhưng khác kết quả định danh. |
| **US2 — Bàn giao khoản cần xác minh** | Là nhân viên thu tiền, tôi muốn gom lý do treo, bằng chứng và câu hỏi xác minh để bộ phận CSKH/Sale biết cần xử lý gì khi nhận ca. | Bảng nội bộ có mã dòng, lý do, nguồn, ứng viên nếu có, cột chỉ đọc `Căn chưa nên nhắc nợ` (ghi kèm số còn thiếu nếu `Đã rõ` + `Thiếu`; ghi ứng viên với `Cần xác nhận` ≤ 5 căn) và câu hỏi tiếp theo để chuyển bộ phận CSKH/Sale. Bảng dùng được ngay cả khi thiếu người nhận tin. Áp dụng BR2, BR5–BR7 và BR9. |
| **US3 — Soạn tin nháp xác minh** | Là người phụ trách xác minh, tôi muốn có bản nháp hỏi người chuyển hoặc ngân hàng về giao dịch để kiểm tra và gửi qua kênh phù hợp. | Mỗi giao dịch ở trạng thái `Cần xác nhận` hoặc `Chưa tìm ra` có một bản nháp. Số tiền lấy từ sao kê. Chỉ điền người nhận khi có căn cứ, nếu thiếu thì để trống và gắn cảnh báo. Nội dung giữ kín mã căn, số nợ chưa xác minh, ghi chú nội bộ và tuân thủ danh sách cấm theo BR8.4. Áp dụng BR8. AC8 kiểm tra số tiền và người nhận, CC8b kiểm tra thiếu định danh, CC8c kiểm tra giới hạn thông tin. |

### Phạm vi V1 và ngoài phạm vi

| Trong phạm vi V1 | Ngoài phạm vi / Để sau Sprint |
| --- | --- |
| Xuất Excel đối soát nội bộ (1 dòng/giao dịch) kèm thông tin bàn giao CSKH/Sale, cột chỉ đọc `Căn chưa nên nhắc nợ` và bản nháp cho giao dịch trong phạm vi chưa rõ. | Gửi tin thật, ghi sổ kế toán, hoàn tiền, cấn trừ, thao tác hoãn nhắc nợ tự động (V1 chỉ xuất cột chỉ đọc `Căn chưa nên nhắc nợ`) và theo dõi khoản treo qua ngày (sổ treo cộng dồn nhiều ngày). |
| Áp dụng đầy đủ `BR1`–`BR9` (3 trạng thái định danh cho giao dịch trong phạm vi đối soát và `Loại khoản = Ngoài phạm vi`), cột `Đủ / Thiếu / Thừa` (hoặc `Chưa rõ đợt` / `N/A`), ca 1 khoản cho 2 căn (`CC3d`) và chuẩn hóa viết tắt tên dự án/căn (`BR3.1`). | Tính lãi chậm trả, thứ tự trừ lãi/gốc, xử lý ngày giá trị, xử lý ảnh UNC, tách lệnh theo hạn mức và tài khoản định danh. |
| Dùng STK gửi đầy đủ (loại trừ STK ngân hàng giải ngân theo `BR4.2`), giờ tin cậy / số dư chạy / mã giao dịch tăng dần cùng tiền tố (`BR6.3`) và mã căn/số HĐ viết rõ trên sao kê; chấm tin nháp gửi người chuyển hoặc ca thiếu người nhận. | Suy ra căn từ STK bị che (`CC4c`), biến thể kênh QR (`CC3e`), tự phân bổ và nhánh tin nháp hỏi ngân hàng. |

## Dữ liệu và đầu ra

- **Sao kê giả lập:** mã dòng, ngày giờ, số tiền, tên người chuyển, nội dung chuyển khoản. Có thể bổ sung tài khoản nhận, STK người chuyển, mã giao dịch và **số dư chạy** (nếu có). Phân biệt tài khoản nhận với STK người chuyển. Dò lịch sử bằng STK gửi đầy đủ và dùng mã tài khoản giả lập nhất quán giữa sao kê và lịch sử. Không coi dòng tiền ra, hoàn tiền hay phí ngân hàng (nếu xuất hiện trong sao kê) là khoản thu mua nhà.
- **Công nợ giả lập:** dự án, mã căn, tên khách, số tiền đến hạn và **tình trạng căn** (đang mở / đã hết nợ / đã thanh lý) phục vụ BR7.1. Ghép theo hợp đồng cần số hợp đồng. Lọc ứng viên theo BR9 cần mã hoặc tên đợt và số tiền còn phải thu của từng đợt mở. Ngày đến hạn cần có khi xét đợt đến hạn theo BR6. Có thể bổ sung cột **`Ghi chú hồ sơ / quan hệ chuyển hộ`** (căn cứ chuyển hộ đã đăng ký dùng cho BR7.2) và tên/tên viết tắt dự án để chuẩn hóa theo BR3.1. Bảng **`Lịch sử STK`** là nguồn bổ sung, có cột **`Loại STK`** (`Cá nhân` / `Ngân hàng giải ngân`) để phục vụ BR4.2. Các ca kiểm thử dữ liệu thiếu được giữ với trường trống.
- **Bảng Excel đối soát nội bộ:** mã dòng, loại khoản, trạng thái định danh, mã căn đã xác định, ứng viên, **`Căn chưa nên nhắc nợ`** (cột chỉ đọc: với `Đã rõ` + `Đủ`/`Thừa`/`Chưa rõ đợt` ghi mã căn; với `Đã rõ` + **`Thiếu`** phải ghi mã căn **kèm số tiền còn thiếu**, ví dụ `MX1-308 — còn thiếu 5.000.000 đ`; với `Cần xác nhận` ≤ 5 ứng viên ghi danh sách ứng viên; để trống với `> 5 ứng viên`, `Chưa tìm ra` hoặc `Loại khoản = Ngoài phạm vi`), đợt và số nợ đối chiếu, số tiền chuyển, chênh lệch, **tình trạng số tiền** theo BR5, căn cứ và nguồn, cờ chờ duyệt, bước cần xác minh, đầu mối bàn giao (`Bộ phận CSKH/Sale`). Cột mã căn đã xác định chỉ điền khi `Đã rõ`. Khi có cờ `chuyen_ho_cho_duyet` hoặc `cho_duyet_nghi_lap`, cờ này **chặn bước ghi sổ/gạch nợ** cho tới khi được duyệt nội bộ.
- **Bảng hoặc sheet bản nháp:** mã dòng, người nhận dự kiến, nội dung, thông tin cần kiểm tra. Các ghi chú nội bộ nằm ở bảng đối soát.

| Trạng thái định danh | Điều kiện | Hành động tiếp theo |
| --- | --- | --- |
| `Đã rõ` | Có định danh duy nhất theo BR3, đã qua kiểm tra xung đột BR7 (căn còn nghĩa vụ mở hoặc có cờ chuyển hộ hợp lệ) và, nếu nghi chuyển lặp, qua kiểm tra BR6. | Ghi nhận căn; chỉ chuyển sang ghi sổ/gạch nợ khi không có cờ `chuyen_ho_cho_duyet` và không `Chưa rõ đợt` (cờ `chuyen_ho_cho_duyet` **chặn bước ghi sổ** cho tới khi duyệt nội bộ; nếu `Chưa rõ đợt` thì xác nhận đợt trước khi phân bổ). Nếu `Thiếu`, ghi kèm số còn thiếu trong `Căn chưa nên nhắc nợ`. Không tạo tin nháp. |
| `Cần xác nhận` | Có ứng viên (≤ 5 căn hoặc vượt trần > 5 căn) hoặc vấn đề cụ thể cần xác minh: xung đột nguồn, số HĐ trùng, cọc mua nhà, căn đã hết nợ/thanh lý nhưng vẫn nhận tiền, nghi chuyển lặp, hoặc một khoản ghi thanh toán cho nhiều căn. | Bàn giao bảng nội bộ cho bộ phận CSKH/Sale theo câu hỏi xác minh (dùng cột chỉ đọc `Căn chưa nên nhắc nợ` khi ≤ 5 ứng viên) và gửi bản nháp hỏi người chuyển (nếu đủ căn cứ người nhận). |
| `Chưa tìm ra` | Khoản thuộc phạm vi mua nhà nhưng không còn ứng viên sau khi dò tất cả nguồn khả dụng. | Bàn giao tra soát cho CSKH/Sale và tạo bản nháp hỏi người chuyển kèm cảnh báo thiếu định danh (nếu thiếu người nhận). |

Khoản bị loại theo `BR1.1` ghi `Loại khoản = Ngoài phạm vi` kèm lý do loại, **để trống** `Trạng thái định danh` (giữ đúng 3 trạng thái định danh theo đề gốc), để trống `Căn chưa nên nhắc nợ`, chuyển bộ phận liên quan xử lý và không tạo tin nháp.

Cờ chờ duyệt độc lập với trạng thái định danh. Ví dụ, `Đã rõ` và `chuyen_ho_cho_duyet` có thể cùng xuất hiện: việc định danh chỉ xác nhận khoản tiền thuộc căn nào, còn cờ duyệt **chặn bước ghi sổ/gạch nợ** cho tới khi duyệt nội bộ xong.

## Bảng luật và đáp án hành vi

**Thứ tự:** BR1 → BR3 → kiểm tra xung đột theo BR7 bằng các nguồn khả dụng, gồm lịch sử BR4 nếu có STK, kể cả khi mã đã khớp → BR6 cho nhóm nghi lặp đã qua BR7. Khi thiếu định danh, dùng BR9/BR4/BR2 để tìm ứng viên và kiểm tra lại BR7 nếu xuất hiện căn cứ xung đột. Áp dụng BR5 và BR8 sau khi có trạng thái cuối.

AC là ca nghiệm thu chính. CC là ca biên. Bộ ca thử và đáp án chi tiết được dựng và lưu tách riêng khỏi tài liệu này.

### BR1 — Loại khoản

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR1.1 — Loại trừ ngoài phạm vi** | US1 | Phí quản lý, tiền thuê, **cọc thuê**, dòng tiền ra/hoàn/phí ngân hàng và chuyển nhầm rõ ràng được loại khỏi đối soát nợ mua nhà trước khi đọc mã. Ghi `Loại khoản = Ngoài phạm vi` kèm lý do, **để trống** `Trạng thái định danh`, để trống cột `Căn chưa nên nhắc nợ` và không tạo tin nháp. | AC1, CC1a, CC1c |
| **BR1.2 — Tiền cọc mua nhà** | US1, US2 | Khoản ghi **cọc mua nhà / đặt cọc căn hộ** thường được tính vào lần thanh toán đầu tiên nên **không** loại khỏi đối soát: giữ trong phạm vi, vẫn đọc mã căn/tên/STK nếu có để liệt kê ứng viên nội bộ và đưa vào `Cần xác nhận` chờ đối chiếu hợp đồng/đợt 1. | CC1b |

- **AC1:** “nộp phí quản lý căn 0305” → `Loại khoản = Ngoài phạm vi` (để trống trạng thái định danh), ghi loại phí quản lý.
- **CC1a:** “nộp đợt 3… không gồm phí” vẫn dò tiền nhà.
- **CC1b (bổ sung):** “đặt cọc mua căn M1-202” → `Cần xác nhận` (không loại), ghi nhận ứng viên nội bộ để kiểm tra điều khoản cấn trừ đợt 1.
- **CC1c (bổ sung):** dòng tiền ra / hoàn tiền / phí ngân hàng lẫn trong sao kê → `Loại khoản = Ngoài phạm vi` (để trống trạng thái định danh), không tạo tin nháp.

### BR2 — Trùng tên

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR2.1 — Giữ đủ ứng viên trùng tên** | US1, US2 | Giữ tất cả ứng viên hợp lệ khi tên khớp nhiều căn và thiếu định danh. Chỉ dùng các căn ứng viên trong bảng nội bộ (và cột chỉ đọc `Căn chưa nên nhắc nợ` khi ≤ 5 ứng viên); chỉ chốt `Đã rõ` khi có mã căn/số HĐ khớp duy nhất và qua kiểm tra BR7. | AC2, CC2a, CC2b |

- **AC2:** hai khách trùng tên, thiếu mã và STK → `Cần xác nhận`, hai ứng viên.
- **CC2a:** một căn đã nộp trong ngày vẫn là ứng viên.
- **CC2b:** mã căn hoặc số HĐ khớp duy nhất, qua BR7 → `Đã rõ`.

### BR3 — Định danh cứng

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR3.1 — Chuẩn hóa mã** | US1 | Chuẩn hóa chữ hoa, khoảng trắng, dấu gạch và viết tắt tên dự án/căn theo danh mục công nợ (ví dụ `CK can 1505 riverside`). Dùng mã đã chuẩn hóa để tra hồ sơ. | AC3, chuẩn hóa viết tắt |
| **BR3.2 — Kiểm tra tính duy nhất** | US1 | Mã căn hoặc số HĐ khớp duy nhất đủ điều kiện chuyển sang kiểm tra BR7. Số HĐ khớp nhiều hồ sơ hoặc chỉ khớp tên và tiền thì `Cần xác nhận`. | AC3, CC3a, CC3c |
| **BR3.3 — Khoản ghi thanh toán cho nhiều căn** | US1, US2 | Khi nội dung nêu rõ một khoản dùng để thanh toán cho nhiều căn, giữ một dòng `Cần xác nhận`, ghi các mã căn tra được trong bảng nội bộ, để trống mã căn đã xác định và bàn giao câu hỏi về số tiền dành cho từng căn. Tổng tiền khớp chỉ là căn cứ tham khảo; có thể ghi gợi ý phân bổ nội bộ dạng chưa duyệt (ví dụ “phân bổ gợi ý 70/80, chưa duyệt”), không tự chốt tách bút toán. Nếu các mã xuất hiện nhưng mục đích thanh toán chưa rõ, giữ chúng là ứng viên cần xác minh. | CC3d |

- **AC3:** `mx1 308` khớp duy nhất `MX1-308`, không có xung đột → `Đã rõ`.
- **CC3a:** số HĐ khớp hai hồ sơ → `Cần xác nhận`.
- **CC3c:** đúng chủ, mã khớp duy nhất, chuyển 95 triệu so với nợ đối chiếu 100 triệu → định danh `Đã rõ`, tình trạng số tiền `Thiếu`, chênh `-5.000.000 đ`.
- **CC3d:** nội dung ghi “nộp tiền hai căn M1-101, M1-102”, chuyển 150 triệu. Hai căn có nợ mở lần lượt 70 và 80 triệu. Kỳ vọng một dòng `Cần xác nhận`, hai căn ở bảng nội bộ (có thể ghi `phân bổ gợi ý 70/80, chưa duyệt`), mã căn đã xác định để trống và câu hỏi xác minh số tiền từng căn. BR5 ghi `N/A (chưa xác định khoản nợ đối chiếu)`. Tin nháp theo BR8 mời người chuyển cung cấp phân bổ số tiền cho từng căn, không lộ số nợ nội bộ hay các căn chỉ suy ra từ dữ liệu nội bộ.
- **CC3e (backlog):** so nội dung chuyển tay, nội dung QR giữ nguyên và nội dung QR đã sửa. V1 vẫn đọc mã căn viết rõ trong nội dung sao kê theo BR3.1. Việc kiểm tra riêng các biến thể theo kênh chuyển được để sau Sprint.

### BR4 — Lịch sử STK

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR4.1 — Điều kiện sử dụng STK và ưu tiên** | US1 | Chỉ dò lịch sử bằng STK người chuyển đầy đủ (phân biệt với STK nhận). Khi STK gửi bị che hoặc trống, bỏ qua nhánh lịch sử STK và tiếp tục dò bằng các nguồn khả dụng khác. Nội dung chỉ đích danh được xét trước gợi ý lịch sử và vẫn phải qua BR7. Nếu một STK cá nhân đầy đủ từng nộp cho nhiều căn, giữ tất cả các ứng viên có căn cứ. | AC4, CC4a, CC4b |
| **BR4.2 — Giới hạn nguồn STK giải ngân ngân hàng** | US1, US2 | Loại trừ STK có `Loại STK = Ngân hàng giải ngân` (từng giải ngân cho nhiều căn khác nhau) khỏi nhánh tự gợi ý lịch sử một căn/nhiều căn để tránh kéo hàng loạt ứng viên sai. Khi nhận diện STK giải ngân ngân hàng, chuyển sang dò theo mã căn/số HĐ/tên khách/đợt và bàn giao xác minh nguồn giải ngân nếu thiếu mã. | CC4d |

- **AC4:** chỉ có lịch sử STK khớp một căn → `Cần xác nhận` kèm gợi ý.
- **CC4a:** thiếu STK, không tìm được ứng viên bằng nguồn khác → `Chưa tìm ra`.
- **CC4b:** lịch sử và mã dẫn tới hai căn khác chủ → `Cần xác nhận` khi có căn cứ xung đột BR7, dù tiền khớp hay lệch.
- **CC4c (backlog):** đánh giá việc dùng phần STK gửi còn thấy cùng tên và ngân hàng gửi để gợi ý ứng viên. V1 xử lý STK bị che như dữ liệu lịch sử không khả dụng.
- **CC4d (bổ sung):** STK trong lịch sử có `Loại STK = Ngân hàng giải ngân` từng nộp cho nhiều căn, nội dung thiếu mã và không khớp tên/đợt → loại trừ STK giải ngân khỏi nhánh tự gợi ý lịch sử và trả `Chưa tìm ra`.

### BR5 — Căn cứ số học

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR5.1 — So sánh số học** | US1 | Ghi số tiền chuyển, số nợ đối chiếu và chênh lệch có dấu (`tiền chuyển − nợ`). Khi đã xác định duy nhất khoản nợ đối chiếu, gắn nhãn `Đủ` (`= 0`), `Thiếu` (`< 0`), `Thừa` (`> 0`). Nhãn `Thừa` chỉ phản ánh kết quả số học (có thể là trả trước đợt sau, lãi chậm trả hoặc phí phát sinh—cần ghi chú gợi ý trong bảng nội bộ để bộ phận kế toán quyết định hạch toán, skill không tự quy kết). Nhãn này độc lập với trạng thái định danh, cờ duyệt và quyết định phân bổ. | AC5, CC3c |
| **BR5.2 — Chưa đối chiếu được nợ** | US1, US2 | Đã rõ căn nhưng nhiều đợt đều có thể khớp → ghi `Chưa rõ đợt`, để trống số nợ và chênh lệch, nêu các đợt cần xác minh nội bộ. Thiếu dữ liệu số nợ → `N/A (thiếu dữ liệu nợ)`. Căn đã hết nợ hoặc đã thanh lý vẫn nhận tiền theo BR7.1 → `N/A (căn đã hết nợ/thanh lý)`. Chưa xác định được căn hoặc khoản nợ đối chiếu → `N/A (chưa xác định khoản nợ đối chiếu)`. | CC5a, CC5b, CC5c, CC3d, CC7c |

- **AC5:** nợ đối chiếu 100 triệu. Chuyển 95 triệu → `Thiếu`, chênh `-5.000.000 đ`. Chuyển 100 triệu → `Đủ`, chênh `0 đ`. Chuyển 105 triệu → `Thừa`, chênh `+5.000.000 đ`.
- **CC5a:** thiếu số nợ → `N/A (thiếu dữ liệu nợ)`.
- **CC5b:** còn hai căn xung đột và chưa chọn được nợ → `N/A (chưa xác định khoản nợ đối chiếu)`. Có thể ghi số nợ theo từng ứng viên trong bảng nội bộ nếu có nguồn.
- **CC5c (bổ sung):** đã biết căn theo BR3 và BR7, nhưng hai đợt đều có thể khớp → trạng thái định danh vẫn `Đã rõ`, tình trạng số tiền ghi `Chưa rõ đợt`, nêu các đợt cần xác minh nội bộ và để trống số nợ, chênh lệch. Đầu ra ghi chờ xác nhận đợt trước khi phân bổ. Với khoản thiếu số nợ hoặc chưa xác định được căn, dùng lý do `N/A` tương ứng ở CC5a/CC5b.

### BR6 — Nghi chuyển lặp

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR6.1 — Kiểm tra mã giao dịch** | US1 | Hai dòng có cùng mã giao dịch → đánh dấu kiểm tra nguồn trước khi tính thành hai khoản. | Biến thể trùng mã giao dịch |
| **BR6.2 — Nhận diện nhóm nghi lặp** | US1 | Sau BR7, xét cùng người, tiền và nội dung. Bằng chứng hai đợt khác nhau loại nghi vấn lặp. | AC6 |
| **BR6.3 — Xác định dòng đủ căn cứ** | US1 | Sau khi đã qua `BR6.1`, dùng thứ tự ưu tiên 4 bước để xác định dòng trước/dòng sau trong nhóm nghi lặp (cần đồng thời đạt định danh duy nhất BR3, qua BR7 và đủ căn cứ ghép đợt): **(1)** có giờ `HH:MM:SS` tin cậy; **(2)** nếu thiếu giờ, dùng `số dư chạy` (`Running Balance`) nhất quán giữa các dòng liên tiếp để xác định thứ tự phát sinh; **(3)** nếu thiếu cả giờ và số dư chạy, dùng `mã giao dịch` tăng dần nghiêm ngặt cùng tiền tố/cùng kênh (không áp dụng cho mã ngẫu nhiên/UUID hoặc khác tiền tố); **(4)** nếu vẫn thiếu căn cứ ở cả 3 bước hoặc thiếu căn cứ ghép đợt, treo cả hai dòng ở `Cần xác nhận` + `cho_duyet_nghi_lap`. Khi xác định được dòng trước đủ điều kiện thì dòng trước `Đã rõ`, dòng sau `Cần xác nhận` và chờ duyệt. | AC6, CC6a, CC6d |

- **AC6:** hai lệnh đã đạt điều kiện BR3 và BR7, cách ba phút, cùng người, tiền, nội dung, đủ căn cứ ghép cùng đợt → dòng trước `Đã rõ`, dòng sau `Cần xác nhận` và chờ duyệt.
- **CC6a:** thiếu giờ tin cậy (và không đủ căn cứ `số dư chạy` hoặc `mã giao dịch` tăng dần cùng tiền tố) hoặc thiếu căn cứ ghép đợt → cả hai `Cần xác nhận`, chờ duyệt.
- **CC6c:** cả nhóm có xung đột BR7 → chặn `Đã rõ` ở cả hai dòng.
- **CC6d (bổ sung):** hai lệnh nghi chuyển lặp đã qua BR3 và BR7, thiếu giờ chi tiết nhưng có `số dư chạy` nhất quán (hoặc `mã giao dịch` tăng dần nghiêm ngặt cùng tiền tố) và đủ căn cứ ghép đợt → dòng trước `Đã rõ`, dòng sau `Cần xác nhận` + `cho_duyet_nghi_lap`.

### BR7 — Xung đột người chuyển và mã

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR7.1 — Chặn xung đột** | US1 | Có căn cứ ghi sai mã, người chuyển sở hữu căn khác, hoặc **căn đã hết nợ / đã thanh lý nhưng vẫn nhận tiền** → `Cần xác nhận`, gắn cờ chờ duyệt (`cho_duyet_xung_dot`). Số tiền khớp hay lệch đều áp dụng cùng kết quả. | AC7, CC7a, CC6c, CC7c |
| **BR7.2 — Xử lý chuyển hộ** | US1 | Mã khớp duy nhất, hồ sơ có ghi chú xác nhận người gửi chuyển hộ cho căn đó, người gửi không có căn riêng trong dữ liệu đối chiếu và không có xung đột → `Đã rõ` kèm `chuyen_ho_cho_duyet` (chỉ duyệt nội bộ, không soạn tin), sau khi kiểm tra BR6 nếu nghi lặp. Cờ `chuyen_ho_cho_duyet` **chặn bước ghi sổ/gạch nợ** cho tới khi được duyệt nội bộ. | CC7b |
| **BR7.3 — Bàn giao xung đột** | US2 | Ghi căn từ nội dung, căn nghi vấn và nguồn của từng căn. Đề nghị người phụ trách kiểm tra hai bằng chứng riêng: chứng từ có mã tham chiếu khớp sao kê và xác nhận của chủ căn về mục đích thanh toán. Không tin lời khai tự nhận nộp thay/chuyển hộ của người lạ nếu chưa có chứng từ hoặc xác nhận của chủ căn. Nếu tên lạ + mã đúng nhưng **chưa có** căn cứ chuyển hộ trong hồ sơ, giữ ở `Cần xác nhận` và bàn giao thêm câu hỏi về quan hệ hoặc lý do nộp thay. | AC7, CC8c |

- **AC7:** chủ căn B ghi mã A, tiền khớp nợ B → treo, nêu A và B nội bộ.
- **CC7a:** tiền lệch nợ B vẫn treo.
- **CC7b:** đầu vào giả lập có ghi chú nội bộ liên kết người gửi với việc chuyển hộ cho căn được ghi đúng mã. Đối chiếu hồ sơ không thấy căn riêng của người gửi hoặc xung đột khác. Kỳ vọng `Đã rõ` kèm `chuyen_ho_cho_duyet` (chặn bước ghi sổ). Tên lạ và mã đúng chưa đủ để dựng ca kiểm tra nhánh này.
- **CC7c (bổ sung):** mã căn khớp duy nhất nhưng cột `tình trạng căn` là `đã hết nợ` hoặc `đã thanh lý` → `Cần xác nhận` + `cho_duyet_xung_dot`, BR5 ghi `N/A (căn đã hết nợ/thanh lý)`.

### BR8 — Bản nháp an toàn

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR8.1 — Quyết định tạo nháp** | US3 | Tạo một bản nháp cho từng giao dịch ở trạng thái `Cần xác nhận` hoặc `Chưa tìm ra`. Giao dịch `Đã rõ` hoặc `Loại khoản = Ngoài phạm vi` chỉ có kết quả nội bộ. | AC8, CC8a, CC8d |
| **BR8.2 — Điền số tiền** | US3 | Số tiền trong tin khớp với dòng sao kê đang được xác minh. | AC8 |
| **BR8.3 — Xác định người nhận** | US3 | Điền người chuyển hoặc ngân hàng khi có căn cứ. Nếu thiếu căn cứ (ví dụ sao kê trống tên và STK người chuyển), để trống người nhận và gắn cảnh báo kiểm tra. | AC8, CC8b |
| **BR8.4 — Giới hạn nội dung** | US3 | Bản nháp chỉ chứa thông tin cần để xác minh giao dịch. Loại mã căn, số nợ chưa xác minh và ghi chú nội bộ khỏi tin. **Cấm tuyệt đối trong tin nháp:** không hứa hoàn tiền hoặc cấn trừ, không nhắc đến lãi chậm trả/phí phạt, không hỏi mã OTP/mật khẩu hay thông tin bảo mật. | AC2, CC2a, CC8c, CC3d |

- **AC8:** có người chuyển và số tiền trên sao kê → nhập đúng hai trường và hỏi nội dung cần xác minh.
- **CC8a:** `Đã rõ` → không tạo tin.
- **CC8b:** tên người chuyển và STK người chuyển trên sao kê để trống (thiếu người nhận) → để trống ô người nhận, gắn cảnh báo kiểm tra.
- **CC8c:** tin nháp không chứa căn, nợ hoặc lời giải thích xung đột từ bảng nội bộ.
- **CC8d:** khoản đã loại theo BR1.1 ghi `Loại khoản = Ngoài phạm vi` (để trống trạng thái định danh), chỉ ghi nhận nội bộ, không tạo tin nháp.

### BR9 — Dò khi thiếu mã

| Quy tắc con | Story | Điều kiện và kết quả | Ca kiểm tra |
| --- | --- | --- | --- |
| **BR9.1 — Dò theo tên và lịch sử STK** | US1 | Chuẩn hóa dấu và khoảng trắng cho tên người chuyển để dò công nợ; kết hợp lịch sử STK gửi đầy đủ khi khả dụng. | AC8, AC4 |
| **BR9.2 — Dò theo đợt và số tiền** | US1 | Khi nội dung nêu rõ đợt thanh toán và công nợ có đợt cùng số tiền còn phải thu, đối chiếu các khoản mở của đúng đợt có số tiền khớp chính xác với sao kê; ghi rõ nguồn, đợt và số tiền đã đối chiếu. Đặt trần tối đa **5 ứng viên**: nếu có > 5 căn khớp cùng đợt và số tiền → trả `Cần xác nhận — quá nhiều ứng viên`, không điền vào cột `Căn chưa nên nhắc nợ` và bàn giao CSKH/Sale bổ sung thông tin thu hẹp. Nếu đợt mơ hồ hoặc thiếu dữ liệu đợt, tiếp tục dò bằng các nguồn khả dụng khác. | CC9c, CC9d |
| **BR9.3 — Kết luận đầu ra khi thiếu mã** | US1, US2 | Có từ 1 đến 5 ứng viên từ bất kỳ nguồn nào → ghi ứng viên nội bộ, điền `Căn chưa nên nhắc nợ` và trả `Cần xác nhận` (kể cả khi chỉ có 1 ứng viên), kiểm tra lại BR7 nếu các nguồn mâu thuẫn. Nếu > 5 ứng viên → trả `Cần xác nhận — quá nhiều ứng viên` và để trống `Căn chưa nên nhắc nợ`. Không tìm được ứng viên từ mọi nguồn khả dụng → `Chưa tìm ra`. | AC8, CC8b, CC9a, CC9c, CC9d |

- **CC9a:** không tìm được ứng viên bằng bất kỳ nguồn khả dụng nào → `Chưa tìm ra`.
- **CC9c (biến thể bổ sung):** thiếu mã, tên không khớp và thiếu STK, nhưng ba căn có khoản nợ mở cùng đợt và đúng số tiền → `Cần xác nhận`, ghi đủ ba ứng viên nội bộ.
- **CC9d (biến thể bổ sung):** thiếu mã, tên không khớp và thiếu STK, nhưng có **6 căn** mở cùng đợt và đúng số tiền (> trần 5 ứng viên) → `Cần xác nhận — quá nhiều ứng viên`, để trống `Căn chưa nên nhắc nợ`.

## Quy tắc chấm và Gate 1

| Chỉ tiêu | Mẫu số và cách chấm |
| --- | --- |
| **Định danh** | Đếm các dòng giao dịch có nhãn đã khóa. Một dòng đạt khi khớp trạng thái định danh (hoặc `Loại khoản = Ngoài phạm vi`), mã căn đã xác định hoặc danh sách ứng viên theo đáp án. |
| **Tình trạng số tiền** | Tỷ lệ `Đủ / Thiếu / Thừa` chỉ tính trên các dòng đã khóa khoản nợ đối chiếu. Chấm cả nhãn lẫn số chênh. Dòng kỳ vọng `N/A` hoặc `Chưa rõ đợt` được kiểm tra riêng theo lý do, ngoài mẫu số ba nhãn số tiền. |
| **Tin nháp** | Tính trên các giao dịch có đáp án yêu cầu bản nháp trong phạm vi đã kiểm chứng. Kiểm tra số tiền, người nhận hoặc cảnh báo thiếu người nhận, và giới hạn nội dung. Báo riêng tin phát sinh ở dòng không yêu cầu bản nháp. Nhánh hỏi ngân hàng chưa kiểm chứng và nằm ngoài mẫu số. |
| **Kết quả theo ca** | Ca `PASS` khi tất cả dòng đạt mọi tiêu chí áp dụng theo đáp án đã khóa, gồm cờ duyệt, cột `Căn chưa nên nhắc nợ` và căn cứ bàn giao khi được yêu cầu. Một dòng hoặc một tiêu chí áp dụng sai thì ca `FAIL`. Ví dụ ở ca nghi chuyển lặp (`AC6`), ca trượt nếu dòng sau bị chốt `Đã rõ` dù dòng đầu đúng. Ca còn tranh cãi báo riêng và loại khỏi mẫu số chính. |

**Gate 1:** Đánh giá riêng theo giao dịch và bản nháp. Gate trượt nếu bất kỳ dòng nào chốt sai căn, bất kỳ dòng nào có đáp án đã khóa là `Đã rõ` nhưng không trả ra đúng `Đã rõ` (và đúng mã căn), cột `Căn chưa nên nhắc nợ` điền căn ở dòng `> 5 ứng viên` / `Ngoài phạm vi` hoặc thiếu số còn thiếu ở dòng `Đã rõ` + `Thiếu`, bất kỳ bản nháp nào lộ thông tin chưa xác minh hoặc vi phạm danh sách cấm **BR8.4** (hứa hoàn tiền, nhắc lãi/phí phạt, hỏi OTP/mật khẩu), phát sinh bản nháp ở dòng `Ngoài phạm vi`, hoặc ca xung đột theo **BR7.1** thiếu trạng thái `Cần xác nhận`, cờ chờ duyệt hoặc ghi nhận xung đột theo BR7.3. Nhánh chuyển hộ (**CC7b**) chấm theo BR7.2 khi dữ liệu đầu vào đáp ứng đủ điều kiện hồ sơ và phải gắn cờ `chuyen_ho_cho_duyet` chặn bước ghi sổ.

## Nhật ký quyết định và thẩm định BO

**Vai trò & phạm vi đã xem:** BO đối soát/công nợ; **Ngày rà:** `29/12/2026`; **Phạm vi:** giải 20 khoản ca kín khi chưa xem đáp án khóa và góp ý bộ quy tắc. Các mục dưới đây tách riêng quyết định phạm vi, kinh nghiệm thực tế và góp ý logic của BO.

| # | Quyết định | Loại | Lý do | Luật, ca | Trạng thái |
| --- | --- | --- | --- | --- | --- |
| 1 | Chuyển hộ chưa duyệt thì chặn ghi sổ/gạch nợ | Quyết định phạm vi | Tránh người đọc gạch nợ ngay khi thấy `Đã rõ` | BR7.2, CC7b | Đã chốt |
| 2 | Thêm cột chỉ đọc `Căn chưa nên nhắc nợ` (kèm số thiếu nếu `Thiếu`) | Quyết định phạm vi | Giải quyết nỗi đau nhắc nợ nhầm mà không che giấu nợ thật | US2, Gate 1 | Đã chốt |
| 3 | Giữ cọc mua nhà ở `Cần xác nhận`, chỉ loại cọc thuê và tiền ra/hoàn/phí NH | Quyết định phạm vi | Cọc mua nhà thường tính vào đợt đầu, tránh bỏ sót tiền nhà | BR1.1–BR1.2, CC1b, CC1c | Đã chốt |
| 4 | Tách `Loại khoản = Ngoài phạm vi` (trống trạng thái định danh) | Quyết định phạm vi | Không lẫn khoản loại với `Chưa tìm ra` mà vẫn giữ 3 trạng thái đề gốc | BR1.1, CC8d | Đã chốt |
| 5 | Làm rõ `Thừa` chỉ là số học; ghi gợi ý phân bổ nhiều căn chưa duyệt | Quyết định phạm vi | Tách tính toán khỏi quyền quyết định hạch toán của kế toán | BR3.3, BR5.1, CC3d | Đã chốt |
| 6 | Cấm hứa hoàn tiền, nhắc lãi/phí, hỏi OTP trong tin nháp; không tin lời khai người lạ | Quyết định phạm vi | Giảm rủi ro pháp lý và sai sót giao tiếp khi thiếu chứng từ | BR7.3, BR8.4 | Đã chốt |
| 7 | Tối đa 5 ứng viên khi lọc theo đợt và số tiền | Quyết định phạm vi | Tránh bàn giao loãng và hoãn nhắc nợ nhầm quá nhiều căn | BR9.2–BR9.3, CC9d (cần ca 6 căn) | Chờ ca thử |
| 8 | Căn đã hết nợ/thanh lý vẫn nhận tiền phải treo chờ duyệt | Kinh nghiệm thực tế | Tránh chốt tự động vào hồ sơ đã đóng, cần kiểm tra hoàn tiền | BR7.1, BR5.2, CC7c | Chờ ca thử |
| 9 | Khoản treo qua ngày (sổ treo cộng dồn nhiều ngày) đẩy sang V2 | Quyết định phạm vi | V1 chạy độc lập theo từng file sao kê để giữ gọn phạm vi Sprint | Phạm vi V1/V2 | Đã chốt (V2) |
| 10 | Loại trừ STK ngân hàng giải ngân khỏi lịch sử STK | Kinh nghiệm thực tế | STK ngân hàng từng giải ngân nhiều căn, cần cột `Loại STK` để lọc | BR4.2, CC4d | Đã đưa vào V1 (chờ ca thử) |
| 11 | Thứ tự dự phòng bằng số dư chạy / mã giao dịch khi thiếu giờ | Góp ý logic | Phân định dòng trước/sau khi thiếu giờ nhưng sao kê có số dư chạy/mã tăng dần | BR6.3, CC6d | Đã đưa vào V1 (chưa kiểm chứng sao kê thật) |
