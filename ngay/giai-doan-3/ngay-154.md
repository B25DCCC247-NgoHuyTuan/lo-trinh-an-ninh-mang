# Ngày 154. Ôn tập và nghỉ

[← Ngày 153](ngay-153.md) · [Tuần 22](../../giai-doan-3-bao-mat-web.md#tuan-22) · [Trang chính](../../README.md) · [Ngày 155 →](ngay-155.md)

Giai đoạn 3 · Tuần 22: SQL injection · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Hiểu tận gốc lỗi kinh điển, từ khai thác tới cách sửa đúng. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 148. SQLi cơ bản](ngay-148.md)
  - [Ngày 149. UNION phần 1](ngay-149.md)
  - [Ngày 150. UNION phần 2](ngay-150.md)
  - [Ngày 151. Blind SQLi phần 1](ngay-151.md)
  - [Ngày 152. Blind SQLi phần 2](ngay-152.md)
  - [Ngày 153. Thực hành: sửa và phát hiện](ngay-153.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Vì sao lọc dấu nháy không phải cách sửa đúng?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Vì còn nhiều cách chèn khác (không cần dấu nháy, dùng mã hóa, dùng số) nên lọc dấu nháy dễ sót. Cách đúng là tham số hóa: dữ liệu không bao giờ được coi là câu lệnh.

  </details>

- [ ] **Câu 2.** Blind SQLi lấy dữ liệu ra bằng cách nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Blind SQLi lấy dữ liệu bằng cách suy luận từng chút: gửi điều kiện đúng/sai rồi xem trang phản hồi khác nhau, hoặc đo thời gian (lệnh gây trễ), lần ra từng ký tự.

  </details>

- [ ] **Câu 3.** Tài khoản CSDL của app nên có quyền gì?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Tài khoản CSDL của app nên có quyền tối thiểu: chỉ đọc/ghi đúng bảng cần, không dùng tài khoản quản trị, không được xóa bảng hay đọc bảng hệ thống.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-3/ngay-154.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 154: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-3-bao-mat-web.md)**, nhấn Ctrl+F tìm `Ngày 154.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 154: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-3-bao-mat-web.md
git commit -m "Ngày 154: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 155. Reflected XSS](ngay-155.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 153](ngay-153.md) · [Tuần 22](../../giai-doan-3-bao-mat-web.md#tuan-22) · [Trang chính](../../README.md) · [Ngày 155 →](ngay-155.md)
