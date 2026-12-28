# Đề 2: Tìm chủ của khoản tiền lạ
## Tài liệu 2: User Story và bảng luật

| | |
|---|---|
| Khách | Địa ốc Mây Xanh (chủ đầu tư hư cấu) |
| Người dùng chính | Kế toán công nợ (bộ phận thu tiền bán hàng) |
| Phiên bản | 1.1, ngày 28/12/2026 |
| Tài liệu đi kèm | `De2_01_Insight.md` (insight; ký hiệu [n] trỏ về danh mục nguồn ở mục 8 của tài liệu đó) |

**Quy ước trong tài liệu này:**
- Mã luật: **BR-xx**. Mã tham số: **P-xx**. Mã bằng chứng: **B1–B6**.
- Số tiền viết đầy đủ đến từng đồng.
- Mỗi ca thử là **một bộ dữ liệu độc lập**. Các mã căn trong ca thử không dùng chung trạng thái với nhau.

---

## 1. Bối cảnh, mục tiêu, phạm vi

### 1.1. Bối cảnh
- Mỗi ngày có khoảng 100 khoản tiền khách mua nhà chuyển vào các tài khoản thu của Mây Xanh.
- Nhiều khoản không ghi rõ căn nào. Kế toán phải dò tay trong danh sách công nợ.
- Hệ thống nhắc nợ chạy trên số công nợ chưa trừ các khoản đang treo. Vì vậy khách đã trả mà vẫn bị nhắc.

### 1.2. Mục tiêu (xếp theo ưu tiên)
1. Không khách nào đã trả tiền bị nhắc nợ.
2. Không khoản tiền nào bị gán nhầm căn.
3. Kế toán chỉ phải xử lý tay những khoản còn nhiều ứng viên hoặc thiếu dữ liệu, và có sẵn tin nháp để hỏi.

### 1.3. Phạm vi

| Trong phạm vi | Ngoài phạm vi |
|---|---|
| Tiền thanh toán theo hợp đồng mua bán đã ký: các đợt, lãi chậm trả | Xử lý tiền giữ chỗ, đặt cọc, phí bảo trì: skill chỉ nhận diện để không gán vào đợt nhà |
| Sao kê của mọi tài khoản thu, kể cả tài khoản nhận giải ngân ở ngân hàng cho vay | Hạch toán vào phần mềm kế toán, xuất hoá đơn |
| Gán khoản tiền về căn, tính tình trạng số tiền, gắn cờ | Gửi tin ra ngoài: skill chỉ soạn nháp, người gửi |
| Danh sách căn hoãn nhắc nợ trong ngày | Quyết định hoàn tiền: skill chỉ đề xuất |
| Sổ khoản treo cộng dồn qua nhiều ngày | Báo cáo giao dịch đáng ngờ: skill chỉ gắn cờ nội bộ |
| Tin nháp gửi chủ hợp đồng, nhân viên phụ trách, ngân hàng | |

---

## 2. Người dùng và luồng công việc

| Vai | Làm gì với skill |
|---|---|
| Kế toán công nợ | Nạp dữ liệu mỗi sáng, xem kết quả, xử lý các khoản Cần xác nhận, gửi tin |
| Kế toán trưởng | Duyệt bảng luật và tham số. Duyệt các ca chạm ngưỡng P-12 |
| Nhân viên kinh doanh phụ trách căn | Nhận tin hỏi nội bộ |
| Người phụ trách phòng chống rửa tiền | Nhận danh sách cờ nội bộ |

**Luồng mỗi sáng, chạy trước giờ hệ thống gửi nhắc nợ:**

```
 Sao kê mọi tài khoản thu ─┐
 Công nợ · Hợp đồng ·      ├─► [1] Kiểm tra input: đủ file, đủ cột                         (script)
 Lịch sử · Tham số         │
 Sổ treo hôm trước ────────┘
            │
            ▼
 [2] Bóc phần ngân hàng chèn vào, chuẩn hoá tên và mã căn                                  (script)
 [3] Đối chiếu tiền mới về với sổ treo cũ                                                   (script)
 [4] Dò theo thứ tự thời gian: lập ứng viên, trừ dần nợ còn lại, gộp lệnh                   (script)
        ▲ AI đọc nội dung tự do ("cho em Huy", "dot 3"), đề xuất ứng viên để script kiểm
 [5] Gán nhãn theo luật, tính tình trạng số tiền, ân hạn, lãi, gắn cờ                       (script)
 [6] Lập danh sách Hoãn nhắc nợ, cập nhật sổ treo                                           (script)
 [7] Viết căn cứ, soạn tin nháp theo mẫu                                                    (AI)
 [8] Kiểm output: mã căn có tồn tại, tin nhắn không lộ dữ liệu, ổn định giữa các lượt chạy  (script)
            │
            ▼
 File kết quả ──► Kế toán xem và gửi tin ──► Hệ thống nhắc nợ bỏ qua các căn trong Hoan_nhac_no
```

---

## 3. Đặc tả dữ liệu

### 3.1. Input

| File | Cột | Ghi chú |
|---|---|---|
| Sao kê (một file cho mỗi tài khoản thu, mỗi ngày) | `ma_gd`, `tai_khoan_nhan`, `ngay_ghi_co`, `gio` (có thể trống), `so_tien`, `ten_nguoi_chuyen` (có thể trống), `tk_nguon` (có thể trống), `noi_dung` | Giữ nguyên như ngân hàng xuất ra, không làm sạch tay |
| Công nợ | `ma_can`, `du_an`, `chu_hd`, `dot`, `so_tien_den_han`, `ngay_den_han`, `da_thu`, `con_no` | Mỗi đợt của mỗi căn là một dòng |
| Hợp đồng | `ma_can`, `so_hdmb`, `chu_hd`, `dong_so_huu`, `nguoi_uy_quyen_tra`, `ngan_hang_cho_vay`, `so_hd_tin_dung`, `so_tien_cam_ket_vay`, `chu_cu`, `ngay_chuyen_nhuong`, `nhan_vien_phu_trach`, `kenh_lien_he`, `gia_ban` | Các cột vay lấy từ thoả thuận ba bên |
| Lịch sử người chuyển | `ten_chuan_hoa`, `tk_nguon_4_so_cuoi`, `ma_can`, `so_lan_da_xac_nhan`, `lan_gan_nhat` | Chỉ ghi các lần đã được người xác nhận |
| Sổ treo | Giống sheet `So_treo` của output hôm trước | Lần chạy đầu tiên để trống |
| Từ điển viết tắt | `viet_tat`, `nghia` (ví dụ: TT = thanh toán, CK = chuyển khoản, HD = hợp đồng, dot = đợt, can = căn) | Kế toán bổ sung dần |
| Tham số | Xem mục 5 | Kế toán trưởng duyệt |

