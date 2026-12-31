# Ngày 81. Mật khẩu yếu trông ra sao

[← Ngày 80](ngay-080.md) · [Tuần 12](../../giai-doan-1-nen-tang.md#tuan-12) · [Trang chính](../../README.md) · [Ngày 82 →](ngay-082.md)

Giai đoạn 1 · Tuần 12: Mật mã và tổng kết giai đoạn 1 · 1,5-2 giờ

## 1. Hôm nay học gì

- Tấn công từ điển và vét cạn trên hash

**Xong khi:** So sánh thời gian phá MD5 và bcrypt với cùng một mật khẩu yếu

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 80. Hàm băm](ngay-080.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Ý chính cần hiểu

Dò hash là băm thử từng từ trong danh sách rồi so sánh. Hàm băm càng chậm, thử càng ít.

### Việc phải làm

- [ ] Room TryHackMe: John the Ripper: The Basics
- [ ] Chỉ dùng hash do bạn tạo hoặc của room

### Làm từng bước

1. Làm room. **Chỉ dùng hash bạn tự tạo hoặc của room.**
2. Trên Kali giải nén danh sách từ: `sudo gunzip /usr/share/wordlists/rockyou.txt.gz`.
3. Tạo hash của cùng mật khẩu yếu `sunshine1`: một file MD5, một file bcrypt.
4. `john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt md5.txt`, rồi `john --format=bcrypt --wordlist=/usr/share/wordlists/rockyou.txt bcrypt.txt`.
5. Ghi số lần thử mỗi giây (c/s) của hai loại và thời gian tìm ra.
6. Viết 2 câu: kết quả này nói gì về cách lưu mật khẩu trong app của bạn?

<details><summary>Tạo file hash cho John</summary>

`htpasswd -bnBC 10 "" sunshine1` in ra chuỗi có dấu `:` ở đầu (vì tên người dùng để trống). Bỏ dấu `:` đó đi, chỉ giữ phần `$2y$...` vào file bcrypt, nếu không John báo sai định dạng.

</details>

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Mật khẩu yếu trông ra sao. Nội dung: Tấn công từ điển và vét cạn trên hash. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **So sánh thời gian phá MD5 và bcrypt với cùng một mật khẩu yếu**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-081.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 081: Mật khẩu yếu trông ra sao`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 81.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-081/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-081` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 081: Mật khẩu yếu trông ra sao` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 081: Mật khẩu yếu trông ra sao"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 82. Hai góc nhìn](ngay-082.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 80](ngay-080.md) · [Tuần 12](../../giai-doan-1-nen-tang.md#tuan-12) · [Trang chính](../../README.md) · [Ngày 82 →](ngay-082.md)
