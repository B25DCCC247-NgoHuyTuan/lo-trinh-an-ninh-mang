# Ngày 173. Tải file lên và file inclusion

[← Ngày 172](ngay-172.md) · [Tuần 25](../../giai-doan-3-bao-mat-web.md#tuan-25) · [Trang chính](../../README.md) · [Ngày 174 →](ngay-174.md)

Giai đoạn 3 · Tuần 25: SSRF, XXE, command injection, tải file lên · 1,5-2 giờ

## 1. Hôm nay học gì

- Kiểm tra loại file, nơi lưu, web shell
- LFI/RFI

**Xong khi:** Viết được 6 quy tắc cho chức năng upload

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 172. XXE](ngay-172.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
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

- [ ] Room TryHackMe: File Inclusion
- [ ] Lab PortSwigger: RCE via web shell upload
- [ ] Lab PortSwigger: Content-Type restriction bypass
- [ ] Lab PortSwigger: path traversal upload

### Làm từng bước

1. **Với room TryHackMe:** gõ đúng tên room vào ô tìm kiếm, bấm **Join Room**. Đọc hết một task, tự làm lại thao tác trong máy ảo hoặc AttackBox, rồi mới trả lời câu hỏi. Đừng dán đáp án tìm trên mạng: điểm có tăng, bài sau vẫn kẹt.
2. **Cuối mỗi room,** đóng trang, viết 3 dòng: kỹ thuật này là gì, dấu hiệu nhận ra, cách phòng.
3. **Với lab PortSwigger:** mở https://portswigger.net/web-security/all-labs, tìm theo tên lab. Đọc phần lý thuyết của chủ đề trước, rồi bấm **Access the lab**.
4. **Trong lab,** bật Burp, dùng trang như người bình thường một lượt, tìm request đáng ngờ, gửi sang Repeater. Mỗi lần chỉ đổi một thứ và ghi lại phản hồi khác gì.
5. **Giải xong lab,** viết 3 dòng: server đã tin nhầm cái gì, request nào chứng minh, sửa trong code thế nào. Mở phần Solution để so cách làm.

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Tải file lên và file inclusion. Nội dung: Kiểm tra loại file, nơi lưu, web shell; LFI/RFI. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Viết được 6 quy tắc cho chức năng upload**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-3/ngay-173.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 173: Tải file lên và file inclusion`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-3-bao-mat-web.md)**, nhấn Ctrl+F tìm `Ngày 173.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-173/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-173` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 173: Tải file lên và file inclusion` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-3-bao-mat-web.md
git commit -m "Ngày 173: Tải file lên và file inclusion"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 174. Thực hành: upload an toàn](ngay-174.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 172](ngay-172.md) · [Tuần 25](../../giai-doan-3-bao-mat-web.md#tuan-25) · [Trang chính](../../README.md) · [Ngày 174 →](ngay-174.md)
