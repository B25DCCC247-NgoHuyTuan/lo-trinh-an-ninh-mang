# Ngày 22. Tiến trình và systemd

[← Ngày 21](ngay-021.md) · [Tuần 4](../../giai-doan-1-nen-tang.md#tuan-4) · [Trang chính](../../README.md) · [Ngày 23 →](ngay-023.md)

Giai đoạn 1 · Tuần 4: Linux phần 2: dịch vụ, log, shell script · 1,5-2 giờ

## 1. Hôm nay học gì

- `ps top kill`, `systemctl`, unit file, tín hiệu

**Xong khi:** Service tự chạy lại sau khi reboot

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 21. Ôn tập và nghỉ](ngay-021.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Ý chính cần hiểu

systemd là tiến trình số 1, quản lý mọi dịch vụ. `start` chạy ngay, `enable` cho chạy cùng máy; hai việc này độc lập nhau.

### Việc phải làm

- [ ] Viết một service systemd chạy script của bạn, tự khởi động cùng máy

### Làm từng bước

1. Viết script `/usr/local/bin/ghi-gio.sh` có vòng lặp: ghi `date` vào `/var/log/ghi-gio.log`, `sleep 60`. Cấp quyền chạy: `sudo chmod 755`.
2. Tạo `/etc/systemd/system/ghi-gio.service` với 3 phần `[Unit]`, `[Service]`, `[Install]` (mẫu ở gợi ý dưới).
3. `sudo systemctl daemon-reload`, `sudo systemctl enable --now ghi-gio`, `systemctl status ghi-gio`.
4. Thử giết tiến trình bằng `sudo kill <PID>`, xem nó có tự sống lại không.
5. `sudo reboot`, đăng nhập lại, kiểm tra `systemctl status ghi-gio`.

<details><summary>Mẫu unit file</summary>

`[Unit]` có `Description=Ghi gio`. `[Service]` có `ExecStart=/usr/local/bin/ghi-gio.sh` và `Restart=always`. `[Install]` có `WantedBy=multi-user.target`. Mỗi mục viết trên một dòng riêng.

</details>

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Tiến trình và systemd. Nội dung: ps top kill, systemctl, unit file, tín hiệu. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Service tự chạy lại sau khi reboot**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-022.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 022: Tiến trình và systemd`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 22.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-022/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-022` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 022: Tiến trình và systemd` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 022: Tiến trình và systemd"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 23. Log trên Linux](ngay-023.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 21](ngay-021.md) · [Tuần 4](../../giai-doan-1-nen-tang.md#tuan-4) · [Trang chính](../../README.md) · [Ngày 23 →](ngay-023.md)
