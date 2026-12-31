# Ngày 5. Cài máy ảo

[← Ngày 4](ngay-004.md) · [Tuần 1](../../giai-doan-1-nen-tang.md#tuan-1) · [Trang chính](../../README.md) · [Ngày 6 →](ngay-006.md)

Giai đoạn 1 · Tuần 1: Làm quen ngành và dựng phòng lab · 1,5-2 giờ

## 1. Hôm nay học gì

- VirtualBox hoặc VMware Workstation
- Các kiểu mạng NAT, Bridged, Host-only
- Snapshot là gì

**Xong khi:** Khôi phục được một máy ảo về snapshot sạch

Đọc kỹ dòng "Xong khi" trước. Mọi việc hôm nay đều để đạt được dòng đó.

## 2. Trước khi bắt đầu (10 phút)

- [ ] Mở [Ngày 4. Client-server, ảo hóa, cloud](ngay-004.md), đọc lại nhật ký, thử trả lời "Câu hỏi còn treo"
- [ ] Mở sẵn một file nháp để ghi lệnh và chỗ kẹt trong lúc học
- [ ] Tắt thông báo điện thoại, đặt giờ 45 phút học, 10 phút nghỉ
- [ ] Bật máy ảo cần dùng; tạo snapshot nếu hôm nay cài đặt hoặc sửa cấu hình

## 3. Hướng dẫn học

### Ý chính cần hiểu

NAT: máy ảo ra Internet nhờ máy thật, máy ngoài không vào được. Bridged: máy ảo như một máy riêng trong mạng nhà. Host-only: chỉ máy thật và các máy ảo thấy nhau, không ra Internet. Máy có lỗ hổng luôn để Host-only.

### Việc phải làm

- [ ] Cài Ubuntu và Kali
- [ ] Đặt mạng Host-only cho máy sẽ chứa ứng dụng có lỗ hổng
- [ ] Tạo snapshot "sạch" cho mỗi máy

### Làm từng bước

1. Kiểm tra ảo hóa đã bật: Task Manager > **Performance** > **CPU** > dòng **Virtualization: Enabled**. Nếu chưa, bật VT-x hoặc AMD-V trong BIOS.
2. Tải VirtualBox ở https://www.virtualbox.org, Ubuntu ở https://ubuntu.com/download, Kali bản máy ảo dựng sẵn ở https://www.kali.org/get-kali. Chỉ tải từ trang chính thức.
3. Tạo máy Ubuntu: 2 CPU, 2-4 GB RAM, ổ 25 GB. Để mạng NAT trong lúc cài và cập nhật.
4. Nhập máy Kali. Tài khoản mặc định là `kali` / `kali`; đổi ngay bằng `passwd`.
5. Cập nhật cả hai: `sudo apt update && sudo apt upgrade -y`.
6. Thêm card mạng thứ hai kiểu **Host-only** cho cả hai máy để chúng thấy nhau.
7. Tắt máy, tạo snapshot tên `sach-ngay-005`.
8. Thử nghiệm: tạo một file rác, khôi phục snapshot, kiểm tra file đã biến mất.

<details><summary>Máy chỉ có 8 GB RAM</summary>

Chạy một máy ảo mỗi lần, chọn Ubuntu Server (không giao diện) cho nhẹ, và dùng AttackBox trên TryHackMe thay cho Kali.

</details>

**Khi bị kẹt:** quá 45 phút thì xem gợi ý, quá 90 phút thì xem lời giải, rồi hôm sau tự làm lại từ đầu.

<details><summary>Nhờ AI hỏi bài (dùng sau khi đã học, dán nguyên câu này)</summary>

```text
Mình vừa học: Cài máy ảo. Nội dung: VirtualBox hoặc VMware Workstation; các kiểu mạng NAT, Bridged, Host-only; snapshot là gì. Hãy hỏi mình từng câu một, từ dễ đến khó, tổng cộng 5 câu. Đợi mình trả lời rồi mới nhận xét đúng sai và giải thích chỗ sai. Đừng đưa đáp án trước.
```

</details>

## 4. Học xong thì làm gì

### Bước 1. Tự kiểm tra (10 phút)

Đóng hết tài liệu và làm lại đúng việc này:

- [ ] **Khôi phục được một máy ảo về snapshot sạch**

- **Đạt:** làm tiếp bước 2.
- **Chưa đạt:** để trống ô trên, ghi rõ kẹt ở đâu vào nhật ký, vẫn cập nhật GitHub. Ngày mai học tiếp chính ngày này, chưa sang ngày mới.

### Bước 2. Viết nhật ký (5-10 phút)

Viết ra Notepad theo mẫu ở cuối trang. Viết bằng lời của bạn, ngắn cũng được, không chép tài liệu.

### Bước 3. Cập nhật lên GitHub (5 phút)

1. Bấm **[Sửa trang này](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/ngay/giai-doan-1/ngay-005.md)**. GitHub mở trang ở chế độ chỉnh sửa (cần đăng nhập).
2. Việc nào đã làm, đổi `- [ ]` thành `- [x]`. Chữ x viết thường, không có khoảng trắng hai bên.
3. Kéo xuống mục **Nhật ký** ở cuối trang, dán phần bạn đã viết vào.
4. Bấm **Commit changes...** ở góc phải trên. Ô tiêu đề ghi `Ngày 005: Cài máy ảo`. Giữ lựa chọn **Commit directly to the main branch**, bấm **Commit changes**.
5. Bấm **[Sửa bảng tiến độ](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/edit/main/giai-doan-1-nen-tang.md)**, nhấn Ctrl+F tìm `Ngày 5.`, đổi `- [ ]` ở đầu dòng đó thành `- [x]`, rồi Commit như bước 4.
6. Có bài làm (ghi chép, sơ đồ, script) thì bấm **[Tạo file bài làm](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang/new/main?filename=bai-lam/ngay-005/README.md)**, dán nội dung, Commit. Muốn thêm ảnh hay file khác: mở thư mục `bai-lam/ngay-005` vừa tạo, chọn **Add file > Upload files**.

Kiểm tra lại: mở [trang chính của repo](https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang), dòng commit mới nhất phải là `Ngày 005: Cài máy ảo` hoặc commit bảng tiến độ.

<details><summary>Cách khác: đẩy bằng lệnh git từ máy của bạn</summary>

Lần đầu dùng, làm theo [huong-dan-github.md](../../huong-dan-github.md) để cài đặt. Sau đó mỗi ngày:

```bash
git pull
# sửa file trong máy: tích ô, viết nhật ký, thêm bài làm
git status
git add ngay bai-lam giai-doan-1-nen-tang.md
git commit -m "Ngày 005: Cài máy ảo"
git push
```

Nếu `git add` báo chưa có thư mục `bai-lam` thì bỏ chữ đó đi.

</details>

> **Trước khi Commit, nhìn lại một lượt.** Repo này công khai. Không để lọt mật khẩu, khóa riêng, token, cookie, IP công cộng, file pcap, đáp án hay flag của room và lab.

### Bước 4. Dọn dẹp và nhìn trước ngày mai (2 phút)

- Tắt máy ảo. Nếu lab đang hỏng thì khôi phục snapshot ngay, đừng để sang hôm sau.
- Đóng các tab, lưu link hay vào nhật ký.
- Ngày mai: [Ngày 6. Thực hành tổng hợp: phòng lab số 1](ngay-006.md). Chỉ đọc mục 1 của trang đó (1 phút), chưa học.

## Nhật ký

**Thời gian học:** __ phút

**Hôm nay mình hiểu ra** (2-4 câu):


**Lệnh hoặc kỹ thuật mới, dùng để làm gì:**


**Chỗ kẹt và cách gỡ:**


**Kẻ tấn công lợi dụng thế nào, phòng ra sao:**


**5 thuật ngữ tiếng Anh kèm nghĩa:**


**Câu hỏi còn treo:**


[← Ngày 4](ngay-004.md) · [Tuần 1](../../giai-doan-1-nen-tang.md#tuan-1) · [Trang chính](../../README.md) · [Ngày 6 →](ngay-006.md)
