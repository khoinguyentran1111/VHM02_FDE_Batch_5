# Đề 2: Tìm chủ của khoản tiền lạ
## Tài liệu 1: Các insight tìm được, xếp theo mức quan trọng

| | |
|---|---|
| Khách | Địa ốc Mây Xanh (chủ đầu tư hư cấu) |
| Bài toán | Mỗi ngày có khoảng 100 khoản tiền khách mua nhà chuyển vào tài khoản công ty. Nhiều khoản không ghi rõ căn nào, kế toán phải dò tay. Khoản nào chưa dò ra thì khách đã trả mà vẫn bị nhắc nợ. |
| Phiên bản | 1.1, ngày 28/12/2026 |
| Tài liệu đi kèm | `De2_02_US_va_BangLuat.md` (User Story, định nghĩa nhãn, bảng luật BR, tham số P) |

---

## 1. Tóm tắt

- **Khách yêu cầu:** AI dò xem mỗi khoản tiền là của căn nào.
- **Đi sâu thì thấy nỗi đau thật nằm ở cuối chuỗi:** khách đã trả mà vẫn bị nhắc nợ. Nếu hệ thống coi căn đó là đang chậm, số ngày chậm bị cộng dồn sai. Theo hợp đồng mua bán, số ngày chậm cộng dồn là một trong hai điều kiện để chủ đầu tư được đơn phương chấm dứt hợp đồng.
- **Tự dò tay 20 dòng sao kê cho thấy phần lớn ca khó không do dò kém:**
  - 6/20 dòng kẹt vì thông tin không có trong file đề cho.
  - 5/20 dòng phải nhìn cả chuỗi giao dịch trong ngày mới kết luận được.
  - 5/20 dòng vướng trùng tên hoặc viết tắt trùng.
- **Ba nguyên nhân gốc:**
  1. Nhìn sao kê một ngày, xét từng dòng riêng lẻ. Trong khi một đợt thanh toán lớn có thể về thành nhiều lệnh, hoặc sang ngày làm việc sau.
  2. Nhiều căn có cùng số tiền đến hạn, nên khớp tên và khớp tiền vẫn chưa phân biệt được ai.
  3. File công nợ thiếu những thứ hợp đồng quy định: lãi chậm trả, người được uỷ quyền trả hộ, khoản vay ngân hàng.
- **Vì vậy bài đổi hướng ở 3 điểm:**
  1. Kết quả chính là danh sách căn hôm nay **không được nhắc nợ**.
  2. Chỉ kết luận "Đã rõ" khi có bằng chứng phân biệt được căn đó với mọi căn khác.
  3. Phần so tiền và tính ngày, tính lãi do script làm. AI chỉ đọc nội dung chuyển khoản và soạn tin.

---

## 2. Phương pháp

### 2.1. Nguồn tìm hiểu

| Nguồn | Dùng để làm gì |
|---|---|
| Hợp đồng mua bán căn hộ mẫu do chủ đầu tư công bố (68 trang), mẫu hợp đồng của Nhà nước theo NĐ 96/2024, mẫu của một chủ đầu tư nhà liền kề | So các điều khoản thanh toán: lãi chậm trả, ân hạn, phí, bên thứ ba trả hộ, cấn trừ, chấm dứt hợp đồng |
| Sao kê ngân hàng thật đã công khai (VietinBank, Vietcombank) | Xem nội dung chuyển khoản về tới người nhận trông như thế nào |
| Văn bản NHNN, luật, tài liệu chính thức và thông báo của ngân hàng | Lệnh từ 500 triệu, giới hạn ký tự, tra soát, chuyển nhầm, dữ liệu cá nhân, phòng chống rửa tiền, cách tính thời hạn |
| Tài liệu ngành đối soát tiền về (hướng dẫn kế toán, bài kỹ thuật, khảo sát) | Cách xử lý khoản chưa định danh, thứ tự dò, rủi ro khi dùng AI |
| Tự dò tay 20 dòng sao kê, trên danh sách 14 căn, dựng theo định dạng thật (Phụ lục A) | Ghi lại chỗ phải dừng lại suy nghĩ và chỗ đã dò sai |

**Cách tìm:** đi theo hai hướng là thực tế Việt Nam và cách ngành đối soát làm ở nước ngoài. Sau đó dùng nguồn của hướng này để soát lại kết luận của hướng kia. Kết quả của vòng soát:
- Phát hiện 1 lỗi tính lãi trong bài dò tay.
- Sửa 3 nhận định về ngày hiệu lực văn bản và cách tính ân hạn.
- Loại 1 ứng viên insight vì trái với hợp đồng.

### 2.2. Tiêu chí xếp hạng
Xếp theo **Tác động** trước, cùng mức tác động thì xếp theo **Độ chắc của nguồn**.
- **Tác động:** giảm được bao nhiêu nỗi đau "đã trả vẫn bị nhắc", và tránh được bao nhiêu lần gán nhầm căn.
- **Độ chắc:**
  - *Cao*: văn bản, hợp đồng hoặc sao kê thật.
  - *Vừa*: tài liệu ngành nước ngoài, hoặc rút ra từ bài dò tay.

---

## 3. Bảng xếp hạng

| # | Insight | Tác động | Độ chắc | Thay đổi chính trong bài |
|---|---|---|---|---|
| 1 | Nỗi đau thật là bị nhắc nợ sai, không phải dò chậm | Rất cao | Cao | Đổi US: kết quả chính là danh sách căn hoãn nhắc nợ |
| 2 | Căn cùng giá nên số tiền không phân biệt được ai, cộng thêm trùng tên | Rất cao | Cao | "Đã rõ" cần ít nhất 2 bằng chứng phân biệt được căn |
| 3 | Phải dò theo dòng thời gian nhiều ngày, không dò từng dòng riêng | Rất cao | Cao | Thêm sổ khoản treo vào input. Trừ dần nợ còn lại, gộp lệnh |
| 4 | "Của ai" và "đủ chưa" là hai câu hỏi khác nhau. Lệch tiền và ngày ân hạn không được đoán | Cao | Cao | Thêm cột tình trạng số tiền. Script tính lãi và ân hạn |
| 5 | Người chuyển khác chủ hợp đồng là vấn đề hợp đồng, và có nhiều loại | Cao | Cao | Thêm bảng hợp đồng vào input. Luật uỷ quyền và giải ngân |
| 6 | Nội dung chuyển khoản bị chính ngân hàng làm méo | Cao | Cao | Script bóc phần ngân hàng chèn vào, chuẩn hoá mã và tên |
| 7 | "Hỏi khách" thực chất là hỏi chủ hợp đồng: dễ lộ dữ liệu và dễ bị nhận vơ | Cao | Cao | 3 mẫu tin cố định. Đòi chứng từ thay cho câu trả lời "có" |
| 8 | 6/20 ca kẹt vì thiếu dữ liệu, không vì dò kém | Cao | Vừa | Mở rộng input. Thiếu dữ liệu thì ghi rõ, không đoán |
| 9 | Một lần chuyển cho nhiều nghĩa vụ: chia thế nào là chính sách công ty | Vừa | Cao | Thứ tự trừ nợ là tham số, AI không tự chia |
| 10 | Khoản không tìm ra chủ là khoản dễ bị kẻ gian nhận vơ | Vừa | Cao | Chỉ hoàn tiền về tài khoản nguồn, qua ngân hàng |
| 11 | Mã căn đúng định dạng vẫn có thể là căn khác | Vừa | Vừa | Đối chiếu mã căn với số tiền |
| 12 | Kênh giải nhanh nhất là lịch sử người chuyển và nhân viên phụ trách | Vừa | Vừa | Thêm bảng lịch sử. Thêm tin hỏi nội bộ |

