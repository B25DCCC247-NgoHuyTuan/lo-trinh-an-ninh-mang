# Ngày 329. Ôn tập và nghỉ

[← Ngày 328](ngay-328.md) · [Tuần 47](../../giai-doan-5a-soc-dfir.md#tuan-47) · [Trang chính](../../README.md) · [Ngày 330 →](../giai-doan-6/ngay-330.md)

Giai đoạn 5, nhánh A · Tuần 47: Tự động hóa, AI và dự án tổng kết · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Có một dự án khiến nhà tuyển dụng muốn hỏi thêm. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 323. SOAR tại nhà](ngay-323.md)
  - [Ngày 324. AI hỗ trợ phân loại](ngay-324.md)
  - [Ngày 325. Đo chất lượng](ngay-325.md)
  - [Ngày 326. Hoàn thiện dự án](ngay-326.md)
  - [Ngày 327. Trình bày](ngay-327.md)
  - [Ngày 328. Bài kiểm tra nhánh A](ngay-328.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Hành động nào không bao giờ để tự động?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Hành động không bao giờ để tự động hoàn toàn: những thứ khó đảo ngược và ảnh hưởng lớn, như xóa dữ liệu, tắt hệ thống sản xuất, khóa tài khoản quan trọng. Luôn cần người duyệt.

  </details>

- [ ] **Câu 2.** AI sai ở loại cảnh báo nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  AI hay sai ở cảnh báo cần nhiều bối cảnh và phán đoán (lỗi logic, hoạt động hợp lệ nhưng bất thường), và dễ bị đánh lừa nếu log chứa lệnh chèn (prompt injection).

  </details>

- [ ] **Câu 3.** Kể dự án của bạn trong 60 giây

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Câu luyện nói: 60 giây kể dự án, gồm vấn đề, bạn dựng gì, phát hiện gì, kết quả. Tập đến khi trôi chảy.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-5a/ngay-329.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 329: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-5a-soc-dfir.md)**, nhấn Ctrl+F tìm `Ngày 329.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 329: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-5a-soc-dfir.md
git commit -m "Ngày 329: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 330. Chọn lọc](../giai-doan-6/ngay-330.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 328](ngay-328.md) · [Tuần 47](../../giai-doan-5a-soc-dfir.md#tuan-47) · [Trang chính](../../README.md) · [Ngày 330 →](../giai-doan-6/ngay-330.md)
