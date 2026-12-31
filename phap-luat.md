# Pháp luật và quy tắc an toàn

Đây là bản tóm tắt để học, không phải tư vấn pháp lý. Khi có việc cụ thể, đọc văn bản gốc hoặc hỏi luật sư.

## Quy tắc một câu

**Không có sự cho phép bằng văn bản của chủ hệ thống thì không quét, không thử, không đăng nhập.** "Chỉ thử xem sao", "không lấy gì cả" hay "để báo lỗi giúp họ" không thay được sự cho phép.

## Được thực hành ở đâu

- Máy ảo của chính bạn, đặt trong mạng Host-only.
- Nền tảng luyện tập: TryHackMe, PortSwigger Web Security Academy, OverTheWire, Hack The Box, CyberDefenders, Blue Team Labs Online. Làm đúng phạm vi họ cho phép.
- Ứng dụng cố ý có lỗ hổng chạy trên máy bạn: Juice Shop, DVWA, WebGoat, Metasploitable.
- Chương trình bug bounty, **sau khi** đọc hết phạm vi và quy định, và chỉ trong phạm vi đó.

## Không bao giờ làm

- Quét hoặc thử lỗi trên web của trường, công ty, quán cà phê, cơ quan nhà nước khi chưa được phép.
- Đăng nhập bằng tài khoản của người khác, kể cả khi mật khẩu đã lộ trên mạng.
- Tải, mua, chia sẻ dữ liệu cá nhân bị rò rỉ.
- Thử công cụ phá mật khẩu wifi trên mạng không phải của bạn.
- Đưa mã độc thật hoặc dữ liệu thật của người khác lên GitHub.

## Văn bản cần biết ở Việt Nam

**Luật An ninh mạng 2025 (số 116/2025/QH15)**, có hiệu lực từ 01/07/2026. [Điều 7](https://thuvienphapluat.vn/van-ban/Cong-nghe-thong-tin/Luat-An-ninh-mang-2025-so-116-2025-QH15-666020.aspx) liệt kê các hành vi bị nghiêm cấm. Những khoản sát với việc học của bạn:

| Khoản | Nội dung tóm tắt |
|---|---|
| Khoản 3 | Tấn công mạng, xâm nhập, chiếm quyền điều khiển, làm gián đoạn hoặc phá hoại hệ thống thông tin |
| Khoản 4 | Làm ra hoặc đưa vào sử dụng công cụ, phần mềm để gây rối loạn; phát tán chương trình gây hại |
| Khoản 5 | Xâm nhập trái phép vào mạng, hệ thống, cơ sở dữ liệu hoặc thiết bị của người khác |
| Khoản 2, điểm h | Thu thập, sử dụng, phát tán, mua bán trái pháp luật dữ liệu cá nhân của người khác |

Luật này được sửa đổi một phần bởi Luật An ninh dữ liệu số 39/2026/QH16, có hiệu lực từ 01/07/2027, tức là trong thời gian bạn đang học. Kiểm tra lại bản hiện hành khi đến tuần 19.

**Bộ luật Hình sự** có các điều riêng về lĩnh vực này, trong đó Điều 286 (phát tán chương trình tin học gây hại), Điều 287 (cản trở hoặc gây rối loạn hoạt động của mạng máy tính) và Điều 289 (xâm nhập trái phép vào mạng máy tính hoặc phương tiện điện tử của người khác).

## Lỡ phát hiện lỗ hổng thì sao

1. Dừng lại ngay. Không thử sâu hơn, không tải dữ liệu để "làm bằng chứng".
2. Ghi lại điều bạn thấy và thời điểm.
3. Tìm kênh báo lỗi chính thức của đơn vị đó (trang bảo mật, `security.txt`).
4. Báo riêng cho họ. Không đăng công khai, không đòi tiền.

## An toàn khi làm lab

- Máy ảo có lỗ hổng không bao giờ để ở chế độ Bridged.
- Tạo snapshot trước khi chạy công cụ lạ. Đọc script trước khi chạy.
- Mẫu mã độc chỉ mở trong máy ảo cô lập, tắt thư mục chia sẻ và clipboard chung.
- Không dùng mật khẩu thật của bạn trong lab.
- Trước khi đẩy lên GitHub: xóa IP công cộng, khóa API, tên người thật.
