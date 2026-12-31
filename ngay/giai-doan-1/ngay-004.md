# Ngày 4. Client-server, ảo hóa, cloud

[← Ngày 3](ngay-003.md) · [Tuần 1](../../giai-doan-1-nen-tang.md#tuan-1) · [Trang chính](../../README.md) · [Ngày 5 →](ngay-005.md)

Giai đoạn 1 · Tuần 1: Làm quen ngành và dựng phòng lab · 1,5-2 giờ

## 1. Hôm nay học gì

- Mô hình client-server
- Hypervisor loại 1 và loại 2
- IaaS, PaaS, SaaS

**Xong khi:** Giải thích được vì sao phân tích mã độc phải làm trong máy ảo

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 3. Bên trong một máy tính](ngay-003.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Ý chính cần hiểu

Client là bên hỏi, server là bên trả lời; một máy có thể đóng cả hai vai. Máy ảo là một máy tính giả chạy trong máy thật, hỏng thì xóa đi làm lại. IaaS thuê máy, PaaS thuê nền chạy code, SaaS thuê luôn phần mềm.

### Việc phải làm

- [ ] Room TryHackMe: Client-Server Basics
- [ ] Room TryHackMe: Virtualisation Basics
- [ ] Room TryHackMe: Cloud Computing Fundamentals

### Làm từng bước

1. Làm 3 room theo thứ tự.
2. Lập bảng 3 cột IaaS, PaaS, SaaS: mỗi cột một ví dụ thật (máy ảo AWS EC2, Render, Gmail) và ai chịu trách nhiệm vá lỗi hệ điều hành.
3. Tự trả lời: nếu mở mã độc trên máy thật thì mất gì, mở trong máy ảo thì mất gì?

<details><summary>Vì sao phân tích mã độc trong máy ảo</summary>

Máy ảo tách khỏi máy thật, quay về snapshot sạch được sau mỗi lần chạy, và ngắt được mạng. Vẫn phải cẩn thận: thư mục chia sẻ, clipboard chung và mạng Bridged có thể thành đường cho mã độc đi ra.

</details>

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Client-server, ảo hóa, cloud. Nội dung: Mô hình client-server; hypervisor loại 1 và loại 2; IaaS, PaaS, SaaS. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Giải thích được vì sao phân tích mã độc phải làm trong máy ảo**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-004.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 004: Client-server, ảo hóa, cloud`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 4.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 004: Client-server, ảo hóa, cloud` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 004: Client-server, ảo hóa, cloud"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 5. Cài máy ảo](ngay-005.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 3](ngay-003.md) · [Tuần 1](../../giai-doan-1-nen-tang.md#tuan-1) · [Trang chính](../../README.md) · [Ngày 5 →](ngay-005.md)
