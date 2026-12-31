# Ngày 83. Bài kiểm tra giai đoạn 1

[← Ngày 82](ngay-082.md) · [Tuần 12](../../giai-doan-1-nen-tang.md#tuan-12) · [Trang chính](../../README.md) · [Ngày 84 →](ngay-084.md)

Giai đoạn 1 · Tuần 12: Mật mã và tổng kết giai đoạn 1 · buổi thực hành, 2,5-3 giờ

## 1. Hôm nay học gì

- Không học mới

**Xong khi:** Làm xong không cần tra từng lệnh. Chưa được thì ôn thêm 1 tuần, đừng bỏ qua

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 82. Hai góc nhìn](ngay-082.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ
- [ ] Bật máy ảo cần dùng; tạo snapshot nếu hôm nay cài đặt hoặc sửa cấu hình

## 3. Hướng dẫn học

### Ý chính cần hiểu

Đây là bài thi thử chính mình. Bấm giờ 3 tiếng. Được xem `man`, không xem lời giải và không hỏi AI.

### Việc phải làm

- [ ] Trong 3 giờ: dựng máy Ubuntu mới, khóa SSH, web nginx có TLS tự ký, tường lửa, script Python cảnh báo đăng nhập sai

### Làm từng bước

1. Máy Ubuntu mới, cập nhật xong. (20 phút)
2. SSH chỉ nhận khóa, cấm root. (20 phút)
3. nginx chạy HTTPS bằng chứng chỉ tự ký, HTTP tự chuyển sang HTTPS. (40 phút)
4. Tường lửa chỉ mở 22, 80, 443. (10 phút)
5. Script Python đọc log, cảnh báo IP sai quá 5 lần trong 1 phút. (60 phút)
6. Kiểm chứng từ Kali: `nmap`, `curl -k https://<IP>`, đăng nhập sai 6 lần. (30 phút)
7. Tự chấm từng mục: tự làm được, phải tra, không làm được. Mục "không làm được" là việc của tuần ôn thêm.

<details><summary>Gợi ý, chỉ mở sau khi hết giờ</summary>

Chứng chỉ tự ký: `openssl req -x509 -newkey rsa:2048 -nodes -keyout web.key -out web.crt -days 365`. Kiểm tra nginx: `sudo nginx -t`. Kiểm tra SSH: `sudo sshd -t`.

</details>

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Bài kiểm tra giai đoạn 1. Nội dung: Không học mới. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Làm xong không cần tra từng lệnh. Chưa được thì ôn thêm 1 tuần, đừng bỏ qua**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-083.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 083: Bài kiểm tra giai đoạn 1`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 83.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-083/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-083` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 083: Bài kiểm tra giai đoạn 1` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 083: Bài kiểm tra giai đoạn 1"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Tắt máy ảo. Nếu lab đang hỏng thì khôi phục snapshot ngay, đừng để sang hôm sau.
- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 84. Ôn tập và nghỉ](ngay-084.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 82](ngay-082.md) · [Tuần 12](../../giai-doan-1-nen-tang.md#tuan-12) · [Trang chính](../../README.md) · [Ngày 84 →](ngay-084.md)
