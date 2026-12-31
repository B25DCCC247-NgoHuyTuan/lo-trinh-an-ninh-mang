# Ngày 238. Ôn tập và nghỉ

[← Ngày 237](ngay-237.md) · [Tuần 34](../../giai-doan-4-soc-phong-thu.md#tuan-34) · [Trang chính](../../README.md) · [Ngày 239 →](ngay-239.md)

Giai đoạn 4 · Tuần 34: Giám sát web và Linux · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Phát hiện tấn công từ log web và log Linux. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 232. Bảo vệ web](ngay-232.md)
  - [Ngày 233. Phát hiện tấn công web](ngay-233.md)
  - [Ngày 234. Web shell và DDoS](ngay-234.md)
  - [Ngày 235. Log Linux cho SOC](ngay-235.md)
  - [Ngày 236. Chuỗi tấn công trên Linux](ngay-236.md)
  - [Ngày 237. Thực hành: săn dấu vết của chính mình](ngay-237.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** `www-data` chạy `bash` có bình thường không?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Không bình thường. `www-data` là tài khoản chạy web server; nó sinh ra bash/sh thường là dấu hiệu web shell hoặc command injection.

  </details>

- [ ] **Câu 2.** Kẻ tấn công duy trì trên Linux bằng cách nào? Kể 4 cách

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  4 cách duy trì trên Linux: thêm khóa vào `authorized_keys`; tạo cron job; tạo systemd service; thêm tài khoản mới hoặc sửa `.bashrc`/profile. (Hoặc cài một SUID backdoor.)

  </details>

- [ ] **Câu 3.** Thiếu log nào thì bạn mù?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Thiếu log tạo tiến trình (ví dụ auditd execve) và log dòng lệnh thì gần như mù với việc kẻ tấn công thật sự chạy gì.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-4/ngay-238.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 238: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-4-soc-phong-thu.md)**, nhấn Ctrl+F tìm `Ngày 238.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 238: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-4-soc-phong-thu.md
git commit -m "Ngày 238: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 239. Log Windows](ngay-239.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 237](ngay-237.md) · [Tuần 34](../../giai-doan-4-soc-phong-thu.md#tuan-34) · [Trang chính](../../README.md) · [Ngày 239 →](ngay-239.md)