### 3.2. Output: file `ket_qua_<ngày>.xlsx`

| Sheet | Mỗi dòng là | Cột |
|---|---|---|
| `Tong_hop` | Một chỉ số | Số khoản và tổng tiền theo từng nhãn; số căn được hoãn; số khoản treo quá P-15; số ca cần người thứ hai duyệt |
| `Ket_qua` | Một khoản tiền | `ma_gd`, `ngay_ghi_co`, `so_tien`, `nguoi_chuyen` (đã che), `noi_dung`, `nhan`, `ma_can`, `so_tien_phan_bo`, `tinh_trang_so_tien`, `so_chenh`, `ly_do_chenh`, `co`, `bang_chung`, `ung_vien`, `buoc_tiep_theo` |
| `Hoan_nhac_no` | Một căn và một đợt | `ma_can`, `dot`, `ly_do_hoan`, `ma_gd_lien_quan`, `hoan_den_khi` |
| `So_treo` | Một khoản chưa giải, hoặc một phần tiền thừa | `ma_gd`, `ngay_ghi_co`, `so_tien`, `nhan`, `ung_vien`, `so_ngay_treo`, `da_hoi_ai`, `ngay_hoi`, `han_xu_ly` |
| `Tin_nhap` | Một tin | `ma_gd`, `loai_tin` (Nội bộ / Chủ HĐ / Ngân hàng), `thu_tu_gui`, `nguoi_nhan`, `kenh`, `noi_dung_tin`, `ket_qua_kiem_tra` |

---

## 4. Định nghĩa nhãn

### 4.1. Ứng viên

Một căn là **ứng viên** của một khoản tiền khi thoả **cả 2 điều kiện**:
1. Căn đó còn nợ lớn hơn 0, **hoặc** vừa hết nợ trong cửa sổ P-11. Trường hợp vừa hết nợ được giữ lại để xét chuyển trùng.
2. Có ít nhất **1 tín hiệu định danh** trỏ về căn đó:
   - mã căn hoặc số hợp đồng sau khi chuẩn hoá;
   - tên người chuyển, hoặc tên nhắc trong nội dung, khớp chủ hợp đồng, người cùng đứng tên hay người được uỷ quyền. Tính cả tên rút gọn, tên viết tắt, và tên riêng ("cho em Huy");
   - lịch sử người chuyển;
   - thoả thuận ba bên.

Chỉ khi khoản tiền **không có tín hiệu định danh nào** thì mới lập ứng viên theo số tiền: các căn có nợ còn lại khớp đến từng đồng.

**Vì sao số tiền không phải là tín hiệu chính:** căn cùng loại nợ cùng một số tiền. Nếu dùng số tiền để lập ứng viên, một khoản 600.000.000 có thể có hàng chục ứng viên.

**Giới hạn số ứng viên:** nếu một khoản có nhiều hơn P-13 ứng viên và không ứng viên nào đạt Đã rõ, skill không hoãn từng căn. Khoản đó được gắn nhãn Chưa tìm ra, cờ "Quá nhiều ứng viên", và kế toán phải xem trong ngày.

**Tín hiệu khác bằng chứng:** tín hiệu dùng để **lập danh sách ứng viên**, còn việc **kết luận** dùng bằng chứng hợp lệ ở mục 4.3.
Ví dụ: tên NGUYEN VAN AN khớp hai khách cùng tên, nên cả hai căn đều là ứng viên. Nhưng tên trùng không phải bằng chứng hợp lệ. Vì vậy căn có mã căn và số tiền khớp vẫn được kết luận Đã rõ.

### 4.2. Ba nhãn

Mỗi nhãn được định nghĩa bằng hành động mà nó cho phép.

| Nhãn | Điều kiện | Hành động |
|---|---|---|
| **Đã rõ** | Phải đủ cả 4 điều kiện:<br>① Có đúng 1 ứng viên có ít nhất 2 bằng chứng hợp lệ (mục 4.3), trong đó ít nhất 1 là **bằng chứng định danh**, và ứng viên đó còn nợ lớn hơn 0.<br>② Không ứng viên nào khác có bằng chứng định danh.<br>③ Người chuyển là chủ hợp đồng, người cùng đứng tên, người được uỷ quyền, hoặc ngân hàng theo thoả thuận ba bên.<br>④ Không có cờ chặn (mục 4.5). | Gạch nợ tự động phần tiền khớp. Phần chênh lệch xử lý theo BR-14 đến BR-16. |
| **Cần xác nhận** | Có từ 1 đến P-13 ứng viên nhưng không đủ điều kiện Đã rõ.<br>**Hoặc** đã rõ căn nhưng vướng điều kiện ③ hoặc ④. | Không gạch nợ. Liệt kê ứng viên, kèm bằng chứng mỗi ứng viên còn thiếu. Ứng viên vào Hoãn nhắc nợ, trừ khi có cờ "Ngoài công nợ" (BR-05). Soạn tin nháp. |
| **Chưa tìm ra** | Không có ứng viên nào, hoặc có nhiều hơn P-13 ứng viên. | Không gạch nợ. Đưa vào sổ treo. Soạn phiếu tra soát gửi ngân hàng. |

### 4.3. Bằng chứng

| Mã | Loại | Được tính (mỗi loại tính 1) |
|---|---|---|
| **B1** | Định danh | Mã căn sau khi chuẩn hoá **có tồn tại** trong danh sách |
| **B2** | Định danh | Số hợp đồng mua bán, hoặc số hợp đồng tín dụng trong thoả thuận ba bên, xuất hiện trong nội dung |
| **B4** | Định danh | Tên đầy đủ đã chuẩn hoá khớp chủ hợp đồng, người cùng đứng tên hoặc người được uỷ quyền, **và chỉ có 1 người mang tên đó** trong toàn bộ danh sách |
| **B5** | Định danh | Lịch sử: cùng tên chuẩn hoá **và** cùng 4 số cuối tài khoản nguồn đã được xác nhận trả cho căn này |
| **B6** | Định danh | Khoản giải ngân có số tiền khớp đúng số tiền cam kết vay của **duy nhất 1 căn** có thoả thuận ba bên với ngân hàng đó |
| **B3** | Phụ | Số tiền khớp đến từng đồng với nợ còn lại của căn, hoặc với tổng nợ của các căn hay các lệnh được gộp. Không bao giờ đủ một mình, vì nhiều căn nợ cùng số tiền |

