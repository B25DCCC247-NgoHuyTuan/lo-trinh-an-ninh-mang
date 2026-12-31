# Ngày 217. Ôn tập và nghỉ

[← Ngày 216](ngay-216.md) · [Tuần 31](../../giai-doan-4-soc-phong-thu.md#tuan-31) · [Trang chính](../../README.md) · [Ngày 218 →](ngay-218.md)

Giai đoạn 4 · Tuần 31: Phân tích email lừa đảo · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Từ một email nghi ngờ, kết luận được và biết chặn thế nào. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 211. Cấu trúc email](ngay-211.md)
  - [Ngày 212. Email lừa đảo thực tế](ngay-212.md)
  - [Ngày 213. Công cụ phân tích](ngay-213.md)
  - [Ngày 214. Phòng chống](ngay-214.md)
  - [Ngày 215. Điều tra trọn vẹn](ngay-215.md)
  - [Ngày 216. Thực hành: script phân tích email](ngay-216.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** SPF và DKIM kiểm tra gì khác nhau?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  SPF kiểm tra máy chủ gửi có nằm trong danh sách được phép của tên miền không; DKIM kiểm tra chữ ký số chứng minh nội dung không bị sửa và đúng tên miền ký. Hai thứ khác nhau: nguồn gửi, và tính toàn vẹn.

  </details>

- [ ] **Câu 2.** DMARC `p=none` nghĩa là gì?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  `p=none` nghĩa là DMARC chỉ GIÁM SÁT, không yêu cầu từ chối hay cách ly email giả, chỉ gửi báo cáo. Chưa bảo vệ thật sự.

  </details>

- [ ] **Câu 3.** Người dùng đã bấm link và nhập mật khẩu, 5 việc đầu tiên là gì?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  5 việc: (1) đổi mật khẩu tài khoản đó ngay và hủy phiên đang mở; (2) bật/kiểm tra MFA; (3) xem tài khoản đã bị dùng làm gì (gửi mail, tạo quy tắc chuyển tiếp); (4) cảnh báo người liên quan, chặn tên miền/URL lừa đảo; (5) tìm ai khác cũng nhận email đó.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-4/ngay-217.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 217: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-4-soc-phong-thu.md)**, nhấn Ctrl+F tìm `Ngày 217.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 217: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-4-soc-phong-thu.md
git commit -m "Ngày 217: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 218. Nguồn dữ liệu mạng](ngay-218.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 216](ngay-216.md) · [Tuần 31](../../giai-doan-4-soc-phong-thu.md#tuan-31) · [Trang chính](../../README.md) · [Ngày 218 →](ngay-218.md)
