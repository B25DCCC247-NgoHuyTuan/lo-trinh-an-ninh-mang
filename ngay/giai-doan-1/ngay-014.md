# Ngày 14. Ôn tập và nghỉ

[← Ngày 13](ngay-013.md) · [Tuần 2](../../giai-doan-1-nen-tang.md#tuan-2) · [Trang chính](../../README.md) · [Ngày 15 →](ngay-015.md)

Giai đoạn 1 · Tuần 2: Hệ điều hành và dòng lệnh · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Dùng được dòng lệnh Windows và Linux ở mức cơ bản mà không cần chuột. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 8. Hệ điều hành làm nhiệm vụ gì](ngay-008.md)
  - [Ngày 9. Windows cơ bản](ngay-009.md)
  - [Ngày 10. Dòng lệnh Linux cơ bản](ngay-010.md)
  - [Ngày 11. Dòng lệnh Windows cơ bản](ngay-011.md)
  - [Ngày 12. Bảo mật hệ điều hành](ngay-012.md)
  - [Ngày 13. Thực hành: Bandit 0 đến 5](ngay-013.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Tiến trình khác dịch vụ ở điểm nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Tiến trình là một chương trình đang chạy. Dịch vụ cũng là tiến trình nhưng chạy nền, do hệ thống quản lý và thường tự khởi động cùng máy.

  </details>

- [ ] **Câu 2.** Vì sao không nên dùng tài khoản Administrator hằng ngày?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Vì chương trình bạn mở sẽ chạy với quyền của bạn. Dính mã độc khi đang là Administrator thì nó dễ chiếm trọn máy.

  </details>

- [ ] **Câu 3.** `find` khác `ls -R` thế nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  `ls -R` chỉ liệt kê mọi thứ. `find` lọc được theo tên, kích thước, quyền, thời gian, chủ sở hữu và chạy lệnh trên từng kết quả.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-014.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 014: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 14.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 014: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 014: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 15. Linux Fundamentals 1](ngay-015.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 13](ngay-013.md) · [Tuần 2](../../giai-doan-1-nen-tang.md#tuan-2) · [Trang chính](../../README.md) · [Ngày 15 →](ngay-015.md)
