# Ngày 252. Ôn tập và nghỉ

[← Ngày 251](ngay-251.md) · [Tuần 36](../../giai-doan-4-soc-phong-thu.md#tuan-36) · [Trang chính](../../README.md) · [Ngày 253 →](ngay-253.md)

Giai đoạn 4 · Tuần 36: Tình báo mối đe dọa và phân loại bằng SIEM · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Làm giàu cảnh báo và xử lý trọn vẹn trong SIEM. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 246. Tình báo mối đe dọa](ngay-246.md)
  - [Ngày 247. Tra cứu file, hash, IP, tên miền](ngay-247.md)
  - [Ngày 248. Phân tích log bằng SIEM](ngay-248.md)
  - [Ngày 249. Phân loại với Splunk](ngay-249.md)
  - [Ngày 250. Phân loại với Elastic](ngay-250.md)
  - [Ngày 251. Thực hành: công cụ làm giàu IOC](ngay-251.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** IOC hết hạn nhanh hay chậm? Vì sao?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  IOC kiểu hash, IP, domain hết hạn NHANH: kẻ tấn công đổi hạ tầng và biên dịch lại mã rất dễ. IOC kiểu hành vi/TTP bền hơn nhiều.

  </details>

- [ ] **Câu 2.** Vì sao không tải tài liệu công ty lên VirusTotal?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Vì file tải lên VirusTotal có thể được chia sẻ cho bên khác; tài liệu nội bộ chứa dữ liệu nhạy cảm sẽ lộ. Dùng môi trường riêng cho dữ liệu nội bộ.

  </details>

- [ ] **Câu 3.** Điểm 3/70 trên VirusTotal kết luận được gì?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  3/70 nghĩa là 3 bộ quét cho là độc. Chưa kết luận chắc: có thể là dương tính giả, cũng có thể là mẫu mới ít bộ nhận ra. Phải xem 3 bộ đó nói gì và kiểm chứng thêm, không bỏ qua cũng không hoảng.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-4/ngay-252.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 252: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-4-soc-phong-thu.md)**, nhấn Ctrl+F tìm `Ngày 252.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 252: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-4-soc-phong-thu.md
git commit -m "Ngày 252: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 253. Tempest](ngay-253.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 251](ngay-251.md) · [Tuần 36](../../giai-doan-4-soc-phong-thu.md#tuan-36) · [Trang chính](../../README.md) · [Ngày 253 →](ngay-253.md)
