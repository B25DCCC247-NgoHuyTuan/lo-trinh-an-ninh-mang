# Ngày 1. Ngành an ninh mạng làm gì

[Tuần 1](../../giai-doan-1-nen-tang.md#tuan-1) · [Trang chính](../../README.md) · [Ngày 2 →](ngay-002.md)

Giai đoạn 1 · Tuần 1: Làm quen ngành và dựng phòng lab · 1,5-2 giờ

## 1. Hôm nay học gì

- Đội đỏ (tấn công thử), đội xanh (phòng thủ), GRC (chính sách, rủi ro), AppSec (bảo mật ứng dụng)
- Khác nhau giữa SOC analyst, pentester, security engineer

**Xong khi:** Viết 5 dòng bằng lời của bạn: mỗi nghề một ngày làm gì, sản phẩm giao ra là gì

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Đọc mục "Một ngày học" ở [trang chính](../../README.md#mot-ngay-hoc)
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Ý chính cần hiểu

An ninh mạng không phải một nghề mà là nhiều nghề. SOC analyst theo dõi cảnh báo và điều tra; pentester được thuê để tìm lỗi và viết báo cáo; security engineer xây và vận hành hệ thống bảo vệ. Hôm nay chỉ cần phân biệt được ba nghề này.

### Việc phải làm

- [ ] Tạo tài khoản TryHackMe
- [ ] Room TryHackMe: Offensive Security Intro
- [ ] Room TryHackMe: Defensive Security Intro
- [ ] Room TryHackMe: Careers in Cyber

### Làm từng bước

1. Vào https://tryhackme.com, đăng ký tài khoản miễn phí. Dùng tên không lộ thông tin cá nhân và mật khẩu riêng, không trùng nơi khác.
2. Gõ tên từng room vào ô tìm kiếm, bấm **Join Room**, đọc từng task rồi trả lời câu hỏi ở cuối task.
3. Room Offensive Security Intro cho bạn thử tấn công một trang giả lập. Làm theo hướng dẫn, chưa cần hiểu hết công cụ.
4. Sau mỗi room, dừng lại viết một câu: "Người làm việc này mỗi ngày nhận vào cái gì và giao ra cái gì?"

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Ngành an ninh mạng làm gì. Nội dung: Đội đỏ (tấn công thử), đội xanh (phòng thủ), GRC (chính sách, rủi ro), AppSec (bảo mật ứng dụng); khác nhau giữa SOC analyst, pentester, security engineer. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Viết 5 dòng bằng lời của bạn: mỗi nghề một ngày làm gì, sản phẩm giao ra là gì**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-001.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 001: Ngành an ninh mạng làm gì`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 1.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-001/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-001` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 001: Ngành an ninh mạng làm gì` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 001: Ngành an ninh mạng làm gì"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 2. Pháp luật và an toàn cá nhân](ngay-002.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[Tuần 1](../../giai-doan-1-nen-tang.md#tuan-1) · [Trang chính](../../README.md) · [Ngày 2 →](ngay-002.md)
