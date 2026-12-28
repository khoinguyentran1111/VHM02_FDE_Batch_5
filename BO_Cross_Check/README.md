# Gói chấm chéo cục bộ — Đề 2 (Địa ốc Mây Xanh)

Gói này dùng để nhờ BO - bạn Gấm - chấm chéo độc lập.

## Bối cảnh

Địa ốc Mây Xanh là chủ đầu tư hư cấu có nghiệp vụ bán nhà và cho thuê hộ chủ căn (toàn bộ dữ liệu đều là giả lập). Skill hỗ trợ nhân viên thu tiền đối soát sao kê ngân hàng với danh sách công nợ và lịch sử chuyển khoản để:

- Phân loại từng giao dịch vào một trong ba trạng thái: **`Đã rõ`**, **`Cần xác nhận`**, hoặc **`Chưa tìm ra`**, kèm tình trạng số tiền (`Đủ / Thiếu / Thừa / Chưa rõ đợt / N/A / Ngoài phạm vi`).
- Chặn chốt nhầm căn khi có xung đột, nghi chuyển lặp hoặc một khoản ghi cho nhiều căn; gom bằng chứng và câu hỏi xác minh để bàn giao cho **bộ phận CSKH/Sale**.
- Soạn bản nháp hỏi người chuyển với thông tin tối thiểu an toàn (không để lộ mã căn hay số nợ nội bộ).

**Mục đích chấm chéo:** Bộ insight và bảng luật (`BR1`–`BR9`) hiện do Thành tự tổng hợp và chốt nhãn, nên cần góc nhìn BO kiểm tra độc lập xem cách ra đề, cách giải tay và bộ luật đã sát nghiệp vụ chưa.

## Bạn làm gì

Làm theo thứ tự dưới đây. Làm **Việc 1** trước khi đọc bảng luật để các ca bạn ra không bị luật dẫn dắt.

| Việc                                    | File mở                                                      | Điền gì                                                                                                                                                                  |
| ---------------------------------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Ra 15–20 khoản tiền mới** | `1_RaCaMoi/CaMoi_MAU.xlsx` và `1_RaCaMoi/DapAn_MAU.xlsx` | Đổi `MAU` thành `<tên bạn>`. Bịa sao kê, công nợ giả và tự chốt đáp án của bạn.                                                                       |
| **2. Tự giải 20 khoản**         | `2_GiaiCaKin/PhieuGiai_20khoan_MAU.xlsx`                    | Đổi `MAU` thành `<tên bạn>`. Tự giải và điền các ô vàng (`KetLuan`, `MaCan_Hoac_UngVien`, `TinhTrangSoTien`, `LuatApDung`, `LyDo`, `PhanVan`). |
| **3. Góp ý BO (ruleset & đáp án)** | `3_BO_Feedback/BO_Feedback_MAU.md`                         | Đổi `MAU` thành `<tên bạn>`. Đọc 2 file `Define/`, trả lời 5 câu hỏi, soát nhanh `BR1`–`BR9` và góp ý đáp án/cải thiện.                    |

## Quy tắc cần giữ

1. **Tự giải một mình:** Không chạy skill, không hỏi AI, không trao đổi đáp án với người chấm khác trước khi gửi.
2. **Chỉ dùng dữ liệu giả:** Không dùng tên khách, STK, số hợp đồng hay mã căn thật.

## Cách gửi lại cho Thành

Gửi file trực tiếp qua **Teams cho Thành** (không push bài làm lên nhánh Git công khai để giữ kín đáp án). Đổi `MAU` trong tên file thành `Gam`:

- **Việc 1:**
  1. Gửi trước `CaMoi_Gam.xlsx` qua Teams để Thành chạy skill đúng 1 lượt và gửi lại kết quả.
  2. Sau khi nhận được kết quả của skill, Gấm mới gửi `DapAn_Gam.xlsx` để hai bên đối chiếu (nhờ vậy Thành không biết trước đáp án khi chạy).
- **Việc 2:**
  - Gửi `PhieuGiai_20khoan_Gam.xlsx` qua Teams. Sau khi nhận bài, Thành sẽ gửi lại file đáp án khóa để hai bên cùng so từng khoản và tìm căn cứ cho những chỗ lệch.
- **Việc 3:**
  - Sau khi xong Việc 1 và Việc 2, điền `BO_Feedback_Gam.md` (hoặc nhắn trực tiếp) gửi lại qua Teams cho Thành.