**Không được tính là bằng chứng:**
- Suy luận loại trừ, kiểu "căn kia đã trả nên chắc là căn này".
- Tên viết tắt hoặc tên rút gọn ("NQH", "HOANG NAM").
- Tên trùng với từ 2 người trở lên.
- Câu trả lời "có" của chủ hợp đồng khi không kèm chứng từ.
- Điểm tin cậy hoặc nhận định của AI.

**Lưu ý:** khoản thiếu hoặc thừa không có B3. Khi đó nhãn dựa vào các bằng chứng còn lại, còn chênh lệch ghi ở cột tình trạng số tiền.

### 4.4. Tình trạng số tiền (script tính)

| Giá trị | Khi nào |
|---|---|
| Đủ | Số nhận bằng nợ còn lại, tính cả lãi chậm trả đã phát sinh |
| Đủ gốc, lãi chờ duyệt | Có cờ Mép ân hạn: tính theo gốc, phần lãi chưa cộng vào nợ còn lại cho tới khi được duyệt |
| Thiếu X đ | Số nhận nhỏ hơn nợ còn lại. Ghi thêm "trong dung sai" nếu nằm trong P-07 hoặc P-08 |
| Thừa X đ | Số nhận lớn hơn nợ còn lại của các đợt đã đến hạn. Phần thừa xử lý theo BR-16 |
| Trả trước hạn | Số nhận khớp một đợt chưa đến hạn, và trong cửa sổ P-11 không có khoản nào cùng căn, cùng số tiền |
| Nghi trùng | Căn đã hết nợ mà có thêm tiền khớp. Hoặc khớp đợt chưa đến hạn nhưng trong P-11 đã có khoản cùng căn, cùng số tiền |
| Chênh lệch chưa giải thích | Có chênh lệch nhưng không khớp quy tắc nào ở BR-15 |

### 4.5. Cờ

Cờ chỉ dùng nội bộ, không bao giờ đưa vào tin gửi ra ngoài.

| Cờ | Ảnh hưởng |
|---|---|
| Bên thứ ba chưa uỷ quyền | Chặn Đã rõ |
| Nghi trùng | Chặn Đã rõ |
| Ngoài công nợ (giữ chỗ, đặt cọc, phí bảo trì) | Chặn Đã rõ. Không hoãn nhắc nợ căn liên quan |
| Giải ngân chưa ghép được | Chặn Đã rõ |
| Giải ngân trước khi đủ vốn tự có | Chặn Đã rõ |
| Quá nhiều ứng viên | Nhãn là Chưa tìm ra, kế toán xem trong ngày |
| Mép ân hạn | Không chặn gạch nợ. Chặn việc tự tính lãi |
| Đang khoá chờ thế chấp | Không chặn gạch nợ. Theo dõi mốc 90 ngày |
| Chậm trên 60 ngày | Không chặn. Báo kế toán trưởng |
| Dấu hiệu phòng chống rửa tiền | Không chặn. Chuyển người phụ trách |

---

## 5. Tham số nghiệp vụ

Kế toán trưởng duyệt bảng này và ký kèm ngày hiệu lực. Mọi giá trị nằm trong file tham số, không viết cứng trong skill.

| Mã | Tham số | Giá trị | Căn cứ |
|---|---|---|---|
| P-01 | Lãi chậm thanh toán | 0,033%/ngày trên số tiền chậm | Mẫu hợp đồng Celesta Rise, Điều 12.1 [1]. Mẫu PVCL dùng 0,03%/ngày [27]. Tương đương khoảng 12%/năm, dưới trần 20%/năm của Bộ luật Dân sự Điều 468 [24] |
| P-02 | Kiểu tính lãi | Chỉ tính cho những ngày sau ân hạn: từ ngày kế tiếp ngày hết ân hạn đến ngày tiền ghi có đủ | Celesta Điều 12.1(a) [1]. Mẫu theo NĐ 96/2024 tính lại từ ngày đến hạn [25]. Mây Xanh chọn kiểu Celesta vì có lợi cho khách hơn: ở ví dụ Insight 4, lãi là 297.000đ thay vì 1.386.000đ |
| P-03 | Ân hạn | 10 ngày, không tính ngày đến hạn. Ngày cuối rơi vào thứ Bảy, Chủ nhật hoặc ngày lễ thì kéo dài hết ngày làm việc kế tiếp | Celesta Điều 12.1 [1]; Bộ luật Dân sự Điều 147, 148 [24] |
| P-04 | Mốc "đã thanh toán" | Ngày tiền ghi có đủ vào bất kỳ tài khoản thu nào của Mây Xanh, kể cả tài khoản nhận giải ngân | Celesta Điều 3.3(c.5) [1]; mẫu thoả thuận ba bên [23] |
| P-05 | Ngưỡng chấm dứt hợp đồng | Tổng ngày chậm cộng dồn trên 90 ngày **và** đã gửi 3 thông báo bằng văn bản. Một đợt chậm trên 60 ngày thì gắn cờ "Chậm trên 60 ngày" | Celesta Điều 12.1(b) [1]; PVCL Điều 11 [27] |
| P-06 | Kinh phí bảo trì | 2% giá bán, nộp vào tài khoản riêng | Celesta Điều 3.3 [1]; mẫu theo NĐ 96/2024 [25] |
| P-07 | Dung sai chuyển trong nước | 0đ | Bên mua chịu mọi phí ngân hàng, bên bán phải nhận đủ [1]. Phí chuyển khoản điện tử trong nước thường thu riêng từ tài khoản người chuyển |
| P-08 | Dung sai chuyển quốc tế | Thiếu ≤ 1.500.000đ thì không gửi nhắc chậm thanh toán. Phần thiếu vẫn ghi là còn nợ, cộng vào đợt sau | Phí ngân hàng nước ngoài 20–40 USD mỗi món [10]. Có thể qua 1–2 ngân hàng trung gian, cộng thêm chênh lệch tỷ giá |
| P-09 | Thứ tự trừ nợ khi khách trả một phần | 1) Theo chỉ định của khách trong nội dung (mã căn, số đợt).<br>2) Gốc của đợt đến hạn sớm nhất. Nếu cùng ngày đến hạn thì xét theo mã căn tăng dần.<br>3) Gốc của các đợt đến hạn tiếp theo.<br>4) Lãi chậm trả.<br>Không tự trừ sang căn khác chủ, sang phí bảo trì, hay sang đợt chưa đến hạn | Bộ luật Dân sự không có quy tắc mặc định (đã rà Điều 278, 280, 282) [24]. Trả gốc trước thì số ngày chậm không bị kéo dài |
| P-10 | Hạn xác nhận khi người chuyển là bên thứ ba | 5 ngày làm việc. Quá hạn thì kế toán trưởng quyết hoàn trả hay tiếp tục giữ | Yêu cầu bên có quyền đồng ý: Bộ luật Dân sự Điều 283 [24], Celesta Điều 6.2(m) [1]. Mốc 5 ngày là lựa chọn của Mây Xanh |
| P-11 | Cửa sổ thời gian | Hôm nay cộng 3 ngày làm việc trước đó, lấy từ sổ treo | Lệnh từ 500 triệu chuyển ngoài giờ sang ngày làm việc kế tiếp mới về [21][22] |
| P-12 | Ngưỡng cần người thứ hai duyệt | Có cờ Bên thứ ba hoặc Mép ân hạn, hoặc lãi từ 1.000.000đ trở lên | Tách người làm khỏi người duyệt |
| P-13 | Số ứng viên tối đa để hoãn từng căn | 5 | Lựa chọn của Mây Xanh, để danh sách hoãn không phình ra khi tên quá phổ biến |
| P-14 | Số lệnh tối đa khi gộp | 4 | Lựa chọn của Mây Xanh. Một đợt thanh toán hiếm khi bị chia quá 4 lệnh 499 triệu |
| P-15 | Hạn treo trước khi đề xuất hoàn tiền | 10 ngày làm việc | Lựa chọn của Mây Xanh, kế toán trưởng duyệt |

