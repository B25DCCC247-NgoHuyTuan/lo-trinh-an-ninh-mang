# Ngày 90. Thực hành: mô hình hóa mối đe dọa

[← Ngày 89](ngay-089.md) · [Tuần 13](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-13) · [Trang chính](../../README.md) · [Ngày 91 →](ngay-091.md)

Giai đoạn 2 · Tuần 13: Nguyên lý bảo mật · buổi thực hành, 2,5-3 giờ

## 1. Hôm nay học gì

- STRIDE, sơ đồ luồng dữ liệu

**Xong khi:** Bảng nguy cơ xếp theo mức nghiêm trọng, có lý do

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 89. Quản lý thay đổi và PKI](ngay-089.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Ý chính cần hiểu

STRIDE là khung nghĩ ra nguy cơ theo 6 loại: Spoofing (giả danh), Tampering (sửa trộm), Repudiation (chối bỏ), Information disclosure (lộ tin), Denial of service (từ chối dịch vụ), Elevation of privilege (leo quyền). Vẽ luồng dữ liệu rồi soi từng điểm theo 6 loại này.

### Việc phải làm

- [ ] Vẽ sơ đồ app tuần 8, áp STRIDE, liệt kê ít nhất 8 nguy cơ và cách giảm

### Làm từng bước

1. Vẽ sơ đồ luồng dữ liệu của app đăng nhập (tuần 8): trình duyệt, server, CSDL, và dữ liệu đi giữa chúng.
2. Với mỗi thành phần và mỗi đường dữ liệu, hỏi lần lượt 6 câu theo STRIDE: có thể bị giả danh, sửa trộm, chối bỏ, lộ tin, từ chối dịch vụ, leo quyền không?
3. Liệt kê ít nhất 8 nguy cơ tìm được, mỗi nguy cơ kèm một cách giảm.
4. Xếp bảng theo mức nghiêm trọng, ghi lý do xếp hạng.

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Thực hành: mô hình hóa mối đe dọa. Nội dung: STRIDE, sơ đồ luồng dữ liệu. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Bảng nguy cơ xếp theo mức nghiêm trọng, có lý do**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-2/ngay-090.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 090: Thực hành: mô hình hóa mối đe dọa`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-2-an-ninh-mang-can-ban.md)**, nhấn Ctrl+F tìm `Ngày 90.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-090/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-090` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 090: Thực hành: mô hình hóa mối đe dọa` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-2-an-ninh-mang-can-ban.md
git commit -m "Ngày 090: Thực hành: mô hình hóa mối đe dọa"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 91. Ôn tập và nghỉ](ngay-091.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 89](ngay-089.md) · [Tuần 13](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-13) · [Trang chính](../../README.md) · [Ngày 91 →](ngay-091.md)
