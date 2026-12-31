# Ngày 133. Ôn tập và nghỉ

[← Ngày 132](ngay-132.md) · [Tuần 19](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-19) · [Trang chính](../../README.md) · [Ngày 134 →](../giai-doan-3/ngay-134.md)

Giai đoạn 2 · Tuần 19: Quản trị rủi ro, an ninh AI, thi thử · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Khép lại phần căn bản và tự chấm bằng đề thi thử. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 127. Quản trị và tuân thủ](ngay-127.md)
  - [Ngày 128. Pháp luật Việt Nam](ngay-128.md)
  - [Ngày 129. Liên tục kinh doanh](ngay-129.md)
  - [Ngày 130. An ninh AI](ngay-130.md)
  - [Ngày 131. Thi thử Security+](ngay-131.md)
  - [Ngày 132. Bài kiểm tra giai đoạn 2](ngay-132.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** RTO khác RPO thế nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  RTO là thời gian chấp nhận được để khôi phục dịch vụ sau sự cố; RPO là lượng dữ liệu chấp nhận mất, tính theo thời gian (bản sao lưu gần nhất cách bao lâu). RTO nói "dịch vụ trở lại khi nào", RPO nói "mất dữ liệu tới đâu".

  </details>

- [ ] **Câu 2.** Trong SY0-801, domain nào nặng nhất?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Trong SY0-801, domain nặng nhất là Security Operations (Domain 4), chiếm 27%.

  </details>

- [ ] **Câu 3.** Bạn có dán dữ liệu công ty vào chatbot công cộng không? Vì sao?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Câu tự trả lời. Nguyên tắc an toàn: không dán dữ liệu thật của công ty (mã nguồn, log, thông tin khách hàng) vào chatbot công cộng, vì dữ liệu có thể bị lưu lại và lộ. Dùng công cụ nội bộ hoặc dữ liệu đã ẩn danh.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-2/ngay-133.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 133: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-2-an-ninh-mang-can-ban.md)**, nhấn Ctrl+F tìm `Ngày 133.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 133: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-2-an-ninh-mang-can-ban.md
git commit -m "Ngày 133: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 134. Burp Repeater](../giai-doan-3/ngay-134.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 132](ngay-132.md) · [Tuần 19](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-19) · [Trang chính](../../README.md) · [Ngày 134 →](../giai-doan-3/ngay-134.md)