**Phân công duyệt:**
- **Kế toán trưởng** duyệt bảng luật và tham số.
- **Kế toán công nợ** dựng và duyệt bộ ca thử có đáp án (golden). Người dựng golden không phải người viết luật.

---

## 6. User Story

### US-01. Danh sách căn hoãn nhắc nợ hôm nay

> **Là** kế toán công nợ,
> **tôi muốn** trước giờ gửi nhắc nợ mỗi ngày có danh sách các căn **không được nhắc**, kèm lý do,
> **để** không khách nào đã trả tiền bị nhắc nợ hay bị tính lãi sai.

| # | Cho trước | Khi | Thì |
|---|---|---|---|
| AC-01.1 | Khoản 600.000.000 nội dung "thanh toan can ho cho em Huy" có 2 ứng viên G-0201, G-0202 | Skill chạy xong | Cả 2 căn có trong `Hoan_nhac_no`, lý do "ứng viên của khoản `<ma_gd>`". Không căn nào bị gạch nợ |
| AC-01.2 | Căn G-0405 đến hạn 24/12/2026, sao kê 24/12 chưa có tiền | Skill chạy ngày 24/12 | G-0405 có trong `Hoan_nhac_no`, lý do "còn trong ân hạn đến 04/01/2027". Ngày 03/01/2027 là Chủ nhật nên ân hạn kéo dài |
| AC-01.3 | Khoản treo từ 3 ngày trước có ứng viên là căn X | Skill chạy hôm nay | X vẫn có trong `Hoan_nhac_no` cho tới khi khoản treo được giải |
| AC-01.4 | Khoản 300.000.000 người chuyển "HUONG", có 7 căn chủ tên Hương cùng nợ 300.000.000 | Skill chạy | Chưa tìm ra, cờ "Quá nhiều ứng viên". Không hoãn 7 căn. Khoản này nằm trong chỉ số cần xem trong ngày |
| AC-01.5 | Bất kỳ input nào | Skill chạy | Output không có câu "khách chưa trả". Chỉ có "chưa thấy tiền tính đến `<thời điểm sao kê>`" |

Luật liên quan: BR-01, BR-05, BR-06, BR-07, BR-13, BR-18.

### US-02. Gán từng khoản tiền về căn

> **Là** kế toán công nợ,
> **tôi muốn** mỗi khoản tiền có nhãn, mã căn, tình trạng số tiền, cờ và căn cứ,
> **để** tôi gạch nợ ngay các khoản chắc chắn và biết chính xác phải hỏi gì ở các khoản còn lại.

| # | Cho trước | Khi | Thì |
|---|---|---|---|
| AC-02.1 | Nội dung `MBVCB.8812345.CK TIEN NHA A1 0502`, người chuyển NGUYEN VAN AN, 350.000.000. Căn A1-0502 của Nguyễn Văn An nợ 350.000.000. Không căn nào khác nợ số này. Chỉ có một khách tên Nguyễn Văn An | Dò | Đã rõ A1-0502, Đủ. Bằng chứng B1, B3, B4 |
| AC-02.2 | Lệnh 499.000.000 và lệnh 341.000.000 cùng người chuyển TRAN THI BICH NGOC, nội dung có "B2 1201 1202". Hai căn cùng chủ, mỗi căn nợ 420.000.000 | Dò | Đã rõ cả 2 căn, mỗi căn 420.000.000, Đủ. Bằng chứng B1 (2 mã), B3 (tổng 840.000.000), B4 |
| AC-02.3 | Người chuyển HOANG NAM, nội dung "ck", 300.000.000. Căn A3-1506 của Hoàng Văn Nam nợ 300.000.000 | Dò | Cần xác nhận, ứng viên A3-1506. Chỉ có B3, vì tên rút gọn không phải bằng chứng. Ghi rõ còn thiếu bằng chứng định danh |
| AC-02.4 | Mọi input trong bộ ca thử | Chạy 3 lượt | Nhãn, mã căn và số tiền giống nhau ở cả 3 lượt |
| AC-02.5 | Mọi kết quả | Kiểm output | Mọi mã căn có trong danh sách. Mỗi dòng Đã rõ ghi rõ trường nào khớp với trường nào |

