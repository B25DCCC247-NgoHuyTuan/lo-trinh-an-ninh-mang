# Ngày 315. Ôn tập và nghỉ

[← Ngày 314](ngay-314.md) · [Tuần 45](../../giai-doan-5a-soc-dfir.md#tuan-45) · [Trang chính](../../README.md) · [Ngày 316 →](ngay-316.md)

Giai đoạn 5, nhánh A · Tuần 45: Phân tích mã độc cơ bản · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Trả lời được câu hỏi của SOC: nó làm gì, chặn thế nào. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 309. Môi trường an toàn](ngay-309.md)
  - [Ngày 310. Phân tích tĩnh](ngay-310.md)
  - [Ngày 311. Phân tích động](ngay-311.md)
  - [Ngày 312. Tài liệu và script độc](ngay-312.md)
  - [Ngày 313. Đọc báo cáo sandbox](ngay-313.md)
  - [Ngày 314. Thực hành: báo cáo mã độc](ngay-314.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Vì sao không phân tích mã độc trên máy thật?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Vì mẫu là mã độc thật; chạy trên máy thật có thể lây, phá dữ liệu, hoặc gọi về máy chủ điều khiển. Phải dùng máy ảo cô lập, không nối Internet, có snapshot.

  </details>

- [ ] **Câu 2.** Mẫu bị đóng gói thì nhận ra bằng cách nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Mẫu bị đóng gói (packed): entropy cao, ít chuỗi đọc được, bảng import nhỏ bất thường, tên section lạ (ví dụ UPX). Công cụ như PEStudio hay capa chỉ ra dấu hiệu này.

  </details>

- [ ] **Câu 3.** IOC nào trong báo cáo của bạn dễ bị thay nhất?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  IOC dễ bị thay nhất là hash, IP và tên miền (kẻ tấn công đổi dễ). IOC bền hơn là hành vi/TTP. Nên trong báo cáo, IOC hạ tầng chỉ dùng ngắn hạn.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-5a/ngay-315.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 315: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-5a-soc-dfir.md)**, nhấn Ctrl+F tìm `Ngày 315.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 315: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-5a-soc-dfir.md
git commit -m "Ngày 315: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 316. Kế hoạch ứng phó](ngay-316.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 314](ngay-314.md) · [Tuần 45](../../giai-doan-5a-soc-dfir.md#tuan-45) · [Trang chính](../../README.md) · [Ngày 316 →](ngay-316.md)
