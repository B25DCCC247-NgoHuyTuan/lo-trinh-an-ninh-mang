# Ngày 69. Thực hành: domain đầu tiên

[← Ngày 68](ngay-068.md) · [Tuần 10](../../giai-doan-1-nen-tang.md#tuan-10) · [Trang chính](../../README.md) · [Ngày 70 →](ngay-070.md)

Giai đoạn 1 · Tuần 10: Windows và Active Directory · buổi thực hành, 2,5-3 giờ

## 1. Hôm nay học gì

- Dựng AD thật để hiểu

**Xong khi:** Máy trạm đăng nhập được bằng tài khoản domain. Máy yếu thì dùng lại room AD và viết sơ đồ

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 68. Active Directory](ngay-068.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ
- [ ] Bật máy ảo cần dùng; tạo snapshot nếu hôm nay cài đặt hoặc sửa cấu hình

## 3. Hướng dẫn học

### Ý chính cần hiểu

Dựng tay một lần thì các tuần tấn công và phòng thủ AD về sau dễ hiểu hơn nhiều.

### Việc phải làm

- [ ] Cài Windows Server bản dùng thử (evaluation) và một máy Windows; tạo domain, 5 người dùng, 1 GPO

### Làm từng bước

1. Tải Windows Server và Windows Enterprise bản **Evaluation** từ Microsoft Evaluation Center. Windows Home không vào được domain.
2. Để cả hai máy trong mạng Host-only. Đặt IP tĩnh cho server. Tạo snapshot trước khi cài vai trò.
3. Server Manager > **Add Roles** > Active Directory Domain Services > **Promote this server**. Tên domain dùng dạng `lab.local`.
4. Tạo 1 OU, 5 người dùng, 1 GPO (ví dụ cấm Control Panel).
5. Máy trạm: đặt DNS trỏ về IP của server, đây là chỗ hay sai nhất, rồi mới gia nhập domain.
6. Đăng nhập bằng tài khoản domain, chạy `gpresult /r` xem GPO đã áp dụng chưa.

<details><summary>Máy yếu</summary>

Làm lại room Active Directory Basics, vẽ sơ đồ domain gồm DC, OU, người dùng, GPO và viết các bước bạn sẽ làm nếu có máy đủ RAM.

</details>

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Thực hành: domain đầu tiên. Nội dung: Dựng AD thật để hiểu. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Máy trạm đăng nhập được bằng tài khoản domain. Máy yếu thì dùng lại room AD và viết sơ đồ**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-069.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 069: Thực hành: domain đầu tiên`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 69.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-069/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-069` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 069: Thực hành: domain đầu tiên` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 069: Thực hành: domain đầu tiên"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Tắt máy ảo. Nếu lab đang hỏng thì khôi phục snapshot ngay, đừng để sang hôm sau.
- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 70. Ôn tập và nghỉ](ngay-070.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 68](ngay-068.md) · [Tuần 10](../../giai-doan-1-nen-tang.md#tuan-10) · [Trang chính](../../README.md) · [Ngày 70 →](ngay-070.md)
