# Ngày 189. Ôn tập và nghỉ

[← Ngày 188](ngay-188.md) · [Tuần 27](../../giai-doan-3-bao-mat-web.md#tuan-27) · [Trang chính](../../README.md) · [Ngày 190 →](../giai-doan-4/ngay-190.md)

Giai đoạn 3 · Tuần 27: Chủ đề nâng cao và báo cáo web đầu tiên · khoảng 45 phút, rồi nghỉ

## 1. Hôm nay làm gì

Không học bài mới. Bạn kiểm tra xem tuần này nhớ được bao nhiêu, học bù chỗ hổng, rồi nghỉ.

**Mục tiêu của tuần:** Chạm vào các lỗi hiện đại, rồi làm một báo cáo pentest hoàn chỉnh. Bạn đã làm được chưa?

## 2. Trước khi bắt đầu (5 phút)

- [ ] Cất tài liệu, chuẩn bị giấy bút
- [ ] Nhìn lại 6 ngày trong tuần, đánh dấu ngày nào chưa đạt "Xong khi":

  - [Ngày 183. NoSQL injection và SSTI](ngay-183.md)
  - [Ngày 184. Deserialization và race condition](ngay-184.md)
  - [Ngày 185. OAuth](ngay-185.md)
  - [Ngày 186. Tấn công ứng dụng LLM](ngay-186.md)
  - [Ngày 187. Lab bí ẩn](ngay-187.md)
  - [Ngày 188. Bài kiểm tra giai đoạn 3](ngay-188.md)

## 3. Hướng dẫn ôn (30 phút)

1. Đọc từng câu, **trả lời thành tiếng** như đang giải thích cho bạn cùng lớp. Không mở tài liệu.
2. Câu nào ngập ngừng quá 10 giây thì coi như chưa nhớ.
3. Mở lại trang của ngày có kiến thức đó, đọc 5 phút, đóng lại, trả lời lại.

- [ ] **Câu 1.** Lỗi web nào bạn tự tin nhất, yếu nhất?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Câu tự đánh giá: ghi ra lỗi web bạn làm nhanh nhất (tự tin nhất) và lỗi còn phải xem gợi ý (yếu nhất), để biết ôn gì.

  </details>

- [ ] **Câu 2.** Vì sao `$ne` nguy hiểm với đăng nhập dùng MongoDB?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Vì MongoDB hiểu `{"$ne": null}` là "khác null", luôn đúng, nên qua mặt được bước so khớp mật khẩu nếu server nhận bừa đối tượng từ JSON. Phải ép kiểu đầu vào thành chuỗi.

  </details>

- [ ] **Câu 3.** Báo cáo tốt cần những phần nào?

  <details><summary>Xem đáp án sau khi đã tự trả lời</summary>

  Báo cáo tốt gồm: tóm tắt cho lãnh đạo, phạm vi, phương pháp, từng phát hiện (mức độ, bước tái hiện, tác động, cách sửa), và phụ lục bằng chứng.

  </details>


**Học bù:** còn ngày chưa đạt thì chọn đúng một ngày quan trọng nhất làm lại hôm nay. Từ hai ngày trở lên thì tuần sau học bù trước, chưa sang bài mới.

## 4. Ôn xong thì làm gì

### Bước 1. Tự chấm (2 phút)

- [ ] Trả lời được cả 3 câu không cần nhìn: sang tuần mới
- [ ] Trượt từ 2 câu trở lên: dành thêm 1-2 ngày ôn, chưa sang tuần mới

### Bước 2. Viết nhật ký tuần (5 phút)

Viết ra giấy hoặc Notepad theo mẫu ở cuối trang, lát nữa dán lên.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-3/ngay-189.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 189: Ôn tập và nghỉ`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-3-bao-mat-web.md)**, nhấn Ctrl+F tìm `Ngày 189.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 189: Ôn tập và nghỉ` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-3-bao-mat-web.md
git commit -m "Ngày 189: Ôn tập và nghỉ"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Nghỉ

- Ngày mai: [Ngày 190. Một ngày của SOC analyst](../giai-doan-4/ngay-190.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.
- Hôm nay nghỉ thật. Đừng học thêm bài mới.

## Nhật ký tuần

**Ba điều mình nhớ nhất tuần này:**


**Chỗ còn hổng, sẽ bù vào ngày nào:**


**Số ngày học được trong tuần:** __ / 7

**Tuần sau thay đổi điều gì:**


[← Ngày 188](ngay-188.md) · [Tuần 27](../../giai-doan-3-bao-mat-web.md#tuan-27) · [Trang chính](../../README.md) · [Ngày 190 →](../giai-doan-4/ngay-190.md)
