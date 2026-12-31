# Ngày 141. Lộ tên người dùng

[← Ngày 140](ngay-140.md) · [Tuần 21](../../giai-doan-3-bao-mat-web.md#tuan-21) · [Trang chính](../../README.md) · [Ngày 142 →](ngay-142.md)

Giai đoạn 3 · Tuần 21: Xác thực và phiên đăng nhập · 1,5-2 giờ

## 1. Hôm nay học gì

- Khác biệt trong thông báo, thời gian phản hồi

**Xong khi:** Viết được thông báo lỗi không làm lộ tài khoản

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 140. Ôn tập và nghỉ](ngay-140.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Học lý thuyết (30-40 phút)

Với từng ý ở mục 1, tìm hiểu cho tới khi tự viết được 3 câu, không chép:

1. Nó là gì?
2. Nó dùng để làm gì, nằm ở đâu trong một hệ thống thật?
3. Nó hỏng hoặc bị lợi dụng thì sao, phòng thế nào?

Nguồn đọc theo từng chủ đề nằm ở [tai-nguyen.md](../../tai-nguyen.md). Bài của hôm nay cũng có phần lý thuyết đi kèm.

### Việc phải làm

- [ ] Lab PortSwigger: username enumeration via different responses
- [ ] Lab PortSwigger: subtly different responses
- [ ] Lab PortSwigger: response timing

### Làm từng bước

1. **Với lab PortSwigger:** mở https://portswigger.net/web-security/all-labs, tìm theo tên lab. Đọc phần lý thuyết của chủ đề trước, rồi bấm **Access the lab**.
2. **Trong lab,** bật Burp, dùng trang như người bình thường một lượt, tìm request đáng ngờ, gửi sang Repeater. Mỗi lần chỉ đổi một thứ và ghi lại phản hồi khác gì.
3. **Giải xong lab,** viết 3 dòng: server đã tin nhầm cái gì, request nào chứng minh, sửa trong code thế nào. Mở phần Solution để so cách làm.

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Lộ tên người dùng. Nội dung: Khác biệt trong thông báo, thời gian phản hồi. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Viết được thông báo lỗi không làm lộ tài khoản**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-3/ngay-141.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 141: Lộ tên người dùng`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-3-bao-mat-web.md)**, nhấn Ctrl+F tìm `Ngày 141.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-141/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-141` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 141: Lộ tên người dùng` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-3-bao-mat-web.md
git commit -m "Ngày 141: Lộ tên người dùng"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 142. Chống dò mật khẩu](ngay-142.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 140](ngay-140.md) · [Tuần 21](../../giai-doan-3-bao-mat-web.md#tuan-21) · [Trang chính](../../README.md) · [Ngày 142 →](ngay-142.md)
