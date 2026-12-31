# Lộ trình học an ninh mạng từ con số 0

350 ngày học, chia thành 50 tuần và 6 giai đoạn. Mỗi ngày ghi rõ: học gì, làm gì, và khi nào được coi là xong.

- **Thời lượng:** ngày thường 1,5-2 giờ, ngày thứ sáu trong tuần 2,5-3 giờ (thực hành), ngày thứ bảy 45 phút (ôn tập rồi nghỉ). Tổng khoảng 600 giờ.
- **Đích đến:** đủ năng lực ứng tuyển thực tập hoặc fresher vị trí SOC analyst, pentester hoặc security engineer, kèm portfolio để chứng minh. Lộ trình không bảo đảm có việc; phần quyết định là những gì bạn tự làm được.
- **Trước khi thực hành:** đọc [phap-luat.md](phap-luat.md). Chỉ thử trên máy ảo của bạn hoặc nền tảng cho phép.

## Lộ trình tổng quan

| Giai đoạn | Tuần | Ngày | Bạn làm được gì khi xong | Mốc nếu bắt đầu 04/01/2027 |
|---|---|---|---|---|
| [1. Nền tảng](giai-doan-1-nen-tang.md) | 1-12 | 1-84 | Quản trị Linux, đọc gói tin, hiểu web, viết công cụ Python nhỏ | xong 28/03/2027 |
| [2. An ninh mạng căn bản](giai-doan-2-an-ninh-mang-can-ban.md) | 13-19 | 85-133 | Hiểu cả tấn công lẫn phòng thủ, đạt 80% đề thử Security+ | xong 16/05/2027 |
| [3. Bảo mật web](giai-doan-3-bao-mat-web.md) | 20-27 | 134-189 | Tìm, khai thác trong lab và sửa lỗi web, viết báo cáo pentest | xong 11/07/2027 |
| [4. Phòng thủ và giám sát](giai-doan-4-soc-phong-thu.md) | 28-37 | 190-259 | Dùng SIEM, điều tra sự cố, viết báo cáo sự cố | xong 19/09/2027 |
| 5. Chuyên sâu, chọn một: [A. SOC và điều tra số](giai-doan-5a-soc-dfir.md) hoặc [B. Pentest](giai-doan-5b-pentest.md) | 38-47 | 260-329 | Có dự án lớn để kể khi phỏng vấn | xong 28/11/2027 |
| [6. Xin việc](giai-doan-6-xin-viec.md) | 48-50 | 330-350 | CV, portfolio, luyện phỏng vấn, nộp đơn | xong 19/12/2027 |

Mốc ngày ở trên là trường hợp học liền mạch. Cộng Tết và các kỳ thi ở trường, tính khoảng 13-14 tháng là thực tế.

<a id="mot-ngay-hoc"></a>

## Một ngày học

**Bắt đầu ở đây: [Ngày 1](ngay/giai-doan-1/ngay-001.md).** Mỗi ngày có một trang riêng, đi từ trên xuống dưới là đủ:

1. **Hôm nay học gì:** nội dung và dòng "Xong khi", tức là đích của ngày.
2. **Trước khi bắt đầu:** xem lại hôm trước, chuẩn bị máy ảo.
3. **Hướng dẫn học:** ý chính, việc phải làm, các bước.
4. **Học xong thì làm gì:** tự kiểm tra, viết nhật ký, tích việc đã làm, đẩy lên GitHub, xem trước ngày mai.
5. **Nhật ký:** chỗ để bạn viết, ở cuối trang.

Cuối trang nào cũng có nút chuyển sang ngày kế tiếp. Muốn biết mình đang ở đâu thì mở file giai đoạn, tìm ngày đầu tiên chưa tích.

Giai đoạn 1 (ngày 1-84) có các bước, lệnh cụ thể và đáp án câu hỏi ôn tập. Từ giai đoạn 2, trang mỗi ngày hướng dẫn cách làm theo từng loại bài (room, lab, cài đặt, viết báo cáo), ít cầm tay chỉ việc hơn.

Lần đầu dùng GitHub: đọc [huong-dan-github.md](huong-dan-github.md).

## Quy tắc

1. Đi theo **số ngày**, không theo ngày trên lịch. Bận thì dừng, quay lại học tiếp đúng ngày đang dở. Đừng học dồn 3 ngày vào 1.
2. **"Xong khi" mới là điều kiện để đi tiếp**, không phải "đã xem hết video".
3. Kẹt quá 45 phút: xem gợi ý. Kẹt quá 90 phút: xem lời giải, rồi hôm sau tự làm lại từ đầu.
4. Cuối mỗi giai đoạn có bài kiểm tra. Chưa đạt thì ôn thêm một tuần. Chậm một tuần rẻ hơn hổng nền.

## Vài lựa chọn nên biết trước

- **Đã học một phần ở trường (Linux, SQL, web)?** Đọc mục "Xong khi" của ngày đó. Làm được ngay thì đánh dấu và sang ngày kế tiếp.
- **Vì sao học cả phòng thủ lẫn tấn công trước khi chọn nhánh?** Người phòng thủ cần biết kẻ tấn công làm gì, người tấn công thử cần biết mình bị phát hiện ra sao. Bạn cũng chỉ biết mình hợp phía nào sau khi đã làm thử cả hai.
- **Dùng AI thế nào?** Nhờ AI giải thích và soát lại, nhưng tự làm lab trước. Từ tuần 11 trở đi, code AI viết ra bạn phải giải thích được từng dòng. Không dán dữ liệu thật, khóa hay log công ty vào chatbot công cộng.
- **Tiếng Anh:** phần lớn tài liệu là tiếng Anh. Mỗi ngày ghi 5 thuật ngữ mới kèm nghĩa vào nhật ký.

## Tài liệu trong repo

| File | Nội dung |
|---|---|
| [ngay/](ngay/) | Trang hướng dẫn riêng của từng ngày |
| [huong-dan-github.md](huong-dan-github.md) | Tích ô, viết nhật ký, đẩy bài lên GitHub, xử lý lỗi hay gặp |
| [phap-luat.md](phap-luat.md) | Ranh giới pháp luật và quy tắc an toàn |
| [tai-nguyen.md](tai-nguyen.md) | Trang học, chi phí, cấu hình máy, cách học không tốn tiền |
| [chung-chi.md](chung-chi.md) | Chứng chỉ nào, khi nào nên thi |
| [mau/](mau/) | Mẫu nhật ký rời, phiếu cảnh báo, báo cáo sự cố, báo cáo pentest |

Nội dung khóa học, giá và quy định được đối chiếu lần cuối vào 31/12/2026. Các trang học hay đổi tên bài; nếu không thấy một room, tìm theo tên chủ đề.
