# Ngày 56. Ôn tập và nghỉ

[← Ngày 55](ngay-055.md) · [Tuần 8](../../giai-doan-1-nen-tang.md#tuan-8) · [Trang chính](../../README.md) · [Ngày 57 →](ngay-057.md)

Giai đoạn 1 · Tuần 8: Web hoạt động thế nào · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Hiểu trọn đường đi của một request, vì đa số lỗ hổng web nằm trong đó. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 50. HTTP chi tiết](ngay-050.md)
  - [Ngày 51. Website hoạt động ra sao](ngay-051.md)
  - [Ngày 52. Cookie, session, token](ngay-052.md)
  - [Ngày 53. Chơi với HTTP bằng curl](ngay-053.md)
  - [Ngày 54. Same-origin policy](ngay-054.md)
  - [Ngày 55. Thực hành: web đăng nhập nhỏ](ngay-055.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** 401 khác 403 thế nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  401: chưa xác thực được bạn là ai. 403: biết bạn là ai nhưng bạn không có quyền.

  </details>

- [ ] **Câu 2.** `HttpOnly` chặn được kiểu tấn công nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Giảm hậu quả của XSS: script chèn vào không đọc được cookie phiên. Nó không ngăn XSS xảy ra.

  </details>

- [ ] **Câu 3.** Vì sao không lưu mật khẩu dạng rõ, và vì sao cũng không dùng MD5?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Lưu dạng rõ thì lộ CSDL là lộ hết mật khẩu. MD5 quá nhanh nên thử được hàng tỷ mật khẩu mỗi giây; cần hàm chậm có salt như bcrypt, argon2.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-056.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 056: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 56.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 056: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 056: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 57. Biểu diễn dữ liệu](ngay-057.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 55](ngay-055.md) · [Tuần 8](../../giai-doan-1-nen-tang.md#tuan-8) · [Trang chính](../../README.md) · [Ngày 57 →](ngay-057.md)
