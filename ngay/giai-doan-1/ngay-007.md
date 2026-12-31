# Ngày 7. Ôn tập và nghỉ

[← Ngày 6](ngay-006.md) · [Tuần 1](../../giai-doan-1-nen-tang.md#tuan-1) · [Trang chính](../../README.md) · [Ngày 8 →](ngay-008.md)

Giai đoạn 1 · Tuần 1: Làm quen ngành và dựng phòng lab · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Biết ngành có những việc gì, ranh giới pháp luật ở đâu, và có máy ảo để thực hành an toàn. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 1. Ngành an ninh mạng làm gì](ngay-001.md)
  - [Ngày 2. Pháp luật và an toàn cá nhân](ngay-002.md)
  - [Ngày 3. Bên trong một máy tính](ngay-003.md)
  - [Ngày 4. Client-server, ảo hóa, cloud](ngay-004.md)
  - [Ngày 5. Cài máy ảo](ngay-005.md)
  - [Ngày 6. Thực hành tổng hợp: phòng lab số 1](ngay-006.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** NAT và Host-only khác nhau thế nào? Khi nào dùng cái nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  NAT cho máy ảo ra Internet qua máy thật nhưng bên ngoài không vào được; dùng khi cần cập nhật, tải gói. Host-only chỉ cho máy thật và các máy ảo thấy nhau, không ra Internet; dùng cho máy có lỗ hổng.

  </details>

- [ ] **Câu 2.** Pentester khác tội phạm mạng ở điểm nào về mặt pháp lý?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Pentester có giấy cho phép bằng văn bản, làm đúng phạm vi và thời gian, rồi giao báo cáo. Kỹ thuật có thể giống nhau, sự cho phép thì không.

  </details>

- [ ] **Câu 3.** Vì sao cần snapshot trước khi thử một công cụ lạ?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Vì công cụ lạ có thể làm hỏng hệ thống hoặc chứa mã độc. Có snapshot thì quay về trạng thái sạch trong một phút.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-007.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 007: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 7.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 007: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 007: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 8. Hệ điều hành làm nhiệm vụ gì](ngay-008.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 6](ngay-006.md) · [Tuần 1](../../giai-doan-1-nen-tang.md#tuan-1) · [Trang chính](../../README.md) · [Ngày 8 →](ngay-008.md)
