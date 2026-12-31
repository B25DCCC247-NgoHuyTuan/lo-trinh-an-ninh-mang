# Ngày 294. Ôn tập và nghỉ

[← Ngày 293](ngay-293.md) · [Tuần 42](../../giai-doan-5b-pentest.md#tuan-42) · [Trang chính](../../README.md) · [Ngày 295 →](ngay-295.md)

Giai đoạn 5, nhánh B · Tuần 42: Nghiên cứu lỗ hổng · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Từ số phiên bản tới kết luận có bị ảnh hưởng hay không. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 288. Cơ sở dữ liệu lỗ hổng](ngay-288.md)
  - [Ngày 289. Công cụ quét](ngay-289.md)
  - [Ngày 290. Lỗ hổng gần đây 1](ngay-290.md)
  - [Ngày 291. Lỗ hổng gần đây 2](ngay-291.md)
  - [Ngày 292. Lỗ hổng gần đây 3](ngay-292.md)
  - [Ngày 293. Thực hành: bản tin lỗ hổng](ngay-293.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** PoC trên GitHub có thể là bẫy, kiểm tra thế nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  PoC lạ có thể chứa mã hại chính người chạy. Kiểm tra: đọc toàn bộ mã trước khi chạy, chạy trong máy ảo cô lập, cảnh giác mã bị làm rối, lệnh tải thêm từ Internet, hoặc kết nối ra ngoài.

  </details>

- [ ] **Câu 2.** Phiên bản bị ảnh hưởng nhưng đã backport bản vá, nhận ra ra sao?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Khi bản vá được "backport": số phiên bản nhìn như bị ảnh hưởng nhưng nhà phân phối đã vá riêng. Nhận ra bằng cách xem changelog/thông báo của bản phân phối, không chỉ nhìn số phiên bản gốc.

  </details>

- [ ] **Câu 3.** Khi nào không nên thử khai thác thật?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Không nên thử khai thác thật khi: ngoài phạm vi, trên hệ thống sản xuất có thể gây gián đoạn, hoặc khai thác có rủi ro phá dữ liệu; khi đó chỉ chứng minh sự tồn tại của lỗ hổng là đủ.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-5b/ngay-294.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 294: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-5b-pentest.md)**, nhấn Ctrl+F tìm `Ngày 294.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 294: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-5b-pentest.md
git commit -m "Ngày 294: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 295. Phishing và danh sách từ](ngay-295.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 293](ngay-293.md) · [Tuần 42](../../giai-doan-5b-pentest.md#tuan-42) · [Trang chính](../../README.md) · [Ngày 295 →](ngay-295.md)