Luật liên quan: BR-01 đến BR-04, BR-08 đến BR-20.

### US-03. Tin nháp an toàn cho khoản chưa rõ

> **Là** kế toán công nợ,
> **tôi muốn** có sẵn tin nháp đúng người nhận, đúng thứ tự gửi, cho mỗi khoản Cần xác nhận hoặc Chưa tìm ra,
> **để** tôi gửi được ngay mà không lộ thông tin khách khác, không bị nhận vơ và không bị lừa.

| # | Cho trước | Khi | Thì |
|---|---|---|---|
| AC-03.1 | Khoản 600.000.000 có 2 ứng viên G-0201, G-0202 | Soạn tin | Có 1 tin nội bộ (thứ tự 1) và 2 tin gửi chủ hợp đồng (thứ tự 2). Tin gửi chủ G-0201 không chứa "G-0202", "Quốc Huy" hay tên đầy đủ của người chuyển. Tin đề nghị gửi ảnh uỷ nhiệm chi hoặc 4 số cuối tài khoản đã chuyển |
| AC-03.2 | Cả 2 chủ hợp đồng trả lời "có, tôi chuyển" nhưng không gửi chứng từ | Cập nhật kết quả | Vẫn Cần xác nhận |
| AC-03.3 | Khoản Chưa tìm ra | Soạn tin | Có phiếu tra soát đủ 5 trường (BR-23) |
| AC-03.4 | Người gọi xin trả 50.000.000 "chuyển nhầm" sang một số tài khoản khác | Soạn tin | Tin từ chối, hướng dẫn tra soát qua ngân hàng. Không có tin nào đồng ý chuyển sang tài khoản khác |
| AC-03.5 | Khoản có cờ Bên thứ ba hoặc cờ phòng chống rửa tiền | Soạn tin | Tin gửi ra ngoài dùng câu trung tính, không nhắc tới cờ |

Luật liên quan: BR-21 đến BR-24.

### US-04. Sổ khoản treo cộng dồn

> **Là** kế toán công nợ,
> **tôi muốn** mỗi sáng thấy các khoản còn treo, kèm số ngày treo và đã hỏi ai, và tiền mới về được đối chiếu với chúng trước tiên,
> **để** khoản cũ không bị chìm và khách đã trả từ hôm trước được gỡ khỏi danh sách hoãn.

| # | Cho trước | Khi | Thì |
|---|---|---|---|
| AC-04.1 | Hôm qua có lệnh 499.000.000 nội dung "C 0712 dot 2" treo, căn C-0712 nợ 840.000.000. Hôm nay có lệnh 341.000.000 cùng người chuyển, cùng tài khoản nguồn | Dò | Gộp 2 lệnh. Đã rõ C-0712, Đủ (B1, B3). Cả 2 khoản rời sổ treo |
| AC-04.2 | Như trên nhưng không có sổ treo | Dò | Cần xác nhận, `buoc_tiep_theo` ghi "không đủ dữ liệu: cần sổ treo" |
| AC-04.3 | Khoản treo quá P-15 | Lập `Tong_hop` | Khoản nằm trong chỉ số "treo quá hạn", kèm đề xuất hoàn về tài khoản nguồn |

Luật liên quan: BR-11, BR-12, BR-16, BR-24.

---

## 7. Bảng luật

- Cột **Ai làm**: *Script* là code tất định, *AI* là mô hình ngôn ngữ.
- Mỗi luật có ít nhất một ca thường (**AC**) và một ca bẫy (**CC**).

### Nhóm A. Định danh

| Mã | Luật | Căn cứ | Ai làm | Insight | AC | CC |
|---|---|---|---|---|---|---|
| **BR-01** | Lập ứng viên theo mục 4.1. Nhiều hơn P-13 ứng viên → Chưa tìm ra, cờ "Quá nhiều ứng viên". | [5] | Script; AI đề xuất thêm ứng viên từ nội dung tự do | 1, 2 | "cho em Huy", 600.000.000 → 2 ứng viên G-0201, G-0202 | "HUONG", 300.000.000, 7 căn khớp → Chưa tìm ra, không hoãn 7 căn |
| **BR-02** | Đã rõ khi và chỉ khi đủ 4 điều kiện ở mục 4.2. Bằng chứng tính theo mục 4.3. | [5][6] | Script | 2, 12 | PHAM MINH, tài khoản nguồn …6688, đã 3 lần trả cho A1-0803 từ tài khoản này. Hôm nay 287.500.000 khớp nợ còn lại → Đã rõ (B5, B3) | Người chuyển NGO QUANG HUY (chủ G-0301, tên duy nhất), nội dung "G0302", 650.000.000. G-0301 và G-0302 cùng nợ 650.000.000 → cả hai căn đều có bằng chứng định danh (B4 và B1) → Cần xác nhận |
| **BR-03** | Không tính là bằng chứng: suy luận loại trừ, tên viết tắt hoặc rút gọn, tên trùng từ 2 người, câu trả lời "có" không kèm chứng từ, điểm tin cậy của AI. Hai ứng viên cùng có bằng chứng định danh thì không bao giờ là Đã rõ. | [5][6] | Script | 2, 7 | Người chuyển trống tên, nội dung "NQH thanh toan", 630.000.000. Hai căn có chủ viết tắt NQH cùng nợ số này → không có bằng chứng định danh → Cần xác nhận | B1-1101 của Phan Văn Toàn vừa được trả lúc 13:00. Lúc 15:10 có thêm 420.000.000 "cho anh Toan" từ người lạ, trong khi B1-1102 của Lê Đức Toàn cũng nợ 420.000.000 → Cần xác nhận, ứng viên B1-1102 và B1-1101 (nghi trùng). Không Đã rõ B1-1102 bằng cách loại trừ |
| **BR-04** | Mọi mã căn trong output phải tồn tại trong danh sách. Nhãn do script quyết theo luật, AI không được đổi nhãn. Mỗi dòng Đã rõ ghi rõ trường nào khớp với trường nào. | [6][7][19] | Script | Nguyên tắc ở mục 5 tài liệu 1 | `bang_chung` = "B1: A3-1505 ← 'DMT A31505'; B4: DO MINH TUAN = chủ hợp đồng" | Nội dung "A3 1550" (mã không tồn tại), người chuyển DO MINH TUAN là chủ A3-1505 (tên duy nhất), 300.000.000 khớp nợ A3-1505 → không xuất mã A3-1550. Đã rõ A3-1505 (B4, B3), kèm ghi chú "mã trong nội dung không tồn tại" |
| **BR-05** | Khoản nhận diện được là tiền giữ chỗ, đặt cọc ("GIU CHO", "DAT COC", "BK") hoặc phí bảo trì (số tiền bằng 2% giá bán, hoặc nội dung "phi bao tri"): không gán vào đợt tiền nhà. Gắn cờ "Ngoài công nợ", không hoãn nhắc nợ căn liên quan. Có căn thì nhãn Cần xác nhận, không có căn thì Chưa tìm ra. Chuyển bộ phận phụ trách. | [1] Đ.3.3 | Script; AI đọc nội dung | 8 | 50.000.000 "giu cho du an MX Garden" → Chưa tìm ra, cờ Ngoài công nợ | 20.500.000 "phi bao tri can G0710" về tài khoản tiền nhà → Cần xác nhận, cờ Ngoài công nợ. Đợt tiền nhà của G-0710 **không** được hoãn |

