# Ngày 15. Linux Fundamentals 1

[← Ngày 14](ngay-014.md) · [Tuần 3](../../giai-doan-1-nen-tang.md#tuan-3) · [Trang chính](../../README.md) · [Ngày 16 →](ngay-016.md)

Giai đoạn 1 · Tuần 3: Linux phần 1: file, quyền, người dùng · 1,5-2 giờ

## 1. Hôm nay học gì

- Cấu trúc thư mục `/etc /var /home /tmp /opt`, chuyển hướng `>` `>>`, nối lệnh bằng ống `|`

**Xong khi:** Giải thích được `cat a.txt | grep x > b.txt`

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 14. Ôn tập và nghỉ](ngay-014.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Ý chính cần hiểu

`>` ghi đè file, `>>` ghi nối vào cuối. Dấu `|` đưa kết quả lệnh trước làm đầu vào cho lệnh sau. Nhờ vậy nhiều lệnh nhỏ ghép thành một công cụ lớn.

### Việc phải làm

- [ ] Room TryHackMe: Linux Fundamentals Part 1

### Làm từng bước

1. Làm room.
2. Đi một vòng: `ls /etc | less`, `ls /var/log`, `ls -la /tmp`, `ls /opt`. Ghi mỗi thư mục chứa gì.
3. Thử khác biệt: `echo mot > a.txt`, `echo hai >> a.txt`, `cat a.txt`; rồi `echo ba > a.txt`, `cat a.txt`.
4. Thử ống: `cat /etc/passwd | grep bash | wc -l`.

<details><summary>Giải thích cat a.txt | grep x > b.txt</summary>

`cat` đọc file, `grep x` giữ lại dòng có chữ x, `>` ghi kết quả vào `b.txt` và xóa nội dung cũ của `b.txt` nếu có.

</details>

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Linux Fundamentals 1. Nội dung: Cấu trúc thư mục /etc /var /home /tmp /opt, chuyển hướng > >>, nối lệnh bằng ống |. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Giải thích được `cat a.txt | grep x > b.txt`**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-015.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 015: Linux Fundamentals 1`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 15.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 015: Linux Fundamentals 1` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 015: Linux Fundamentals 1"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 16. Linux Fundamentals 2](ngay-016.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 14](ngay-014.md) · [Tuần 3](../../giai-doan-1-nen-tang.md#tuan-3) · [Trang chính](../../README.md) · [Ngày 16 →](ngay-016.md)
