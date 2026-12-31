# Ngày 112. Ôn tập và nghỉ

[← Ngày 111](ngay-111.md) · [Tuần 16](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-16) · [Trang chính](../../README.md) · [Ngày 113 →](ngay-113.md)

Giai đoạn 2 · Tuần 16: Công cụ tấn công web và OWASP Top 10 · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Làm quen công cụ và danh sách rủi ro web mà mọi nơi đều nhắc tới. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 106. Ứng dụng web và Burp](ngay-106.md)
  - [Ngày 107. Dò mật khẩu và thư mục](ngay-107.md)
  - [Ngày 108. SQLMap](ngay-108.md)
  - [Ngày 109. OWASP Top 10:2025 phần 1](ngay-109.md)
  - [Ngày 110. OWASP Top 10:2025 phần 2](ngay-110.md)
  - [Ngày 111. Thực hành: Juice Shop lần 1](ngay-111.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** A01:2025 là gì và vì sao đứng đầu?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  A01:2025 là Broken Access Control (phá vỡ kiểm soát truy cập). Nó đứng đầu vì xuất hiện ở rất nhiều ứng dụng và hậu quả nặng: người dùng làm được việc ngoài quyền của mình. Bản 2025 còn gộp cả SSRF vào nhóm này.

  </details>

- [ ] **Câu 2.** Lỗi chuỗi cung ứng phần mềm là gì?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Lỗi chuỗi cung ứng phần mềm (mục mới năm 2025): rủi ro đến từ thư viện, gói phụ thuộc, công cụ build mà bạn dùng lại; một gói bị cài mã độc hoặc có lỗ hổng là cả ứng dụng dính theo.

  </details>

- [ ] **Câu 3.** Khóa tài khoản sau 5 lần sai có mặt trái nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Mặt trái của khóa tài khoản sau 5 lần sai: kẻ tấn công cố tình nhập sai để khóa tài khoản người khác (một kiểu từ chối dịch vụ). Vì vậy nên kết hợp giới hạn theo IP, CAPTCHA, hoặc làm chậm thay vì khóa cứng.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-2/ngay-112.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 112: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-2-an-ninh-mang-can-ban.md)**, nhấn Ctrl+F tìm `Ngày 112.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 112: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-2-an-ninh-mang-can-ban.md
git commit -m "Ngày 112: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 113. SOC là gì](ngay-113.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 111](ngay-111.md) · [Tuần 16](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-16) · [Trang chính](../../README.md) · [Ngày 113 →](ngay-113.md)
