# Ngày 273. Ôn tập và nghỉ

[← Ngày 272](ngay-272.md) · [Tuần 39](../../giai-doan-5a-soc-dfir.md#tuan-39) · [Trang chính](../../README.md) · [Ngày 274 →](ngay-274.md)

Giai đoạn 5, nhánh A · Tuần 39: Mô phỏng tấn công và đo độ phủ · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Biết lab của mình thấy được gì, mù ở đâu. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 267. Atomic Red Team](ngay-267.md)
  - [Ngày 268. Thu thập thông tin](ngay-268.md)
  - [Ngày 269. Duy trì](ngay-269.md)
  - [Ngày 270. Né tránh và lấy thông tin đăng nhập](ngay-270.md)
  - [Ngày 271. Lấp khoảng trống](ngay-271.md)
  - [Ngày 272. Thực hành: báo cáo độ phủ](ngay-272.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Vì sao phải thử, không chỉ tin vào luật có sẵn?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Vì luật có sẵn chưa chắc hợp môi trường của bạn và chưa chắc thật sự kêu. Thử (ví dụ bằng Atomic Red Team) mới biết lab của bạn thấy được gì, mù ở đâu.

  </details>

- [ ] **Câu 2.** Có log nhưng không cảnh báo thì có ích không?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Có ích một phần: có log thì điều tra ngược được sau khi đã biết có sự cố, nhưng không có cảnh báo thì không ai biết để điều tra lúc đang xảy ra. Cần cả hai.

  </details>

- [ ] **Câu 3.** Kỹ thuật nào không nên cảnh báo riêng lẻ?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Kỹ thuật quá phổ biến trong hoạt động bình thường (ví dụ chạy PowerShell, truy vấn DNS) không nên cảnh báo riêng lẻ, sẽ ngập báo nhầm; nên kết hợp nhiều dấu hiệu.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-5a/ngay-273.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 273: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-5a-soc-dfir.md)**, nhấn Ctrl+F tìm `Ngày 273.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 273: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-5a-soc-dfir.md
git commit -m "Ngày 273: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 274. Sigma cơ bản](ngay-274.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 272](ngay-272.md) · [Tuần 39](../../giai-doan-5a-soc-dfir.md#tuan-39) · [Trang chính](../../README.md) · [Ngày 274 →](ngay-274.md)