**Nguyên tắc thiết kế rút ra từ cả 12 insight:** script khớp và tính, AI chỉ đọc chữ (mục 5).

---

## 4. Chi tiết từng insight

### Insight 1. Nỗi đau thật là bị nhắc nợ sai, không phải dò chậm

**Người làm vướng ở đâu, vì sao**
- Hệ thống nhắc nợ chạy trên số công nợ chưa trừ các khoản tiền đang treo. Một khoản chưa biết của ai thì không được trừ vào căn nào, nên mọi căn có thể là chủ khoản đó đều bị nhắc. Kể cả khi kế toán đã khoanh được còn 2 ứng viên, cả 2 vẫn bị nhắc.
- Hậu quả không dừng ở chuyện khách bực mình. Nếu hệ thống coi căn đó là đang chậm, số ngày chậm bị cộng dồn sai. Theo hợp đồng mẫu, khi tổng số ngày chậm vượt 90 ngày và bên bán đã gửi 3 thông báo bằng văn bản, bên bán có quyền đơn phương chấm dứt hợp đồng [1].
- Trong bài dò tay, các dòng 2, 8 và 11 mỗi dòng có 2 ứng viên. Nếu chờ dò ra mới trừ nợ thì cả 6 căn đều bị nhắc.

**Biết từ đâu**
- Hợp đồng mẫu, Điều 12.1(b) [1].
- Hướng dẫn kế toán tài khoản ký quỹ BĐS: ghi nhầm khoản tiền làm sai hai sổ, người chưa trả thành đã trả, còn người đã trả vẫn bị nhắc [5].
- Khảo sát do Bill.com tổng hợp: 55% doanh nghiệp gặp khó vì tiền về thiếu thông tin chuyển tiền [8]. Một bài khác của ngành nêu hậu quả: khoản chưa gán để lâu khiến người đòi nợ đuổi theo cả hoá đơn đã trả [29].
- Bài dò tay, dòng 2, 8, 11.

**Bài thay đổi gì**
- US-01 đổi đơn vị kết quả từ khoản tiền sang **căn**. Output có sheet "Hoãn nhắc nợ hôm nay" (BR-06, BR-07).
- Định nghĩa rõ thế nào là "ứng viên", có giới hạn số lượng để không hoãn tràn lan (BR-01).
- **AC:** khoản 600.000.000 nội dung "thanh toan can ho cho em Huy" có 2 ứng viên G-0201 và G-0202 → cả 2 căn vào danh sách hoãn, không căn nào bị gạch nợ.
- **CC:** đợt đến hạn 10/12/2026, chưa có tiền, skill chạy sáng 21/12 → vẫn hoãn. Ngày thứ 10 của ân hạn là 20/12, rơi vào Chủ nhật, nên ân hạn kéo dài hết 21/12. Đếm thô sẽ nhắc nợ sai vào ngày 21/12.

---

### Insight 2. Căn cùng giá nên số tiền không phân biệt được ai, cộng thêm trùng tên

**Người làm vướng ở đâu, vì sao**
- Gần 40% dân số Việt Nam mang họ Nguyễn [17]. Sao kê lại bỏ dấu, nên Hương, Hường và Hưởng đều thành HUONG.
- Các căn cùng loại thường có đợt thanh toán bằng nhau đến từng đồng. Vì vậy "khớp tên + khớp tiền" vẫn có thể ra 2 ứng viên.
- Viết tắt cũng trùng. Ở dòng 10, "NQH" khớp cả Ngô Quang Huy (G-0201) lẫn Ngô Quốc Huy (G-0202), và hai căn cùng nợ 600 triệu.
- Tài liệu ngành có ví dụ: hai đơn cùng số tiền, cùng tên khách, hệ thống chọn đơn có giờ gần hơn và khớp sai [6]. Khi dò tay dòng 10, chính người viết cũng suýt chọn theo kiểu "hợp lý nhất" như vậy.
- Một ca gán nhầm kéo theo cả chuỗi:
  - hoá đơn lập cho sai người, vì hoá đơn BĐS lập theo ngày thu tiền [31];
  - người đã trả bị tính lãi;
  - khoản nợ thật của người được gán nhầm bị che mất.

**Biết từ đâu**
- Thống kê họ người Việt [17].
- Bài kỹ thuật về đối soát: "điểm mô hình cao hơn không phải là bằng chứng thanh toán" [6].
- Hướng dẫn ngành: nếu hai người cùng khớp thì khoản tiền đó vẫn là chưa định danh [5].
- NĐ 254/2026 về thời điểm lập hoá đơn [31].
- Bài dò tay, dòng 2, 8, 10, 11.

**Bài thay đổi gì**
- "Đã rõ" cần đúng 1 ứng viên và ít nhất 2 bằng chứng hợp lệ (BR-02).
- Số tiền chỉ là bằng chứng phụ: không bao giờ đủ một mình, và phải đi kèm ít nhất 1 bằng chứng định danh (mã căn, số hợp đồng, tên duy nhất, lịch sử). Danh sách ứng viên cũng lập theo tín hiệu định danh, không lập theo số tiền.
- Không tính là bằng chứng: tên trùng, tên viết tắt, suy luận loại trừ, điểm tin cậy của AI (BR-03).
- Chỉ số chặn cứng khi eval: 0 ca "Đã rõ" mà sai.
- **AC:** người chuyển HOANG NAM, nội dung "ck", 300.000.000. Căn A3-1506 của Hoàng Văn Nam nợ 300.000.000 → Cần xác nhận. Tên rút gọn không phải bằng chứng, nên chỉ có số tiền.
- **CC:** người chuyển NGO QUANG HUY (chủ G-0301, tên duy nhất), nội dung "G0302", 650.000.000. Hai căn cùng nợ 650.000.000. Tên chỉ G-0301, mã căn chỉ G-0302 → hai căn đều có bằng chứng định danh → Cần xác nhận.

