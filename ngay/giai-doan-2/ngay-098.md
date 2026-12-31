# Ngày 98. Ôn tập và nghỉ

[← Ngày 97](ngay-097.md) · [Tuần 14](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-14) · [Trang chính](../../README.md) · [Ngày 99 →](ngay-099.md)

Giai đoạn 2 · Tuần 14: Mối đe dọa và lỗ hổng · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Phân biệt được nguy cơ, lỗ hổng, rủi ro và biết xếp ưu tiên vá. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 92. Mã độc](ngay-092.md)
  - [Ngày 93. Lừa đảo và kỹ nghệ xã hội](ngay-093.md)
  - [Ngày 94. CVE, CVSS, KEV](ngay-094.md)
  - [Ngày 95. Quét lỗ hổng](ngay-095.md)
  - [Ngày 96. Một CVE từ đầu đến cuối](ngay-096.md)
  - [Ngày 97. Thực hành: báo cáo lỗ hổng](ngay-097.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Rủi ro = ? Cho ví dụ

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Rủi ro = khả năng xảy ra × tác động, tức một nguy cơ khai thác được một lỗ hổng và gây hại. Ví dụ: máy chủ chưa vá (lỗ hổng) + có mã khai thác công khai (nguy cơ) thì rủi ro bị chiếm quyền là cao, tác động là mất dữ liệu.

  </details>

- [ ] **Câu 2.** Vì sao cần quét có đăng nhập?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Vì quét có đăng nhập nhìn được từ bên trong: phiên bản phần mềm, bản vá đã cài, cấu hình. Nhờ đó phát hiện lỗ hổng mà quét ngoài không thấy và giảm báo nhầm.

  </details>

- [ ] **Câu 3.** Worm khác virus thế nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Worm tự lây lan qua mạng, không cần người dùng làm gì. Virus phải bám vào một file hay chương trình và cần có người chạy nó mới lây.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-2/ngay-098.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 098: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-2-an-ninh-mang-can-ban.md)**, nhấn Ctrl+F tìm `Ngày 98.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 098: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-2-an-ninh-mang-can-ban.md
git commit -m "Ngày 098: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 99. Quy trình tấn công](ngay-099.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 97](ngay-097.md) · [Tuần 14](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-14) · [Trang chính](../../README.md) · [Ngày 99 →](ngay-099.md)
