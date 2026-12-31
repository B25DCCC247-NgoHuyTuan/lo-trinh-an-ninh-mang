# Ngày 77. Ôn tập và nghỉ

[← Ngày 76](ngay-076.md) · [Tuần 11](../../giai-doan-1-nen-tang.md#tuan-11) · [Trang chính](../../README.md) · [Ngày 78 →](ngay-078.md)

Giai đoạn 1 · Tuần 11: Python cho an ninh mạng · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Tự viết công cụ nhỏ thay vì chỉ biết bấm công cụ có sẵn. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 71. Python căn bản](ngay-071.md)
  - [Ngày 72. File và biểu thức chính quy](ngay-072.md)
  - [Ngày 73. Socket](ngay-073.md)
  - [Ngày 74. HTTP bằng Python](ngay-074.md)
  - [Ngày 75. Tổ chức công cụ](ngay-075.md)
  - [Ngày 76. Thực hành: công cụ đầu tiên](ngay-076.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Khi nào cần `timeout` cho socket?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Luôn luôn khi nối ra ngoài. Không có timeout thì một máy không trả lời sẽ làm treo cả script.

  </details>

- [ ] **Câu 2.** Dùng AI viết script thì bạn kiểm tra bằng cách nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Đọc và giải thích từng dòng, chạy trong máy ảo, thử với dữ liệu đã biết đáp án và với đầu vào lạ, xem nó gọi mạng hay xóa file gì không.

  </details>

- [ ] **Câu 3.** Vì sao không được đẩy mật khẩu, API key lên GitHub?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Có máy tự động quét GitHub tìm khóa trong vài phút. Xóa ở commit sau không đủ vì vẫn còn trong lịch sử; phải thu hồi khóa đó ngay.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-077.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 077: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 77.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 077: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 077: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 78. CIA và khái niệm mật mã](ngay-078.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 76](ngay-076.md) · [Tuần 11](../../giai-doan-1-nen-tang.md#tuan-11) · [Trang chính](../../README.md) · [Ngày 78 →](ngay-078.md)
