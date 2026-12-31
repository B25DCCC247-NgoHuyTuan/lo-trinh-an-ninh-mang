# Ngày 8. Hệ điều hành làm nhiệm vụ gì

[← Ngày 7](ngay-007.md) · [Tuần 2](../../giai-doan-1-nen-tang.md#tuan-2) · [Trang chính](../../README.md) · [Ngày 9 →](ngay-009.md)

Giai đoạn 1 · Tuần 2: Hệ điều hành và dòng lệnh · 1,5-2 giờ

## 1. Hôm nay học gì

- Kernel, tiến trình, bộ nhớ, driver, user mode và kernel mode, system call

**Xong khi:** Giải thích được chuyện gì xảy ra khi bấm đúp một file .exe

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 7. Ôn tập và nghỉ](ngay-007.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Ý chính cần hiểu

Kernel là phần lõi điều khiển phần cứng. Chương trình thường chạy ở user mode, muốn đọc file hay gửi mạng phải nhờ kernel qua system call. Chiếm được kernel là chiếm cả máy, nên lỗi ở driver và kernel rất nghiêm trọng.

### Việc phải làm

- [ ] Room TryHackMe: Operating Systems: Introduction

### Làm từng bước

1. Làm room, ghi lại định nghĩa kernel, process, driver bằng lời của bạn.
2. Trên Windows mở Task Manager > **Details**: tìm PID của trình duyệt, xem nó chạy bằng tài khoản nào.
3. Trên Ubuntu: `ps aux | head`, đọc các cột USER, PID, COMMAND.
4. Chạy `strace -c ls` (cài bằng `sudo apt install strace`) để thấy một lệnh đơn giản cũng gọi rất nhiều system call.

<details><summary>Chuyện gì xảy ra khi bấm đúp .exe</summary>

Explorer yêu cầu Windows tạo tiến trình; Defender quét file; nếu cần quyền cao thì UAC hỏi; kernel cấp bộ nhớ, nạp file .exe và các DLL; luồng chính bắt đầu chạy.

</details>

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Hệ điều hành làm nhiệm vụ gì. Nội dung: Kernel, tiến trình, bộ nhớ, driver, user mode và kernel mode, system call. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Giải thích được chuyện gì xảy ra khi bấm đúp một file .exe**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-008.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 008: Hệ điều hành làm nhiệm vụ gì`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 8.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 008: Hệ điều hành làm nhiệm vụ gì` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 008: Hệ điều hành làm nhiệm vụ gì"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 9. Windows cơ bản](ngay-009.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 7](ngay-007.md) · [Tuần 2](../../giai-doan-1-nen-tang.md#tuan-2) · [Trang chính](../../README.md) · [Ngày 9 →](ngay-009.md)
