# Giai đoạn 5, nhánh A: SOC nâng cao, viết luật phát hiện, điều tra số

Dành cho người thích phòng thủ. SOC cấp thấp đang bị tự động hóa dần, nên nhánh này nhắm vào phần khó thay hơn: viết luật phát hiện, điều tra, ứng phó.

[Về trang chính](README.md)

Bấm vào tên ngày để mở trang hướng dẫn riêng của ngày đó. File này là bảng tiến độ: học xong ngày nào thì tích ngày đó.

## Các tuần trong giai đoạn này

| Tuần | Ngày | Chủ đề |
|---|---|---|
| [38](#tuan-38) | 260-266 | SIEM tại nhà |
| [39](#tuan-39) | 267-273 | Mô phỏng tấn công và đo độ phủ |
| [40](#tuan-40) | 274-280 | Viết luật phát hiện: Sigma và YARA |
| [41](#tuan-41) | 281-287 | Truy vấn nâng cao với dữ liệu lớn |
| [42](#tuan-42) | 288-294 | Điều tra máy Windows |
| [43](#tuan-43) | 295-301 | Điều tra bộ nhớ và ổ đĩa |
| [44](#tuan-44) | 302-308 | Điều tra mạng nâng cao |
| [45](#tuan-45) | 309-315 | Phân tích mã độc cơ bản |
| [46](#tuan-46) | 316-322 | Ứng phó sự cố, săn tìm, cloud |
| [47](#tuan-47) | 323-329 | Tự động hóa, AI và dự án tổng kết |

<a id="tuan-38"></a>

## Tuần 38: SIEM tại nhà

**Mục tiêu tuần:** Có một hệ thống giám sát thật của riêng mình.

- [ ] **[Ngày 260. Thiết kế](ngay/giai-doan-5a/ngay-260.md)**
  - Học: Nguồn log, dung lượng, lưu bao lâu
  - Làm: Vẽ kiến trúc: Wazuh, 1 Windows có Sysmon, 1 Ubuntu, 1 Kali
  - Xong khi: Có sơ đồ và bảng tài nguyên RAM/đĩa. Máy dưới 16 GB thì chạy lần lượt từng phần
- [ ] **[Ngày 261. Cài Wazuh](ngay/giai-doan-5a/ngay-261.md)**
  - Học: Manager, indexer, dashboard, agent
  - Làm: Cài bản all-in-one trên Ubuntu theo tài liệu chính thức
  - Xong khi: Vào được dashboard
- [ ] **[Ngày 262. Gắn agent Linux](ngay/giai-doan-5a/ngay-262.md)**
  - Học: Thu `auth.log`, giám sát toàn vẹn file
  - Làm: Gắn Ubuntu, bật FIM cho `/etc`
  - Xong khi: Sửa `/etc/hosts` thì có cảnh báo
- [ ] **[Ngày 263. Gắn agent Windows](ngay/giai-doan-5a/ngay-263.md)**
  - Học: Sysmon vào Wazuh
  - Làm: Gắn Windows, đưa kênh Sysmon vào cấu hình
  - Xong khi: Tìm thấy Sysmon Event ID 1 trên dashboard
- [ ] **[Ngày 264. Cảnh báo ra ngoài](ngay/giai-doan-5a/ngay-264.md)**
  - Học: Mức cảnh báo, tích hợp
  - Làm: Đẩy cảnh báo mức cao sang Telegram hoặc Discord cá nhân
  - Xong khi: Nhận được tin trong vòng 1 phút
- [ ] **[Ngày 265. Thực hành: tài liệu hóa](ngay/giai-doan-5a/ngay-265.md)**
  - Học: Hạ tầng dựng lại được
  - Làm: Viết README đầy đủ cho lab SIEM: sơ đồ, lệnh cài, lỗi hay gặp
  - Xong khi: Repo "home-soc-lab" sẵn sàng cho nhà tuyển dụng xem
- [ ] **[Ngày 266. Ôn tập và nghỉ](ngay/giai-doan-5a/ngay-266.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. FIM phát hiện được gì và bỏ sót gì?
    2. Log nào tốn dung lượng nhất mà ít giá trị?
    3. Kẻ tấn công xóa log cục bộ thì bạn còn gì?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-39"></a>

## Tuần 39: Mô phỏng tấn công và đo độ phủ

**Mục tiêu tuần:** Biết lab của mình thấy được gì, mù ở đâu.

- [ ] **[Ngày 267. Atomic Red Team](ngay/giai-doan-5a/ngay-267.md)**
  - Học: Bài thử nhỏ theo từng kỹ thuật ATT&CK
  - Làm: Cài trong máy ảo Windows của lab, đọc nội dung trước khi chạy
  - Xong khi: Chạy và dọn dẹp được 1 bài thử
- [ ] **[Ngày 268. Thu thập thông tin](ngay/giai-doan-5a/ngay-268.md)**
  - Học: T1087, T1082, T1016
  - Làm: Chạy 3 bài, tìm dấu vết trong Wazuh
  - Xong khi: Bảng: kỹ thuật, có log không, có cảnh báo không
- [ ] **[Ngày 269. Duy trì](ngay/giai-doan-5a/ngay-269.md)**
  - Học: Scheduled task, Run key, service
  - Làm: Chạy 3 bài, ghi như trên
  - Xong khi: Biết sự kiện nào ứng với từng cách
- [ ] **[Ngày 270. Né tránh và lấy thông tin đăng nhập](ngay/giai-doan-5a/ngay-270.md)**
  - Học: Tắt log, truy cập LSASS
  - Làm: Chạy 2 bài trong máy ảo cô lập
  - Xong khi: Nêu được nguồn log cần bật thêm
- [ ] **[Ngày 271. Lấp khoảng trống](ngay/giai-doan-5a/ngay-271.md)**
  - Học: Bật log dòng lệnh, PowerShell script block
  - Làm: Sửa cấu hình thu log rồi chạy lại các bài đã trượt
  - Xong khi: Độ phủ tăng, có số trước và sau
- [ ] **[Ngày 272. Thực hành: báo cáo độ phủ](ngay/giai-doan-5a/ngay-272.md)**
  - Học: Trình bày bằng Navigator
  - Làm: Tô ATT&CK Navigator theo 3 màu: có cảnh báo, chỉ có log, không thấy gì
  - Xong khi: Có 5 việc ưu tiên cho tuần sau
- [ ] **[Ngày 273. Ôn tập và nghỉ](ngay/giai-doan-5a/ngay-273.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Vì sao phải thử, không chỉ tin vào luật có sẵn?
    2. Có log nhưng không cảnh báo thì có ích không?
    3. Kỹ thuật nào không nên cảnh báo riêng lẻ?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-40"></a>

## Tuần 40: Viết luật phát hiện: Sigma và YARA

**Mục tiêu tuần:** Tự viết được luật tốt, có kiểm thử.

- [ ] **[Ngày 274. Sigma cơ bản](ngay/giai-doan-5a/ngay-274.md)**
  - Học: Logsource, detection, condition
  - Làm: Đọc 10 luật trong SigmaHQ, giải thích từng dòng
  - Xong khi: Tự viết được 1 luật đơn giản
- [ ] **[Ngày 275. Chuyển đổi luật](ngay/giai-doan-5a/ngay-275.md)**
  - Học: `sigma-cli`, backend Splunk và Elastic
  - Làm: Chuyển 3 luật sang SPL và chạy trên Splunk
  - Xong khi: Luật trả về đúng sự kiện
- [ ] **[Ngày 276. Viết luật cho khoảng trống](ngay/giai-doan-5a/ngay-276.md)**
  - Học: Từ tuần trước
  - Làm: Viết 3 luật Sigma cho kỹ thuật chưa phát hiện được
  - Xong khi: Bắt đúng Atomic, không kêu trong 1 ngày dùng bình thường
- [ ] **[Ngày 277. YARA cơ bản](ngay/giai-doan-5a/ngay-277.md)**
  - Học: Chuỗi, điều kiện, siêu dữ liệu
  - Làm: Viết 3 luật YARA cho file mẫu vô hại do bạn tạo (có thể dùng file thử EICAR)
  - Xong khi: Khớp đúng, không khớp nhầm trên `C:\Windows\System32`
- [ ] **[Ngày 278. Detection as code](ngay/giai-doan-5a/ngay-278.md)**
  - Học: Luật trong Git, kiểm tra tự động
  - Làm: Tạo repo luật, thêm GitHub Actions kiểm tra cú pháp Sigma
  - Xong khi: Pull request sai cú pháp bị báo đỏ
- [ ] **[Ngày 279. Thực hành: hồ sơ một luật](ngay/giai-doan-5a/ngay-279.md)**
  - Học: Luật không có tài liệu thì khó dùng
  - Làm: Viết hồ sơ cho 3 luật: mục tiêu, ATT&CK, dương tính giả đã biết, cách điều tra khi kêu
  - Xong khi: Người trực mới đọc là xử lý được
- [ ] **[Ngày 280. Ôn tập và nghỉ](ngay/giai-doan-5a/ngay-280.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Luật quá rộng và quá hẹp hại thế nào?
    2. Sigma giải quyết vấn đề gì?
    3. Khi nào dùng YARA thay vì hash?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-41"></a>

## Tuần 41: Truy vấn nâng cao với dữ liệu lớn

**Mục tiêu tuần:** Điều tra nhanh trong hàng triệu sự kiện.

- [ ] **[Ngày 281. Boss of the SOC](ngay/giai-doan-5a/ngay-281.md)**
  - Học: Bộ dữ liệu luyện tập công khai của Splunk
  - Làm: Nạp BOTS v1 vào Splunk, xem có những sourcetype nào
  - Xong khi: Đếm được sự kiện theo từng nguồn
- [ ] **[Ngày 282. SPL nâng cao 1](ngay/giai-doan-5a/ngay-282.md)**
  - Học: `eval`, `rex`, `transaction`, `lookup`
  - Làm: Trả lời 5 câu hỏi đầu của BOTS v1
  - Xong khi: Ghi lại truy vấn và cách nghĩ
- [ ] **[Ngày 283. SPL nâng cao 2](ngay/giai-doan-5a/ngay-283.md)**
  - Học: `tstats`, `streamstats`, độ lệch thống kê
  - Làm: Viết truy vấn tìm beaconing theo chu kỳ
  - Xong khi: Tìm được kết nối đều đặn trong dữ liệu
- [ ] **[Ngày 284. Kịch bản ransomware](ngay/giai-doan-5a/ngay-284.md)**
  - Học: Lần từ dấu hiệu tới nguồn
  - Làm: Làm phần ransomware của BOTS v1
  - Xong khi: Có dòng thời gian
- [ ] **[Ngày 285. KQL của Microsoft](ngay/giai-doan-5a/ngay-285.md)**
  - Học: `where`, `summarize`, `join`; Sentinel và Defender
  - Làm: Luyện trên KC7 hoặc môi trường demo Log Analytics của Microsoft
  - Xong khi: Viết lại 5 truy vấn SPL bằng KQL
- [ ] **[Ngày 286. Thực hành: sổ tay truy vấn](ngay/giai-doan-5a/ngay-286.md)**
  - Học: Tài sản dùng cả đời đi làm
  - Làm: Gom 20 truy vấn hay nhất, mỗi cái có mục đích và ví dụ
  - Xong khi: Đưa lên GitHub
- [ ] **[Ngày 287. Ôn tập và nghỉ](ngay/giai-doan-5a/ngay-287.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. `transaction` chậm, thay bằng gì?
    2. Làm sao phát hiện beaconing khi có độ trễ ngẫu nhiên?
    3. Bắt đầu điều tra từ đâu khi chỉ có một IP?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-42"></a>

## Tuần 42: Điều tra máy Windows

**Mục tiêu tuần:** Dựng lại được người dùng và kẻ tấn công đã làm gì.

- [ ] **[Ngày 288. Thu thập chứng cứ](ngay/giai-doan-5a/ngay-288.md)**
  - Học: Thứ tự, hash, công cụ KAPE
  - Làm: Tạo máy ảo "nạn nhân", thực hiện vài hành vi, thu thập bằng KAPE
  - Xong khi: Có hash chứng minh dữ liệu không đổi
- [ ] **[Ngày 289. Dấu vết chạy chương trình](ngay/giai-doan-5a/ngay-289.md)**
  - Học: Prefetch, Amcache, ShimCache, BAM
  - Làm: Phân tích bằng bộ công cụ của Eric Zimmerman
  - Xong khi: Chứng minh được một chương trình đã chạy, lúc nào
- [ ] **[Ngày 290. Registry](ngay/giai-doan-5a/ngay-290.md)**
  - Học: Run key, USB, tài liệu mở gần đây
  - Làm: Dùng Registry Explorer
  - Xong khi: Tìm ra USB đã cắm và thời điểm
- [ ] **[Ngày 291. Hệ thống file](ngay/giai-doan-5a/ngay-291.md)**
  - Học: $MFT, USN Journal, file đã xóa
  - Làm: Dùng MFTECmd và Timeline Explorer
  - Xong khi: Tìm được dấu vết một file đã xóa
- [ ] **[Ngày 292. Trình duyệt và sự kiện](ngay/giai-doan-5a/ngay-292.md)**
  - Học: Lịch sử, tải xuống, log sự kiện
  - Làm: Phân tích log bằng Chainsaw hoặc Hayabusa
  - Xong khi: Nối được "tải về" với "đã chạy"
- [ ] **[Ngày 293. Thực hành: vụ án trọn vẹn](ngay/giai-doan-5a/ngay-293.md)**
  - Học: Tự làm trên đề có sẵn
  - Làm: Giải 1 bài điều tra Windows trên CyberDefenders hoặc Blue Team Labs Online
  - Xong khi: Báo cáo có dòng thời gian và nguồn chứng cứ từng dòng
- [ ] **[Ngày 294. Ôn tập và nghỉ](ngay/giai-doan-5a/ngay-294.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Prefetch có trên Windows Server không?
    2. Thời gian file bị sửa giả, phát hiện bằng cách nào?
    3. Vì sao cần hash trước và sau?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-43"></a>

## Tuần 43: Điều tra bộ nhớ và ổ đĩa

**Mục tiêu tuần:** Tìm thứ chỉ tồn tại trong RAM.

- [ ] **[Ngày 295. Chụp bộ nhớ](ngay/giai-doan-5a/ngay-295.md)**
  - Học: Khi nào cần, rủi ro
  - Làm: Chụp RAM máy ảo bằng DumpIt hoặc snapshot
  - Xong khi: Có file dump và hash
- [ ] **[Ngày 296. Volatility 3 phần 1](ngay/giai-doan-5a/ngay-296.md)**
  - Học: `pslist`, `pstree`, `cmdline`, `netscan`
  - Làm: Phân tích dump sạch để biết "bình thường" trông thế nào
  - Xong khi: Vẽ được cây tiến trình Windows chuẩn
- [ ] **[Ngày 297. Volatility 3 phần 2](ngay/giai-doan-5a/ngay-297.md)**
  - Học: `malfind`, `dlllist`, `handles`, tiến trình bị tiêm mã
  - Làm: Phân tích dump mẫu có mã độc từ bài tập công khai
  - Xong khi: Chỉ ra được tiến trình đáng ngờ và lý do
- [ ] **[Ngày 298. Autopsy](ngay/giai-doan-5a/ngay-298.md)**
  - Học: Ảnh đĩa, khôi phục file, tìm từ khóa
  - Làm: Phân tích ảnh đĩa mẫu của Digital Corpora hoặc NIST CFReDS
  - Xong khi: Khôi phục được 1 file đã xóa
- [ ] **[Ngày 299. Ghép RAM và đĩa](ngay/giai-doan-5a/ngay-299.md)**
  - Học: Hai nguồn xác nhận nhau
  - Làm: Làm 1 bài về bộ nhớ trên CyberDefenders
  - Xong khi: Kết luận có ít nhất 2 nguồn chứng cứ
- [ ] **[Ngày 300. Thực hành: hướng dẫn thu thập](ngay/giai-doan-5a/ngay-300.md)**
  - Học: Viết cho đồng nghiệp
  - Làm: Viết checklist thu chứng cứ cho nhân viên IT không chuyên
  - Xong khi: Dưới 1 trang, có thứ tự và điều cấm làm
- [ ] **[Ngày 301. Ôn tập và nghỉ](ngay/giai-doan-5a/ngay-301.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Tắt máy làm mất gì?
    2. `svchost.exe` bình thường có cha là ai?
    3. `malfind` có dương tính giả không?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-44"></a>

## Tuần 44: Điều tra mạng nâng cao

**Mục tiêu tuần:** Dùng log mạng ở quy mô lớn thay vì đọc từng gói.

- [ ] **[Ngày 302. Zeek](ngay/giai-doan-5a/ngay-302.md)**
  - Học: `conn.log`, `dns.log`, `http.log`, `ssl.log`
  - Làm: Chạy Zeek trên một pcap, đọc các log
  - Xong khi: Trả lời được 5 câu hỏi mà không mở Wireshark
- [ ] **[Ngày 303. Suricata kết hợp Zeek](ngay/giai-doan-5a/ngay-303.md)**
  - Học: Cảnh báo và bối cảnh
  - Làm: Đưa EVE JSON của Suricata vào SIEM
  - Xong khi: Từ cảnh báo nhảy sang được kết nối trong Zeek
- [ ] **[Ngày 304. Tìm C2](ngay/giai-doan-5a/ngay-304.md)**
  - Học: Beaconing, JA3/JA4, tên miền lạ
  - Làm: Dùng RITA hoặc tự viết script tính độ đều
  - Xong khi: Tìm ra được kết nối C2 trong pcap mẫu
- [ ] **[Ngày 305. Bài thực tế 1](ngay/giai-doan-5a/ngay-305.md)**
  - Học: Không xem gợi ý
  - Làm: 1 bài trên malware-traffic-analysis.net
  - Xong khi: Đủ IOC, đúng máy nhiễm
- [ ] **[Ngày 306. Bài thực tế 2](ngay/giai-doan-5a/ngay-306.md)**
  - Học: Tính giờ
  - Làm: Thêm 1 bài, giới hạn 90 phút
  - Xong khi: Ghi lại mình mất thời gian ở đâu
- [ ] **[Ngày 307. Thực hành: luật từ điều tra](ngay/giai-doan-5a/ngay-307.md)**
  - Học: Khép vòng
  - Làm: Từ 2 bài trên viết 2 luật Suricata và 1 luật Sigma
  - Xong khi: Luật bắt được pcap gốc
- [ ] **[Ngày 308. Ôn tập và nghỉ](ngay/giai-doan-5a/ngay-308.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Zeek khác Suricata ở mục đích nào?
    2. JA3 giúp gì khi lưu lượng đã mã hóa?
    3. Vì sao cần baseline?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-45"></a>

## Tuần 45: Phân tích mã độc cơ bản

**Mục tiêu tuần:** Trả lời được câu hỏi của SOC: nó làm gì, chặn thế nào.

- [ ] **[Ngày 309. Môi trường an toàn](ngay/giai-doan-5a/ngay-309.md)**
  - Học: Cô lập mạng, snapshot, INetSim
  - Làm: Dựng FLARE VM và REMnux trong mạng riêng không ra Internet
  - Xong khi: Kiểm chứng được máy phân tích không ra được mạng ngoài
- [ ] **[Ngày 310. Phân tích tĩnh](ngay/giai-doan-5a/ngay-310.md)**
  - Học: Hash, strings, PE header, import, đóng gói
  - Làm: Dùng PEStudio, FLOSS, capa trên mẫu luyện tập của khóa học hoặc room
  - Xong khi: Viết được giả thuyết trước khi chạy
- [ ] **[Ngày 311. Phân tích động](ngay/giai-doan-5a/ngay-311.md)**
  - Học: Procmon, Process Hacker, Regshot, bắt mạng
  - Làm: Chạy mẫu luyện tập trong máy ảo cô lập
  - Xong khi: Danh sách file, registry, kết nối tạo ra
- [ ] **[Ngày 312. Tài liệu và script độc](ngay/giai-doan-5a/ngay-312.md)**
  - Học: Macro, PDF, PowerShell bị làm rối
  - Làm: Dùng `oletools`, CyberChef gỡ rối script mẫu
  - Xong khi: Đọc được URL giấu bên trong
- [ ] **[Ngày 313. Đọc báo cáo sandbox](ngay/giai-doan-5a/ngay-313.md)**
  - Học: ANY.RUN, Hybrid Analysis, bản công khai
  - Làm: Đọc 3 báo cáo của 3 họ mã độc khác nhau
  - Xong khi: Tóm tắt mỗi cái 5 dòng
- [ ] **[Ngày 314. Thực hành: báo cáo mã độc](ngay/giai-doan-5a/ngay-314.md)**
  - Học: Đầu ra cho đội phòng thủ
  - Làm: Viết báo cáo 1 mẫu: hành vi, IOC, ATT&CK, luật YARA
  - Xong khi: Đồng đội dùng được ngay để chặn
- [ ] **[Ngày 315. Ôn tập và nghỉ](ngay/giai-doan-5a/ngay-315.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Vì sao không phân tích mã độc trên máy thật?
    2. Mẫu bị đóng gói thì nhận ra bằng cách nào?
    3. IOC nào trong báo cáo của bạn dễ bị thay nhất?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-46"></a>

## Tuần 46: Ứng phó sự cố, săn tìm, cloud

**Mục tiêu tuần:** Chủ động đi tìm và xử lý sự cố trên cả cloud.

- [ ] **[Ngày 316. Kế hoạch ứng phó](ngay/giai-doan-5a/ngay-316.md)**
  - Học: NIST SP 800-61, vai trò, liên lạc
  - Làm: Viết playbook cho ransomware và cho tài khoản email bị chiếm
  - Xong khi: Có mốc quyết định và người chịu trách nhiệm
- [ ] **[Ngày 317. Diễn tập trên giấy](ngay/giai-doan-5a/ngay-317.md)**
  - Học: Tabletop exercise
  - Làm: Tự chạy 1 kịch bản tabletop có sẵn của CISA với 1-2 người bạn
  - Xong khi: Ghi 5 điểm yếu của playbook
- [ ] **[Ngày 318. Săn tìm mối đe dọa](ngay/giai-doan-5a/ngay-318.md)**
  - Học: Giả thuyết, dữ liệu, kết luận
  - Làm: Lập 2 giả thuyết và săn trong lab của bạn
  - Xong khi: Ghi lại cả giả thuyết không tìm thấy gì
- [ ] **[Ngày 319. Log AWS](ngay/giai-doan-5a/ngay-319.md)**
  - Học: CloudTrail, GuardDuty, IAM
  - Làm: Làm flaws.cloud để hiểu lỗi cấu hình, rồi đọc log CloudTrail mẫu
  - Xong khi: Chỉ ra được sự kiện bất thường
- [ ] **[Ngày 320. Log Microsoft 365 và Entra ID](ngay/giai-doan-5a/ngay-320.md)**
  - Học: Đăng nhập, quy tắc hộp thư, OAuth app độc
  - Làm: Đọc tài liệu và mẫu log về chiếm email doanh nghiệp (BEC)
  - Xong khi: Viết được 5 điều cần kiểm tra khi nghi bị BEC
- [ ] **[Ngày 321. Thực hành: sự cố mô phỏng](ngay/giai-doan-5a/ngay-321.md)**
  - Học: Từ phát hiện đến bài học
  - Làm: Nhờ bạn bè (hoặc dùng script Atomic ngẫu nhiên) tạo sự cố trong lab mà bạn không biết trước, rồi xử lý
  - Xong khi: Báo cáo sự cố hoàn chỉnh, có phần rút kinh nghiệm
- [ ] **[Ngày 322. Ôn tập và nghỉ](ngay/giai-doan-5a/ngay-322.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Săn tìm khác giám sát thế nào?
    2. Khi nào thông báo cho lãnh đạo, khi nào cho cơ quan chức năng?
    3. Khóa AWS bị lộ: 5 việc đầu tiên?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-47"></a>

## Tuần 47: Tự động hóa, AI và dự án tổng kết

**Mục tiêu tuần:** Có một dự án khiến nhà tuyển dụng muốn hỏi thêm.

- [ ] **[Ngày 323. SOAR tại nhà](ngay/giai-doan-5a/ngay-323.md)**
  - Học: Shuffle hoặc n8n
  - Làm: Dựng luồng: cảnh báo Wazuh, tra IOC, gửi thông báo kèm kết quả
  - Xong khi: Chạy tự động từ đầu đến cuối
- [ ] **[Ngày 324. AI hỗ trợ phân loại](ngay/giai-doan-5a/ngay-324.md)**
  - Học: Tóm tắt cảnh báo, giới hạn, prompt injection trong log
  - Làm: Thêm bước tóm tắt bằng LLM với dữ liệu giả; thử chèn chỉ dẫn vào log
  - Xong khi: Có người duyệt trước mọi hành động chặn, ghi lại lỗi AI mắc
- [ ] **[Ngày 325. Đo chất lượng](ngay/giai-doan-5a/ngay-325.md)**
  - Học: Tỷ lệ đúng, thời gian tiết kiệm
  - Làm: So 20 cảnh báo: bạn phân loại và AI phân loại
  - Xong khi: Bảng so sánh trung thực, kể cả khi AI sai
- [ ] **[Ngày 326. Hoàn thiện dự án](ngay/giai-doan-5a/ngay-326.md)**
  - Học: Đóng gói
  - Làm: Nối: lab SIEM, luật, SOAR, báo cáo sự cố thành một câu chuyện
  - Xong khi: README có sơ đồ và ảnh chụp
- [ ] **[Ngày 327. Trình bày](ngay/giai-doan-5a/ngay-327.md)**
  - Học: Nói cho người khác hiểu
  - Làm: Quay video 5 phút giới thiệu dự án
  - Xong khi: Người không chuyên hiểu được mục đích
- [ ] **[Ngày 328. Bài kiểm tra nhánh A](ngay/giai-doan-5a/ngay-328.md)**
  - Học: Tính giờ như thi thật
  - Làm: 4 giờ: 1 bài CyberDefenders mức trung bình, viết báo cáo đầy đủ
  - Xong khi: Tìm đúng từ 80% câu trả lời
- [ ] **[Ngày 329. Ôn tập và nghỉ](ngay/giai-doan-5a/ngay-329.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Hành động nào không bao giờ để tự động?
    2. AI sai ở loại cảnh báo nào?
    3. Kể dự án của bạn trong 60 giây
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.
