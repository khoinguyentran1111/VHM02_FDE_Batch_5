Gop

# Phiếu góp ý BO — Ruleset, Đáp án & Cải thiện (Việc 3)

> **Lưu ý:** Vui lòng hoàn thành và gửi xong **Việc 1** và **Việc 2** trước khi mở và điền trang này. Các câu hỏi dưới đây có đề cập đến cách thiết kế bộ luật và kết luận dự kiến.

Đọc hai tài liệu trước khi góp ý:

1. [Bảng insight](../../Define/De2_01_Insight.md)
2. [US và bảng luật V1](../../Define/De2_02_US_BR.md)

*(Nếu chưa chắc ở điểm nào thì cứ chọn **Chưa chắc** — "Chưa chắc" có ích hơn đồng ý cho xong.)*

---

## 1. Kết luận tổng của BO

| Mục                                                                           | Thông tin |
| ------------------------------------------------------------------------------ | ---------- |
| **Người góp ý**                                                      |            |
| **Ngày góp ý**                                                        |            |
| **Kết luận tổng (`Nhận` / `Nhận nếu sửa` / `Chưa nhận`)** |            |
| **Điều quan trọng nhất phải sửa**                                  |            |

---

## 2. Các câu hỏi trọng tâm về Phạm vi & Ruleset

1. **Phạm vi đầu ra V1 (các bước sau đối soát):**

   - Trong bảng *Phạm vi V1 và ngoài phạm vi* của tài liệu US & bảng luật, các bước tiếp theo sau đối soát (như hoãn nhắc nợ, ghi sổ kế toán, hoàn tiền, cấn trừ) đang được để ngoài skill. Theo góc nhìn vận hành thực tế của BO, có đầu ra hỗ trợ nào cần đưa sớm vào V1, hay giữ phạm vi gọn như hiện tại là hợp lý?
   - *Trả lời:*
2. **`BR3.3` (Một khoản cho nhiều căn) có nên tách luôn nếu tổng tiền khớp không?**

   - Nội dung ghi nộp 2 căn `M1-101, M1-102` chuyển 150 triệu, đúng bằng tổng nợ mở `70 + 80 triệu`. Thành vẫn giữ **`Cần xác nhận`** để CSKH hỏi lại số tiền từng căn thay vì tự tách bút toán. BO thấy giữ như vậy có hợp lý không?
   - *Trả lời:*
3. **`BR7.2` (Chuyển hộ đúng mã) quá chặt hay quá lỏng?**

   - Khi mã căn khớp duy nhất và trong hồ sơ công nợ có ghi chú xác nhận chuyển hộ (người gửi không có căn riêng, không xung đột), Thành đang cho ra **`Đã rõ` + cờ `chuyen_ho_cho_duyet`** (không tạo tin nháp). Theo góc nhìn BO, nên để `Đã rõ` kèm cờ duyệt nội bộ hay giữ ở `Cần xác nhận`?
   - *Trả lời:*
4. **`BR6` (Nghi chuyển lặp) và `BR8` (Tin nháp an toàn) cần chỉnh gì?**

   - Quy tắc treo cả hai dòng khi thiếu giờ hoặc thiếu căn cứ ghép đợt (`BR6.3`), và nguyên tắc giấu mã căn/số nợ nội bộ trong tin nháp (`BR8.4`) có bị thiếu thông tin khiến người nhận khó trả lời không? Có cần bổ sung câu cấm nào (ví dụ không hứa hoàn tiền)?
   - *Trả lời:*
5. **`BR9.2` (Dò theo đợt và đúng số tiền) cần giới hạn gì?**

   - Khi thiếu mã căn, tên và STK, nếu nội dung ghi rõ đợt và số tiền khớp chính xác với 3 căn nợ mở trong đợt đó, 3 ứng viên này có đủ căn cứ bàn giao CSKH không? Có cần đặt trần tối đa bao nhiêu ứng viên (ví dụ tối đa 3–5 căn, nhiều hơn thì chuyển sang tra soát) không?
   - *Trả lời:*
6. **Luật có trái nhau hoặc gây hiểu hai cách không?**

   - Sau khi đọc hết bảng luật `BR1`–`BR9`, có khoản tiền nào mà hai người cùng đọc sẽ ra hai kết luận khác nhau không? Nếu có, cho Thành một ví dụ cụ thể.
   - *Trả lời:*

---

## 3. Soát nhanh bảng luật (`BR1`–`BR9`)

Điền **`Đồng ý`**, **`Không đồng ý`**, hoặc **`Chưa chắc`** vào cột 3. Nếu `Không đồng ý` hoặc `Chưa chắc`, ghi rõ đề xuất sửa ở cột 4.