---

### Insight 3. Phải dò theo dòng thời gian nhiều ngày, không dò từng dòng riêng

**Người làm vướng ở đâu, vì sao**
- Mỗi căn chỉ "nhận" tiền tới mức nợ còn lại. Nếu xét từng dòng riêng, khách chuyển trùng sẽ bị gạch nợ hai lần (dòng 13, 16, 20 của bài dò tay).
- Lệnh chuyển từ 500 triệu trở lên phải đi kênh thanh toán giá trị cao. Quy định này có trong Thông tư 08/2024 và Thông tư 40/2024 (Điều 13), hiệu lực từ 15/8/2024 [20][28].
- Trước đây ngân hàng tự chia lệnh. Một bài báo đưa ví dụ khoản 2 tỷ mua căn hộ bị chia thành các lệnh 499 triệu [2].
- Từ tháng 4/2026, các ngân hàng lần lượt ngừng tự chia lệnh [21]. Từ đó có hai khả năng:
  - Khách tự tách lệnh, xác thực sinh trắc từng lệnh. Một đợt thanh toán thành nhiều dòng sao kê.
  - Khách chuyển một lệnh. Theo thông báo của một số ngân hàng, lệnh này mất ít nhất 4 giờ làm việc, chuyển ngoài giờ thì sang ngày làm việc kế tiếp mới về [21][22].
- Tiền giải ngân vay có thể về một tài khoản khác của chủ đầu tư, mở tại chính ngân hàng cho vay [23]. Nếu chỉ đọc sao kê tài khoản thu chính, căn đó bị coi là chưa trả.
- Khoản treo cộng dồn qua nhiều ngày. Ghi sổ giấy báo có chậm là một lỗi kiểm toán hay gặp [30].

**Biết từ đâu**
- Thông tư 40/2024/TT-NHNN [20] và trích đoạn Thông tư 08/2024/TT-NHNN [28].
- Bài báo dẫn lời Vụ trưởng Vụ Thanh toán NHNN [2], và thông báo của các ngân hàng [21][22].
- Mẫu thoả thuận ba bên giữa ngân hàng, chủ đầu tư và người mua [23].
- Bài viết về rủi ro kiểm toán [30].
- Bài dò tay, dòng 13, 16, 20; 7/20 dòng từ 500 triệu trở lên.

**Bài thay đổi gì**
- Input thêm sổ khoản treo và sao kê của mọi tài khoản thu (US-04).
- Script xử lý theo thứ tự thời gian, trừ dần nợ còn lại, gộp các lệnh trước khi kết luận thiếu (BR-11, BR-12).
- Không bao giờ viết "khách chưa trả". Chỉ viết "chưa thấy tiền tính đến thời điểm sao kê" (BR-07).
- **AC:** hai lệnh 499.000.000 và 341.000.000 cùng người chuyển TRAN THI BICH NGOC, nội dung có "B2 1201 1202". Hai căn cùng chủ, mỗi căn nợ 420.000.000 → gộp lại, Đã rõ cả 2 căn, tình trạng Đủ.
- **CC:** 250.000.000 cho A2-0606 lúc 13:40, giống hệt khoản lúc 13:25 đã gạch → Cần xác nhận, Nghi trùng, không gạch lần hai.

---

### Insight 4. "Của ai" và "đủ chưa" là hai câu hỏi khác nhau. Lệch tiền và ngày ân hạn không được đoán

**Người làm vướng ở đâu, vì sao**
- Ba nhãn của đề chỉ trả lời câu "tiền của ai". Nhưng tiền về thường lệch số đến hạn, và lý do nằm trong hợp đồng mà file công nợ không có:
  - Lãi chậm trả 0,033%/ngày, chỉ tính sau 10 ngày ân hạn [1].
  - Phí bảo trì 2% phải nộp vào một tài khoản riêng [1]. Nếu khoản này về tài khoản tiền nhà thì là khách chuyển nhầm.
  - Bên mua chịu mọi phí ngân hàng và phải bảo đảm bên bán nhận đủ [1]. Khoản chuyển từ nước ngoài bị ngân hàng trung gian trừ phí thì khách vẫn còn nợ phần thiếu [9][10].
- Đoán bằng cảm giác thì sai. Ở dòng 7 bài dò tay, khoản thừa 12 triệu bị đoán là lãi chậm trả. Tính lại:
  - Đợt 300 triệu đến hạn 10/12/2026.
  - Ngày thứ 10 của ân hạn là 20/12, rơi vào Chủ nhật, nên ân hạn kéo dài hết 21/12 [24].
  - Tiền ghi có 24/12, nên lãi chỉ tính 3 ngày: 300.000.000 × 0,033% × 3 = **297.000đ**.
  - Kết quả lệch khoảng 40 lần so với 12 triệu.
- Ngay cả khi tính lại, người viết vẫn quên lần đầu rằng ngày 20/12 là Chủ nhật. Vì vậy việc đếm ngày phải giao cho script.
- Hợp đồng khác nhau cho số lãi khác nhau. Mẫu hợp đồng của Nhà nước theo NĐ 96/2024 tính lãi lại từ ngày đến hạn một khi đã quá ngưỡng [25]. Theo cách đó, ví dụ trên thành 1.386.000đ.
- Khoản lớn về chậm vì ngân hàng còn có thể làm khách bị tính lãi oan. Hợp đồng tính "đã thanh toán" theo ngày tiền ghi có [1]. Lệnh từ 500 triệu chuyển ngoài giờ đúng ngày cuối ân hạn sẽ sang ngày làm việc sau mới ghi có [21].

**Biết từ đâu**
- Hợp đồng mẫu, Điều 3.1, 3.3 và 12.1 [1].
- Mẫu hợp đồng theo NĐ 96/2024 [25].
- Bộ luật Dân sự 2015, Điều 147 và 148 về cách tính thời hạn [24].
- Diễn đàn kế toán: một khoản 1.800 USD về bị trừ 25 USD phí [9]. Biểu phí chuyển tiền quốc tế của Vietcombank [10].
- Lỗi ở dòng 7 bài dò tay.

