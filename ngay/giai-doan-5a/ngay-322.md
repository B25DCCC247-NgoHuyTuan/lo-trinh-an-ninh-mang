# Ngày 322. Ôn tập và nghỉ

[← Ngày 321](ngay-321.md) · [Tuần 46](../../giai-doan-5a-soc-dfir.md#tuan-46) · [Trang chính](../../README.md) · [Ngày 323 →](ngay-323.md)

Giai đoạn 5, nhánh A · Tuần 46: Ứng phó sự cố, săn tìm, cloud · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Chủ động đi tìm và xử lý sự cố trên cả cloud. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 316. Kế hoạch ứng phó](ngay-316.md)
  - [Ngày 317. Diễn tập trên giấy](ngay-317.md)
  - [Ngày 318. Săn tìm mối đe dọa](ngay-318.md)
  - [Ngày 319. Log AWS](ngay-319.md)
  - [Ngày 320. Log Microsoft 365 và Entra ID](ngay-320.md)
  - [Ngày 321. Thực hành: sự cố mô phỏng](ngay-321.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Săn tìm khác giám sát thế nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Săn tìm là CHỦ ĐỘNG đặt giả thuyết rồi đi tìm bằng chứng kẻ tấn công có thể đã lọt qua; giám sát là chờ cảnh báo tự kêu. Săn tìm tìm được thứ chưa có luật nào bắt.

  </details>

- [ ] **Câu 2.** Khi nào thông báo cho lãnh đạo, khi nào cho cơ quan chức năng?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Thông báo lãnh đạo khi sự cố ảnh hưởng nghiệp vụ, dữ liệu, hoặc cần quyết định (ngừng dịch vụ, chi tiền); thông báo cơ quan chức năng khi luật yêu cầu (lộ dữ liệu cá nhân) hoặc cần hỗ trợ điều tra. Theo quy định và playbook.

  </details>

- [ ] **Câu 3.** Khóa AWS bị lộ: 5 việc đầu tiên?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Khóa AWS lộ, 5 việc: (1) vô hiệu/khóa ngay access key đó; (2) tạo khóa mới cho dịch vụ hợp lệ; (3) xem CloudTrail khóa đã bị dùng làm gì; (4) kiểm tra tài nguyên lạ (máy ảo, user IAM mới); (5) thu hồi quyền thừa, bật cảnh báo, và tìm vì sao khóa lộ (thường là lọt lên Git).

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-5a/ngay-322.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 322: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-5a-soc-dfir.md)**, nhấn Ctrl+F tìm `Ngày 322.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 322: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-5a-soc-dfir.md
git commit -m "Ngày 322: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 323. SOAR tại nhà](ngay-323.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 321](ngay-321.md) · [Tuần 46](../../giai-doan-5a-soc-dfir.md#tuan-46) · [Trang chính](../../README.md) · [Ngày 323 →](ngay-323.md)