| Mã luật            | Tóm tắt quy tắc hiện tại                                                                                                                                                                                            | Đánh giá (`Đồng ý` / `Không đồng ý` / `Chưa chắc`) | Góp ý / Luật nên là gì |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------- | ---------------------------- |
| **BR1**        | Loại phí, thuê, cọc, chuyển nhầm trước khi đọc mã (`Chưa tìm ra`, không tạo nháp); cụm *"không gồm phí"* vẫn dò tiền nhà.                                                                    |                                                                      |                              |
| **BR2**        | Trùng tên & thiếu định danh cứng → `Cần xác nhận`, giữ tất cả ứng viên (kể cả căn đã nộp trong ngày).                                                                                            |                                                                      |                              |
| **BR3.1**      | Chuẩn hóa hoa/thường, khoảng trắng, dấu gạch và viết tắt tên dự án/căn.                                                                                                                                   |                                                                      |                              |
| **BR3.2**      | Mã căn hoặc số HĐ khớp duy nhất mới qua `BR7`; trùng số HĐ hoặc chỉ khớp tên + tiền → `Cần xác nhận`.                                                                                            |                                                                      |                              |
| **BR3.3**      | Một khoản ghi thanh toán nhiều căn → giữ 1 dòng `Cần xác nhận`, hỏi số tiền từng căn.                                                                                                                  |                                                                      |                              |
| **BR4**        | Chỉ dò lịch sử bằng STK gửi đầy đủ (bỏ qua STK che/trống, không dùng TK nhận).                                                                                                                            |                                                                      |                              |
| **BR5.1**      | Khi rõ duy nhất nợ đối chiếu: tính `tiền chuyển − nợ` và gắn `Đủ / Thiếu / Thừa`.                                                                                                                   |                                                                      |                              |
| **BR5.2**      | Rõ căn nhưng nhiều đợt khớp → `Chưa rõ đợt`; thiếu số liệu nợ / chưa rõ nợ → `N/A` theo đúng lý do.                                                                                           |                                                                      |                              |
| **BR6.1–6.3** | Trùng mã GD → kiểm tra nguồn. Khác đợt → loại nghi lặp. Cùng đợt & đủ căn cứ → dòng 1 `Đã rõ`, dòng 2 `Cần xác nhận`; thiếu giờ hoặc thiếu căn cứ ghép đợt → treo cả hai.      |                                                                      |                              |
| **BR7.1–7.3** | Xung đột người chuyển & mã → `Cần xác nhận`, chờ duyệt (dù tiền khớp hay lệch). Chuyển hộ có ghi chú hồ sơ → `Đã rõ` + `chuyen_ho_cho_duyet`; chưa có ghi chú → `Cần xác nhận`. |                                                                      |                              |
| **BR8.1–8.4** | Tạo nháp cho khoản mua nhà chưa rõ; lấy tiền/người nhận từ sao kê (trống → để trống + cảnh báo); không lộ mã căn/số nợ/ghi chú nội bộ.                                                      |                                                                      |                              |
| **BR9.1–9.3** | Thiếu mã: dò tên chuẩn hóa, lịch sử STK, hoặc đúng đợt + đúng số tiền; có ≥ 1 ứng viên → `Cần xác nhận`, không có → `Chưa tìm ra`.                                                     |                                                                      |                              |

---

## 4. Góp ý về Đáp án 20 khoản & Điểm cần cải thiện

1. **Chỗ lệch ở Đáp án 20 khoản (sau khi đối chiếu với Thành ở Việc 2):**

   - Khoản `GD-xx` nào bạn thấy đáp án khóa chưa hợp lý? Vì sao?
   - *Góp ý:*
2. **Đề xuất bổ sung luật mới (nếu `BR1`–`BR9` còn thiếu tình huống thực tế):**

   - Từ các ca bạn tự ra ở Việc 1 hoặc khi giải ở Việc 2, có tình huống nào chưa được `BR1`–`BR9` bao phủ (ví dụ: mã căn trùng giữa 2 dự án, khoản gộp tiền nhà + phí, dữ liệu đầu vào lỗi/bất thường, hoặc ngoại lệ khác)?

   | Tình huống / Ngoại lệ chưa có trong `BR1`–`BR9` | Luật đề xuất (Điều kiện → Kết quả) | Mức độ nghiêm trọng (`Cao` / `Trung bình` / `Thấp`) | Căn cứ nghiệp vụ / Ví dụ |
   | ---------------------------------------------------------- | -------------------------------------------- | ---------------------------------------------------------------- | ------------------------------ |
   |                                                            |                                              |                                                                  |                                |
   |                                                            |                                              |                                                                  |                                |
3. **Insight cần chỉnh hoặc bổ sung:**

   - Insight nào bạn thấy căn cứ còn yếu, chưa sát thực tế hoặc thiếu bối cảnh nghiệp vụ?
   - *Góp ý:*
4. **Cải thiện khác (cấu trúc bảng bàn giao, cột đầu ra, cách ghi chú...):**

   - *Góp ý:*