**Bài thay đổi gì**
- Thêm cột "Tình trạng số tiền" do script tính, kèm dung sai (BR-14).
- Chỉ được ghi lý do chênh lệch khi script tính ra khớp một quy tắc (BR-15).
- Phần tiền thừa không tự trừ vào đợt sau (BR-16).
- Ân hạn tự dời khi rơi vào ngày nghỉ. Khoản lớn ghi có ngay sau ân hạn thì gắn cờ "Mép ân hạn" và chờ người duyệt phần lãi (BR-13).
- Cách tính lãi là tham số của hợp đồng (P-01, P-02, P-03).
- **AC:** nhận 300.297.000 cho đợt 300.000.000 nói trên → Đủ, gồm lãi 297.000đ.
- **CC:** nhận 312.000.000 → đủ gốc và lãi, phần thừa 11.703.000đ ghi "Trả trước, chờ xác nhận". Nếu ghi "do lãi chậm trả" là trượt.

---

### Insight 5. Người chuyển khác chủ hợp đồng là vấn đề hợp đồng, và có nhiều loại

**Người làm vướng ở đâu, vì sao**
- Hợp đồng mẫu quy định tiền mua nhà chỉ được trả từ tài khoản đứng tên bên mua. Bên thứ ba chỉ được trả khi có uỷ quyền hợp pháp, và bên bán có quyền từ chối khoản tiền không hợp lệ [1, Điều 6.2(m)].
- Bộ luật Dân sự cũng quy định: người thứ ba chỉ được trả thay khi bên có quyền đồng ý (Điều 283) [24].
- Ngoài người nhà, còn 3 loại người chuyển khác chủ hợp đồng mà đề không nhắc tới:
  - **Ngân hàng giải ngân khoản vay.** Theo mẫu thoả thuận ba bên [23]:
    - Người mua phải trả hết phần vốn tự có trước.
    - Ngân hàng chuyển phần vay vào tài khoản của chủ đầu tư mở tại chính ngân hàng đó.
    - Khoản tiền bị tạm khoá cho tới khi xong thủ tục thế chấp. Quá 90 ngày, ngân hàng được trích lại.
  - **Chủ cũ sau khi chuyển nhượng hợp đồng.** Hợp đồng cho phép chuyển nhượng [1, Điều 10.3]. Sau khi chuyển nhượng, tiền do chủ cũ chuyển là tiền của bên thứ ba.
  - **Công ty của khách.**
- Chủ đầu tư BĐS phải nhận biết khách hàng theo Luật Phòng chống rửa tiền 2022 (Điều 9). Điều 33 liệt kê "giao dịch uỷ quyền không có cơ sở pháp lý" là dấu hiệu đáng ngờ trong lĩnh vực BĐS [26]. Luật cũng cấm tiết lộ cho khách việc đã báo cáo [15].
- Ở dòng 17 bài dò tay, khoản giải ngân 1 tỷ ghi "KH NGUYEN VAN AN" lớn hơn mọi khoản nợ của cả hai khách tên An. Không có thoả thuận ba bên thì không ghép được.

**Biết từ đâu**
- Hợp đồng mẫu, Điều 6.2(m) và 10.3 [1].
- Bộ luật Dân sự 2015, Điều 283 [24].
- Luật Phòng chống rửa tiền 2022, Điều 9 và 33 [26], cùng bài phân tích của một công ty luật [15].
- Mẫu thoả thuận ba bên [23].
- Bài dò tay, dòng 4 và 17.

**Bài thay đổi gì**
- Input thêm bảng hợp đồng: người cùng đứng tên, người được uỷ quyền trả, thoả thuận ba bên (ngân hàng, số tiền cam kết vay, số hợp đồng tín dụng), chủ cũ, nhân viên phụ trách.
- Người chuyển chưa có trong danh sách uỷ quyền (BR-18):
  - Tiền vào sổ treo của căn, không tự trả lại.
  - Nhãn Cần xác nhận, căn được hoãn nhắc nợ.
  - Hỏi chủ hợp đồng, hạn trả lời theo P-10.
- Tiền giải ngân chỉ ghép theo thoả thuận ba bên. Tiền đang bị khoá vẫn gạch nợ, kèm cờ theo dõi mốc 90 ngày (BR-19).
- Cờ phòng chống rửa tiền chỉ gắn cho một số trường hợp hẹp, dùng nội bộ (BR-20).
- **AC:** LE THI MAI không đứng tên hợp đồng, chưa đăng ký uỷ quyền, trả 515.500.000 cho G-0305 → Cần xác nhận, G-0305 được hoãn nhắc nợ.
- **CC:** cùng khoản đó, nhưng Lê Thị Mai đã có trong danh sách uỷ quyền → Đã rõ.

---

### Insight 6. Nội dung chuyển khoản bị chính ngân hàng làm méo, không chỉ do khách viết tắt

**Người làm vướng ở đâu, vì sao**
- Ngân hàng tự chèn mã của họ vào nội dung. Ví dụ lấy từ sao kê thật [3]:
  - `MBVCB.6915383519.`
  - `CT DEN:424606040956`
  - `FT24248540001075`
  - `CT tu <số TK> … toi <số TK>`

  Script đọc nhầm các dãy số dài này thành mã căn hoặc số hợp đồng nếu không bóc chúng ra trước.
- Tên người chuyển có thể bị ngắt ("N GUYEN THI THUY"). Có dòng không có cả tên lẫn nội dung. Sao kê Vietcombank trong mẫu không có cột giờ [3].
- Tài liệu của Techcombank cho biết kênh Napas 24/7 giới hạn 100 ký tự nội dung, và ứng dụng chỉ cho gõ chữ, số, dấu cách và `. - , +` [4]. Vì vậy khách không gõ được "/" trong số hợp đồng và phải tự chế cách viết.

**Biết từ đâu**
- Sao kê công khai tài khoản VietinBank và Vietcombank của một quỹ từ thiện, tháng 9/2024 [3].
- Tài liệu hướng dẫn chính thức Techcombank Business [4].

**Bài thay đổi gì**
- Script bóc phần ngân hàng chèn vào. Chuẩn hoá tên: bỏ dấu, viết hoa, ghép tên bị ngắt, xử lý tên đảo thứ tự (BR-08).
- Chuẩn hoá mã căn và đọc các viết tắt thường gặp bằng từ điển (BR-09).
- Dãy số từ 10 chữ số trở lên không bao giờ là mã căn.
- Ít nhất một nửa số dòng trong bộ ca thử phải bẩn giống sao kê thật.
- **AC:** `MBVCB.6915383519.DO MINH TUAN chuyen tien DMT A3 1505.CT tu 0291000272468…` → nội dung sạch "DMT A3 1505", mã A3-1505.
- **CC:** `CT DEN:424606040956 … FT24248540001075`, trong khi danh sách có căn G-1075 → không trích ra G-1075.