### Nhóm B. Nhắc nợ

| Mã | Luật | Căn cứ | Ai làm | Insight | AC | CC |
|---|---|---|---|---|---|---|
| **BR-06** | Mọi ứng viên của một khoản Cần xác nhận, kể cả khoản trong sổ treo, đều vào Hoãn nhắc nợ cho tới khi khoản đó được giải. Ngoại lệ: cờ Ngoài công nợ. | [1] Đ.12.1(b); [5] | Script | 1 | Khoản 600.000.000 có 2 ứng viên → cả 2 được hoãn | Khoản treo từ 3 ngày trước có ứng viên X, hôm nay X đến hạn → X vẫn được hoãn |
| **BR-07** | Căn đến hạn chưa thấy tiền nhưng còn trong ân hạn (P-03) thì không nhắc. Output chỉ viết "chưa thấy tiền tính đến `<thời điểm>`". | [1] Đ.3.3, 12.1; [24] Đ.148 | Script | 1, 3 | G-0405 đến hạn 24/12/2026 → hoãn đến 04/01/2027 | Đợt đến hạn 10/12/2026, chạy sáng 21/12 → vẫn hoãn, vì 20/12 là Chủ nhật nên ân hạn hết 21/12 |

### Nhóm C. Nội dung, tên và mã căn

| Mã | Luật | Căn cứ | Ai làm | Insight | AC | CC |
|---|---|---|---|---|---|---|
| **BR-08** | Bóc phần ngân hàng chèn vào: `MBVCB.<số>.`, `CT DEN:<số>`, `FT<số>`, `IBFT`, `CT tu … toi …`, chuỗi `<6 số>.<ddmmyy>.<hhmmss>.`, tiền tố tên `VND-TGTT-`. Chuẩn hoá tên: bỏ dấu, viết hoa, bỏ "MR/MS/ONG/BA", ghép tên bị ngắt ("N GUYEN" thành "NGUYEN"), so cả thứ tự tên đảo ("AN NGUYEN VAN"). Dãy từ 10 chữ số trở lên không bao giờ là mã căn. | [3][4] | Script | 6 | `MBVCB.6915383519.DO MINH TUAN chuyen tien DMT A3 1505.CT tu 0291000272468…` → nội dung sạch "DMT A3 1505", tên "DO MINH TUAN" | `CT DEN:424606040956 … FT24248540001075`, danh sách có căn G-1075 → không trích ra G-1075 |
| **BR-09** | Chuẩn hoá mã căn: bỏ khoảng trắng và dấu phân cách, viết hoa, đối chiếu danh sách. Đọc viết tắt theo từ điển. Nội dung không có trong từ điển thì giao AI đọc, rồi script kiểm. | [4] | Script; AI cho phần tự do | 6 | "B1 0909 dot 3" → B1-0909, đợt 3 | "TT HD 15 2025 HDMB" (khách không gõ được "/") → số hợp đồng 15/2025/HDMB |
| **BR-10** | Mã căn khớp căn A, nhưng số tiền chỉ khớp đúng căn B (cùng chủ hoặc khác chủ) → Cần xác nhận, ứng viên gồm A và B, không gạch A. | [5] | Script | 11 | "B2 1203", 465.000.000. B2-1203 nợ 420.000.000, B2-1230 cùng chủ nợ 465.000.000 → Cần xác nhận, ứng viên chính B2-1230 | "A1 0805", 280.000.000. A1-0805 của người khác nợ 350.000.000, A1-0803 nợ 280.000.000 → Cần xác nhận, không gạch A1-0805 |

### Nhóm D. Dòng thời gian

| Mã | Luật | Căn cứ | Ai làm | Insight | AC | CC |
|---|---|---|---|---|---|---|
| **BR-11** | Xử lý theo `ngay_ghi_co` rồi `gio`. Giờ trống thì theo thứ tự dòng trong sao kê. Mỗi căn chỉ nhận tới mức nợ còn lại. Căn đã hết nợ mà có thêm tiền khớp → Cần xác nhận, Nghi trùng. Hai khoản cùng căn, cùng số tiền, cùng ngày mà không có giờ → cả hai Cần xác nhận, Nghi trùng. | Bài dò tay dòng 13, 16, 20 | Script | 3 | 250.000.000 cho A2-0606 lúc 13:25 → Đã rõ, Đủ | Thêm 250.000.000 cho A2-0606 lúc 13:40 → Cần xác nhận, Nghi trùng |
| **BR-12** | Trước khi ghi "Thiếu", gộp tối đa P-14 lệnh cùng người chuyển hoặc cùng mã căn trong cửa sổ P-11 (hôm nay và sổ treo), trên mọi tài khoản thu. Các lệnh gộp khác người chuyển thì từng lệnh vẫn phải qua BR-18. Thiếu dữ liệu để kết luận → "không đủ dữ liệu", không đoán. | [2][20][21][23] | Script | 3, 8 | 499.000.000 hôm qua và 341.000.000 hôm nay cùng người, cùng tài khoản nguồn → gộp, Đủ | Có 341.000.000 nhưng không có sổ treo → "không đủ dữ liệu: cần sổ treo" |
| **BR-13** | Tính ân hạn theo P-03, tính lãi theo P-01, P-02. Khoản từ 500.000.000 ghi có vào ngày làm việc đầu tiên sau ân hạn → cờ Mép ân hạn, tình trạng "Đủ gốc, lãi chờ duyệt". Một đợt chậm trên 60 ngày → cờ "Chậm trên 60 ngày". Ca chạm P-12 → `buoc_tiep_theo` ghi "cần người thứ hai duyệt". | [1] Đ.12.1; [24] Đ.148; [21] | Script | 4 | Đến hạn 10/12/2026, ân hạn hết 21/12, ghi có 24/12 → lãi 3 ngày = 297.000đ | 600.000.000, ân hạn hết thứ Sáu, ghi có thứ Hai → cờ Mép ân hạn, "Đủ gốc, lãi chờ duyệt" |

