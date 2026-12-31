# Ngày 245. Ôn tập và nghỉ

[← Ngày 244](ngay-244.md) · [Tuần 35](../../giai-doan-4-soc-phong-thu.md#tuan-35) · [Trang chính](../../README.md) · [Ngày 246 →](ngay-246.md)

Giai đoạn 4 · Tuần 35: Giám sát Windows và mã độc · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Đọc được log Windows và Sysmon, hiểu mã độc ở mức SOC cần. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 239. Log Windows](ngay-239.md)
  - [Ngày 240. Phát hiện trên Windows 1](ngay-240.md)
  - [Ngày 241. Phát hiện trên Windows 2 và 3](ngay-241.md)
  - [Ngày 242. Phân loại mã độc](ngay-242.md)
  - [Ngày 243. Sống nhờ công cụ sẵn có](ngay-243.md)
  - [Ngày 244. Thực hành: Sysmon tại nhà](ngay-244.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Logon type 3 và 10 khác nhau thế nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Logon type 3 là đăng nhập qua mạng (truy cập thư mục chia sẻ, chạy lệnh từ xa); type 10 là đăng nhập điều khiển từ xa có giao diện (RDP). Type 10 thường đáng chú ý hơn.

  </details>

- [ ] **Câu 2.** Word sinh ra PowerShell thì nghĩ gì?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Rất đáng nghi: Word (hay Excel, Outlook) sinh ra PowerShell thường là macro độc đang chạy, một chuỗi điển hình của phishing. Cần điều tra ngay.

  </details>

- [ ] **Câu 3.** Phân tích động nguy hiểm ở điểm nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Vì bạn CHẠY mã độc thật; nếu máy phân tích không cô lập mạng, nó có thể lây ra ngoài, gọi về máy chủ điều khiển, hoặc phá dữ liệu. Phải dùng máy ảo cô lập, có snapshot.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-4/ngay-245.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 245: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-4-soc-phong-thu.md)**, nhấn Ctrl+F tìm `Ngày 245.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 245: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-4-soc-phong-thu.md
git commit -m "Ngày 245: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 246. Tình báo mối đe dọa](ngay-246.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 244](ngay-244.md) · [Tuần 35](../../giai-doan-4-soc-phong-thu.md#tuan-35) · [Trang chính](../../README.md) · [Ngày 246 →](ngay-246.md)
