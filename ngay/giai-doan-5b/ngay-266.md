# Ngày 266. Ôn tập và nghỉ

[← Ngày 265](ngay-265.md) · [Tuần 38](../../giai-doan-5b-pentest.md#tuan-38) · [Trang chính](../../README.md) · [Ngày 267 →](ngay-267.md)

Giai đoạn 5, nhánh B · Tuần 38: Quy trình pentest và trinh sát · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Làm việc có phương pháp, không bấm công cụ bừa. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 260. Pentest mẫu: web](ngay-260.md)
  - [Ngày 261. Pentest mẫu: hạ tầng](ngay-261.md)
  - [Ngày 262. Khung làm việc](ngay-262.md)
  - [Ngày 263. Trinh sát thụ động](ngay-263.md)
  - [Ngày 264. Trinh sát chủ động](ngay-264.md)
  - [Ngày 265. Thực hành: hồ sơ phạm vi](ngay-265.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Trinh sát thụ động khác chủ động về rủi ro pháp lý ở đâu?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Trinh sát thụ động chỉ dùng thông tin công khai, không chạm vào hệ thống mục tiêu nên rủi ro pháp lý rất thấp. Trinh sát chủ động gửi gói tới mục tiêu, để lại dấu vết và cần có phép trước.

  </details>

- [ ] **Câu 2.** Không có văn bản cho phép thì làm gì?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Không có văn bản cho phép thì KHÔNG làm gì chạm vào mục tiêu. Chỉ luyện trên lab của bạn hoặc nền tảng cho phép. Không có phép bằng văn bản nghĩa là không được thử.

  </details>

- [ ] **Câu 3.** Phạm vi thiếu một IP, bạn có được quét không?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Không. Chỉ quét đúng những gì ghi trong phạm vi. Một IP không nằm trong phạm vi thì không được quét, dù nó nằm ngay cạnh.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-5b/ngay-266.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 266: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-5b-pentest.md)**, nhấn Ctrl+F tìm `Ngày 266.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 266: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-5b-pentest.md
git commit -m "Ngày 266: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 267. Giao thức và máy chủ 1](ngay-267.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 265](ngay-265.md) · [Tuần 38](../../giai-doan-5b-pentest.md#tuan-38) · [Trang chính](../../README.md) · [Ngày 267 →](ngay-267.md)
