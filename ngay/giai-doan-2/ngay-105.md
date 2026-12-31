# Ngày 105. Ôn tập và nghỉ

[← Ngày 104](ngay-104.md) · [Tuần 15](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-15) · [Trang chính](../../README.md) · [Ngày 106 →](ngay-106.md)

Giai đoạn 2 · Tuần 15: Khai thác cơ bản trong lab · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Hiểu một cuộc xâm nhập diễn ra thế nào để biết chặn và phát hiện nó. Chỉ làm trên room hoặc máy ảo của bạn. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 99. Quy trình tấn công](ngay-099.md)
  - [Ngày 100. Shell là gì](ngay-100.md)
  - [Ngày 101. Metasploit phần 1](ngay-101.md)
  - [Ngày 102. Metasploit phần 2](ngay-102.md)
  - [Ngày 103. Sau khai thác](ngay-103.md)
  - [Ngày 104. Thực hành: Blue](ngay-104.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Reverse shell vì sao hay lọt tường lửa hơn bind shell?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Reverse shell cho máy nạn nhân chủ động nối RA NGOÀI tới kẻ tấn công, đi theo chiều mà tường lửa thường cho phép ra. Bind shell mở một cổng nghe trên nạn nhân, mà tường lửa vào thường chặn.

  </details>

- [ ] **Câu 2.** Bản vá MS17-010 có trước hay sau WannaCry?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Bản vá MS17-010 ra tháng 3/2017, TRƯỚC WannaCry (tháng 5/2017). Những máy chưa cài bản vá đó mới bị.

  </details>

- [ ] **Câu 3.** Dấu hiệu nào trong log cho thấy EternalBlue?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Dấu hiệu EternalBlue: lưu lượng SMBv1 bất thường tới cổng 445, chuỗi gói trans2 lạ; trên máy có tiến trình con sinh ra từ dịch vụ; IDS kêu luật cho CVE-2017-0144.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-2/ngay-105.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 105: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-2-an-ninh-mang-can-ban.md)**, nhấn Ctrl+F tìm `Ngày 105.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 105: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-2-an-ninh-mang-can-ban.md
git commit -m "Ngày 105: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 106. Ứng dụng web và Burp](ngay-106.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 104](ngay-104.md) · [Tuần 15](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-15) · [Trang chính](../../README.md) · [Ngày 106 →](ngay-106.md)
