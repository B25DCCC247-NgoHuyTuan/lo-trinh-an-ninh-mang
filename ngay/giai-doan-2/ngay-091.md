# Ngày 91. Ôn tập và nghỉ

[← Ngày 90](ngay-090.md) · [Tuần 13](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-13) · [Trang chính](../../README.md) · [Ngày 92 →](ngay-092.md)

Giai đoạn 2 · Tuần 13: Nguyên lý bảo mật · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Có bộ khái niệm chung để đọc tài liệu và nói chuyện với người trong nghề. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 85. Nguyên lý nền](ngay-085.md)
  - [Ngày 86. Kỹ năng tra cứu](ngay-086.md)
  - [Ngày 87. Kẻ tấn công là ai](ngay-087.md)
  - [Ngày 88. Biện pháp kiểm soát](ngay-088.md)
  - [Ngày 89. Quản lý thay đổi và PKI](ngay-089.md)
  - [Ngày 90. Thực hành: mô hình hóa mối đe dọa](ngay-090.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Zero trust nghĩa là gì trong một câu?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Zero trust: không tin mặc định bất kỳ người dùng hay thiết bị nào, kể cả đã ở trong mạng nội bộ; mọi truy cập đều phải xác minh lại danh tính và quyền ("never trust, always verify").

  </details>

- [ ] **Câu 2.** Camera an ninh là kiểm soát phòng ngừa hay phát hiện?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Camera chủ yếu là kiểm soát phát hiện (ghi lại việc đã xảy ra để điều tra). Tấm biển báo "khu vực có camera" mới mang tính răn đe, tức phòng ngừa.

  </details>

- [ ] **Câu 3.** STRIDE viết tắt những gì?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  STRIDE: Spoofing (giả danh), Tampering (sửa trộm), Repudiation (chối bỏ), Information disclosure (lộ thông tin), Denial of service (từ chối dịch vụ), Elevation of privilege (leo quyền).

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-2/ngay-091.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 091: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-2-an-ninh-mang-can-ban.md)**, nhấn Ctrl+F tìm `Ngày 91.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 091: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-2-an-ninh-mang-can-ban.md
git commit -m "Ngày 091: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 92. Mã độc](ngay-092.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 90](ngay-090.md) · [Tuần 13](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-13) · [Trang chính](../../README.md) · [Ngày 92 →](ngay-092.md)
