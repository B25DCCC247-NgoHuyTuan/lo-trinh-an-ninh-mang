# Ngày 85. Nguyên lý nền

[← Ngày 84](../giai-doan-1/ngay-084.md) · [Tuần 13](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-13) · [Trang chính](../../README.md) · [Ngày 86 →](ngay-086.md)

Giai đoạn 2 · Tuần 13: Nguyên lý bảo mật · 1,5-2 giờ

## 1. Hôm nay học gì

- CIA, AAA, phòng thủ nhiều lớp, quyền tối thiểu, zero trust

**Xong khi:** Áp dụng được 4 nguyên lý vào app đăng nhập của bạn

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 84. Ôn tập và nghỉ](../giai-doan-1/ngay-084.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Ý chính cần hiểu

CIA là ba mục tiêu của bảo mật: Bí mật (Confidentiality), Toàn vẹn (Integrity), Sẵn sàng (Availability). AAA là cách thực thi: Xác thực (bạn là ai), Phân quyền (được làm gì), Ghi vết (đã làm gì). Phòng thủ nhiều lớp đặt nhiều rào để một lớp thủng vẫn còn lớp sau; quyền tối thiểu và zero trust giảm thiệt hại khi một phần bị chiếm.

### Việc phải làm

- [ ] Room TryHackMe: Security Principles
- [ ] Xem 3-4 video Professor Messer, Domain 1 ([danh sách SY0-701](https://www.youtube.com/playlist?list=PLG49S3nxzAnl4QDVqK-hOnoqcSKEIDDuv))

### Làm từng bước

1. **Với room TryHackMe:** gõ đúng tên room vào ô tìm kiếm, bấm **Join Room**. Đọc hết một task, tự làm lại thao tác trong máy ảo hoặc AttackBox, rồi mới trả lời câu hỏi. Đừng dán đáp án tìm trên mạng: điểm có tăng, bài sau vẫn kẹt.
2. **Cuối mỗi room,** đóng trang, viết 3 dòng: kỹ thuật này là gì, dấu hiệu nhận ra, cách phòng.

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Nguyên lý nền. Nội dung: CIA, AAA, phòng thủ nhiều lớp, quyền tối thiểu, zero trust. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Áp dụng được 4 nguyên lý vào app đăng nhập của bạn**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-2/ngay-085.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 085: Nguyên lý nền`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-2-an-ninh-mang-can-ban.md)**, nhấn Ctrl+F tìm `Ngày 85.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 085: Nguyên lý nền` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-2-an-ninh-mang-can-ban.md
git commit -m "Ngày 085: Nguyên lý nền"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 86. Kỹ năng tra cứu](ngay-086.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 84](../giai-doan-1/ngay-084.md) · [Tuần 13](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-13) · [Trang chính](../../README.md) · [Ngày 86 →](ngay-086.md)
