# Giai đoạn 2: An ninh mạng căn bản

Có cái nhìn toàn cảnh cả tấn công lẫn phòng thủ, đồng thời phủ phần lớn kiến thức của Security+. Ngoài phần ghi trong từng ngày, mỗi ngày học xem thêm 3-4 video của Professor Messer (bộ SY0-701 miễn phí, 121 video, khoảng 15 giờ): tuần 13 xem Domain 1, tuần 14-15 Domain 2, tuần 16-17 Domain 4, tuần 18 Domain 3, tuần 19 Domain 5.

[Về trang chính](README.md)

Bấm vào tên ngày để mở trang hướng dẫn riêng của ngày đó. File này là bảng tiến độ: học xong ngày nào thì tích ngày đó.

## Các tuần trong giai đoạn này

| Tuần | Ngày | Chủ đề |
|---|---|---|
| [13](#tuan-13) | 85-91 | Nguyên lý bảo mật |
| [14](#tuan-14) | 92-98 | Mối đe dọa và lỗ hổng |
| [15](#tuan-15) | 99-105 | Khai thác cơ bản trong lab |
| [16](#tuan-16) | 106-112 | Công cụ tấn công web và OWASP Top 10 |
| [17](#tuan-17) | 113-119 | Phòng thủ căn bản |
| [18](#tuan-18) | 120-126 | Công cụ phòng thủ, kiến trúc, định danh, cloud |
| [19](#tuan-19) | 127-133 | Quản trị rủi ro, an ninh AI, thi thử |

<a id="tuan-13"></a>

## Tuần 13: Nguyên lý bảo mật

**Mục tiêu tuần:** Có bộ khái niệm chung để đọc tài liệu và nói chuyện với người trong nghề.

- [ ] **[Ngày 85. Nguyên lý nền](ngay/giai-doan-2/ngay-085.md)**
  - Học: CIA, AAA, phòng thủ nhiều lớp, quyền tối thiểu, zero trust
  - Làm: TryHackMe: Security Principles
  - Xong khi: Áp dụng được 4 nguyên lý vào app đăng nhập của bạn
- [ ] **[Ngày 86. Kỹ năng tra cứu](ngay/giai-doan-2/ngay-086.md)**
  - Học: Toán tử tìm kiếm, CVE, NVD, tài liệu chính hãng, `man`
  - Làm: TryHackMe: Search Skills
  - Xong khi: Tìm được CVE của một phần mềm bạn đang cài và bản vá của nó
- [ ] **[Ngày 87. Kẻ tấn công là ai](ngay/giai-doan-2/ngay-087.md)**
  - Học: Tội phạm, nhóm nhà nước hậu thuẫn, nội gián, script kiddie; động cơ
  - Làm: Video Messer: nhóm bài về threat actors, attack surfaces
  - Xong khi: Lập bảng 5 loại kẻ tấn công, động cơ, mức kỹ năng
- [ ] **[Ngày 88. Biện pháp kiểm soát](ngay/giai-doan-2/ngay-088.md)**
  - Học: Kỹ thuật, quản lý, vận hành, vật lý; phòng ngừa, phát hiện, khắc phục
  - Làm: Video Messer: Security Controls và các bài còn lại của Domain 1
  - Xong khi: Phân loại đúng 15 biện pháp
- [ ] **[Ngày 89. Quản lý thay đổi và PKI](ngay/giai-doan-2/ngay-089.md)**
  - Học: Quy trình thay đổi, vai trò chứng chỉ trong doanh nghiệp
  - Làm: Tạo CA nội bộ bằng `openssl`, ký chứng chỉ cho nginx trong lab
  - Xong khi: Trình duyệt trong lab tin chứng chỉ đó
- [ ] **[Ngày 90. Thực hành: mô hình hóa mối đe dọa](ngay/giai-doan-2/ngay-090.md)**
  - Học: STRIDE, sơ đồ luồng dữ liệu
  - Làm: Vẽ sơ đồ app tuần 8, áp STRIDE, liệt kê ít nhất 8 nguy cơ và cách giảm
  - Xong khi: Bảng nguy cơ xếp theo mức nghiêm trọng, có lý do
- [ ] **[Ngày 91. Ôn tập và nghỉ](ngay/giai-doan-2/ngay-091.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Zero trust nghĩa là gì trong một câu?
    2. Camera an ninh là kiểm soát phòng ngừa hay phát hiện?
    3. STRIDE viết tắt những gì?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-14"></a>

## Tuần 14: Mối đe dọa và lỗ hổng

**Mục tiêu tuần:** Phân biệt được nguy cơ, lỗ hổng, rủi ro và biết xếp ưu tiên vá.

- [ ] **[Ngày 92. Mã độc](ngay/giai-doan-2/ngay-092.md)**
  - Học: Virus, worm, trojan, ransomware, rootkit, spyware, botnet, mã độc không file
  - Làm: Đọc một báo cáo ransomware thật của CISA (chuỗi #StopRansomware)
  - Xong khi: Tóm tắt nó vào bằng đường nào, làm gì, chặn ở đâu
- [ ] **[Ngày 93. Lừa đảo và kỹ nghệ xã hội](ngay/giai-doan-2/ngay-093.md)**
  - Học: Phishing, spear phishing, vishing, smishing, quishing, deepfake
  - Làm: Thu thập 5 ví dụ email/tin nhắn lừa đảo công khai, đánh dấu dấu hiệu
  - Xong khi: Viết hướng dẫn 1 trang cho người nhà cách nhận biết
- [ ] **[Ngày 94. CVE, CVSS, KEV](ngay/giai-doan-2/ngay-094.md)**
  - Học: Điểm CVSS nghĩa là gì, danh mục lỗ hổng đang bị khai thác của CISA
  - Làm: Chọn 5 CVE trong KEV, so điểm CVSS với việc có bị khai thác thật
  - Xong khi: Giải thích được vì sao CVSS cao chưa chắc vá trước
- [ ] **[Ngày 95. Quét lỗ hổng](ngay/giai-doan-2/ngay-095.md)**
  - Học: Quét có và không có đăng nhập, dương tính giả
  - Làm: TryHackMe: Vulnerability Scanner Overview. Cài Greenbone/OpenVAS hoặc Nessus Essentials, quét máy ảo của bạn
  - Xong khi: Kiểm chứng tay được 1 cảnh báo đúng và 1 cảnh báo sai
- [ ] **[Ngày 96. Một CVE từ đầu đến cuối](ngay/giai-doan-2/ngay-096.md)**
  - Học: Đọc bản tin lỗ hổng, điều kiện khai thác, cách phát hiện, cách vá
  - Làm: TryHackMe: Moniker Link (CVE-2024-21413)
  - Xong khi: Viết 1 trang: nguyên nhân, tác động, dấu hiệu, cách khắc phục
- [ ] **[Ngày 97. Thực hành: báo cáo lỗ hổng](ngay/giai-doan-2/ngay-097.md)**
  - Học: Viết cho người quản lý đọc
  - Làm: Từ kết quả quét, viết báo cáo: 3 lỗi cần vá trước, vì sao, làm thế nào, mất bao lâu
  - Xong khi: Người không chuyên đọc hiểu được
- [ ] **[Ngày 98. Ôn tập và nghỉ](ngay/giai-doan-2/ngay-098.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Rủi ro = ? Cho ví dụ
    2. Vì sao cần quét có đăng nhập?
    3. Worm khác virus thế nào?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-15"></a>

## Tuần 15: Khai thác cơ bản trong lab

**Mục tiêu tuần:** Hiểu một cuộc xâm nhập diễn ra thế nào để biết chặn và phát hiện nó. Chỉ làm trên room hoặc máy ảo của bạn.

- [ ] **[Ngày 99. Quy trình tấn công](ngay/giai-doan-2/ngay-099.md)**
  - Học: Trinh sát, quét, khai thác, leo quyền, duy trì, xóa dấu vết
  - Làm: Ghép từng bước với một dấu vết mà đội phòng thủ có thể thấy
  - Xong khi: Bảng 6 bước, mỗi bước 1 dấu vết
- [ ] **[Ngày 100. Shell là gì](ngay/giai-doan-2/ngay-100.md)**
  - Học: Reverse shell, bind shell, web shell; vì sao kẻ tấn công cần chúng
  - Làm: TryHackMe: Shells Overview
  - Xong khi: Vẽ được chiều kết nối của từng loại và luật tường lửa nào chặn được
- [ ] **[Ngày 101. Metasploit phần 1](ngay/giai-doan-2/ngay-101.md)**
  - Học: Module, payload, exploit, option
  - Làm: TryHackMe: Metasploit: Introduction
  - Xong khi: Giải thích được exploit khác payload
- [ ] **[Ngày 102. Metasploit phần 2](ngay/giai-doan-2/ngay-102.md)**
  - Học: Quét, khai thác, quản lý phiên
  - Làm: TryHackMe: Metasploit: Exploitation
  - Xong khi: Hoàn thành room và ghi lại từng bước
- [ ] **[Ngày 103. Sau khai thác](ngay/giai-doan-2/ngay-103.md)**
  - Học: Meterpreter, di chuyển tiến trình, vì sao nó khó phát hiện
  - Làm: TryHackMe: Metasploit: Meterpreter
  - Xong khi: Nêu được 3 dấu hiệu trên máy bị chiếm
- [ ] **[Ngày 104. Thực hành: Blue](ngay/giai-doan-2/ngay-104.md)**
  - Học: MS17-010 (EternalBlue) và bài học về bản vá
  - Làm: TryHackMe: Blue. Sau đó đọc lại sự kiện WannaCry 2017
  - Xong khi: Viết writeup đầy đủ, nửa sau là cách phát hiện và phòng
- [ ] **[Ngày 105. Ôn tập và nghỉ](ngay/giai-doan-2/ngay-105.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Reverse shell vì sao hay lọt tường lửa hơn bind shell?
    2. Bản vá MS17-010 có trước hay sau WannaCry?
    3. Dấu hiệu nào trong log cho thấy EternalBlue?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-16"></a>

## Tuần 16: Công cụ tấn công web và OWASP Top 10

**Mục tiêu tuần:** Làm quen công cụ và danh sách rủi ro web mà mọi nơi đều nhắc tới.

- [ ] **[Ngày 106. Ứng dụng web và Burp](ngay/giai-doan-2/ngay-106.md)**
  - Học: URL, request, response, security header; proxy
  - Làm: TryHackMe: Web Application Basics; Burp Suite: The Basics
  - Xong khi: Bắt và sửa được một request bằng Burp
- [ ] **[Ngày 107. Dò mật khẩu và thư mục](ngay/giai-doan-2/ngay-107.md)**
  - Học: Vì sao cần giới hạn số lần thử, danh sách từ
  - Làm: TryHackMe: Hydra; Gobuster: The Basics
  - Xong khi: Nêu được 3 cách phòng cho mỗi kiểu
- [ ] **[Ngày 108. SQLMap](ngay/giai-doan-2/ngay-108.md)**
  - Học: Tự động hóa SQL injection, rủi ro khi chạy bừa
  - Làm: TryHackMe: SQLMap: The Basics
  - Xong khi: Giải thích được công cụ đang gửi gì (xem trong Burp)
- [ ] **[Ngày 109. OWASP Top 10:2025 phần 1](ngay/giai-doan-2/ngay-109.md)**
  - Học: Nhóm lỗi về định danh, xác thực, phân quyền, ghi log
  - Làm: TryHackMe: OWASP Top 10 2025: IAAA Failures
  - Xong khi: Mỗi loại một ví dụ và một cách phòng
- [ ] **[Ngày 110. OWASP Top 10:2025 phần 2](ngay/giai-doan-2/ngay-110.md)**
  - Học: Lỗi thiết kế, cấu hình sai, chuỗi cung ứng, mật mã, injection
  - Làm: TryHackMe: OWASP Top 10 2025: Application Design Flaws; OWASP Top 10 2025: Insecure Data Handling
  - Xong khi: Thuộc đủ 10 mục và giải thích được từng mục
- [ ] **[Ngày 111. Thực hành: Juice Shop lần 1](ngay/giai-doan-2/ngay-111.md)**
  - Học: Ứng dụng cố ý có lỗ hổng của OWASP
  - Làm: Chạy Juice Shop bằng Docker trong mạng Host-only, giải các thử thách 1 sao và 2 sao
  - Xong khi: Ghép mỗi thử thách với một mục OWASP Top 10
- [ ] **[Ngày 112. Ôn tập và nghỉ](ngay/giai-doan-2/ngay-112.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. A01:2025 là gì và vì sao đứng đầu?
    2. Lỗi chuỗi cung ứng phần mềm là gì?
    3. Khóa tài khoản sau 5 lần sai có mặt trái nào?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-17"></a>

## Tuần 17: Phòng thủ căn bản

**Mục tiêu tuần:** Biết đội phòng thủ có công cụ gì và xử lý sự cố theo quy trình nào.

- [ ] **[Ngày 113. SOC là gì](ngay/giai-doan-2/ngay-113.md)**
  - Học: Con người, quy trình, công nghệ; tier 1, 2, 3
  - Làm: TryHackMe: SOC Fundamentals
  - Xong khi: Vẽ được đường đi của một cảnh báo
- [ ] **[Ngày 114. Log](ngay/giai-doan-2/ngay-114.md)**
  - Học: Loại log, log Windows, log web
  - Làm: TryHackMe: Logs Fundamentals
  - Xong khi: Đọc được một dòng log Apache và một sự kiện 4625
- [ ] **[Ngày 115. SIEM và IDS](ngay/giai-doan-2/ngay-115.md)**
  - Học: Thu thập, chuẩn hóa, tương quan; IDS và IPS; dấu hiệu và bất thường
  - Làm: TryHackMe: Introduction to SIEM; IDS Fundamentals
  - Xong khi: Phân biệt được dương tính giả, âm tính giả
- [ ] **[Ngày 116. Ứng phó sự cố](ngay/giai-doan-2/ngay-116.md)**
  - Học: Các pha: chuẩn bị, phát hiện, cô lập, loại bỏ, khôi phục, rút kinh nghiệm
  - Làm: TryHackMe: Incident Response Fundamentals
  - Xong khi: Viết quy trình 1 trang cho sự cố "nhân viên bấm link lừa đảo"
- [ ] **[Ngày 117. Điều tra số](ngay/giai-doan-2/ngay-117.md)**
  - Học: Chuỗi bảo quản chứng cứ, ảnh đĩa, thứ tự thu thập
  - Làm: TryHackMe: Digital Forensics Fundamentals
  - Xong khi: Giải thích được vì sao thu RAM trước ổ đĩa
- [ ] **[Ngày 118. Thực hành: từ tấn công tới log](ngay/giai-doan-2/ngay-118.md)**
  - Học: Nhìn cả hai phía
  - Làm: Từ Kali dò mật khẩu SSH vào Ubuntu trong lab, tìm lại toàn bộ trong log, rồi cài `fail2ban` và thử lại
  - Xong khi: Có ảnh trước và sau, kèm dòng thời gian
- [ ] **[Ngày 119. Ôn tập và nghỉ](ngay/giai-doan-2/ngay-119.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Dương tính giả gây hại gì cho SOC?
    2. Cô lập máy khác tắt máy thế nào?
    3. IPS khác IDS ở đâu?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-18"></a>

## Tuần 18: Công cụ phòng thủ, kiến trúc, định danh, cloud

**Mục tiêu tuần:** Hiểu hệ thống doanh nghiệp được thiết kế an toàn ra sao.

- [ ] **[Ngày 120. CyberChef và CAPA](ngay/giai-doan-2/ngay-120.md)**
  - Học: Giải mã nhiều lớp; đọc khả năng của file thực thi
  - Làm: TryHackMe: CyberChef: The Basics; CAPA: The Basics
  - Xong khi: Giải được chuỗi mã hóa 3 lớp
- [ ] **[Ngày 121. Môi trường phân tích](ngay/giai-doan-2/ngay-121.md)**
  - Học: REMnux và FLARE VM dùng để làm gì
  - Làm: TryHackMe: REMnux: Getting Started; FlareVM: Arsenal of Tools
  - Xong khi: Nêu được 5 công cụ và công dụng
- [ ] **[Ngày 122. Kiến trúc mạng an toàn](ngay/giai-doan-2/ngay-122.md)**
  - Học: DMZ, phân đoạn, bastion, VPN, SASE, WAF
  - Làm: Vẽ mạng cho công ty 50 người có web công khai, CSDL, văn phòng
  - Xong khi: CSDL không thể truy cập trực tiếp từ Internet
- [ ] **[Ngày 123. Định danh và truy cập](ngay/giai-doan-2/ngay-123.md)**
  - Học: MFA, SSO, SAML, OAuth/OIDC, passkey, RBAC, truy cập đúng lúc (JIT)
  - Làm: Bật passkey cho một tài khoản của bạn; viết ma trận vai trò cho app của bạn
  - Xong khi: Giải thích được vì sao passkey chống được phishing
- [ ] **[Ngày 124. Bảo mật cloud](ngay/giai-doan-2/ngay-124.md)**
  - Học: Mô hình chia sẻ trách nhiệm, IAM, bucket công khai, khóa lộ
  - Làm: Đọc mô hình chia sẻ trách nhiệm của AWS; thử công cụ quét secret `gitleaks` trên repo của bạn
  - Xong khi: Repo không còn secret nào
- [ ] **[Ngày 125. Thực hành: làm cứng máy chủ](ngay/giai-doan-2/ngay-125.md)**
  - Học: CIS Benchmark là gì
  - Làm: Chạy `lynis` trên Ubuntu, sửa ít nhất 10 mục, chạy lại
  - Xong khi: Điểm tăng, có bảng ghi việc đã sửa và vì sao
- [ ] **[Ngày 126. Ôn tập và nghỉ](ngay/giai-doan-2/ngay-126.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Khách hàng hay nhà cung cấp chịu trách nhiệm vá hệ điều hành trên IaaS?
    2. MFA bằng SMS yếu ở đâu?
    3. WAF có thay được việc sửa code không?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-19"></a>

## Tuần 19: Quản trị rủi ro, an ninh AI, thi thử

**Mục tiêu tuần:** Khép lại phần căn bản và tự chấm bằng đề thi thử.

- [ ] **[Ngày 127. Quản trị và tuân thủ](ngay/giai-doan-2/ngay-127.md)**
  - Học: Chính sách, ISO 27001, NIST CSF, đánh giá rủi ro định tính và định lượng
  - Làm: Lập sổ rủi ro (risk register) 8 dòng cho một cửa hàng online nhỏ
  - Xong khi: Mỗi rủi ro có khả năng, tác động, người chịu trách nhiệm
- [ ] **[Ngày 128. Pháp luật Việt Nam](ngay/giai-doan-2/ngay-128.md)**
  - Học: Luật An ninh mạng 2025, luật bảo vệ dữ liệu cá nhân
  - Làm: Đọc Điều 7 Luật An ninh mạng 2025 và các điều về xử lý sự cố an ninh mạng
  - Xong khi: Nói được app thu số điện thoại người dùng phải chú ý gì
- [ ] **[Ngày 129. Liên tục kinh doanh](ngay/giai-doan-2/ngay-129.md)**
  - Học: RTO, RPO, MTTR, MTBF, sao lưu 3-2-1
  - Làm: Sao lưu CSDL của app, xóa đi rồi khôi phục, đo thời gian
  - Xong khi: Biết RTO và RPO thực tế của bạn là bao nhiêu
- [ ] **[Ngày 130. An ninh AI](ngay/giai-doan-2/ngay-130.md)**
  - Học: Prompt injection, đầu độc dữ liệu, lộ dữ liệu qua chatbot, ảo giác; OWASP Top 10 cho ứng dụng LLM
  - Làm: Đọc danh sách OWASP LLM Top 10, viết ví dụ cho 5 mục
  - Xong khi: Giải thích được prompt injection gián tiếp
- [ ] **[Ngày 131. Thi thử Security+](ngay/giai-doan-2/ngay-131.md)**
  - Học: Cấu trúc đề, câu hỏi tình huống
  - Làm: Làm 1 đề thử đủ 90 câu trong 90 phút
  - Xong khi: Ghi điểm từng domain, liệt kê chỗ yếu
- [ ] **[Ngày 132. Bài kiểm tra giai đoạn 2](ngay/giai-doan-2/ngay-132.md)**
  - Học: Không học mới
  - Làm: Ôn các chủ đề dưới 70%, rồi làm đề thứ hai. Tự viết "bản đồ kiến thức" 1 trang
  - Xong khi: Đạt từ 80% trở lên ở đề thứ hai
- [ ] **[Ngày 133. Ôn tập và nghỉ](ngay/giai-doan-2/ngay-133.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. RTO khác RPO thế nào?
    2. Trong SY0-801, domain nào nặng nhất?
    3. Bạn có dán dữ liệu công ty vào chatbot công cộng không? Vì sao?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.
