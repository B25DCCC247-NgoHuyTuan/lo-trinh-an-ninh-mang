# Ngày 39. Giao thức an toàn

[← Ngày 38](ngay-038.md) · [Tuần 6](../../giai-doan-1-nen-tang.md#tuan-6) · [Trang chính](../../README.md) · [Ngày 40 →](ngay-040.md)

Giai đoạn 1 · Tuần 6: Mạng phần 2: giao thức · 1,5-2 giờ

## 1. Hôm nay học gì

- TLS, HTTPS, SSH, SFTP, VPN

**Xong khi:** Chỉ ra được cái gì còn lộ khi dùng HTTPS (ví dụ tên miền trong SNI)

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 38. Giao thức cốt lõi](ngay-038.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Ý chính cần hiểu

TLS lo ba việc: mã hóa, chống sửa, chứng minh server đúng là nó. HTTPS chỉ là HTTP đặt bên trong TLS.

### Việc phải làm

- [ ] Room TryHackMe: Networking Secure Protocols

### Làm từng bước

1. Làm room.
2. Trong trình duyệt, bấm biểu tượng cạnh địa chỉ, xem chứng chỉ: cấp cho ai, ai cấp, hết hạn khi nào.
3. Chạy `openssl s_client -connect example.com:443 -servername example.com </dev/null | head -20`.
4. Lập bảng 2 cột: người nghe lén thấy gì, không thấy gì khi bạn vào một trang HTTPS.

<details><summary>Người nghe lén vẫn thấy</summary>

IP đích, tên miền trong SNI (nếu không dùng ECH), DNS nếu chưa mã hóa, thời điểm và dung lượng. Không thấy đường dẫn, nội dung, cookie.

</details>

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Giao thức an toàn. Nội dung: TLS, HTTPS, SSH, SFTP, VPN. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Chỉ ra được cái gì còn lộ khi dùng HTTPS (ví dụ tên miền trong SNI)**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-039.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 039: Giao thức an toàn`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 39.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 039: Giao thức an toàn` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 039: Giao thức an toàn"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 40. DNS kỹ hơn](ngay-040.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 38](ngay-038.md) · [Tuần 6](../../giai-doan-1-nen-tang.md#tuan-6) · [Trang chính](../../README.md) · [Ngày 40 →](ngay-040.md)
