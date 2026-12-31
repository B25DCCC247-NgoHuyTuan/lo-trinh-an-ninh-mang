# Ngày 84. Ôn tập và nghỉ

[← Ngày 83](ngay-083.md) · [Tuần 12](../../giai-doan-1-nen-tang.md#tuan-12) · [Trang chính](../../README.md) · [Ngày 85 →](../giai-doan-2/ngay-085.md)

Giai đoạn 1 · Tuần 12: Mật mã và tổng kết giai đoạn 1 · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Dùng đúng mã hóa, băm, chữ ký số và kiểm tra lại toàn bộ nền tảng. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 78. CIA và khái niệm mật mã](ngay-078.md)
  - [Ngày 79. Mã khóa công khai](ngay-079.md)
  - [Ngày 80. Hàm băm](ngay-080.md)
  - [Ngày 81. Mật khẩu yếu trông ra sao](ngay-081.md)
  - [Ngày 82. Hai góc nhìn](ngay-082.md)
  - [Ngày 83. Bài kiểm tra giai đoạn 1](ngay-083.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Từ gõ URL đến hiện trang: kể đủ DNS, TCP, TLS, HTTP

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  DNS tìm IP; TCP bắt tay 3 bước; TLS kiểm tra chứng chỉ và thống nhất khóa; HTTP gửi request, nhận response; trình duyệt dựng trang và tải tiếp tài nguyên.

  </details>

- [ ] **Câu 2.** Encode, encrypt, hash khác nhau thế nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Encode đổi dạng, ai cũng đổi ngược. Encrypt cần khóa để đổi ngược. Hash một chiều, dùng để kiểm tra.

  </details>

- [ ] **Câu 3.** Phần nào yếu nhất của bạn sau 12 tuần?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Câu này không có đáp án chung. Xem lại các ô chưa tích và mục "Chỗ kẹt" trong nhật ký 12 tuần, chọn đúng 2 chủ đề để ôn.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-084.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 084: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 84.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 084: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 084: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 85. Nguyên lý nền](../giai-doan-2/ngay-085.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 83](ngay-083.md) · [Tuần 12](../../giai-doan-1-nen-tang.md#tuan-12) · [Trang chính](../../README.md) · [Ngày 85 →](../giai-doan-2/ngay-085.md)
