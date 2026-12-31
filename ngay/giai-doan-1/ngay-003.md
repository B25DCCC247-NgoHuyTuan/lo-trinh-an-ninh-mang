# Ngày 3. Bên trong một máy tính

[← Ngày 2](ngay-002.md) · [Tuần 1](../../giai-doan-1-nen-tang.md#tuan-1) · [Trang chính](../../README.md) · [Ngày 4 →](ngay-004.md)

Giai đoạn 1 · Tuần 1: Làm quen ngành và dựng phòng lab · 1,5-2 giờ

## 1. Hôm nay học gì

- CPU, RAM, ổ đĩa, firmware/BIOS/UEFI, quá trình khởi động
- Máy chủ, máy trạm, thiết bị nhúng

**Xong khi:** Vẽ được các bước từ lúc bấm nguồn tới lúc hiện màn hình đăng nhập

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 2. Pháp luật và an toàn cá nhân](ngay-002.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Ý chính cần hiểu

Khi bấm nguồn: firmware (UEFI/BIOS) kiểm tra phần cứng, tìm ổ khởi động, nạp boot loader; boot loader nạp kernel; kernel khởi động các dịch vụ rồi mới tới màn hình đăng nhập. Mỗi mắt xích đều có thể bị tấn công, nên mới có Secure Boot.

### Việc phải làm

- [ ] Room TryHackMe: Inside a Computer System
- [ ] Room TryHackMe: Computer Types

### Làm từng bước

1. Làm 2 room theo thứ tự ghi ở trên.
2. Trên Windows mở Task Manager, tab **Performance**: ghi lại CPU, RAM, loại ổ đĩa của máy bạn.
3. Bấm Win+R, gõ `msinfo32`, tìm dòng **BIOS Mode** và **Secure Boot State**.
4. Vẽ ra giấy 5 ô từ "bấm nguồn" tới "màn hình đăng nhập", mỗi ô một câu giải thích.

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Bên trong một máy tính. Nội dung: CPU, RAM, ổ đĩa, firmware/BIOS/UEFI, quá trình khởi động; máy chủ, máy trạm, thiết bị nhúng. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Vẽ được các bước từ lúc bấm nguồn tới lúc hiện màn hình đăng nhập**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-003.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 003: Bên trong một máy tính`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 3.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 003: Bên trong một máy tính` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 003: Bên trong một máy tính"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 4. Client-server, ảo hóa, cloud](ngay-004.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 2](ngay-002.md) · [Tuần 1](../../giai-doan-1-nen-tang.md#tuan-1) · [Trang chính](../../README.md) · [Ngày 4 →](ngay-004.md)
