# Giai đoạn 3: Bảo mật ứng dụng web

Học chính trên PortSwigger Web Security Academy (miễn phí). Mỗi lỗi luôn làm đủ hai chiều: khai thác trong lab, rồi sửa trong code. Lab nào cần Burp Collaborator (bản Pro) thì đọc lời giải rồi bỏ qua.

[Về trang chính](README.md)

Bấm vào tên ngày để mở trang hướng dẫn riêng của ngày đó. File này là bảng tiến độ: học xong ngày nào thì tích ngày đó.

## Các tuần trong giai đoạn này

| Tuần | Ngày | Chủ đề |
|---|---|---|
| [20](#tuan-20) | 134-140 | Burp Suite, path traversal, phân quyền |
| [21](#tuan-21) | 141-147 | Xác thực và phiên đăng nhập |
| [22](#tuan-22) | 148-154 | SQL injection |
| [23](#tuan-23) | 155-161 | Cross-site scripting (XSS) |
| [24](#tuan-24) | 162-168 | CSRF, CORS, clickjacking và WebSocket |
| [25](#tuan-25) | 169-175 | SSRF, XXE, command injection, tải file lên |
| [26](#tuan-26) | 176-182 | Logic nghiệp vụ, API, JWT, lộ thông tin |
| [27](#tuan-27) | 183-189 | Chủ đề nâng cao và báo cáo web đầu tiên |

<a id="tuan-20"></a>

## Tuần 20: Burp Suite, path traversal, phân quyền

**Mục tiêu tuần:** Dùng thạo Burp và hiểu nhóm lỗi đứng đầu OWASP.

- [ ] **[Ngày 134. Burp Repeater](ngay/giai-doan-3/ngay-134.md)**
  - Học: Gửi lại request, so sánh response
  - Làm: TryHackMe: Burp Suite: Repeater
  - Xong khi: Sửa và gửi lại một request 5 lần để tìm khác biệt
- [ ] **[Ngày 135. Burp Intruder và module khác](ngay/giai-doan-3/ngay-135.md)**
  - Học: Các kiểu tấn công của Intruder, Decoder, Comparer, Sequencer
  - Làm: TryHackMe: Burp Suite: Intruder; Burp Suite: Other Modules; Burp Suite: Extensions
  - Xong khi: Nói được 4 kiểu tấn công khác nhau thế nào
- [ ] **[Ngày 136. Path traversal](ngay/giai-doan-3/ngay-136.md)**
  - Học: `../`, giải mã 2 lần, kiểm tra đường dẫn chuẩn hóa
  - Làm: PortSwigger: File path traversal, simple case; absolute path bypass; stripped non-recursively
  - Xong khi: Viết được hàm mở file an toàn trong Node hoặc Python
- [ ] **[Ngày 137. Phân quyền phần 1](ngay/giai-doan-3/ngay-137.md)**
  - Học: Phân quyền dọc và ngang, giấu URL không phải bảo mật
  - Làm: PortSwigger (access control): unprotected admin functionality; unpredictable URL; user role controlled by request parameter; role modified in user profile
  - Xong khi: 4 lab xong, ghi mẫu chung
- [ ] **[Ngày 138. Phân quyền phần 2: IDOR](ngay/giai-doan-3/ngay-138.md)**
  - Học: Tham chiếu đối tượng trực tiếp, UUID không thay được kiểm tra quyền
  - Làm: PortSwigger: user ID controlled by request parameter (4 biến thể); insecure direct object references. TryHackMe: IDOR
  - Xong khi: Giải thích được vì sao đổi sang UUID chưa phải là sửa
- [ ] **[Ngày 139. Thực hành: sửa phân quyền](ngay/giai-doan-3/ngay-139.md)**
  - Học: Kiểm tra quyền ở server, mặc định từ chối
  - Làm: Rà mọi route trong app của bạn: ai được gọi, kiểm tra ở đâu. Thêm middleware và test tự động
  - Xong khi: Test chứng minh người A không đọc được dữ liệu người B
- [ ] **[Ngày 140. Ôn tập và nghỉ](ngay/giai-doan-3/ngay-140.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Phân quyền ngang khác dọc thế nào?
    2. Vì sao ẩn nút Admin là chưa đủ?
    3. Hàm mở file an toàn cần kiểm tra gì?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-21"></a>

## Tuần 21: Xác thực và phiên đăng nhập

**Mục tiêu tuần:** Biết chỗ hỏng thường gặp của đăng nhập, 2FA và đặt lại mật khẩu.

- [ ] **[Ngày 141. Lộ tên người dùng](ngay/giai-doan-3/ngay-141.md)**
  - Học: Khác biệt trong thông báo, thời gian phản hồi
  - Làm: PortSwigger: username enumeration via different responses; subtly different responses; response timing
  - Xong khi: Viết được thông báo lỗi không làm lộ tài khoản
- [ ] **[Ngày 142. Chống dò mật khẩu](ngay/giai-doan-3/ngay-142.md)**
  - Học: Khóa theo IP, theo tài khoản, và cách lách
  - Làm: PortSwigger: broken brute-force protection, IP block; account lock
  - Xong khi: Thiết kế được giới hạn số lần thử cho app của bạn
- [ ] **[Ngày 143. 2FA](ngay/giai-doan-3/ngay-143.md)**
  - Học: Bỏ qua bước 2, logic sai
  - Làm: PortSwigger: 2FA simple bypass; 2FA broken logic
  - Xong khi: Nêu được server phải nhớ trạng thái gì giữa 2 bước
- [ ] **[Ngày 144. Đặt lại mật khẩu](ngay/giai-doan-3/ngay-144.md)**
  - Học: Token dùng một lần, hết hạn, đầu độc header Host
  - Làm: PortSwigger: password reset broken logic; password reset poisoning via middleware
  - Xong khi: Viết được danh sách kiểm tra cho chức năng quên mật khẩu
- [ ] **[Ngày 145. Quản lý phiên](ngay/giai-doan-3/ngay-145.md)**
  - Học: Tạo, xoay vòng, hủy phiên; session fixation
  - Làm: TryHackMe: Session Management; Broken Authentication
  - Xong khi: Đăng xuất trên app của bạn thực sự hủy phiên ở server
- [ ] **[Ngày 146. Thực hành: làm lại đăng nhập](ngay/giai-doan-3/ngay-146.md)**
  - Học: Áp dụng OWASP Authentication Cheat Sheet
  - Làm: Thêm vào app: giới hạn thử, xoay phiên sau đăng nhập, quên mật khẩu bằng token dùng một lần
  - Xong khi: Tự tấn công lại app theo 5 lab trên và không thành công
- [ ] **[Ngày 147. Ôn tập và nghỉ](ngay/giai-doan-3/ngay-147.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Vì sao phải đổi session ID sau đăng nhập?
    2. Token đặt lại mật khẩu cần 3 tính chất gì?
    3. "Sai mật khẩu" và "Sai tài khoản" nên hiển thị thế nào?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-22"></a>

## Tuần 22: SQL injection

**Mục tiêu tuần:** Hiểu tận gốc lỗi kinh điển, từ khai thác tới cách sửa đúng.

- [ ] **[Ngày 148. SQLi cơ bản](ngay/giai-doan-3/ngay-148.md)**
  - Học: Dữ liệu người dùng trở thành câu lệnh
  - Làm: TryHackMe: SQL Injection Introduction. PortSwigger: WHERE clause retrieval of hidden data; login bypass
  - Xong khi: Viết ra câu SQL thật sau khi chèn, chỉ rõ phần nào bị biến đổi
- [ ] **[Ngày 149. UNION phần 1](ngay/giai-doan-3/ngay-149.md)**
  - Học: Tìm số cột, cột kiểu chuỗi
  - Làm: PortSwigger: UNION, determining number of columns; finding a column containing text
  - Xong khi: Giải thích được vì sao dùng `NULL`
- [ ] **[Ngày 150. UNION phần 2](ngay/giai-doan-3/ngay-150.md)**
  - Học: Lấy dữ liệu bảng khác, đọc cấu trúc CSDL
  - Làm: PortSwigger: retrieving data from other tables; multiple values in a single column; listing database contents (non-Oracle)
  - Xong khi: Tự tìm được tên bảng và cột mà không xem lời giải
- [ ] **[Ngày 151. Blind SQLi phần 1](ngay/giai-doan-3/ngay-151.md)**
  - Học: Suy luận đúng/sai qua phản hồi
  - Làm: PortSwigger: blind SQL injection with conditional responses; conditional errors
  - Xong khi: Viết script Python tự động hóa lab này
- [ ] **[Ngày 152. Blind SQLi phần 2](ngay/giai-doan-3/ngay-152.md)**
  - Học: Dựa trên thời gian, lỗi hiển thị, lách bộ lọc
  - Làm: PortSwigger: visible error-based; time delays; filter bypass via XML encoding
  - Xong khi: 3 lab xong
- [ ] **[Ngày 153. Thực hành: sửa và phát hiện](ngay/giai-doan-3/ngay-153.md)**
  - Học: Prepared statement, ORM, quyền tối thiểu cho tài khoản CSDL
  - Làm: Quét code của bạn bằng Semgrep tìm chỗ nối chuỗi SQL, sửa hết. Viết biểu thức tìm dấu hiệu SQLi trong access log
  - Xong khi: Semgrep sạch, biểu thức bắt được request thử nghiệm
- [ ] **[Ngày 154. Ôn tập và nghỉ](ngay/giai-doan-3/ngay-154.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Vì sao lọc dấu nháy không phải cách sửa đúng?
    2. Blind SQLi lấy dữ liệu ra bằng cách nào?
    3. Tài khoản CSDL của app nên có quyền gì?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-23"></a>

## Tuần 23: Cross-site scripting (XSS)

**Mục tiêu tuần:** Phân biệt 3 loại XSS và chặn theo đúng ngữ cảnh.

- [ ] **[Ngày 155. Reflected XSS](ngay/giai-doan-3/ngay-155.md)**
  - Học: Dữ liệu trong request hiện lại trong trang
  - Làm: TryHackMe: XSS Introduction. PortSwigger: reflected XSS into HTML context with nothing encoded
  - Xong khi: Vẽ được luồng dữ liệu từ URL ra HTML
- [ ] **[Ngày 156. Stored XSS](ngay/giai-doan-3/ngay-156.md)**
  - Học: Lưu vào CSDL, ảnh hưởng mọi người xem
  - Làm: PortSwigger: stored XSS into HTML context; stored XSS into anchor href attribute
  - Xong khi: Giải thích được vì sao stored nguy hiểm hơn reflected
- [ ] **[Ngày 157. DOM XSS](ngay/giai-doan-3/ngay-157.md)**
  - Học: Source và sink, `innerHTML`, `document.write`
  - Làm: PortSwigger: DOM XSS in document.write; innerHTML sink; jQuery anchor href; jQuery selector hashchange
  - Xong khi: Lập bảng source và sink đã gặp
- [ ] **[Ngày 158. XSS theo ngữ cảnh](ngay/giai-doan-3/ngay-158.md)**
  - Học: Trong thuộc tính, trong chuỗi JavaScript
  - Làm: PortSwigger: reflected XSS into attribute (angle brackets encoded); into a JavaScript string (angle brackets encoded)
  - Xong khi: Nêu được cách encode đúng cho từng ngữ cảnh
- [ ] **[Ngày 159. Phòng thủ XSS](ngay/giai-doan-3/ngay-159.md)**
  - Học: Encode đầu ra, sanitize, CSP, `HttpOnly`
  - Làm: Thêm CSP vào app của bạn, bắt đầu ở chế độ `Report-Only`
  - Xong khi: Script chèn thử bị CSP chặn, trang vẫn chạy bình thường
- [ ] **[Ngày 160. Thực hành: Juice Shop lần 2](ngay/giai-doan-3/ngay-160.md)**
  - Học: Tự tìm, không theo hướng dẫn
  - Làm: Tìm và ghi lại ít nhất 3 lỗi XSS hoặc injection trong Juice Shop, viết báo cáo theo mẫu
  - Xong khi: Mỗi lỗi có bước tái hiện, tác động, cách sửa
- [ ] **[Ngày 161. Ôn tập và nghỉ](ngay/giai-doan-3/ngay-161.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. React đã chặn XSS mặc định, còn hở ở đâu?
    2. CSP thay được encode không?
    3. Source và sink là gì?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-24"></a>

## Tuần 24: CSRF, CORS, clickjacking và WebSocket

**Mục tiêu tuần:** Hiểu các lỗi lợi dụng trình duyệt của nạn nhân.

- [ ] **[Ngày 162. CSRF cơ bản](ngay/giai-doan-3/ngay-162.md)**
  - Học: Trình duyệt tự gửi cookie, điều kiện để bị CSRF
  - Làm: TryHackMe: CSRF Introduction. PortSwigger: CSRF with no defenses
  - Xong khi: Nêu được 3 điều kiện
- [ ] **[Ngày 163. Token CSRF sai cách](ngay/giai-doan-3/ngay-163.md)**
  - Học: Token không gắn phiên, bỏ được token
  - Làm: PortSwigger: token validation depends on request method; on token being present; token not tied to user session
  - Xong khi: Viết được 3 yêu cầu của token đúng
- [ ] **[Ngày 164. SameSite](ngay/giai-doan-3/ngay-164.md)**
  - Học: `Lax`, `Strict`, `None`
  - Làm: PortSwigger: SameSite Lax bypass via method override
  - Xong khi: Biết trình duyệt mặc định ra sao và khi nào vẫn cần token
- [ ] **[Ngày 165. CORS](ngay/giai-doan-3/ngay-165.md)**
  - Học: Phản chiếu Origin, origin `null`
  - Làm: PortSwigger: CORS with basic origin reflection; trusted null origin
  - Xong khi: Cấu hình CORS đúng cho API của bạn, không dùng `*` kèm cookie
- [ ] **[Ngày 166. Clickjacking và WebSocket](ngay/giai-doan-3/ngay-166.md)**
  - Học: Khung ẩn, `frame-ancestors`; tin nhắn WebSocket cũng là đầu vào
  - Làm: PortSwigger: basic clickjacking with CSRF token protection; manipulating WebSocket messages
  - Xong khi: App của bạn không nhúng được vào iframe lạ
- [ ] **[Ngày 167. Thực hành: bộ header bảo mật](ngay/giai-doan-3/ngay-167.md)**
  - Học: Gộp phòng thủ phía trình duyệt
  - Làm: Thêm và giải thích CSP, HSTS, `X-Content-Type-Options`, `frame-ancestors`, `Referrer-Policy`; viết test kiểm tra
  - Xong khi: Mỗi header có một câu: chặn cái gì, tắt đi thì sao
- [ ] **[Ngày 168. Ôn tập và nghỉ](ngay/giai-doan-3/ngay-168.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. CORS bảo vệ server hay người dùng?
    2. API dùng token trong header Authorization có bị CSRF không?
    3. `SameSite=Lax` chặn được POST chéo trang không?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-25"></a>

## Tuần 25: SSRF, XXE, command injection, tải file lên

**Mục tiêu tuần:** Nhóm lỗi thường dẫn tới chiếm máy chủ.

- [ ] **[Ngày 169. SSRF phần 1](ngay/giai-doan-3/ngay-169.md)**
  - Học: Server gọi URL thay người dùng, dịch vụ nội bộ, metadata cloud
  - Làm: TryHackMe: Intro to SSRF. PortSwigger: basic SSRF against the local server; against another back-end system
  - Xong khi: Vẽ được đường đi và chỗ tường lửa không giúp được
- [ ] **[Ngày 170. SSRF phần 2](ngay/giai-doan-3/ngay-170.md)**
  - Học: Lách danh sách chặn, open redirect
  - Làm: PortSwigger: SSRF with blacklist-based input filter; filter bypass via open redirection
  - Xong khi: Thiết kế được danh sách cho phép (allowlist) đúng
- [ ] **[Ngày 171. OS command injection](ngay/giai-doan-3/ngay-171.md)**
  - Học: Dữ liệu người dùng vào shell
  - Làm: TryHackMe: Command Injection. PortSwigger: OS command injection, simple case; blind with time delays; blind with output redirection
  - Xong khi: Viết lại đoạn gọi lệnh bằng mảng tham số, không qua shell
- [ ] **[Ngày 172. XXE](ngay/giai-doan-3/ngay-172.md)**
  - Học: Thực thể ngoài trong XML
  - Làm: PortSwigger: XXE to retrieve files; XXE to perform SSRF; XInclude
  - Xong khi: Tắt được external entity trong thư viện bạn dùng
- [ ] **[Ngày 173. Tải file lên và file inclusion](ngay/giai-doan-3/ngay-173.md)**
  - Học: Kiểm tra loại file, nơi lưu, web shell; LFI/RFI
  - Làm: TryHackMe: File Inclusion. PortSwigger: RCE via web shell upload; Content-Type restriction bypass; path traversal upload
  - Xong khi: Viết được 6 quy tắc cho chức năng upload
- [ ] **[Ngày 174. Thực hành: upload an toàn](ngay/giai-doan-3/ngay-174.md)**
  - Học: Áp dụng cả tuần
  - Làm: Thêm chức năng ảnh đại diện vào app: đổi tên file, kiểm tra nội dung, giới hạn dung lượng, lưu ngoài web root
  - Xong khi: Tự thử 3 kiểu tấn công của lab, đều bị chặn
- [ ] **[Ngày 175. Ôn tập và nghỉ](ngay/giai-doan-3/ngay-175.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Địa chỉ 169.254.169.254 là gì?
    2. Vì sao kiểm tra Content-Type là chưa đủ?
    3. SSRF nằm trong mục nào của OWASP Top 10:2025?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-26"></a>

## Tuần 26: Logic nghiệp vụ, API, JWT, lộ thông tin

**Mục tiêu tuần:** Các lỗi công cụ quét tự động và AI hay bỏ sót.

- [ ] **[Ngày 176. Lỗi logic phần 1](ngay/giai-doan-3/ngay-176.md)**
  - Học: Tin dữ liệu phía client, số âm
  - Làm: PortSwigger: excessive trust in client-side controls; high-level logic vulnerability
  - Xong khi: Nghĩ ra 3 lỗi logic có thể có trong app của bạn
- [ ] **[Ngày 177. Lỗi logic phần 2](ngay/giai-doan-3/ngay-177.md)**
  - Học: Mã giảm giá, bỏ bước trong quy trình
  - Làm: PortSwigger: inconsistent security controls; flawed enforcement of business rules
  - Xong khi: Vẽ được sơ đồ trạng thái đúng của quy trình mua hàng
- [ ] **[Ngày 178. Lộ thông tin](ngay/giai-doan-3/ngay-178.md)**
  - Học: Thông báo lỗi, trang debug, file sao lưu, thư mục `.git`
  - Làm: PortSwigger: information disclosure in error messages; on debug page; via backup files
  - Xong khi: App của bạn không trả stack trace ở môi trường thật
- [ ] **[Ngày 179. Bảo mật API](ngay/giai-doan-3/ngay-179.md)**
  - Học: OWASP API Top 10, endpoint ẩn, mass assignment
  - Làm: TryHackMe: API Pentesting. PortSwigger: exploiting an API endpoint using documentation; finding an unused API endpoint; mass assignment
  - Xong khi: Liệt kê mọi endpoint và trường được phép ghi của app bạn
- [ ] **[Ngày 180. JWT](ngay/giai-doan-3/ngay-180.md)**
  - Học: Chữ ký, `alg`, khóa yếu
  - Làm: PortSwigger: JWT bypass via unverified signature; flawed signature verification; weak signing key
  - Xong khi: Viết được đoạn kiểm tra JWT đúng: thuật toán cố định, hạn dùng, issuer
- [ ] **[Ngày 181. Thực hành: đọc code tìm lỗi](ngay/giai-doan-3/ngay-181.md)**
  - Học: Review code thủ công
  - Làm: Đọc toàn bộ backend của một app bạn viết (hoặc nhóm bạn đồng ý), tìm lỗi phân quyền, logic, mass assignment
  - Xong khi: Danh sách lỗi có dòng code, mức độ, bản sửa
- [ ] **[Ngày 182. Ôn tập và nghỉ](ngay/giai-doan-3/ngay-182.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Vì sao công cụ quét khó tìm lỗi logic?
    2. JWT có bị sửa nội dung được không? Khi nào server phát hiện?
    3. Mass assignment là gì?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-27"></a>

## Tuần 27: Chủ đề nâng cao và báo cáo web đầu tiên

**Mục tiêu tuần:** Chạm vào các lỗi hiện đại, rồi làm một báo cáo pentest hoàn chỉnh.

- [ ] **[Ngày 183. NoSQL injection và SSTI](ngay/giai-doan-3/ngay-183.md)**
  - Học: Toán tử `$ne`, `$regex`; template engine
  - Làm: PortSwigger: detecting NoSQL injection; operator injection to bypass authentication; basic server-side template injection
  - Xong khi: Biết chặn toán tử lạ trong truy vấn MongoDB
- [ ] **[Ngày 184. Deserialization và race condition](ngay/giai-doan-3/ngay-184.md)**
  - Học: Tin dữ liệu đã tuần tự hóa; hai request cùng lúc
  - Làm: PortSwigger: modifying serialized objects; limit overrun race conditions
  - Xong khi: Sửa được race condition bằng transaction hoặc khóa
- [ ] **[Ngày 185. OAuth](ngay/giai-doan-3/ngay-185.md)**
  - Học: Luồng authorization code, `state`, PKCE
  - Làm: PortSwigger: authentication bypass via OAuth implicit flow
  - Xong khi: Vẽ được luồng đăng nhập bằng Google
- [ ] **[Ngày 186. Tấn công ứng dụng LLM](ngay/giai-doan-3/ngay-186.md)**
  - Học: Quyền quá mức của AI, prompt injection gián tiếp
  - Làm: PortSwigger: exploiting LLM APIs with excessive agency; indirect prompt injection
  - Xong khi: Viết 5 quy tắc khi gắn chatbot vào web có dữ liệu người dùng
- [ ] **[Ngày 187. Lab bí ẩn](ngay/giai-doan-3/ngay-187.md)**
  - Học: Tự nhận dạng lỗi khi không được báo trước
  - Làm: PortSwigger: Mystery lab challenge, mức Apprentice, ít nhất 4 lab
  - Xong khi: Tự tìm ra ít nhất 3 lab
- [ ] **[Ngày 188. Bài kiểm tra giai đoạn 3](ngay/giai-doan-3/ngay-188.md)**
  - Học: Viết báo cáo chuyên nghiệp
  - Làm: Pentest trọn một ứng dụng cố ý có lỗi (Juice Shop, DVWA hoặc WebGoat) trong lab, viết báo cáo theo [mau/bao-cao-pentest.md](mau/bao-cao-pentest.md)
  - Xong khi: Từ 8 lỗi trở lên, có tóm tắt cho lãnh đạo. Đưa vào portfolio
- [ ] **[Ngày 189. Ôn tập và nghỉ](ngay/giai-doan-3/ngay-189.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Lỗi web nào bạn tự tin nhất, yếu nhất?
    2. Vì sao `$ne` nguy hiểm với đăng nhập dùng MongoDB?
    3. Báo cáo tốt cần những phần nào?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.