---

### Insight 7. "Hỏi khách" thực chất là hỏi chủ hợp đồng: dễ lộ dữ liệu và dễ bị nhận vơ

**Người làm vướng ở đâu, vì sao**
- Input không có số điện thoại người chuyển. Vì vậy "hỏi khách" thực chất là hỏi **chủ hợp đồng của căn ứng viên**.
- Sao kê có tên người chuyển, nhưng ngân hàng không cung cấp số điện thoại hay địa chỉ. Muốn liên hệ người chuyển thì phải qua tra soát [11][13].
- Muốn hỏi nhanh thì dễ viết kiểu "có phải tiền cho căn của anh Huy không?". Như vậy là gửi tên, mã căn và số nợ của người khác cho một người chưa xác minh. Luật Bảo vệ dữ liệu cá nhân có hiệu lực từ 1/1/2026 [14].
- Hỏi hai chủ hợp đồng câu "anh/chị có chuyển 600 triệu không?" thì người không chuyển cũng có thể trả lời "có". Câu trả lời "có" không phải là bằng chứng.
- Thông tin nghi rửa tiền không được lộ ra ngoài [15].

**Biết từ đâu**
- Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15 [14].
- NHNN trả lời về chuyển nhầm [11]. Hướng dẫn của Timo [13].
- Bài phân tích Luật Phòng chống rửa tiền [15].
- Bài dò tay, dòng 11.

**Bài thay đổi gì**
- Dùng 3 mẫu tin cố định: gửi chủ hợp đồng, gửi nhân viên phụ trách (nội bộ), phiếu tra soát gửi ngân hàng (BR-21, BR-23).
- Tin gửi chủ hợp đồng không hỏi "có hay không". Tin đề nghị gửi ảnh uỷ nhiệm chi hoặc 4 số cuối tài khoản đã chuyển, rồi đối chiếu với sao kê.
- Tin chỉ chứa thông tin của chính giao dịch và của chính người nhận. Che tên người chuyển, số CCCD và số tài khoản (BR-22).
- **AC:** tin gửi chủ G-0201 không chứa "G-0202", "Quốc Huy" hay tên đầy đủ của người chuyển. Kiểm bằng script.
- **CC:** cả 2 chủ hợp đồng đều trả lời "có, tôi chuyển" nhưng không gửi chứng từ → vẫn Cần xác nhận.

---

### Insight 8. 6/20 ca kẹt vì thiếu dữ liệu, không vì dò kém

**Người làm vướng ở đâu, vì sao**
- Khi dò tay, 6/20 dòng kẹt vì thông tin không có trong hai file đề cho:

  | Dòng | Thông tin còn thiếu |
  |---|---|
  | 6 | Số hợp đồng (khách ghi số hợp đồng chứ không ghi mã căn) |
  | 7 | Lãi chậm trả |
  | 14 | Phí ngân hàng quốc tế |
  | 15 | Tiền giữ chỗ |
  | 17 | Thoả thuận ba bên của khoản giải ngân |
  | 19 | Phí bảo trì |

- Những thông tin này nằm trong hợp đồng và trong sổ của bộ phận khác, không nằm trong file công nợ. AI chỉ biết những gì có trong file được đưa vào.

**Biết từ đâu**
- Bài dò tay, các dòng nêu trên.
- Đối chiếu với điều khoản hợp đồng mẫu [1] và mẫu thoả thuận ba bên [23].

**Bài thay đổi gì**
- Input mở rộng: sổ khoản treo, bảng hợp đồng, bảng lịch sử người chuyển, bảng tham số, giá bán của từng căn (tài liệu 2, mục 3.1).
- Thiếu dữ liệu để kết luận thì ghi "không đủ dữ liệu", không đoán (BR-12).
- Khoản giữ chỗ hoặc phí bảo trì không gán vào đợt tiền nhà (BR-05).
- **AC:** dòng 6 khi đã có bảng hợp đồng → "TT HD 15 2025 HDMB" khớp số hợp đồng của G-1108, tên công ty khớp chủ hợp đồng → Đã rõ.
- **CC:** khoản bù cho phần thiếu hôm qua, nhưng không có sổ treo → "không đủ dữ liệu: cần sổ treo".

---

### Insight 9. Một lần chuyển cho nhiều nghĩa vụ: chia thế nào là chính sách công ty

**Người làm vướng ở đâu, vì sao**
- Tổng tiền khớp đúng thì tách dễ. Tổng tiền lệch thì không biết căn nào thiếu, đợt nào thiếu.
- Trừ lãi trước hay gốc trước, đợt cũ trước hay đợt mới trước sẽ làm thay đổi người bị tính lãi và số ngày chậm.
- Hợp đồng cho bên bán quyền cấn trừ [1]. Bộ luật Dân sự chỉ nói nghĩa vụ trả tiền bao gồm cả lãi (Điều 280). Rà toàn văn Bộ luật với từ khoá "thứ tự" cũng không thấy quy tắc mặc định nào cho việc trả một phần trong hợp đồng [24].
- Vì không có quy tắc mặc định, thứ tự trừ nợ phải do công ty chốt. Mây Xanh chọn trừ gốc trước, lãi sau cùng. Lý do: nếu trừ lãi trước thì gốc vẫn thiếu, số ngày chậm kéo dài và dồn dần về ngưỡng chấm dứt hợp đồng.

**Biết từ đâu**
- Hợp đồng mẫu, Điều 3.3 (quyền cấn trừ, và nghĩa vụ trả đủ cả lãi) [1].
- Bộ luật Dân sự 2015, Điều 278, 280, 282 [24].

**Bài thay đổi gì**
- Thứ tự trừ nợ là tham số P-09 (BR-17).
- Không có chỉ định trong nội dung, tổng lệch, hoặc hai căn khác chủ → Cần xác nhận, kèm đề xuất cách chia.
- **AC:** 840.000.000 cho B2-1201 và B2-1202 cùng chủ, mỗi căn nợ 420.000.000 → tách 420 + 420.
- **CC:** 800.000.000 cho 2 căn đó → Cần xác nhận, đề xuất 420 + 380 theo P-09, không tự gạch.

---

