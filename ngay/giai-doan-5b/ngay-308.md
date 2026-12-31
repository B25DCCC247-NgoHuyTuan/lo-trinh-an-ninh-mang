# Ngày 308. Ôn tập và nghỉ

[← Ngày 307](ngay-307.md) · [Tuần 44](../../giai-doan-5b-pentest.md#tuan-44) · [Trang chính](../../README.md) · [Ngày 309 →](ngay-309.md)

Giai đoạn 5, nhánh B · Tuần 44: Leo thang đặc quyền · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Từ người dùng thường tới quản trị trên Linux và Windows. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 302. Rà cấu hình máy](ngay-302.md)
  - [Ngày 303. Linux: liệt kê](ngay-303.md)
  - [Ngày 304. Linux: khai thác](ngay-304.md)
  - [Ngày 305. Linux: tự động](ngay-305.md)
  - [Ngày 306. Windows](ngay-306.md)
  - [Ngày 307. Thực hành: tự tạo rồi tự tìm](ngay-307.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** `sudo -l` cho biết gì?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  `sudo -l` cho biết người dùng hiện tại được phép chạy lệnh gì bằng sudo. Đây là việc đầu tiên khi leo quyền trên Linux: một lệnh sudo cấu hình sai thường mở đường lên root.

  </details>

- [ ] **Câu 2.** Vì sao cron chạy bằng root với script ai cũng sửa được là nguy hiểm?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Vì cron chạy script đó bằng quyền root theo lịch; nếu ai cũng sửa được script, kẻ tấn công chỉ cần ghi lệnh của mình vào đó rồi đợi cron chạy bằng root.

  </details>

- [ ] **Câu 3.** Phòng thủ phát hiện leo quyền bằng log nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Phòng thủ phát hiện leo quyền qua: log tạo tiến trình (execve, Event 4688), log sudo và `auth.log`, auditd theo dõi file nhạy cảm, và cảnh báo khi một tiến trình đổi sang UID 0.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-5b/ngay-308.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 308: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-5b-pentest.md)**, nhấn Ctrl+F tìm `Ngày 308.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 308: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-5b-pentest.md
git commit -m "Ngày 308: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 309. Xác thực trong AD](ngay-309.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 307](ngay-307.md) · [Tuần 44](../../giai-doan-5b-pentest.md#tuan-44) · [Trang chính](../../README.md) · [Ngày 309 →](ngay-309.md)
