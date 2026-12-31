# Ngày 153. Thực hành: sửa và phát hiện

[← Ngày 152](ngay-152.md) · [Tuần 22](../../giai-doan-3-bao-mat-web.md#tuan-22) · [Trang chính](../../README.md) · [Ngày 154 →](ngay-154.md)

Giai đoạn 3 · Tuần 22: SQL injection · buổi thực hành, 2,5-3 giờ

## 1. Hôm nay học gì

- Prepared statement, ORM, quyền tối thiểu cho tài khoản CSDL

**Xong khi:** Semgrep sạch, biểu thức bắt được request thử nghiệm

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 152. Blind SQLi phần 2](ngay-152.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ
- [ ] Bật máy ảo cần dùng; tạo snapshot nếu hôm nay cài đặt hoặc sửa cấu hình

## 3. Hướng dẫn học

### Chuẩn bị (15 phút)

Hôm nay chủ yếu là làm. Lướt lại nhật ký các ngày trong tuần, viết ra những lệnh và khái niệm bạn nghĩ sẽ cần, rồi bắt tay vào.

### Việc phải làm

- [ ] Quét code của bạn bằng Semgrep tìm chỗ nối chuỗi SQL, sửa hết
- [ ] Viết biểu thức tìm dấu hiệu SQLi trong access log

### Làm từng bước

1. **Phần làm trong lab:** tạo snapshot trước. Làm từng bước nhỏ, sau mỗi bước chạy một lệnh kiểm tra. Chép lại lệnh và kết quả ngay lúc làm, vì cuối buổi sẽ quên.
2. **Phần viết code:** viết cách làm bằng lời trước, rồi mới code. Chạy thử sau mỗi 10-15 dòng. Thử cả đầu vào sai và đầu vào rỗng.
3. **Phần viết:** lập dàn ý 5 gạch đầu dòng trong 5 phút, viết nhanh bản nháp, rồi cắt bớt. Ghi nguồn cho mọi số liệu và nhận định lấy từ nơi khác.

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Thực hành: sửa và phát hiện. Nội dung: Prepared statement, ORM, quyền tối thiểu cho tài khoản CSDL. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Semgrep sạch, biểu thức bắt được request thử nghiệm**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-3/ngay-153.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 153: Thực hành: sửa và phát hiện`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-3-bao-mat-web.md)**, nhấn Ctrl+F tìm `Ngày 153.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-153/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-153` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 153: Thực hành: sửa và phát hiện` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-3-bao-mat-web.md
git commit -m "Ngày 153: Thực hành: sửa và phát hiện"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Tắt máy ảo. Nếu lab đang hỏng thì khôi phục snapshot ngay, đừng để sang hôm sau.
- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 154. Ôn tập và nghỉ](ngay-154.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 152](ngay-152.md) · [Tuần 22](../../giai-doan-3-bao-mat-web.md#tuan-22) · [Trang chính](../../README.md) · [Ngày 154 →](ngay-154.md)