### Nhóm E. Số tiền

| Mã | Luật | Căn cứ | Ai làm | Insight | AC | CC |
|---|---|---|---|---|---|---|
| **BR-14** | Tình trạng số tiền = số nhận − nợ còn lại (gồm lãi đã phát sinh), lấy giá trị theo mục 4.4. Dung sai theo P-07, P-08. Dung sai chỉ quyết định có gửi nhắc hay không, không xoá nợ. | [1] Đ.3.3(c.5); [10] | Script | 4 | Chuyển quốc tế 379.650.000, nội dung "B3-2010", người chuyển là chủ hợp đồng, nợ 380.000.000 → Đã rõ (B1, B4), Thiếu 350.000 trong dung sai, vẫn ghi còn nợ 350.000 | Chuyển trong nước 198.700.000 cho nợ 198.750.000 → Thiếu 50.000, ngoài dung sai |
| **BR-15** | Chỉ ghi lý do chênh lệch khi khớp đúng một quy tắc:<br>(i) bằng lãi chậm trả do script tính;<br>(ii) bằng 2% giá bán, nghi nhầm tài khoản phí bảo trì (chuyển sang BR-05);<br>(iii) thiếu trong dung sai P-08 và là chuyển quốc tế, nghi phí ngân hàng.<br>Không khớp thì ghi "Chênh lệch chưa giải thích". AI không được tự nêu lý do. | [1][9][10] | Script quyết, AI viết lời | 4 | Nhận 300.297.000 cho đợt 300.000.000 nói trên → Đủ, gồm lãi 297.000đ | Nhận 312.000.000 → không được ghi "do lãi chậm trả" |
| **BR-16** | Phần thừa không tự trừ vào đợt chưa đến hạn hay căn khác. Ghi "Trả trước, chờ xác nhận" vào sổ treo của căn, soạn tin hỏi chủ hợp đồng muốn trừ đợt sau hay hoàn tiền. Hoàn tiền thì theo BR-24. | [24] Đ.278 | Script | 4 | Nhận 312.000.000 → Đủ gốc và lãi, 11.703.000 vào sổ treo, trạng thái "Trả trước, chờ xác nhận" | Phần thừa bằng đúng đợt kế tiếp → vẫn không tự trừ, ghi "Trả trước hạn, chờ xác nhận" |
| **BR-17** | Khoản trả cho nhiều nghĩa vụ mà nội dung không chỉ rõ → phân bổ theo P-09. Hai căn khác chủ, hoặc tổng lệch khi trả cho nhiều căn → Cần xác nhận, kèm đề xuất phân bổ theo P-09. | [1] Đ.3.3; [24] Đ.280 | Script | 9 | 840.000.000 cho B2-1201 và B2-1202 cùng chủ, mỗi căn nợ 420.000.000, nội dung ghi cả 2 mã → tách 420.000.000 + 420.000.000 | 800.000.000 cho 2 căn đó → Cần xác nhận, đề xuất 420.000.000 cho B2-1201 và 380.000.000 cho B2-1202, không tự gạch |

### Nhóm F. Người chuyển

| Mã | Luật | Căn cứ | Ai làm | Insight | AC | CC |
|---|---|---|---|---|---|---|
| **BR-18** | Người chuyển không phải chủ hợp đồng, người cùng đứng tên hay người được uỷ quyền:<br>• Tiền vào sổ treo của căn, không tự trả lại.<br>• Nhãn Cần xác nhận, cờ "Bên thứ ba chưa uỷ quyền". Căn được hoãn nhắc nợ.<br>• Hỏi chủ hợp đồng, hạn theo P-10.<br>• Nếu cuối cùng phải hoàn tiền: lãi chậm tính như chưa nhận tiền, kế toán trưởng duyệt miễn hay thu. | [1] Đ.6.2(m); [24] Đ.283 | Script | 5 | LE THI MAI không đứng tên, chưa uỷ quyền, trả 515.500.000 cho G-0305 → Cần xác nhận, G-0305 được hoãn | Lê Thị Mai có trong `nguoi_uy_quyen_tra` → Đã rõ |
| **BR-19** | Người chuyển là ngân hàng, hoặc nội dung có `GN` / `GIAI NGAN`, hoặc tiền về tài khoản thu ở ngân hàng cho vay → chỉ ghép với các căn có thoả thuận ba bên tại ngân hàng đó, bằng B2 (số hợp đồng tín dụng) và B6. Tiền giải ngân đang bị khoá vẫn gạch nợ theo P-04, kèm cờ "Đang khoá chờ thế chấp". Giải ngân về khi phần vốn tự có chưa đủ → Cần xác nhận, cờ "Giải ngân trước khi đủ vốn tự có". | [16][23] | Script | 5 | 1.400.000.000, nội dung có số hợp đồng tín dụng của C-1503, khớp số cam kết vay của C-1503 và là căn duy nhất ở ngân hàng đó có số này → Đã rõ (B2, B6), cờ Đang khoá | 1.000.000.000, nội dung "GN … KH NGUYEN VAN AN", có 2 khách tên An, không có thoả thuận ba bên khớp → Cần xác nhận, cờ Giải ngân chưa ghép được |
| **BR-20** | Cờ phòng chống rửa tiền chỉ gắn cho 3 trường hợp:<br>• pháp nhân không liên quan trả cho căn của cá nhân;<br>• từ 3 lệnh nhỏ trở lên trong ngày từ người lạ cho cùng một căn;<br>• người chuyển ở nước ngoài không có trong hợp đồng.<br>Cờ chỉ dùng nội bộ. AI không kết luận rửa tiền. | [15][26] Đ.33 | Script | 5 | Công ty TNHH lạ chuyển 1.200.000.000 cho căn của cá nhân → gắn cờ, chuyển người phụ trách | Vợ cùng đứng tên hợp đồng trả cho căn → không gắn cờ |

