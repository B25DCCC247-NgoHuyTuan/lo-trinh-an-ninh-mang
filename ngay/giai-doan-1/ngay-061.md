# Ngày 61. Truy vấn an toàn

[← Ngày 60](ngay-060.md) · [Tuần 9](../../giai-doan-1-nen-tang.md#tuan-9) · [Trang chính](../../README.md) · [Ngày 62 →](ngay-062.md)

Giai đoạn 1 · Tuần 9: Dữ liệu, mã hóa ký tự, JavaScript và SQL · 1,5-2 giờ

## 1. Hôm nay học gì

- Nối chuỗi và truy vấn tham số hóa (prepared statement)

**Xong khi:** Giải thích được vì sao bản tham số hóa an toàn

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 60. SQL căn bản](ngay-060.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Ý chính cần hiểu

Nối chuỗi: dữ liệu người dùng trở thành một phần của câu lệnh. Tham số hóa: câu lệnh được gửi trước, dữ liệu gửi sau và luôn chỉ là dữ liệu.

### Việc phải làm

- [ ] Trong app tuần 8, viết 2 phiên bản truy vấn đăng nhập: nối chuỗi và tham số hóa

### Làm từng bước

1. Chỉ làm trên app của bạn, chạy ở localhost.
2. Viết bản nối chuỗi, in câu SQL ra màn hình rồi đăng nhập bằng tên `admin' -- `. Quan sát câu SQL thực tế.
3. Viết bản tham số hóa (dùng dấu `?` hoặc `$1` tùy thư viện), thử lại đúng đầu vào đó.
4. Viết 3 câu so sánh câu SQL ở hai bản.
5. Xóa bản nối chuỗi khỏi app, hoặc giữ ở nhánh riêng có ghi rõ "cố ý có lỗi".

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Truy vấn an toàn. Nội dung: Nối chuỗi và truy vấn tham số hóa (prepared statement). Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Giải thích được vì sao bản tham số hóa an toàn**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-061.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 061: Truy vấn an toàn`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 61.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-061/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-061` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 061: Truy vấn an toàn` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 061: Truy vấn an toàn"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 62. Thực hành: tra dữ liệu](ngay-062.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 60](ngay-060.md) · [Tuần 9](../../giai-doan-1-nen-tang.md#tuan-9) · [Trang chính](../../README.md) · [Ngày 62 →](ngay-062.md)
