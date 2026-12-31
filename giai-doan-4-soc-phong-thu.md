# Giai đoạn 4: Phòng thủ và giám sát (SOC)

Đi theo path SOC Level 1 của TryHackMe, kèm bài tự làm trong lab. Ai cũng nên học phần này, kể cả khi sau đó chọn pentest: biết bị phát hiện thế nào mới tấn công thử có giá trị.

[Về trang chính](README.md)

Bấm vào tên ngày để mở trang hướng dẫn riêng của ngày đó. File này là bảng tiến độ: học xong ngày nào thì tích ngày đó.

## Các tuần trong giai đoạn này

| Tuần | Ngày | Chủ đề |
|---|---|---|
| [28](#tuan-28) | 190-196 | Công việc của SOC |
| [29](#tuan-29) | 197-203 | Công cụ lõi: EDR, SIEM, SOAR |
| [30](#tuan-30) | 204-210 | Khung phân tích tấn công |
| [31](#tuan-31) | 211-217 | Phân tích email lừa đảo |
| [32](#tuan-32) | 218-224 | Phân tích lưu lượng mạng |
| [33](#tuan-33) | 225-231 | Giám sát an ninh mạng |
| [34](#tuan-34) | 232-238 | Giám sát web và Linux |
| [35](#tuan-35) | 239-245 | Giám sát Windows và mã độc |
| [36](#tuan-36) | 246-252 | Tình báo mối đe dọa và phân loại bằng SIEM |
| [37](#tuan-37) | 253-259 | Bài tổng hợp SOC và chọn nhánh |

<a id="tuan-28"></a>

## Tuần 28: Công việc của SOC

**Mục tiêu tuần:** Biết một ca trực làm gì và viết được một phiếu cảnh báo tử tế.

- [ ] **[Ngày 190. Một ngày của SOC analyst](ngay/giai-doan-4/ngay-190.md)**
  - Học: Vai trò, ca trực, công cụ
  - Làm: TryHackMe: Junior Security Analyst Intro; SOC Role in Blue Team
  - Xong khi: Mô tả được một ca trực từ đầu đến cuối
- [ ] **[Ngày 191. Con người và hệ thống là cửa vào](ngay/giai-doan-4/ngay-191.md)**
  - Học: Các đường tấn công phổ biến
  - Làm: TryHackMe: Humans as Attack Vectors; Systems as Attack Vectors
  - Xong khi: Mỗi loại 3 ví dụ và 1 cách giảm rủi ro
- [ ] **[Ngày 192. Phân loại cảnh báo](ngay/giai-doan-4/ngay-192.md)**
  - Học: Mức độ, trạng thái, kết luận đúng/sai
  - Làm: TryHackMe: SOC L1 Alert Triage
  - Xong khi: Nêu được thứ tự ưu tiên khi có 10 cảnh báo cùng lúc
- [ ] **[Ngày 193. Viết phiếu và chuyển cấp](ngay/giai-doan-4/ngay-193.md)**
  - Học: Năm câu hỏi: ai, cái gì, khi nào, ở đâu, vì sao
  - Làm: TryHackMe: SOC L1 Alert Reporting
  - Xong khi: Viết 1 phiếu theo [mau/phieu-canh-bao.md](mau/phieu-canh-bao.md)
- [ ] **[Ngày 194. Quy trình và chỉ số](ngay/giai-doan-4/ngay-194.md)**
  - Học: Workbook, tra cứu tài sản và người dùng, MTTD, MTTR
  - Làm: TryHackMe: SOC Workbooks and Lookups; SOC Metrics and Objectives
  - Xong khi: Vẽ được workbook cho cảnh báo "đăng nhập từ quốc gia lạ"
- [ ] **[Ngày 195. Thực hành: 5 phiếu cảnh báo](ngay/giai-doan-4/ngay-195.md)**
  - Học: Luyện viết ngắn và đủ
  - Làm: Tự nghĩ 5 tình huống (dò mật khẩu, email lừa đảo, USB lạ, quét cổng, tải file lạ), viết 5 phiếu
  - Xong khi: Mỗi phiếu dưới 150 từ, có kết luận và bước tiếp theo
- [ ] **[Ngày 196. Ôn tập và nghỉ](ngay/giai-doan-4/ngay-196.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Khi nào phải chuyển lên L2?
    2. MTTD và MTTR là gì?
    3. Phiếu cảnh báo thiếu gì là vô dụng?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-29"></a>

## Tuần 29: Công cụ lõi: EDR, SIEM, SOAR

**Mục tiêu tuần:** Tìm kiếm được trong Splunk và Elastic.

- [ ] **[Ngày 197. EDR](ngay/giai-doan-4/ngay-197.md)**
  - Học: Khác antivirus ở đâu, dữ liệu thu được, hành động cô lập
  - Làm: TryHackMe: Introduction to EDR
  - Xong khi: Nêu được 5 loại dữ liệu EDR ghi lại
- [ ] **[Ngày 198. SIEM ôn lại, SOAR](ngay/giai-doan-4/ngay-198.md)**
  - Học: Playbook tự động
  - Làm: TryHackMe: Introduction to SOAR
  - Xong khi: Vẽ 1 playbook có 1 bước cần người duyệt
- [ ] **[Ngày 199. Splunk cơ bản](ngay/giai-doan-4/ngay-199.md)**
  - Học: SPL: `search`, `stats`, `table`, `sort`, `top`
  - Làm: TryHackMe: Splunk: The Basics
  - Xong khi: Viết được 5 truy vấn SPL
- [ ] **[Ngày 200. Elastic cơ bản](ngay/giai-doan-4/ngay-200.md)**
  - Học: Index, KQL, dashboard
  - Làm: TryHackMe: Elastic Stack: The Basics
  - Xong khi: Viết lại 5 truy vấn trên bằng KQL
- [ ] **[Ngày 201. Splunk tại nhà](ngay/giai-doan-4/ngay-201.md)**
  - Học: Bản miễn phí, nạp dữ liệu, trường (field)
  - Làm: Cài Splunk Enterprise trong máy ảo, nạp access log và auth log của bạn
  - Xong khi: Tìm được 10 IP truy cập nhiều nhất bằng SPL
- [ ] **[Ngày 202. Thực hành: dashboard đầu tiên](ngay/giai-doan-4/ngay-202.md)**
  - Học: Trực quan hóa cho người trực
  - Làm: Tạo dashboard 4 ô: đăng nhập sai theo giờ, IP sai nhiều nhất, mã lỗi web, tài khoản mới
  - Xong khi: Nhìn vào thấy ngay cuộc dò mật khẩu bạn tạo trong lab
- [ ] **[Ngày 203. Ôn tập và nghỉ](ngay/giai-doan-4/ngay-203.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. EDR và SIEM bổ sung nhau thế nào?
    2. Việc gì không nên để SOAR tự làm?
    3. `stats count by src_ip` cho ra gì?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-30"></a>

## Tuần 30: Khung phân tích tấn công

**Mục tiêu tuần:** Mô tả được cuộc tấn công bằng ngôn ngữ chung của ngành.

- [ ] **[Ngày 204. Pyramid of Pain](ngay/giai-doan-4/ngay-204.md)**
  - Học: Hash, IP, tên miền, công cụ, TTP
  - Làm: TryHackMe: Pyramid Of Pain
  - Xong khi: Giải thích được vì sao chặn hash ít tác dụng
- [ ] **[Ngày 205. Cyber Kill Chain](ngay/giai-doan-4/ngay-205.md)**
  - Học: 7 pha, điểm có thể bẻ gãy
  - Làm: TryHackMe: Cyber Kill Chain
  - Xong khi: Áp vào sự cố ransomware đã đọc ở tuần 14
- [ ] **[Ngày 206. Unified Kill Chain](ngay/giai-doan-4/ngay-206.md)**
  - Học: 18 pha, khác bản gốc
  - Làm: TryHackMe: Unified Kill Chain
  - Xong khi: So sánh được 2 mô hình
- [ ] **[Ngày 207. MITRE ATT&CK](ngay/giai-doan-4/ngay-207.md)**
  - Học: Chiến thuật, kỹ thuật, nhóm, nguồn dữ liệu
  - Làm: TryHackMe: MITRE
  - Xong khi: Tra được 1 nhóm APT và 5 kỹ thuật họ dùng
- [ ] **[Ngày 208. Luyện tập với ATT&CK](ngay/giai-doan-4/ngay-208.md)**
  - Học: Từ dấu vết tới quy tắc phát hiện
  - Làm: TryHackMe: Summit; Eviction
  - Xong khi: Hoàn thành 2 room, ghi lý do từng lựa chọn
- [ ] **[Ngày 209. Thực hành: bản đồ ATT&CK](ngay/giai-doan-4/ngay-209.md)**
  - Học: Dùng ATT&CK Navigator
  - Làm: Đọc 1 báo cáo APT công khai, tô các kỹ thuật lên Navigator, đánh dấu cái nào lab của bạn phát hiện được
  - Xong khi: Có file Navigator và 1 trang nhận xét khoảng trống
- [ ] **[Ngày 210. Ôn tập và nghỉ](ngay/giai-doan-4/ngay-210.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. TTP là gì?
    2. Chiến thuật khác kỹ thuật thế nào trong ATT&CK?
    3. Khung nào hợp để giải thích cho lãnh đạo?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-31"></a>

## Tuần 31: Phân tích email lừa đảo

**Mục tiêu tuần:** Từ một email nghi ngờ, kết luận được và biết chặn thế nào.

- [ ] **[Ngày 211. Cấu trúc email](ngay/giai-doan-4/ngay-211.md)**
  - Học: Header, đường đi, SPF, DKIM, DMARC
  - Làm: TryHackMe: Phishing Analysis Fundamentals
  - Xong khi: Đọc được header thật của một email trong hộp thư bạn
- [ ] **[Ngày 212. Email lừa đảo thực tế](ngay/giai-doan-4/ngay-212.md)**
  - Học: Kỹ thuật ngụy trang
  - Làm: TryHackMe: Phishing Emails in Action
  - Xong khi: Liệt kê 8 dấu hiệu
- [ ] **[Ngày 213. Công cụ phân tích](ngay/giai-doan-4/ngay-213.md)**
  - Học: Kiểm tra URL, file đính kèm, sandbox; cách viết URL an toàn `hxxp[://]`
  - Làm: TryHackMe: Phishing Analysis Tools
  - Xong khi: Phân tích được mà không bấm vào link
- [ ] **[Ngày 214. Phòng chống](ngay/giai-doan-4/ngay-214.md)**
  - Học: Chính sách DMARC, lọc, đào tạo, nút báo cáo
  - Làm: TryHackMe: Phishing Prevention
  - Xong khi: Đọc và nhận xét DMARC của 5 tên miền lớn ở Việt Nam
- [ ] **[Ngày 215. Điều tra trọn vẹn](ngay/giai-doan-4/ngay-215.md)**
  - Học: Gắn các bước lại
  - Làm: TryHackMe: The Greenholt Phish; Snapped Phish-ing Line
  - Xong khi: Viết báo cáo cho một trong hai room
- [ ] **[Ngày 216. Thực hành: script phân tích email](ngay/giai-doan-4/ngay-216.md)**
  - Học: Tự động hóa việc lặp lại
  - Làm: Viết Python đọc file `.eml`: rút header, kết quả SPF/DKIM/DMARC, URL, hash file đính kèm
  - Xong khi: Chạy đúng với 3 email mẫu, đưa lên GitHub
- [ ] **[Ngày 217. Ôn tập và nghỉ](ngay/giai-doan-4/ngay-217.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. SPF và DKIM kiểm tra gì khác nhau?
    2. DMARC `p=none` nghĩa là gì?
    3. Người dùng đã bấm link và nhập mật khẩu, 5 việc đầu tiên là gì?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-32"></a>

## Tuần 32: Phân tích lưu lượng mạng

**Mục tiêu tuần:** Tìm được hoạt động xấu trong pcap thật.

- [ ] **[Ngày 218. Nguồn dữ liệu mạng](ngay/giai-doan-4/ngay-218.md)**
  - Học: Pcap, flow, log proxy, log DNS
  - Làm: TryHackMe: Network Traffic Basics
  - Xong khi: Nói được khi nào chỉ cần flow, khi nào cần pcap
- [ ] **[Ngày 219. Wireshark: thao tác gói](ngay/giai-doan-4/ngay-219.md)**
  - Học: Thống kê, bộ lọc nâng cao
  - Làm: TryHackMe: Wireshark: Packet Operations
  - Xong khi: Viết được 10 bộ lọc hay dùng
- [ ] **[Ngày 220. Wireshark: phân tích tấn công](ngay/giai-doan-4/ngay-220.md)**
  - Học: Quét, ARP poisoning, tunneling, giao thức rõ
  - Làm: TryHackMe: Wireshark: Traffic Analysis
  - Xong khi: Nhận ra được 4 kiểu tấn công
- [ ] **[Ngày 221. NetworkMiner](ngay/giai-doan-4/ngay-221.md)**
  - Học: Rút file, thông tin máy từ pcap
  - Làm: TryHackMe: NetworkMiner
  - Xong khi: So sánh được với Wireshark
- [ ] **[Ngày 222. Tự phân tích](ngay/giai-doan-4/ngay-222.md)**
  - Học: Làm không có gợi ý
  - Làm: Làm 1 bài cũ trên malware-traffic-analysis.net trong máy ảo cô lập
  - Xong khi: So kết quả với lời giải, ghi chỗ bỏ sót
- [ ] **[Ngày 223. Thực hành: báo cáo sự cố mạng](ngay/giai-doan-4/ngay-223.md)**
  - Học: Viết dòng thời gian
  - Làm: Làm thêm 1 bài nữa và viết báo cáo: máy nào nhiễm, lúc nào, từ đâu, dấu hiệu chặn
  - Xong khi: Dòng thời gian đúng, IOC đầy đủ
- [ ] **[Ngày 224. Ôn tập và nghỉ](ngay/giai-doan-4/ngay-224.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Dấu hiệu của DNS tunneling?
    2. Beaconing trông thế nào trong lưu lượng?
    3. Lưu lượng TLS mã hóa vẫn cho biết những gì?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-33"></a>

## Tuần 33: Giám sát an ninh mạng

**Mục tiêu tuần:** Viết và tinh chỉnh được luật IDS.

- [ ] **[Ngày 225. Vành đai và thiết bị mạng](ngay/giai-doan-4/ngay-225.md)**
  - Học: Tường lửa, VPN, thiết bị biên
  - Làm: TryHackMe: Network Security Essentials
  - Xong khi: Nêu được log nào của thiết bị biên cần gửi về SIEM
- [ ] **[Ngày 226. Phát hiện dò quét](ngay/giai-doan-4/ngay-226.md)**
  - Học: Quét ngang, quét dọc
  - Làm: TryHackMe: Network Discovery Detection
  - Xong khi: Viết được truy vấn phát hiện quét cổng
- [ ] **[Ngày 227. Phát hiện tuồn dữ liệu](ngay/giai-doan-4/ngay-227.md)**
  - Học: DNS, HTTP, ICMP, FTP
  - Làm: TryHackMe: Data Exfiltration Detection
  - Xong khi: Nêu được ngưỡng nghi ngờ cho từng kênh
- [ ] **[Ngày 228. Phát hiện tấn công xen giữa](ngay/giai-doan-4/ngay-228.md)**
  - Học: ARP spoofing, DNS spoofing, SSL stripping
  - Làm: TryHackMe: Man-in-the-Middle Detection
  - Xong khi: Tìm được dấu hiệu ARP giả trong pcap
- [ ] **[Ngày 229. Snort](ngay/giai-doan-4/ngay-229.md)**
  - Học: Cấu trúc luật, chế độ
  - Làm: TryHackMe: Snort
  - Xong khi: Viết được 3 luật và kiểm tra bằng pcap
- [ ] **[Ngày 230. Thực hành: Suricata trong lab](ngay/giai-doan-4/ngay-230.md)**
  - Học: IDS thật với luật thật
  - Làm: Cài Suricata trên máy ảo, bật bộ luật ET Open, thêm 2 luật của bạn, tạo lưu lượng thử
  - Xong khi: 2 luật kêu đúng lúc, không kêu khi lướt web bình thường
- [ ] **[Ngày 231. Ôn tập và nghỉ](ngay/giai-doan-4/ngay-231.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Vì sao luật IDS cần tinh chỉnh?
    2. Quét ngang khác quét dọc?
    3. Tuồn dữ liệu qua DNS để lại dấu vết gì?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-34"></a>

## Tuần 34: Giám sát web và Linux

**Mục tiêu tuần:** Phát hiện tấn công từ log web và log Linux.

- [ ] **[Ngày 232. Bảo vệ web](ngay/giai-doan-4/ngay-232.md)**
  - Học: WAF, CDN, log truy cập
  - Làm: TryHackMe: Web Security Essentials
  - Xong khi: Đọc được mọi trường trong một dòng access log
- [ ] **[Ngày 233. Phát hiện tấn công web](ngay/giai-doan-4/ngay-233.md)**
  - Học: SQLi, XSS, dò thư mục trong log
  - Làm: TryHackMe: Detecting Web Attacks
  - Xong khi: Viết được 5 mẫu tìm kiếm
- [ ] **[Ngày 234. Web shell và DDoS](ngay/giai-doan-4/ngay-234.md)**
  - Học: File lạ trong thư mục web, tiến trình con của web server
  - Làm: TryHackMe: Detecting Web Shells; Detecting Web DDoS
  - Xong khi: Nêu được 4 dấu hiệu web shell
- [ ] **[Ngày 235. Log Linux cho SOC](ngay/giai-doan-4/ngay-235.md)**
  - Học: `auth.log`, `auditd`
  - Làm: TryHackMe: Linux Logging for SOC; Linux Threat Detection 1
  - Xong khi: Bật được `auditd` theo dõi `/etc/passwd`
- [ ] **[Ngày 236. Chuỗi tấn công trên Linux](ngay/giai-doan-4/ngay-236.md)**
  - Học: Vào, leo quyền, duy trì, đào tiền ảo
  - Làm: TryHackMe: Linux Threat Detection 2; Linux Threat Detection 3
  - Xong khi: Kể lại được chuỗi tấn công từ log
- [ ] **[Ngày 237. Thực hành: săn dấu vết của chính mình](ngay/giai-doan-4/ngay-237.md)**
  - Học: Tấn công rồi điều tra
  - Làm: Trong lab, tấn công web app có lỗ hổng, sau đó chỉ dùng log dựng lại sự việc
  - Xong khi: Báo cáo khớp với những gì bạn đã làm, ghi rõ chỗ log không thấy
- [ ] **[Ngày 238. Ôn tập và nghỉ](ngay/giai-doan-4/ngay-238.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. `www-data` chạy `bash` có bình thường không?
    2. Kẻ tấn công duy trì trên Linux bằng cách nào? Kể 4 cách
    3. Thiếu log nào thì bạn mù?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-35"></a>

## Tuần 35: Giám sát Windows và mã độc

**Mục tiêu tuần:** Đọc được log Windows và Sysmon, hiểu mã độc ở mức SOC cần.

- [ ] **[Ngày 239. Log Windows](ngay/giai-doan-4/ngay-239.md)**
  - Học: Security, System, PowerShell, Sysmon
  - Làm: TryHackMe: Windows Logging for SOC
  - Xong khi: Thuộc ý nghĩa 4624, 4625, 4688, 4720, 4732, 7045 và Sysmon 1, 3, 11
- [ ] **[Ngày 240. Phát hiện trên Windows 1](ngay/giai-doan-4/ngay-240.md)**
  - Học: Xâm nhập ban đầu, RDP, phishing
  - Làm: TryHackMe: Windows Threat Detection 1
  - Xong khi: Nhận ra được đăng nhập RDP kiểu dò mật khẩu
- [ ] **[Ngày 241. Phát hiện trên Windows 2 và 3](ngay/giai-doan-4/ngay-241.md)**
  - Học: Thu thập thông tin, C2, duy trì
  - Làm: TryHackMe: Windows Threat Detection 2; Windows Threat Detection 3
  - Xong khi: Kể 5 vị trí duy trì trên Windows
- [ ] **[Ngày 242. Phân loại mã độc](ngay/giai-doan-4/ngay-242.md)**
  - Học: Họ mã độc, phân tích tĩnh và động
  - Làm: TryHackMe: Malware Classification; Intro to Malware Analysis
  - Xong khi: Phân biệt được dropper, loader, stealer, RAT
- [ ] **[Ngày 243. Sống nhờ công cụ sẵn có](ngay/giai-doan-4/ngay-243.md)**
  - Học: `certutil`, `mshta`, `rundll32`, PowerShell; dự án LOLBAS
  - Làm: TryHackMe: Living Off the Land Attacks; Shadow Trace
  - Xong khi: Giải thích được vì sao khó phát hiện và nhìn vào đâu
- [ ] **[Ngày 244. Thực hành: Sysmon tại nhà](ngay/giai-doan-4/ngay-244.md)**
  - Học: Thu log tốt là nửa công việc
  - Làm: Cài Sysmon với cấu hình cộng đồng trên máy ảo Windows, tạo hành vi thử, xem sự kiện sinh ra
  - Xong khi: Bảng 8 hành vi và sự kiện tương ứng
- [ ] **[Ngày 245. Ôn tập và nghỉ](ngay/giai-doan-4/ngay-245.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Logon type 3 và 10 khác nhau thế nào?
    2. Word sinh ra PowerShell thì nghĩ gì?
    3. Phân tích động nguy hiểm ở điểm nào?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-36"></a>

## Tuần 36: Tình báo mối đe dọa và phân loại bằng SIEM

**Mục tiêu tuần:** Làm giàu cảnh báo và xử lý trọn vẹn trong SIEM.

- [ ] **[Ngày 246. Tình báo mối đe dọa](ngay/giai-doan-4/ngay-246.md)**
  - Học: IOC, nguồn tin, độ tin cậy, vòng đời
  - Làm: TryHackMe: Intro to Cyber Threat Intel
  - Xong khi: Phân biệt tình báo chiến lược, chiến thuật, vận hành
- [ ] **[Ngày 247. Tra cứu file, hash, IP, tên miền](ngay/giai-doan-4/ngay-247.md)**
  - Học: VirusTotal, AbuseIPDB, WHOIS; rủi ro khi tải file nội bộ lên dịch vụ công cộng
  - Làm: TryHackMe: File and Hash Threat Intel; IP and Domain Threat Intel; Invite Only
  - Xong khi: Kết luận được có căn cứ, không chỉ dựa vào điểm VirusTotal
- [ ] **[Ngày 248. Phân tích log bằng SIEM](ngay/giai-doan-4/ngay-248.md)**
  - Học: Tương quan nhiều nguồn
  - Làm: TryHackMe: Log Analysis with SIEM
  - Xong khi: Lần được một IP qua 3 nguồn log
- [ ] **[Ngày 249. Phân loại với Splunk](ngay/giai-doan-4/ngay-249.md)**
  - Học: Từ cảnh báo tới kết luận
  - Làm: TryHackMe: Alert Triage With Splunk; Benign
  - Xong khi: Viết phiếu cho mỗi trường hợp
- [ ] **[Ngày 250. Phân loại với Elastic](ngay/giai-doan-4/ngay-250.md)**
  - Học: Làm lại bằng KQL
  - Làm: TryHackMe: Alert Triage With Elastic; ItsyBitsy
  - Xong khi: Nói được bạn thích công cụ nào hơn và vì sao
- [ ] **[Ngày 251. Thực hành: công cụ làm giàu IOC](ngay/giai-doan-4/ngay-251.md)**
  - Học: Tự động hóa tra cứu
  - Làm: Viết Python nhận danh sách IP/hash, hỏi API miễn phí, xuất CSV. Khóa API để trong biến môi trường
  - Xong khi: Chạy được, repo không chứa khóa
- [ ] **[Ngày 252. Ôn tập và nghỉ](ngay/giai-doan-4/ngay-252.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. IOC hết hạn nhanh hay chậm? Vì sao?
    2. Vì sao không tải tài liệu công ty lên VirusTotal?
    3. Điểm 3/70 trên VirusTotal kết luận được gì?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-37"></a>

## Tuần 37: Bài tổng hợp SOC và chọn nhánh

**Mục tiêu tuần:** Tự điều tra sự cố nhiều giai đoạn rồi quyết định hướng chuyên sâu.

- [ ] **[Ngày 253. Tempest](ngay/giai-doan-4/ngay-253.md)**
  - Học: Điều tra máy trạm bị xâm nhập
  - Làm: TryHackMe: Tempest
  - Xong khi: Có dòng thời gian đầy đủ
- [ ] **[Ngày 254. Boogeyman 1](ngay/giai-doan-4/ngay-254.md)**
  - Học: Phishing tới tuồn dữ liệu
  - Làm: TryHackMe: Boogeyman 1
  - Xong khi: Ánh xạ mọi bước vào ATT&CK
- [ ] **[Ngày 255. Boogeyman 2](ngay/giai-doan-4/ngay-255.md)**
  - Học: Phân tích bộ nhớ và tài liệu độc
  - Làm: TryHackMe: Boogeyman 2
  - Xong khi: Ghi lại các lệnh đã dùng và lý do
- [ ] **[Ngày 256. Boogeyman 3](ngay/giai-doan-4/ngay-256.md)**
  - Học: Điều tra toàn domain bằng Elastic
  - Làm: TryHackMe: Boogeyman 3
  - Xong khi: Vẽ được đường di chuyển giữa các máy
- [ ] **[Ngày 257. Viết báo cáo sự cố](ngay/giai-doan-4/ngay-257.md)**
  - Học: Tóm tắt cho lãnh đạo, chi tiết cho kỹ thuật
  - Làm: Chọn 1 bài Boogeyman, viết theo [mau/bao-cao-su-co.md](mau/bao-cao-su-co.md)
  - Xong khi: Báo cáo 2-4 trang, đưa vào portfolio
- [ ] **[Ngày 258. Bài kiểm tra giai đoạn 4 và chọn nhánh](ngay/giai-doan-4/ngay-258.md)**
  - Học: Nhìn lại 37 tuần
  - Làm: Xem lại nhật ký: phần nào làm quên giờ, phần nào phải ép mình? Đọc 10 tin tuyển dụng SOC và 10 tin pentest gần nhất, đếm kỹ năng lặp lại
  - Xong khi: Chọn [Nhánh A](giai-doan-5a-soc-dfir.md) hoặc [Nhánh B](giai-doan-5b-pentest.md) và viết 5 dòng lý do
- [ ] **[Ngày 259. Ôn tập và nghỉ](ngay/giai-doan-4/ngay-259.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Bạn thích đi tìm cái hỏng hay dựng lại chuyện đã xảy ra?
    2. Tin tuyển dụng đòi gì mà bạn chưa có?
    3. Báo cáo nào của bạn đủ tốt để đưa nhà tuyển dụng xem?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.