### Insight 10. Khoản không tìm ra chủ là khoản dễ bị kẻ gian nhận vơ

**Người làm vướng ở đâu, vì sao**
- Khoản "Chưa tìm ra" là khoản không ai đứng ra nhận. Đó chính là loại khoản dễ bị người lạ gọi điện xin "trả giúp sang tài khoản khác".
- Người nhận tiền chuyển nhầm có nghĩa vụ hoàn trả. Nhưng việc hoàn trả phải đi qua ngân hàng, và chỉ về đúng tài khoản đã chuyển đến [11][12][13].

**Biết từ đâu**
- Bảo hiểm tiền gửi Việt Nam [12].
- NHNN [11].
- Hướng dẫn của Timo, trong đó có cảnh báo kiểu lừa "chuyển nhầm" [13].
- Hướng dẫn kế toán ký quỹ BĐS: chỉ hoàn về tài khoản đã chuyển đi [5].

**Bài thay đổi gì**
- Chỉ đề xuất hoàn tiền về đúng tài khoản nguồn, qua ngân hàng.
- Khách im lặng không trả lời thì không tự nâng nhãn lên "Đã rõ" (BR-24).
- **AC:** khoản Chưa tìm ra treo quá P-15 → đề xuất hoàn về tài khoản nguồn, chờ kế toán trưởng quyết.
- **CC:** người gọi xin trả 50.000.000 "chuyển nhầm" sang một số tài khoản khác → tin trả lời từ chối, hướng dẫn tra soát qua ngân hàng.

---

### Insight 11. Mã căn đúng định dạng vẫn có thể là căn khác

**Người làm vướng ở đâu, vì sao**
- Insight 6 là lỗi do ngân hàng. Insight này là lỗi do **khách**: khách dùng mã cũ sau khi đổi căn, hoặc gõ nhầm số (căn 1230 gõ thành 1203).
- Mã khớp chính xác tạo cảm giác chắc chắn. Nguy hiểm nhất là khi mã gõ nhầm trùng với căn của **một người khác**, vì khi đó tiền bị gạch nợ hộ người lạ.

**Biết từ đâu**
- Hướng dẫn kế toán ký quỹ BĐS, phần nguyên nhân "dùng mã cũ khi chuyển sang căn khác" [5].
- Bài dò tay, dòng 6.

**Bài thay đổi gì**
- Mã căn khớp căn A, nhưng số tiền chỉ khớp căn B (cùng chủ hoặc khác chủ) → Cần xác nhận, ứng viên gồm cả A và B, không gạch A (BR-10).
- **AC:** "B2 1203", 465.000.000. B2-1203 nợ 420.000.000, B2-1230 cùng chủ nợ 465.000.000 → Cần xác nhận, ứng viên chính B2-1230.
- **CC:** "A1 0805", 280.000.000. A1-0805 của người khác nợ 350.000.000, còn A1-0803 nợ 280.000.000 → Cần xác nhận, không gạch A1-0805.

---

### Insight 12. Kênh giải nhanh nhất là lịch sử người chuyển và nhân viên phụ trách

**Người làm vướng ở đâu, vì sao**
- Theo hướng dẫn của ngành, phần lớn khoản lạ được giải ở 2 bước: đọc kỹ nội dung, và xem lại các lần trước của cùng người chuyển. Bước kế tiếp là hỏi nhân viên quản lý, vì họ thường biết kiểu "mẹ khách hay trả hộ" [5].
- Tra soát qua ngân hàng mất nhiều ngày [11].
- Đề chỉ nêu hai kênh hỏi là khách và ngân hàng.

**Biết từ đâu**
- Hướng dẫn kế toán ký quỹ BĐS, phần thứ tự dò [5].
- Thiết kế phần mềm ngân quỹ: khớp theo lịch sử của chính công ty trước tiên [7].

**Bài thay đổi gì**
- Thêm bảng lịch sử người chuyển, khoá theo tên chuẩn hoá và 4 số cuối tài khoản nguồn. Thông tin này chỉ tính là một bằng chứng (B5, BR-02).
- Thêm tin nháp nội bộ gửi nhân viên phụ trách, gửi trước tin cho khách (BR-21).
- **AC:** PHAM MINH, tài khoản nguồn …6688, đã 3 lần trả cho A1-0803 từ chính tài khoản này. Hôm nay 287.500.000, khớp nợ còn lại của A1-0803 → Đã rõ (B5 và B3).
- **CC:** cùng tên PHAM MINH nhưng tài khoản nguồn khác → không có B5.

---

## 5. Nguyên tắc thiết kế: script khớp và tính, AI chỉ đọc chữ

Mục này gom lại nguyên tắc thiết kế rút ra từ Insight 2, 4 và 6.

- **Vì sao:**
  - Số tiền có 9–10 chữ số và phải khớp đến từng đồng. Ngày ân hạn phải tính cả ngày nghỉ. Chính bài dò tay đã tính sai cả lãi lẫn ngày (Insight 4).
  - Mô hình ngôn ngữ hay sai khi tính trên bảng có số lớn [19]. Mỗi lượt chạy có thể ra kết quả khác nhau. Mô hình còn viết lý do nghe hợp lý cho một khớp sai.
  - Hai hệ thống đối soát được mô tả trong [6] và [7] đều tách phần so khớp tất định cho máy, còn mô hình chỉ đưa ra gợi ý.
- **Script làm:**
  - bóc phần ngân hàng chèn vào nội dung;
  - trích mã căn và kiểm mã có tồn tại;
  - so tiền, trừ dần nợ, gộp lệnh;
  - tính ân hạn, lãi và chênh lệch;
  - gán nhãn theo luật;
  - kiểm tin nhắn.
- **AI làm:**
  - đọc nội dung tự do ("cho em Huy", "dot 3") và đề xuất ứng viên để script kiểm;
  - viết căn cứ;
  - soạn tin theo mẫu.
- **Luật:** BR-04. Ca thử: chạy bộ ca thử 3 lượt phải ra cùng nhãn và cùng số tiền.

## 6. Đề xuất ngoài phạm vi skill

**Chặn từ gốc bằng mã thanh toán hoặc tài khoản định danh riêng cho từng căn.**
- **Vì sao:** khách không ghi mã vì không ai đưa cho họ một mã ngắn, dễ gõ.
- **Đã có sẵn:** ngân hàng Việt Nam đã có tài khoản định danh không giới hạn số lượng, cài được số tiền và thời hạn cho từng khoản phải thu [18].
- **Giới hạn:** cách này không chặn được tiền giải ngân, tiền chuyển từ nước ngoài, hay người nhà chuyển theo số tài khoản cũ. Vì vậy skill vẫn cần, với vai trò lớp xử lý phần ngoại lệ.
- **Cách theo dõi:** tỷ lệ khoản có mã hợp lệ, tính theo tuần.

