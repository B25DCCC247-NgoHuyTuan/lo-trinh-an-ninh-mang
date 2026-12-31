# Ngày 24. Xử lý văn bản

[← Ngày 23](ngay-023.md) · [Tuần 4](../../giai-doan-1-nen-tang.md#tuan-4) · [Trang chính](../../README.md) · [Ngày 25 →](ngay-025.md)

Giai đoạn 1 · Tuần 4: Linux phần 2: dịch vụ, log, shell script · 1,5-2 giờ

## 1. Hôm nay học gì

- `grep -E`, `cut`, `sort | uniq -c`, `sed`, `awk`, biểu thức chính quy

**Xong khi:** Tự viết lại được dòng lệnh đó mà không xem ghi chú

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 23. Log trên Linux](ngay-023.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Ý chính cần hiểu

Cách nghĩ: lấy đúng cột cần (`awk`), xếp cho giống nhau nằm cạnh nhau (`sort`), đếm (`uniq -c`), xếp theo số đếm (`sort -nr`), lấy phần đầu (`head`).

### Việc phải làm

- [ ] Từ một file access log mẫu, lấy ra 10 IP truy cập nhiều nhất bằng một dòng lệnh

### Làm từng bước

1. Tạo log giả: `for i in $(seq 500); do echo "10.0.0.$((RANDOM%20)) - - [01/Jan/2027:10:00:00 +0700] \"GET / HTTP/1.1\" 200 512"; done > access.log`.
2. Xây từng bước, mỗi lần thêm một khúc và nhìn kết quả: `awk '{print $1}' access.log | head`, rồi thêm `| sort`, rồi `| uniq -c`...
3. Thử biểu thức chính quy: `grep -E "10\.0\.0\.(1|2) " access.log`.
4. Thử thay thế: `sed 's/10\.0\.0\./x.x.x./' access.log | head -3`.
5. Đóng ghi chú, viết lại dòng lệnh hoàn chỉnh từ đầu.

<details><summary>Dòng lệnh hoàn chỉnh</summary>

`awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -10`

</details>

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Xử lý văn bản. Nội dung: grep -E, cut, sort | uniq -c, sed, awk, biểu thức chính quy. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Tự viết lại được dòng lệnh đó mà không xem ghi chú**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-024.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 024: Xử lý văn bản`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 24.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-024/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-024` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 024: Xử lý văn bản` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 024: Xử lý văn bản"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 25. SSH đúng cách](ngay-025.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 23](ngay-023.md) · [Tuần 4](../../giai-doan-1-nen-tang.md#tuan-4) · [Trang chính](../../README.md) · [Ngày 25 →](ngay-025.md)
