# Ngày 33. Chia mạng con

[← Ngày 32](ngay-032.md) · [Tuần 5](../../giai-doan-1-nen-tang.md#tuan-5) · [Trang chính](../../README.md) · [Ngày 34 →](ngay-034.md)

Giai đoạn 1 · Tuần 5: Mạng phần 1: mô hình và địa chỉ · 1,5-2 giờ

## 1. Hôm nay học gì

- CIDR, subnet mask, địa chỉ mạng, broadcast, dải IP riêng

**Xong khi:** Tính `192.168.10.77/27` thuộc mạng nào trong dưới 1 phút

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 32. Mở rộng mạng](ngay-032.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ

## 3. Hướng dẫn học

### Ý chính cần hiểu

`/27` nghĩa là 27 bit cho mạng, còn 5 bit cho máy: 2^5 = 32 địa chỉ mỗi mạng. Mạng con bắt đầu ở bội số của 32: 0, 32, 64, 96... Tìm bội số lớn nhất không vượt quá số cuối của IP là ra địa chỉ mạng.

### Việc phải làm

- [ ] Làm 20 bài chia subnet bằng tay, rồi kiểm tra bằng `ipcalc`

### Làm từng bước

1. Học thuộc bảng: /24=256, /25=128, /26=64, /27=32, /28=16, /29=8, /30=4 địa chỉ.
2. Làm mẫu: `10.0.0.200/26`. Khối 64, các mốc 0, 64, 128, 192. 200 nằm trong khối 192. Mạng `10.0.0.192`, broadcast `10.0.0.255`, dùng được 62 máy.
3. Tự ra 20 đề: mỗi đề một IP và một mask từ /25 đến /30. Tính mạng, broadcast, số máy dùng được.
4. Kiểm tra bằng `ipcalc <IP>/<mask>` (cài bằng `sudo apt install ipcalc`). Sai câu nào làm lại câu đó.

<details><summary>Đáp án 192.168.10.77/27</summary>

Khối 32, các mốc 0, 32, 64, 96. 77 thuộc khối 64. Mạng `192.168.10.64`, broadcast `192.168.10.95`, dùng được 30 máy.

</details>

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Chia mạng con. Nội dung: CIDR, subnet mask, địa chỉ mạng, broadcast, dải IP riêng. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Tính `192.168.10.77/27` thuộc mạng nào trong dưới 1 phút**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-033.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 033: Chia mạng con`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 33.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-033/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-033` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 033: Chia mạng con` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 033: Chia mạng con"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 34. Thực hành: sơ đồ mạng nhà mình](ngay-034.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 32](ngay-032.md) · [Tuần 5](../../giai-doan-1-nen-tang.md#tuan-5) · [Trang chính](../../README.md) · [Ngày 34 →](ngay-034.md)
