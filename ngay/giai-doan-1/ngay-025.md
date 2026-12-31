# Ngày 25. SSH đúng cách

[← Ngày 24](ngay-024.md) · [Tuần 4](../../giai-doan-1-nen-tang.md#tuan-4) · [Trang chính](../../README.md) · [Ngày 26 →](ngay-026.md)

Giai đoạn 1 · Tuần 4: Linux phần 2: dịch vụ, log, shell script · 1,5-2 giờ

## 1. Hôm nay học gì

- Khóa công khai và khóa riêng, `ssh-keygen`, `authorized_keys`, `sshd_config`

**Xong khi:** Đăng nhập bằng mật khẩu bị từ chối, bằng khóa thì được

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 24. Xử lý văn bản](ngay-024.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ
- [ ] Bật máy ảo cần dùng; tạo snapshot nếu hôm nay cài đặt hoặc sửa cấu hình

## 3. Hướng dẫn học

### Ý chính cần hiểu

Khóa riêng nằm ở máy bạn và không bao giờ rời đi. Khóa công khai đặt trên máy chủ. Máy chủ kiểm tra bạn có giữ khóa riêng hay không, không có mật khẩu nào đi qua mạng để bị dò.

### Việc phải làm

- [ ] Bật đăng nhập bằng khóa, tắt đăng nhập bằng mật khẩu và đăng nhập root trên máy ảo

### Làm từng bước

1. Tạo snapshot Ubuntu trước, phòng khi tự khóa mình ở ngoài.
2. Trên Kali: `ssh-keygen -t ed25519`, đặt cụm mật khẩu cho khóa.
3. Chép khóa công khai: `ssh-copy-id <user>@<IP Ubuntu>`, rồi thử `ssh` xem vào bằng khóa được chưa.
4. **Giữ nguyên một phiên SSH đang mở.** Sửa `/etc/ssh/sshd_config`: `PasswordAuthentication no`, `PermitRootLogin no`.
5. Kiểm tra cú pháp `sudo sshd -t`, rồi `sudo systemctl restart ssh`.
6. Mở cửa sổ mới thử: bằng khóa thì vào được; `ssh -o PubkeyAuthentication=no <user>@<IP>` phải bị từ chối.

<details><summary>Đã sửa mà vẫn đăng nhập được bằng mật khẩu</summary>

Xem giá trị thật đang dùng: `sudo sshd -T | grep -i passwordauthentication`. Trên Ubuntu, file trong `/etc/ssh/sshd_config.d/` có thể đang ghi đè, sửa ở đó.

</details>

<details><summary>Trên Ubuntu 24.04 SSH chạy qua socket</summary>

Bản 24.04 bật SSH theo kiểu socket (`ssh.socket`). `sudo systemctl restart ssh` vẫn áp dụng cấu hình mới. Kiểm chứng bằng `sudo sshd -T`, đừng chỉ nhìn `systemctl status`.

</details>

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: SSH đúng cách. Nội dung: Khóa công khai và khóa riêng, ssh-keygen, authorized_keys, sshd_config. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Đăng nhập bằng mật khẩu bị từ chối, bằng khóa thì được**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-025.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 025: SSH đúng cách`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 25.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-025/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-025` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 025: SSH đúng cách` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 025: SSH đúng cách"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Tắt máy ảo. Nếu lab đang hỏng thì khôi phục snapshot ngay, đừng để sang hôm sau.
- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 26. Bash script](ngay-026.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 24](ngay-024.md) · [Tuần 4](../../giai-doan-1-nen-tang.md#tuan-4) · [Trang chính](../../README.md) · [Ngày 26 →](ngay-026.md)
