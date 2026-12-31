# Ngày 99. Quy trình tấn công

[← Ngày 98](ngay-098.md) · [Tuần 15](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-15) · [Trang chính](../../README.md) · [Ngày 100 →](ngay-100.md)

Giai đoạn 2 · Tuần 15: Khai thác cơ bản trong lab · 1,5-2 giờ

## 1. Hôm nay học gì

- Trinh sát, quét, khai thác, leo quyền, duy trì, xóa dấu vết

**Xong khi:** Bảng 6 bước, mỗi bước 1 dấu vết

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 98. Ôn tập và nghỉ](ngay-098.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Học lý thuyết (30-40 phút)

Với từng ý ở mục 1, tìm hiểu cho tới khi tự viết được 3 câu, không chép:

1. Nó là gì?
2. Nó dùng để làm gì, nằm ở đâu trong một hệ thống thật?
3. Nó hỏng hoặc bị lợi dụng thì sao, phòng thế nào?

Nguồn đọc theo từng chủ đề nằm ở [tai-nguyen.md](../../tai-nguyen.md). Bài của hôm nay cũng có phần lý thuyết đi kèm.

### Việc phải làm

- [ ] Ghép từng bước với một dấu vết mà đội phòng thủ có thể thấy
- [ ] Xem 3-4 video Professor Messer, Domain 2 ([danh sách SY0-701](https://www.youtube.com/playlist?list=PLG49S3nxzAnl4QDVqK-hOnoqcSKEIDDuv))

### Làm từng bước

1. Kẻ bảng 3 cột: bước tấn công, việc kẻ tấn công làm, dấu vết để lại.
2. Với mỗi bước, tự hỏi: việc này chạm vào mạng, vào file, vào tài khoản hay vào tiến trình? Mỗi cái đó có log nào?
3. Dùng lại những gì đã thấy: quét cổng (ngày 46), đăng nhập sai (ngày 23).
4. Đánh dấu bước nào dễ phát hiện nhất và sớm nhất.

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Quy trình tấn công. Nội dung: Trinh sát, quét, khai thác, leo quyền, duy trì, xóa dấu vết. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Bảng 6 bước, mỗi bước 1 dấu vết**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-2/ngay-099.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 099: Quy trình tấn công`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-2-an-ninh-mang-can-ban.md)**, nhấn Ctrl+F tìm `Ngày 99.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-099/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-099` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 099: Quy trình tấn công` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-2-an-ninh-mang-can-ban.md
git commit -m "Ngày 099: Quy trình tấn công"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 100. Shell là gì](ngay-100.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 98](ngay-098.md) · [Tuần 15](../../giai-doan-2-an-ninh-mang-can-ban.md#tuan-15) · [Trang chính](../../README.md) · [Ngày 100 →](ngay-100.md)
