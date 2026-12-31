# Ngày 265. Thực hành: hồ sơ phạm vi

[← Ngày 264](ngay-264.md) · [Tuần 38](../../giai-doan-5b-pentest.md#tuan-38) · [Trang chính](../../README.md) · [Ngày 266 →](ngay-266.md)

Giai đoạn 5, nhánh B · Tuần 38: Quy trình pentest và trinh sát · buổi thực hành, 2,5-3 giờ

## 1. Hôm nay học gì

- Việc đầu tiên của mọi dự án

**Xong khi:** Có mục tiêu, thời gian, việc cấm, người liên hệ khẩn cấp

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 264. Trinh sát chủ động](ngay-264.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ
- [ ] Bật máy ảo cần dùng; tạo snapshot nếu hôm nay cài đặt hoặc sửa cấu hình

## 3. Hướng dẫn học

### Ý chính cần hiểu

Việc đầu tiên của mọi dự án là hồ sơ phạm vi và quy tắc thực hiện (rules of engagement): mục tiêu, thời gian, việc cấm, người liên hệ khẩn. Không có nó thì không bắt đầu.

### Việc phải làm

- [ ] Room TryHackMe: Planning and Scoping
- [ ] Viết tài liệu phạm vi và quy tắc thực hiện (rules of engagement) cho lab của bạn

### Làm từng bước

1. **Với room TryHackMe:** gõ đúng tên room vào ô tìm kiếm, bấm **Join Room**. Đọc hết một task, tự làm lại thao tác trong máy ảo hoặc AttackBox, rồi mới trả lời câu hỏi. Đừng dán đáp án tìm trên mạng: điểm có tăng, bài sau vẫn kẹt.
2. **Cuối mỗi room,** đóng trang, viết 3 dòng: kỹ thuật này là gì, dấu hiệu nhận ra, cách phòng.
3. **Phần làm trong lab:** tạo snapshot trước. Làm từng bước nhỏ, sau mỗi bước chạy một lệnh kiểm tra. Chép lại lệnh và kết quả ngay lúc làm, vì cuối buổi sẽ quên.
4. **Phần viết:** lập dàn ý 5 gạch đầu dòng trong 5 phút, viết nhanh bản nháp, rồi cắt bớt. Ghi nguồn cho mọi số liệu và nhận định lấy từ nơi khác.

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Thực hành: hồ sơ phạm vi. Nội dung: Việc đầu tiên của mọi dự án. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Có mục tiêu, thời gian, việc cấm, người liên hệ khẩn cấp**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-5b/ngay-265.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 265: Thực hành: hồ sơ phạm vi`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-5b-pentest.md)**, nhấn Ctrl+F tìm `Ngày 265.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-265/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-265` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 265: Thực hành: hồ sơ phạm vi` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-5b-pentest.md
git commit -m "Ngày 265: Thực hành: hồ sơ phạm vi"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Tắt máy ảo. Nếu lab đang hỏng thì khôi phục snapshot ngay, đừng để sang hôm sau.
- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 266. Ôn tập và nghỉ](ngay-266.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 264](ngay-264.md) · [Tuần 38](../../giai-doan-5b-pentest.md#tuan-38) · [Trang chính](../../README.md) · [Ngày 266 →](ngay-266.md)
