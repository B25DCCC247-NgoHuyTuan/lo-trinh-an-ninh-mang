# Ngày 293. Thực hành: vụ án trọn vẹn

[← Ngày 292](ngay-292.md) · [Tuần 42](../../giai-doan-5a-soc-dfir.md#tuan-42) · [Trang chính](../../README.md) · [Ngày 294 →](ngay-294.md)

Giai đoạn 5, nhánh A · Tuần 42: Điều tra máy Windows · buổi thực hành, 2,5-3 giờ

## 1. Hôm nay học gì

- Tự làm trên đề có sẵn

**Xong khi:** Báo cáo có dòng thời gian và nguồn chứng cứ từng dòng

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 292. Trình duyệt và sự kiện](ngay-292.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Chuẩn bị (15 phút)

Hôm nay chủ yếu là làm. Lướt lại nhật ký các ngày trong tuần, viết ra những lệnh và khái niệm bạn nghĩ sẽ cần, rồi bắt tay vào.

### Việc phải làm

- [ ] Giải 1 bài điều tra Windows trên CyberDefenders hoặc Blue Team Labs Online

### Làm từng bước

1. Chọn bài mức dễ hoặc trung bình. Đọc hết câu hỏi trước để biết cần tìm gì.
2. Giải nén và phân tích trong máy ảo. Mật khẩu file nén thường ghi ở trang đề.
3. Lập dòng thời gian ngay từ đầu, thêm dần khi tìm được. Mỗi dòng ghi nguồn chứng cứ.
4. Viết báo cáo bằng lời của bạn. Kiểm tra quy định của trang trước khi công khai lời giải.

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Thực hành: vụ án trọn vẹn. Nội dung: Tự làm trên đề có sẵn. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Báo cáo có dòng thời gian và nguồn chứng cứ từng dòng**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-5a/ngay-293.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 293: Thực hành: vụ án trọn vẹn`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-5a-soc-dfir.md)**, nhấn Ctrl+F tìm `Ngày 293.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-293/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-293` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 293: Thực hành: vụ án trọn vẹn` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-5a-soc-dfir.md
git commit -m "Ngày 293: Thực hành: vụ án trọn vẹn"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 294. Ôn tập và nghỉ](ngay-294.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 292](ngay-292.md) · [Tuần 42](../../giai-doan-5a-soc-dfir.md#tuan-42) · [Trang chính](../../README.md) · [Ngày 294 →](ngay-294.md)