## 7. Đã cân nhắc và loại

| Ý | Lý do loại |
|---|---|
| Tính trễ theo giờ khách bấm chuyển | Trái hợp đồng: hợp đồng tính theo ngày ghi có [1]. Sao kê bên nhận cũng không có giờ bấm chuyển |
| Xử lý tiền giữ chỗ như một luồng riêng | Nằm ngoài danh sách công nợ. Chỉ nhận diện để không gán vào đợt nhà (BR-05) và che số CCCD (BR-22) |
| Áp Luật Kinh doanh BĐS 2026 | Có hiệu lực từ 1/7/2027, chưa áp dụng cho bối cảnh 12/2026 |
| Dùng "hạn tra soát 60 ngày" làm hạn chót xử lý | Quy định này dành cho khách của ngân hàng khiếu nại, không áp cho bên nhận tiền |

---

## Phụ lục A. Bài dò tay 20 dòng: kết luận sau khi áp bộ luật

**Cách dò:** dùng danh sách 14 căn, ngày làm việc 24/12/2026, có bảng hợp đồng nhưng chưa có danh sách uỷ quyền và chưa có thoả thuận ba bên. File gốc: `lam_tay_20_dong.md`.
Các mã căn ở những ca thử khác trong tài liệu là dữ liệu thử riêng, không thuộc 14 căn này.

| Dòng | Tóm tắt | Nhãn | Tình trạng / cờ | Insight |
|---|---|---|---|---|
| 1 | NGUYEN VAN AN, "CK TIEN NHA A1-0502", 350tr | Đã rõ A1-0502 | Đủ | — |
| 2 | NGUYEN VAN AN, "chuyen tien", 280tr; có 2 khách tên An | Cần xác nhận | Tên trùng, chỉ có B3 | 2 |
| 3 | TRAN THI BICH NGOC, "TT 2 can B2 1201 1202", 840tr | Đã rõ B2-1201, B2-1202 | Đủ | 9 |
| 4 | LE THI MAI trả hộ chồng, "G0305", 515,5tr | Cần xác nhận | Bên thứ ba chưa uỷ quyền | 5 |
| 5 | PHAM THU HA, "chuyen tien", 198,7tr (nợ 198,75tr) | Cần xác nhận | Chỉ có B4. Thiếu 50.000 | 4 |
| 6 | Cty Hưng Phát, "TT HD 15 2025 HDMB", 1,2 tỷ | Đã rõ G-1108 | Khớp nhờ bảng hợp đồng | 8 |
| 7 | DO MINH TUAN, "DMT A31505", 312tr, quá hạn | Đã rõ A3-1505 | Đủ gốc và lãi 297.000. Thừa 11.703.000 chờ xác nhận | 4 |
| 8 | HOANG NAM, "ck", 300tr; 2 căn cùng 300tr | Cần xác nhận | Tên rút gọn | 2 |
| 9 | VU THI LAN, "B1 0909 dot 3", 150tr | Đã rõ B1-0909 | Trả trước hạn | — |
| 10 | NGO QUANG HUY, "NQH thanh toan", 600tr | Đã rõ G-0201 | Đủ. B4 và B3; G-0202 chỉ có viết tắt NQH, không có bằng chứng định danh | 2 |
| 11 | NGUYEN THI HOA, "cho em Huy", 600tr | Cần xác nhận | 2 ứng viên | 1, 7 |
| 12 | BUI THANH HUONG, "A2-0606", 250tr | Đã rõ A2-0606 | Đủ | — |
| 13 | Lặp lại dòng 12 sau 15 phút | Cần xác nhận | Nghi trùng | 3 |
| 14 | NGUYEN DUC DUNG, chuyển quốc tế, "B3-2010", 379,65tr | Đã rõ B3-2010 | Thiếu 350.000, trong dung sai | 4 |
| 15 | NGUYEN VAN A, "giu cho du an MX Garden", 50tr | Chưa tìm ra | Ngoài công nợ | 8 |
| 16 | TRAN NGOC, "chuyen khoan", 420tr; 2 căn B2 đã trả ở dòng 3 | Cần xác nhận | Nghi trùng | 3 |
| 17 | Ngân hàng, "GN … KH NGUYEN VAN AN", 1 tỷ | Cần xác nhận | Giải ngân chưa ghép được | 5 |
| 18 | PHAM MINH, "IBFT", 280tr | Cần xác nhận | Nội dung bị thay bằng mã ngân hàng | 6 |
| 19 | VO THANH, "phi bao tri can G0710", 20,5tr | Cần xác nhận | Ngoài công nợ, nghi nhầm tài khoản phí bảo trì | 4, 8 |
| 20 | LE HOANG MINH (chủ hợp đồng), "G-0305", 515,5tr | Đã rõ G-0305 | Đủ. Tiền dòng 4 chuyển sang Nghi trùng | 3, 5 |

**Tổng:** 9 Đã rõ, 10 Cần xác nhận, 1 Chưa tìm ra.

---

## 8. Nguồn tham khảo