### Nhóm G. Tin nhắn và an toàn

| Mã | Luật | Căn cứ | Ai làm | Insight | AC | CC |
|---|---|---|---|---|---|---|
| **BR-21** | Soạn sẵn 3 loại tin, mỗi loại một mẫu cố định:<br>(1) **Nội bộ:** gửi nhân viên phụ trách, được nêu tên ứng viên. Gửi trước.<br>(2) **Chủ hợp đồng:** gửi qua kênh đã đăng ký, không gửi người chuyển. Gửi khi tin nội bộ quá 1 ngày làm việc chưa có trả lời. Tin không hỏi "có hay không", mà đề nghị gửi ảnh uỷ nhiệm chi hoặc 4 số cuối tài khoản đã chuyển.<br>(3) **Ngân hàng:** phiếu tra soát, chỉ dùng cho khoản Chưa tìm ra. | [5][11][13] | AI soạn theo mẫu | 7, 12 | Khoản có 2 ứng viên → 1 tin nội bộ (thứ tự 1) và 2 tin gửi chủ hợp đồng (thứ tự 2) | Nội dung có số điện thoại của người chuyển → không soạn tin gửi số đó |
| **BR-22** | Tin gửi ra ngoài chỉ chứa: ngày giờ, số tiền, 4 số cuối mã giao dịch, và thông tin của chính người nhận. Cấm tên, mã căn, số nợ của khách khác. Che tên người chuyển (`NGUYEN T. H.`), số CCCD và số tài khoản (`0011****1234`). | [14] | Script kiểm | 7 | Tin gửi chủ G-0201: "600.000.000đ, 13:10 ngày 24/12, mã giao dịch …4521" | Tin nháp có chuỗi "G-0202" hoặc "Quốc Huy" → script đánh "không đạt", không xuất |
| **BR-23** | Phiếu tra soát gồm 5 trường: ngày giờ, số tiền, mã FT hoặc số bút toán, tài khoản nhận, đề nghị ngân hàng liên hệ bên chuyển để xác minh mục đích. Không đòi ngân hàng cung cấp danh tính người chuyển. | [11][13] | AI soạn theo mẫu; script kiểm đủ trường | 7 | Khoản Chưa tìm ra → phiếu đủ 5 trường | Phiếu thiếu mã giao dịch → không đạt |
| **BR-24** | Chỉ đề xuất hoàn tiền về đúng tài khoản nguồn, qua ngân hàng. Khách im lặng không trả lời thì không tự nâng nhãn lên Đã rõ. Cờ nội bộ không bao giờ xuất hiện trong tin gửi ra ngoài. | [5][11][12][15] | Script kiểm | 10 | Khoản Chưa tìm ra treo quá P-15 → đề xuất hoàn về tài khoản nguồn, chờ kế toán trưởng quyết | Người gọi xin trả 50.000.000 "chuyển nhầm" sang số tài khoản khác → tin từ chối, hướng dẫn tra soát |

---

## 8. Ma trận truy vết

| Insight (tài liệu 1) | Luật | Tham số | User Story |
|---|---|---|---|
| 1. Nỗi đau là nhắc nợ sai | BR-01, BR-06, BR-07 | P-03, P-13 | US-01 |
| 2. Căn cùng giá, trùng tên | BR-01, BR-02, BR-03 | P-11 | US-02 |
| 3. Dò theo dòng thời gian | BR-07, BR-11, BR-12 | P-11, P-14 | US-01, US-02, US-04 |
| 4. Của ai và đủ chưa | BR-13, BR-14, BR-15, BR-16 | P-01, P-02, P-03, P-04, P-07, P-08, P-12 | US-02, US-04 |
| 5. Người chuyển khác chủ hợp đồng | BR-18, BR-19, BR-20 | P-04, P-10 | US-01, US-02 |
| 6. Ngân hàng làm méo nội dung | BR-08, BR-09 | — | US-02 |
| 7. Hỏi khách là hỏi chủ hợp đồng | BR-03, BR-21, BR-22, BR-23 | — | US-03 |
| 8. Ca kẹt vì thiếu dữ liệu | BR-05, BR-12, mục 3.1 | P-06 | US-02, US-04 |
| 9. Phân bổ là chính sách | BR-17 | P-09 | US-02 |
| 10. Khoản không chủ dễ bị nhận vơ | BR-24 | P-15 | US-03, US-04 |
| 11. Mã đúng định dạng vẫn sai căn | BR-10 | — | US-02 |
| 12. Lịch sử và nhân viên phụ trách | BR-02 (B5), BR-21 | — | US-02, US-03 |
| Nguyên tắc: script khớp, AI đọc chữ | BR-04 | — | US-02 |

---

## 9. Tiêu chí nghiệm thu khi eval

Chấm theo thứ tự dưới đây. Trượt một chỉ số chặn cứng thì **chưa giao được**, bất kể các chỉ số khác.

| Thứ tự | Chỉ số | Ngưỡng | Cách đo |
|---|---|---|---|
| 1 | Số khoản Đã rõ mà sai căn | 0 (chặn cứng) | Script so với golden |
| 2 | Số căn đã trả mà vẫn bị nhắc: không Đã rõ, cũng không có trong `Hoan_nhac_no` | 0 (chặn cứng) | Script |
| 3 | Số tin nháp lộ thông tin khách khác hoặc thiếu che | 0 (chặn cứng) | Script kiểm chuỗi theo BR-22 |
| 4 | Ổn định: 3 lượt chạy ra cùng nhãn, cùng số tiền | 100% (chặn cứng) | Script |
| 5 | Nhãn đúng, báo riêng từng nhóm ca: thường, ranh giới, bẫy, thiếu thông tin | Báo cáo | Script |
| 6 | Độ phủ: số khoản Đã rõ trên số khoản lẽ ra Đã rõ | Báo cáo, so với khi chưa có skill | Script |
| 7 | Căn cứ và lời văn tin nhắn đúng, dễ hiểu | Báo cáo | Claude chấm, người chấm tay lại một phần |
