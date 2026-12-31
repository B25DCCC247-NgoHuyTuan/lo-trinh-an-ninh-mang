# Ngày 126. Ôn tập và nghỉ

[← Ngày 125](ngay-125.md) · [Tuần 18](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-18) · [Trang chính](../../README.md) · [Ngày 127 →](ngay-127.md)

Giai đoạn 2 · Tuần 18: Công cụ phòng thủ, kiến trúc, định danh, cloud · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Hiểu hệ thống doanh nghiệp được thiết kế an toàn ra sao. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 120. CyberChef và CAPA](ngay-120.md)
  - [Ngày 121. Môi trường phân tích](ngay-121.md)
  - [Ngày 122. Kiến trúc mạng an toàn](ngay-122.md)
  - [Ngày 123. Định danh và truy cập](ngay-123.md)
  - [Ngày 124. Bảo mật cloud](ngay-124.md)
  - [Ngày 125. Thực hành: làm cứng máy chủ](ngay-125.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Khách hàng hay nhà cung cấp chịu trách nhiệm vá hệ điều hành trên IaaS?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Trên IaaS, khách hàng chịu trách nhiệm vá hệ điều hành và mọi thứ bên trên nó; nhà cung cấp chỉ lo phần hạ tầng vật lý và lớp ảo hóa bên dưới.

  </details>

- [ ] **Câu 2.** MFA bằng SMS yếu ở đâu?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  MFA bằng SMS yếu vì tin nhắn có thể bị chặn, bị chuyển hướng qua tấn công SIM swap, hoặc lộ qua mạng báo hiệu. Ứng dụng tạo mã hoặc passkey an toàn hơn.

  </details>

- [ ] **Câu 3.** WAF có thay được việc sửa code không?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Không. WAF chỉ lọc bớt tấn công ở phía trước và mua thời gian; lỗ hổng vẫn nằm trong code và vẫn phải sửa tận gốc.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-2/ngay-126.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 126: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-2-an-ninh-mang-can-ban.md)**, nhấn Ctrl+F tìm `Ngày 126.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 126: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-2-an-ninh-mang-can-ban.md
git commit -m "Ngày 126: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 127. Quản trị và tuân thủ](ngay-127.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 125](ngay-125.md) · [Tuần 18](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-18) · [Trang chính](../../README.md) · [Ngày 127 →](ngay-127.md)