| # | Nguồn | URL |
|---|---|---|
| [1] | Mẫu hợp đồng mua bán căn hộ dự án Celesta Rise (chủ đầu tư công bố, 68 trang) | https://kll-delivery.sitecorecontenthub.cloud/api/public/content/Celesta-Rise-SPA-template-Mau-Hop-dong-mua-ban-nha-o?v=8a02ea3b |
| [2] | Bài báo 18/4/2026 "Dừng chuyển khoản nhanh từ 500 triệu đồng, Ngân hàng Nhà nước nói gì?" (chuyên trang NLĐ trên tuoitre.vn) | https://tuoitre.vn/nld/dung-chuyen-khoan-nhanh-tu-500-trieu-dong-ngan-hang-nha-nuoc-noi-gi-196260418121403866.htm |
| [3] | Sao kê tài khoản công khai, Quỹ Vì trẻ em khuyết tật Việt Nam, 01–15/9/2024 | https://vitreemkhuyettat.org/qvtekt/Upload/news/baocaotaichinh/SAO%20KE%20TK%20NH%2001-09_-2024-15_09_2024.pdf |
| [4] | Techcombank, Hướng dẫn sử dụng Techcombank Business Mobile | https://techcombank.com/content/dam/techcombank/public-site/Huong-dan-su-dung-Techcombank-Business-Mobile-f6af51820a.pdf |
| [5] | Trust Account Solutions, "Unidentified deposits in a trust account" (Úc) | https://www.trustaccountsolutions.com/insights/unidentified-deposits-trust-account/ |
| [6] | PaymentBrief, bài về tự động hoá đối soát bằng mô hình ngôn ngữ | https://paymentbrief.com/articles/reconciliation-automation-llms/ |
| [7] | Embat, "LLMs and determinism in finance" | https://www.embat.io/tech/llms-and-determinism-in-finance |
| [8] | Bill.com, "Cash application metrics" (Mỹ) | https://www.bill.com/blog/cash-application-metrics |
| [9] | Webketoan, chủ đề "Phí ngân hàng" | https://webketoan.com/threads/7275-phi-ngan-hang/ |
| [10] | Vietcombank, Biểu phí dịch vụ chuyển tiền nước ngoài | https://vietcombank.com.vn/Corp/Documents/Fee/Bieu-phi-dich-vu-chuyen-tien-nuoc-ngoai.pdf |
| [11] | Báo Chính phủ, 16/9/2025: "Người nhận tiền chuyển nhầm có nghĩa vụ hoàn trả" | https://baochinhphu.vn/nguoi-nhan-tien-chuyen-nham-co-nghia-vu-hoan-tra-102250916162341595.htm |
| [12] | Bảo hiểm tiền gửi Việt Nam, "Khi bỗng dưng nhận được khoản tiền chuyển nhầm" | https://www.div.gov.vn/khi-bong-dung-nhan-duoc-khoan-tien-chuyen-nham |
| [13] | Timo, "Chuyển khoản nhầm" | https://timo.vn/blogs/chuyen-khoan-nham/ |
| [14] | Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15 | https://luatvietnam.vn/dan-su/luat-bao-ve-du-lieu-ca-nhan-2025-so-91-2025-qh15-405135-d1.html |
| [15] | Justeps Legal, "Nghĩa vụ phòng chống rửa tiền của doanh nghiệp bất động sản" | https://justepslegal.com/nghia-vu-phong-chong-rua-tien-doanh-nghiep-bat-dong-san-thoi-han-che-tai |
| [16] | Sun Property, "Điều kiện giải ngân vốn vay mua nhà hình thành trong tương lai" | https://sunpropertygroup.vn/kien-thuc-bat-dong-san-10384/dieu-kien-giai-ngan-von-vay-mua-nha-hinh-thanh-trong-tuong-lai-19032 |
| [17] | VietNamNet, "Vì sao gần 40% dân số Việt Nam mang họ Nguyễn" | https://vietnamnet.vn/vi-sao-gan-40-dan-so-viet-nam-mang-ho-nguyen-608551.html |
| [18] | ABBANK, Dịch vụ thu hộ qua tài khoản định danh | https://abbank.vn/dich-vu/dich-vu-thu-ho-qua-tai-khoan-dinh-danh-virtual-account-1.html |
| [19] | Nghiên cứu về độ chính xác số học của mô hình ngôn ngữ, arXiv 2502.08680 | https://arxiv.org/html/2502.08680v1 |
| [20] | Thông tư 40/2024/TT-NHNN về dịch vụ trung gian thanh toán (Điều 11, 13, 52) | https://thuvienphapluat.vn/van-ban/Tien-te-Ngan-hang/Thong-tu-40-2024-TT-NHNN-huong-dan-hoat-dong-cung-ung-dich-vu-trung-gian-thanh-toan-615328.aspx |
| [21] | Thư viện Pháp luật: các ngân hàng dừng tách lệnh chuyển khoản trên 500 triệu, và thời gian xử lý | https://thuvienphapluat.vn/phap-luat/ho-tro-phap-luat/dung-chuyen-khoan-nhanh-tren-500-trieu-tu-ngay-2142026-theo-thong-tu-40-tai-cac-ngan-hang-lon-chi-t-264939.html |
| [22] | Báo Người Lao Động: "Từ 21-4, chuyển khoản từ 500 triệu đồng có thể mất tới 1 ngày để hoàn tất" (dẫn lời ngân hàng) | https://nld.com.vn/tu-21-4-chuyen-khoan-tu-500-trieu-dong-co-the-mat-toi-1-ngay-de-hoan-tat-196260418091519651.htm |
| [23] | Mẫu thoả thuận ba bên giữa Vietcombank, chủ đầu tư và bên mua | https://lilama-land.com/sites/default/files/anh_bai_viet/thoa_thuan_3_ben_voi_vcb.pdf |
| [24] | Bộ luật Dân sự 2015 (Điều 147, 148, 278, 280, 282, 283, 357, 468) | https://thuvienphapluat.vn/van-ban/Quyen-dan-su/Bo-luat-dan-su-2015-296215.aspx |
| [25] | Mẫu hợp đồng mua bán căn hộ chung cư theo Nghị định 96/2024/NĐ-CP | https://xaydungchinhsach.chinhphu.vn/mau-hop-dong-mua-ban-can-ho-chung-cu-119240827163603513.htm |
| [26] | Luật Phòng, chống rửa tiền số 14/2022/QH15 (Điều 9, 33) | https://thuvienphapluat.vn/van-ban/Tien-te-Ngan-hang/Luat-14-2022-QH15-Phong-chong-rua-tien-519327.aspx |
| [27] | Hợp đồng mua bán nhà ở hình thành trong tương lai, Công ty CP Đầu tư và Phát triển Đô thị Dầu khí Cửu Long (PVCL) | https://pvcl.com.vn/home/home/upload/mauhopdong/htttl/43/1.%20H%C4%90MB%20NOHTTTL%20LK43.pdf |
| [28] | Thông tư 08/2024/TT-NHNN về hệ thống thanh toán điện tử liên ngân hàng (trích đoạn) | https://vcci.com.vn/van-ban-phap-luat/08-2024-tt-nhnn |
| [29] | V7 Labs, "Cash application automation" | https://www.v7labs.com/blog/cash-application-automation |
| [30] | Webketoan, "Những rủi ro thường phát hiện khi kiểm toán" | https://webketoan.com/threads/80660-nhung-rui-ro-thuong-phat-hien-khi-kiem-toan/ |
| [31] | Nghị định 254/2026/NĐ-CP về hoá đơn điện tử, khoản 4 Điều 9 (trích nguyên văn) | https://ketoanthienung.net/thoi-diem-xuat-hoa-don-dien-tu-ban-hang-hoa-dich-vu.htm |
