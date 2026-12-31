# Cập nhật tiến độ lên GitHub

[Về trang chính](README.md)

Có hai cách. Người mới dùng cách 1. Từ khoảng tuần 11, khi bắt đầu viết code nhiều, chuyển sang cách 2.

## Vài từ cần biết

| Từ | Nghĩa |
|---|---|
| Repo | Thư mục dự án trên GitHub |
| Commit | Một lần lưu, có kèm lời ghi chú |
| Push | Đẩy các commit từ máy bạn lên GitHub |
| Pull | Kéo thay đổi mới từ GitHub về máy |

## Cách 1: Sửa ngay trên trang web

1. Đăng nhập GitHub, mở trang của ngày đang học.
2. Bấm biểu tượng bút chì ở góc phải trên nội dung file, hoặc bấm link **Sửa trang này** ở phần cuối trang.
3. Đổi `- [ ]` thành `- [x]` ở việc đã làm. Viết nhật ký vào cuối trang.
4. Bấm tab **Preview** để xem trước.
5. Bấm **Commit changes...**, ghi `Ngày 001: ...`, bấm **Commit changes**.
6. Mở file giai đoạn (bảng tiến độ), tích ngày đó, commit lần nữa.

Không bấm thẳng vào ô vuông khi đang xem file được, phải vào chế độ sửa.

## Cách 2: Dùng git trên máy

### Cài một lần

1. Cài Git: Windows tải ở https://git-scm.com, Ubuntu chạy `sudo apt install git`.
2. Khai báo tên và email. Muốn giấu email thật thì lấy địa chỉ dạng `...@users.noreply.github.com` trong GitHub **Settings > Emails**.

   ```bash
   git config --global user.name "Tên của bạn"
   git config --global user.email "email dùng cho GitHub"
   ```

3. Tải repo về:

   ```bash
   git clone https://github.com/B25DCCC247-NgoHuyTuan/lo-trinh-an-ninh-mang.git
   cd lo-trinh-an-ninh-mang
   ```

4. Lần push đầu tiên, Git trên Windows mở trình duyệt để bạn đăng nhập. Trên Linux, dùng khóa SSH (bài ngày 25) hoặc GitHub CLI (`gh auth login`). GitHub không nhận mật khẩu tài khoản khi push.

### Mỗi ngày

```bash
git pull                              # lấy bản mới nhất, luôn làm trước khi sửa
# ... tích ô, viết nhật ký, thêm bài làm ...
git status                            # xem file nào đã đổi
git diff                              # đọc lại, chắc chắn không lộ bí mật
git add ngay giai-doan-1-nen-tang.md  # thêm bai-lam nếu có bài làm
git commit -m "Ngày 001: Ngành an ninh mạng làm gì"
git push
```

## Để bài làm ở đâu

Mỗi ngày một thư mục: `bai-lam/ngay-006/`. File chính là `README.md`, ảnh và script để cùng chỗ. Dự án lớn (ví dụ công cụ ở ngày 76, lab SIEM) thì tạo repo riêng.

## Không được đưa lên

- Mật khẩu, khóa riêng, token, API key, cookie, file `.env`
- IP công cộng, tên wifi, ảnh chụp có thông tin cá nhân
- File pcap, ảnh đĩa, bản chụp RAM, mẫu mã độc
- Đáp án, flag của TryHackMe, mật khẩu Bandit
- Dữ liệu của người khác hoặc của công ty

**Lỡ đưa bí mật lên rồi:** đổi hoặc thu hồi bí mật đó ngay, rồi mới xóa file. Xóa file không đủ vì nó vẫn nằm trong lịch sử commit.

## Lỗi hay gặp

| Hiện tượng | Cách xử lý |
|---|---|
| `rejected ... fetch first` khi push | Trên GitHub có thay đổi mới. Chạy `git pull --rebase` rồi `git push` |
| `CONFLICT` khi pull | Mở file, tìm đoạn giữa `<<<<<<<` và `>>>>>>>`, giữ phần đúng, xóa các dấu đó, `git add <file>`, rồi `git rebase --continue` (hoặc `git commit` nếu không dùng rebase) |
| `Authentication failed` | GitHub không nhận mật khẩu tài khoản. Đăng nhập lại qua trình duyệt, `gh auth login` hoặc khóa SSH |
| `Please tell me who you are` | Chưa làm bước 2 phần cài đặt |
| Tích rồi mà ô vẫn trống | Phải đúng dạng `- [x]`: có khoảng trắng sau dấu gạch, chữ x viết thường, không có khoảng trắng trong ngoặc |
| Commit nhầm nội dung, chưa push | `git reset --soft HEAD~1` rồi commit lại |
| Lỡ sửa hỏng trang | Mở file trên GitHub, bấm **History**, xem bản cũ và chép lại |
