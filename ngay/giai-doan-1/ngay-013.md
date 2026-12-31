# Ngày 13. Thực hành: Bandit 0 đến 5

[← Ngày 12](ngay-012.md) · [Tuần 2](../../giai-doan-1-nen-tang.md#tuan-2) · [Trang chính](../../README.md) · [Ngày 14 →](ngay-014.md)

Giai đoạn 1 · Tuần 2: Hệ điều hành và dòng lệnh · buổi thực hành, 2,5-3 giờ

## 1. Hôm nay học gì

- SSH là gì, cách đọc đề Bandit

**Xong khi:** Qua level 5 và giải thích được từng lệnh

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 12. Bảo mật hệ điều hành](ngay-012.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Ý chính cần hiểu

SSH cho bạn điều khiển máy khác bằng dòng lệnh qua kênh mã hóa. Bandit là trò chơi nhiều level: mật khẩu tìm được ở level này là chìa khóa vào level sau.

### Việc phải làm

- [ ] OverTheWire Bandit level 0-5
- [ ] Ghi lệnh đã dùng và lý do, không ghi mật khẩu của từng level lên repo công khai

### Làm từng bước

1. Mở https://overthewire.org/wargames/bandit/ và đọc trang Level 0.
2. Kết nối: `ssh bandit0@bandit.labs.overthewire.org -p 2220`, mật khẩu level 0 ghi ngay trên trang.
3. Mỗi level: đọc mục tiêu, `ls -la`, thử, lấy mật khẩu, lưu vào trình quản lý mật khẩu, `exit`, vào level sau.
4. Gặp file tên lạ (dấu `-`, có khoảng trắng, file ẩn): nghĩ tới `./` đứng trước, dấu nháy, `ls -a`.
5. Kẹt thì đọc `man` của các lệnh trang đó gợi ý trước khi tìm lời giải.
6. Ghi cho mỗi level: lệnh đã dùng và vì sao. Không ghi mật khẩu.

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Thực hành: Bandit 0 đến 5. Nội dung: SSH là gì, cách đọc đề Bandit. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Qua level 5 và giải thích được từng lệnh**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-013.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 013: Thực hành: Bandit 0 đến 5`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 13.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-013/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-013` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 013: Thực hành: Bandit 0 đến 5` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 013: Thực hành: Bandit 0 đến 5"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 14. Ôn tập và nghỉ](ngay-014.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 12](ngay-012.md) · [Tuần 2](../../giai-doan-1-nen-tang.md#tuan-2) · [Trang chính](../../README.md) · [Ngày 14 →](ngay-014.md)
