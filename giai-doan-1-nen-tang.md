# Giai đoạn 1: Nền tảng máy tính, Linux, mạng, web, Python

Chưa học "hack" vội. Mọi kỹ thuật tấn công và phòng thủ về sau đều dựa trên phần này. Nếu phần nào bạn đã học ở trường thì vẫn làm mục "Xong khi"; đạt ngay thì sang ngày kế tiếp.

[Về trang chính](README.md)

Bấm vào tên ngày để mở trang hướng dẫn riêng của ngày đó. File này là bảng tiến độ: học xong ngày nào thì tích ngày đó.

## Các tuần trong giai đoạn này

| Tuần | Ngày | Chủ đề |
|---|---|---|
| [1](#tuan-1) | 1-7 | Làm quen ngành và dựng phòng lab |
| [2](#tuan-2) | 8-14 | Hệ điều hành và dòng lệnh |
| [3](#tuan-3) | 15-21 | Linux phần 1: file, quyền, người dùng |
| [4](#tuan-4) | 22-28 | Linux phần 2: dịch vụ, log, shell script |
| [5](#tuan-5) | 29-35 | Mạng phần 1: mô hình và địa chỉ |
| [6](#tuan-6) | 36-42 | Mạng phần 2: giao thức |
| [7](#tuan-7) | 43-49 | Mạng phần 3: bắt và đọc gói tin |
| [8](#tuan-8) | 50-56 | Web hoạt động thế nào |
| [9](#tuan-9) | 57-63 | Dữ liệu, mã hóa ký tự, JavaScript và SQL |
| [10](#tuan-10) | 64-70 | Windows và Active Directory |
| [11](#tuan-11) | 71-77 | Python cho an ninh mạng |
| [12](#tuan-12) | 78-84 | Mật mã và tổng kết giai đoạn 1 |

<a id="tuan-1"></a>

## Tuần 1: Làm quen ngành và dựng phòng lab

**Mục tiêu tuần:** Biết ngành có những việc gì, ranh giới pháp luật ở đâu, và có máy ảo để thực hành an toàn.

- [ ] **[Ngày 1. Ngành an ninh mạng làm gì](ngay/giai-doan-1/ngay-001.md)**
  - Học: Đội đỏ (tấn công thử), đội xanh (phòng thủ), GRC (chính sách, rủi ro), AppSec (bảo mật ứng dụng); khác nhau giữa SOC analyst, pentester, security engineer
  - Làm: Tạo tài khoản, rồi làm TryHackMe: Offensive Security Intro; Defensive Security Intro; Careers in Cyber
  - Xong khi: Viết 5 dòng bằng lời của bạn: mỗi nghề một ngày làm gì, sản phẩm giao ra là gì
- [ ] **[Ngày 2. Pháp luật và an toàn cá nhân](ngay/giai-doan-1/ngay-002.md)**
  - Học: Đọc hết [phap-luat.md](phap-luat.md); khái niệm "được phép bằng văn bản", phạm vi (scope), tiết lộ lỗ hổng có trách nhiệm
  - Làm: Cài trình quản lý mật khẩu (Bitwarden hoặc KeePassXC), bật xác thực 2 lớp cho email và GitHub, lưu mã dự phòng
  - Xong khi: Nêu được 3 việc tuyệt đối không làm và 3 nơi được phép thực hành
- [ ] **[Ngày 3. Bên trong một máy tính](ngay/giai-doan-1/ngay-003.md)**
  - Học: CPU, RAM, ổ đĩa, firmware/BIOS/UEFI, quá trình khởi động; máy chủ, máy trạm, thiết bị nhúng
  - Làm: TryHackMe: Inside a Computer System; Computer Types
  - Xong khi: Vẽ được các bước từ lúc bấm nguồn tới lúc hiện màn hình đăng nhập
- [ ] **[Ngày 4. Client-server, ảo hóa, cloud](ngay/giai-doan-1/ngay-004.md)**
  - Học: Mô hình client-server; hypervisor loại 1 và loại 2; IaaS, PaaS, SaaS
  - Làm: TryHackMe: Client-Server Basics; Virtualisation Basics; Cloud Computing Fundamentals
  - Xong khi: Giải thích được vì sao phân tích mã độc phải làm trong máy ảo
- [ ] **[Ngày 5. Cài máy ảo](ngay/giai-doan-1/ngay-005.md)**
  - Học: VirtualBox hoặc VMware Workstation; các kiểu mạng NAT, Bridged, Host-only; snapshot là gì
  - Làm: Cài Ubuntu và Kali. Đặt mạng Host-only cho máy sẽ chứa ứng dụng có lỗ hổng. Tạo snapshot "sạch" cho mỗi máy
  - Xong khi: Khôi phục được một máy ảo về snapshot sạch
- [ ] **[Ngày 6. Thực hành tổng hợp: phòng lab số 1](ngay/giai-doan-1/ngay-006.md)**
  - Học: Ghép lại kiến thức cả tuần
  - Làm: Vẽ sơ đồ lab (máy, IP, kiểu mạng), ping giữa hai máy ảo, viết `lab.md` mô tả cách dựng lại từ đầu
  - Xong khi: Người khác đọc `lab.md` dựng lại được
- [ ] **[Ngày 7. Ôn tập và nghỉ](ngay/giai-doan-1/ngay-007.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. NAT và Host-only khác nhau thế nào? Khi nào dùng cái nào?
    2. Pentester khác tội phạm mạng ở điểm nào về mặt pháp lý?
    3. Vì sao cần snapshot trước khi thử một công cụ lạ?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-2"></a>

## Tuần 2: Hệ điều hành và dòng lệnh

**Mục tiêu tuần:** Dùng được dòng lệnh Windows và Linux ở mức cơ bản mà không cần chuột.

- [ ] **[Ngày 8. Hệ điều hành làm nhiệm vụ gì](ngay/giai-doan-1/ngay-008.md)**
  - Học: Kernel, tiến trình, bộ nhớ, driver, user mode và kernel mode, system call
  - Làm: TryHackMe: Operating Systems: Introduction
  - Xong khi: Giải thích được chuyện gì xảy ra khi bấm đúp một file .exe
- [ ] **[Ngày 9. Windows cơ bản](ngay/giai-doan-1/ngay-009.md)**
  - Học: NTFS, Registry, dịch vụ, Task Manager, UAC, tài khoản cục bộ và quyền Administrator
  - Làm: TryHackMe: Windows Basics
  - Xong khi: Tìm được một dịch vụ đang chạy, file thực thi và tài khoản chạy nó
- [ ] **[Ngày 10. Dòng lệnh Linux cơ bản](ngay/giai-doan-1/ngay-010.md)**
  - Học: `pwd ls cd cat less cp mv rm mkdir find man`, đường dẫn tuyệt đối và tương đối
  - Làm: TryHackMe: Linux CLI Basics
  - Xong khi: Tạo, di chuyển, tìm, xóa file mà không mở trình quản lý file
- [ ] **[Ngày 11. Dòng lệnh Windows cơ bản](ngay/giai-doan-1/ngay-011.md)**
  - Học: `dir cd type copy tasklist netstat ipconfig whoami systeminfo`
  - Làm: TryHackMe: Windows CLI Basics; Windows Command Line
  - Xong khi: Lập bảng 15 lệnh Windows và lệnh Linux tương đương
- [ ] **[Ngày 12. Bảo mật hệ điều hành](ngay/giai-doan-1/ngay-012.md)**
  - Học: Nguyên tắc quyền tối thiểu, cập nhật bản vá, mật khẩu yếu, phân quyền file
  - Làm: TryHackMe: Operating System Security
  - Xong khi: Liệt kê 5 việc làm cứng (harden) máy bạn đang dùng và làm ít nhất 2 việc
- [ ] **[Ngày 13. Thực hành: Bandit 0 đến 5](ngay/giai-doan-1/ngay-013.md)**
  - Học: SSH là gì, cách đọc đề Bandit
  - Làm: OverTheWire Bandit level 0-5. Ghi lệnh đã dùng và lý do, không ghi mật khẩu của từng level lên repo công khai
  - Xong khi: Qua level 5 và giải thích được từng lệnh
- [ ] **[Ngày 14. Ôn tập và nghỉ](ngay/giai-doan-1/ngay-014.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Tiến trình khác dịch vụ ở điểm nào?
    2. Vì sao không nên dùng tài khoản Administrator hằng ngày?
    3. `find` khác `ls -R` thế nào?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-3"></a>

## Tuần 3: Linux phần 1: file, quyền, người dùng

**Mục tiêu tuần:** Đọc và sửa được quyền file, hiểu vì sao phân quyền sai dẫn tới bị chiếm máy.

- [ ] **[Ngày 15. Linux Fundamentals 1](ngay/giai-doan-1/ngay-015.md)**
  - Học: Cấu trúc thư mục `/etc /var /home /tmp /opt`, chuyển hướng `>` `>>`, nối lệnh bằng ống `|`
  - Làm: TryHackMe: Linux Fundamentals Part 1
  - Xong khi: Giải thích được `cat a.txt | grep x > b.txt`
- [ ] **[Ngày 16. Linux Fundamentals 2](ngay/giai-doan-1/ngay-016.md)**
  - Học: Cờ lệnh, SSH, quyền `rwx`, `chmod`, `chown`
  - Làm: TryHackMe: Linux Fundamentals Part 2
  - Xong khi: Đổi qua lại được giữa `rwxr-x---` và `750`
- [ ] **[Ngày 17. Linux Fundamentals 3](ngay/giai-doan-1/ngay-017.md)**
  - Học: Trình soạn thảo `nano`/`vim`, tải file, tiến trình, cron, gói phần mềm, log
  - Làm: TryHackMe: Linux Fundamentals Part 3
  - Xong khi: Tạo được một cron job ghi giờ vào file mỗi phút
- [ ] **[Ngày 18. Người dùng và nhóm](ngay/giai-doan-1/ngay-018.md)**
  - Học: `/etc/passwd`, `/etc/shadow`, `useradd`, `usermod`, `sudo`, `visudo`
  - Làm: Tạo 3 người dùng, 2 nhóm; cho một người chỉ được `sudo` đúng một lệnh
  - Xong khi: Kiểm chứng được người đó không chạy được lệnh khác
- [ ] **[Ngày 19. Quyền đặc biệt](ngay/giai-doan-1/ngay-019.md)**
  - Học: SUID, SGID, sticky bit, umask, ACL
  - Làm: Tìm mọi file SUID bằng `find / -perm -4000 2>/dev/null`; tra xem vì sao từng file cần SUID
  - Xong khi: Giải thích được vì sao `passwd` có SUID và vì sao SUID trên `vim` là nguy hiểm
- [ ] **[Ngày 20. Thực hành: Bandit 6 đến 12](ngay/giai-doan-1/ngay-020.md)**
  - Học: Tìm file theo thuộc tính, `sort`, `uniq`, `strings`, `base64`, `tar`, `gzip`
  - Làm: Bandit level 6-12
  - Xong khi: Qua level 12, có ghi chép cách nghĩ cho từng level
- [ ] **[Ngày 21. Ôn tập và nghỉ](ngay/giai-doan-1/ngay-021.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. `/etc/shadow` chứa gì và vì sao người thường không đọc được?
    2. Quyền `x` trên thư mục có nghĩa gì?
    3. Khi nào dùng `sudo`, khi nào dùng `su`?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-4"></a>

## Tuần 4: Linux phần 2: dịch vụ, log, shell script

**Mục tiêu tuần:** Quản trị được một máy chủ Linux nhỏ và đọc được log của nó.

- [ ] **[Ngày 22. Tiến trình và systemd](ngay/giai-doan-1/ngay-022.md)**
  - Học: `ps top kill`, `systemctl`, unit file, tín hiệu
  - Làm: Viết một service systemd chạy script của bạn, tự khởi động cùng máy
  - Xong khi: Service tự chạy lại sau khi reboot
- [ ] **[Ngày 23. Log trên Linux](ngay/giai-doan-1/ngay-023.md)**
  - Học: `journalctl`, `/var/log/auth.log`, `syslog`, mức độ log
  - Làm: Cố ý đăng nhập SSH sai 5 lần rồi tìm đúng 5 dòng đó trong log
  - Xong khi: Chỉ ra được IP, tài khoản và thời gian từ log
- [ ] **[Ngày 24. Xử lý văn bản](ngay/giai-doan-1/ngay-024.md)**
  - Học: `grep -E`, `cut`, `sort | uniq -c`, `sed`, `awk`, biểu thức chính quy
  - Làm: Từ một file access log mẫu, lấy ra 10 IP truy cập nhiều nhất bằng một dòng lệnh
  - Xong khi: Tự viết lại được dòng lệnh đó mà không xem ghi chú
- [ ] **[Ngày 25. SSH đúng cách](ngay/giai-doan-1/ngay-025.md)**
  - Học: Khóa công khai và khóa riêng, `ssh-keygen`, `authorized_keys`, `sshd_config`
  - Làm: Bật đăng nhập bằng khóa, tắt đăng nhập bằng mật khẩu và đăng nhập root trên máy ảo
  - Xong khi: Đăng nhập bằng mật khẩu bị từ chối, bằng khóa thì được
- [ ] **[Ngày 26. Bash script](ngay/giai-doan-1/ngay-026.md)**
  - Học: Biến, `if`, `for`, `while`, mã thoát, `$1`
  - Làm: TryHackMe: Linux Shells. Viết `check.sh` in dung lượng đĩa, dịch vụ lỗi, 5 lần đăng nhập gần nhất
  - Xong khi: Script chạy không lỗi trên máy ảo mới
- [ ] **[Ngày 27. Thực hành: Bandit 13 đến 20](ngay/giai-doan-1/ngay-027.md)**
  - Học: Khóa SSH, `nc`, `openssl s_client`, `nmap` cơ bản, SUID
  - Làm: Bandit level 13-20
  - Xong khi: Qua level 20. Đây là mốc đáng ghi vào nhật ký
- [ ] **[Ngày 28. Ôn tập và nghỉ](ngay/giai-doan-1/ngay-028.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Đăng nhập SSH sai được ghi ở đâu?
    2. Vì sao khóa SSH an toàn hơn mật khẩu?
    3. `awk '{print $1}'` làm gì với một dòng log?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-5"></a>

## Tuần 5: Mạng phần 1: mô hình và địa chỉ

**Mục tiêu tuần:** Hiểu một gói tin đi từ máy bạn ra Internet qua những gì.

- [ ] **[Ngày 29. Mạng là gì](ngay/giai-doan-1/ngay-029.md)**
  - Học: LAN, WAN, địa chỉ IP, địa chỉ MAC, `ping`
  - Làm: TryHackMe: What is Networking?; Intro to LAN
  - Xong khi: Phân biệt được IP và MAC, cho ví dụ thật từ máy mình
- [ ] **[Ngày 30. Mô hình OSI và TCP/IP](ngay/giai-doan-1/ngay-030.md)**
  - Học: 7 tầng OSI, 4 tầng TCP/IP, đóng gói dữ liệu
  - Làm: TryHackMe: OSI Model
  - Xong khi: Xếp đúng tầng cho HTTP, TCP, IP, ARP, Ethernet, TLS
- [ ] **[Ngày 31. Gói tin và khung](ngay/giai-doan-1/ngay-031.md)**
  - Học: TCP bắt tay 3 bước, cờ SYN/ACK/FIN/RST, UDP, cổng (port)
  - Làm: TryHackMe: Packets & Frames
  - Xong khi: Vẽ được bắt tay 3 bước kèm số sequence
- [ ] **[Ngày 32. Mở rộng mạng](ngay/giai-doan-1/ngay-032.md)**
  - Học: Router, switch, VLAN, NAT, port forwarding, tường lửa, VPN
  - Làm: TryHackMe: Extending Your Network
  - Xong khi: Giải thích được vì sao máy ngoài Internet không vào thẳng được laptop của bạn
- [ ] **[Ngày 33. Chia mạng con](ngay/giai-doan-1/ngay-033.md)**
  - Học: CIDR, subnet mask, địa chỉ mạng, broadcast, dải IP riêng
  - Làm: Làm 20 bài chia subnet bằng tay, rồi kiểm tra bằng `ipcalc`
  - Xong khi: Tính `192.168.10.77/27` thuộc mạng nào trong dưới 1 phút
- [ ] **[Ngày 34. Thực hành: sơ đồ mạng nhà mình](ngay/giai-doan-1/ngay-034.md)**
  - Học: Ghép kiến thức cả tuần
  - Làm: Dùng `ip a`, `ip route`, `arp -a`, `traceroute` để vẽ sơ đồ mạng nhà: thiết bị của bạn, gateway, DNS
  - Xong khi: Sơ đồ có IP, mask, gateway đúng. Che IP công cộng trước khi đẩy lên repo
- [ ] **[Ngày 35. Ôn tập và nghỉ](ngay/giai-doan-1/ngay-035.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Switch và router làm việc ở tầng nào?
    2. Vì sao TCP cần bắt tay 3 bước còn UDP thì không?
    3. /26 có bao nhiêu máy dùng được?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-6"></a>

## Tuần 6: Mạng phần 2: giao thức

**Mục tiêu tuần:** Nắm các giao thức sẽ gặp hằng ngày trong log và gói tin.

- [ ] **[Ngày 36. Khái niệm mạng, ôn sâu](ngay/giai-doan-1/ngay-036.md)**
  - Học: Đóng gói, telnet thử giao thức bằng tay
  - Làm: TryHackMe: Networking Concepts
  - Xong khi: Gửi được một request HTTP bằng tay qua `telnet` hoặc `nc`
- [ ] **[Ngày 37. DHCP, ARP, ICMP, định tuyến](ngay/giai-doan-1/ngay-037.md)**
  - Học: Bốn bước DHCP, bảng ARP, TTL, các giao thức định tuyến
  - Làm: TryHackMe: Networking Essentials
  - Xong khi: Kể được 4 bước DHCP và rủi ro khi có DHCP server giả
- [ ] **[Ngày 38. Giao thức cốt lõi](ngay/giai-doan-1/ngay-038.md)**
  - Học: DNS, HTTP, FTP, SMTP, POP3, IMAP và cổng của chúng
  - Làm: TryHackMe: Networking Core Protocols
  - Xong khi: Nhớ được cổng của 15 giao thức phổ biến
- [ ] **[Ngày 39. Giao thức an toàn](ngay/giai-doan-1/ngay-039.md)**
  - Học: TLS, HTTPS, SSH, SFTP, VPN
  - Làm: TryHackMe: Networking Secure Protocols
  - Xong khi: Chỉ ra được cái gì còn lộ khi dùng HTTPS (ví dụ tên miền trong SNI)
- [ ] **[Ngày 40. DNS kỹ hơn](ngay/giai-doan-1/ngay-040.md)**
  - Học: Bản ghi A, AAAA, CNAME, MX, TXT, NS; phân giải đệ quy
  - Làm: TryHackMe: DNS in Detail. Dùng `dig +trace` cho một tên miền
  - Xong khi: Đọc được bản ghi MX và SPF của một tên miền
- [ ] **[Ngày 41. Thực hành: máy chủ dịch vụ](ngay/giai-doan-1/ngay-041.md)**
  - Học: Tự dựng để hiểu dịch vụ
  - Làm: Trên Ubuntu cài nginx, OpenSSH, dnsmasq trong mạng lab; bật `ufw`, chỉ mở cổng cần thiết
  - Xong khi: Máy ảo kia chỉ thấy đúng các cổng bạn cho phép
- [ ] **[Ngày 42. Ôn tập và nghỉ](ngay/giai-doan-1/ngay-042.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. DNS dùng UDP hay TCP? Khi nào đổi?
    2. ARP không có xác thực, hậu quả là gì?
    3. HTTPS bảo vệ được gì và không bảo vệ được gì?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-7"></a>

## Tuần 7: Mạng phần 3: bắt và đọc gói tin

**Mục tiêu tuần:** Nhìn vào một file pcap và kể lại được chuyện đã xảy ra.

- [ ] **[Ngày 43. Wireshark cơ bản](ngay/giai-doan-1/ngay-043.md)**
  - Học: Giao diện, display filter, follow stream
  - Làm: TryHackMe: Wireshark: The Basics
  - Xong khi: Lọc được riêng lưu lượng DNS và HTTP
- [ ] **[Ngày 44. Tcpdump](ngay/giai-doan-1/ngay-044.md)**
  - Học: Bộ lọc BPF, ghi và đọc pcap
  - Làm: TryHackMe: Tcpdump: The Basics
  - Xong khi: Bắt 100 gói tới cổng 53 và lưu ra file
- [ ] **[Ngày 45. Nmap cơ bản](ngay/giai-doan-1/ngay-045.md)**
  - Học: Quét cổng TCP/UDP, phát hiện dịch vụ; vì sao quét máy người khác khi chưa xin phép là rủi ro pháp lý
  - Làm: TryHackMe: Nmap: The Basics. Chỉ quét máy ảo của bạn
  - Xong khi: Đọc được khác nhau giữa open, closed, filtered
- [ ] **[Ngày 46. Nhìn cuộc quét từ phía phòng thủ](ngay/giai-doan-1/ngay-046.md)**
  - Học: Dấu vết của SYN scan trong gói tin
  - Làm: Kali quét Ubuntu trong lab, đồng thời bắt gói bằng tcpdump trên Ubuntu
  - Xong khi: Chỉ ra được trong Wireshark đâu là quét, vì sao biết
- [ ] **[Ngày 47. Tường lửa](ngay/giai-doan-1/ngay-047.md)**
  - Học: Lọc theo trạng thái (stateful), luật vào/ra, `iptables`/`nftables`/`ufw`
  - Làm: TryHackMe: Firewall Fundamentals
  - Xong khi: Viết được 5 luật cho một máy chủ web
- [ ] **[Ngày 48. Thực hành: phân tích pcap](ngay/giai-doan-1/ngay-048.md)**
  - Học: Kết hợp mọi thứ về mạng
  - Làm: Tải pcap mẫu từ trang Sample Captures của Wireshark; trả lời ai nói chuyện với ai, giao thức gì, có gì bất thường
  - Xong khi: Viết báo cáo 1 trang có ảnh chụp bộ lọc
- [ ] **[Ngày 49. Ôn tập và nghỉ](ngay/giai-doan-1/ngay-049.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Làm sao nhận ra quét cổng trong Wireshark?
    2. filtered khác closed ở điểm nào?
    3. Bộ lọc nào chỉ hiện gói SYN không có ACK?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-8"></a>

## Tuần 8: Web hoạt động thế nào

**Mục tiêu tuần:** Hiểu trọn đường đi của một request, vì đa số lỗ hổng web nằm trong đó.

- [ ] **[Ngày 50. HTTP chi tiết](ngay/giai-doan-1/ngay-050.md)**
  - Học: Phương thức, mã trạng thái, header, cookie
  - Làm: TryHackMe: HTTP in Detail
  - Xong khi: Giải thích được 200, 301, 302, 401, 403, 404, 500
- [ ] **[Ngày 51. Website hoạt động ra sao](ngay/giai-doan-1/ngay-051.md)**
  - Học: Frontend, backend, HTML/JS, lộ dữ liệu trong mã nguồn
  - Làm: TryHackMe: How Websites Work; Putting it all together
  - Xong khi: Kể được đầy đủ từ lúc gõ URL tới lúc trang hiện ra
- [ ] **[Ngày 52. Cookie, session, token](ngay/giai-doan-1/ngay-052.md)**
  - Học: Thuộc tính `HttpOnly`, `Secure`, `SameSite`; session phía server; JWT
  - Làm: Mở DevTools, xem cookie của một trang bạn có tài khoản và ghi ý nghĩa từng thuộc tính
  - Xong khi: Giải thích được vì sao mất cookie phiên là mất tài khoản
- [ ] **[Ngày 53. Chơi với HTTP bằng curl](ngay/giai-doan-1/ngay-053.md)**
  - Học: `curl -v -X -H -d -b -c`
  - Làm: Tự viết 10 lệnh `curl` gọi API công khai hoặc web của bạn: GET, POST JSON, gửi cookie
  - Xong khi: Đăng nhập vào web của bạn chỉ bằng `curl`
- [ ] **[Ngày 54. Same-origin policy](ngay/giai-doan-1/ngay-054.md)**
  - Học: Origin là gì, CORS, vì sao trình duyệt chặn
  - Làm: Tạo 2 trang ở 2 cổng khác nhau trên localhost, thử đọc dữ liệu chéo
  - Xong khi: Giải thích được lỗi CORS bạn nhìn thấy
- [ ] **[Ngày 55. Thực hành: web đăng nhập nhỏ](ngay/giai-doan-1/ngay-055.md)**
  - Học: Ráp frontend, backend, CSDL
  - Làm: Viết app đăng ký/đăng nhập (Node hoặc Flask) có session và mật khẩu băm bằng bcrypt hoặc argon2
  - Xong khi: App chạy được. Giữ lại, giai đoạn 3 sẽ dùng để tự tìm lỗi
- [ ] **[Ngày 56. Ôn tập và nghỉ](ngay/giai-doan-1/ngay-056.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. 401 khác 403 thế nào?
    2. `HttpOnly` chặn được kiểu tấn công nào?
    3. Vì sao không lưu mật khẩu dạng rõ, và vì sao cũng không dùng MD5?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-9"></a>

## Tuần 9: Dữ liệu, mã hóa ký tự, JavaScript và SQL

**Mục tiêu tuần:** Đọc được dữ liệu ở mọi dạng và hiểu ngôn ngữ của trình duyệt, CSDL.

- [ ] **[Ngày 57. Biểu diễn dữ liệu](ngay/giai-doan-1/ngay-057.md)**
  - Học: Nhị phân, hex, ASCII, Unicode, endianness
  - Làm: TryHackMe: Data Representation
  - Xong khi: Đổi qua lại thập phân, nhị phân, hex không cần máy tính
- [ ] **[Ngày 58. Mã hóa ký tự](ngay/giai-doan-1/ngay-058.md)**
  - Học: Base64, URL encoding, HTML entity; khác nhau giữa encode, encrypt, hash
  - Làm: TryHackMe: Data Encoding
  - Xong khi: Nhìn chuỗi đoán được là Base64, hex hay hash
- [ ] **[Ngày 59. JavaScript cho bảo mật](ngay/giai-doan-1/ngay-059.md)**
  - Học: Biến, hàm, DOM, sự kiện, console
  - Làm: TryHackMe: JavaScript: Simple Demo; JavaScript Essentials
  - Xong khi: Sửa được giá trị một trường ẩn bằng console và hiểu vì sao server phải kiểm tra lại
- [ ] **[Ngày 60. SQL căn bản](ngay/giai-doan-1/ngay-060.md)**
  - Học: `SELECT`, `WHERE`, `UNION`, `ORDER BY`, comment trong SQL
  - Làm: TryHackMe: Database SQL Basics; SQL Fundamentals
  - Xong khi: Viết được câu `UNION` ghép 2 bảng khác nhau
- [ ] **[Ngày 61. Truy vấn an toàn](ngay/giai-doan-1/ngay-061.md)**
  - Học: Nối chuỗi và truy vấn tham số hóa (prepared statement)
  - Làm: Trong app tuần 8, viết 2 phiên bản truy vấn đăng nhập: nối chuỗi và tham số hóa
  - Xong khi: Giải thích được vì sao bản tham số hóa an toàn
- [ ] **[Ngày 62. Thực hành: tra dữ liệu](ngay/giai-doan-1/ngay-062.md)**
  - Học: Áp dụng SQL vào việc điều tra
  - Làm: Tạo bảng log đăng nhập giả 200 dòng, viết truy vấn tìm: tài khoản bị thử sai nhiều nhất, đăng nhập lúc nửa đêm, một IP thử nhiều tài khoản
  - Xong khi: 3 truy vấn chạy đúng, có giải thích
- [ ] **[Ngày 63. Ôn tập và nghỉ](ngay/giai-doan-1/ngay-063.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Base64 có phải mã hóa bảo mật không?
    2. `UNION` cần 2 điều kiện gì giữa hai câu SELECT?
    3. Kiểm tra dữ liệu ở frontend có đủ không? Vì sao?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-10"></a>

## Tuần 10: Windows và Active Directory

**Mục tiêu tuần:** Đa số doanh nghiệp chạy Windows và AD, nên cả tấn công lẫn phòng thủ đều xoay quanh nó.

- [ ] **[Ngày 64. Windows Fundamentals 1](ngay/giai-doan-1/ngay-064.md)**
  - Học: NTFS, quyền file, tài khoản, UAC
  - Làm: TryHackMe: Windows Fundamentals 1
  - Xong khi: Đọc được bảng quyền của một thư mục
- [ ] **[Ngày 65. Windows Fundamentals 2](ngay/giai-doan-1/ngay-065.md)**
  - Học: MSConfig, Computer Management, Event Viewer, Registry Editor
  - Làm: TryHackMe: Windows Fundamentals 2
  - Xong khi: Mở được Event Viewer và lọc sự kiện 4624, 4625
- [ ] **[Ngày 66. Windows Fundamentals 3](ngay/giai-doan-1/ngay-066.md)**
  - Học: Windows Update, Defender, Firewall, BitLocker, VSS
  - Làm: TryHackMe: Windows Fundamentals 3
  - Xong khi: Nói được mỗi thành phần chống lại nguy cơ nào
- [ ] **[Ngày 67. PowerShell](ngay/giai-doan-1/ngay-067.md)**
  - Học: Cmdlet, đối tượng, pipeline, `Get-Process`, `Get-Service`, `Get-WinEvent`
  - Làm: TryHackMe: Windows PowerShell
  - Xong khi: Lấy 20 sự kiện đăng nhập gần nhất bằng `Get-WinEvent`
- [ ] **[Ngày 68. Active Directory](ngay/giai-doan-1/ngay-068.md)**
  - Học: Domain, forest, OU, GPO, Kerberos và NTLM ở mức khái niệm
  - Làm: TryHackMe: Active Directory Basics
  - Xong khi: Vẽ được các bước Kerberos cấp vé ở mức đơn giản
- [ ] **[Ngày 69. Thực hành: domain đầu tiên](ngay/giai-doan-1/ngay-069.md)**
  - Học: Dựng AD thật để hiểu
  - Làm: Cài Windows Server bản dùng thử (evaluation) và một máy Windows; tạo domain, 5 người dùng, 1 GPO
  - Xong khi: Máy trạm đăng nhập được bằng tài khoản domain. Máy yếu thì dùng lại room AD và viết sơ đồ
- [ ] **[Ngày 70. Ôn tập và nghỉ](ngay/giai-doan-1/ngay-070.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Event ID 4624 và 4625 nghĩa là gì?
    2. GPO dùng để làm gì?
    3. Vì sao Domain Controller là mục tiêu số một?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-11"></a>

## Tuần 11: Python cho an ninh mạng

**Mục tiêu tuần:** Tự viết công cụ nhỏ thay vì chỉ biết bấm công cụ có sẵn.

- [ ] **[Ngày 71. Python căn bản](ngay/giai-doan-1/ngay-071.md)**
  - Học: Biến, danh sách, dict, vòng lặp, hàm
  - Làm: TryHackMe: Python: Simple Demo; Python: Core Concepts
  - Xong khi: Viết hàm đếm số lần xuất hiện của mỗi IP trong một danh sách
- [ ] **[Ngày 72. File và biểu thức chính quy](ngay/giai-doan-1/ngay-072.md)**
  - Học: `open`, `re`, `csv`, `json`, `argparse`
  - Làm: Viết `logparser.py` đọc `auth.log`, in ra IP đăng nhập sai nhiều nhất
  - Xong khi: Chạy được với `--file` và `--top`
- [ ] **[Ngày 73. Socket](ngay/giai-doan-1/ngay-073.md)**
  - Học: TCP client/server, timeout
  - Làm: Viết script kiểm tra danh sách cổng trên máy ảo của bạn, so với kết quả Nmap
  - Xong khi: Kết quả khớp Nmap
- [ ] **[Ngày 74. HTTP bằng Python](ngay/giai-doan-1/ngay-074.md)**
  - Học: `requests`, session, header
  - Làm: Viết script đăng nhập app tuần 8 và kiểm tra các header bảo mật còn thiếu
  - Xong khi: In ra được danh sách header thiếu
- [ ] **[Ngày 75. Tổ chức công cụ](ngay/giai-doan-1/ngay-075.md)**
  - Học: Tách hàm, xử lý lỗi, README, môi trường ảo
  - Làm: TryHackMe: Python: Building Scripts
  - Xong khi: Công cụ có `README`, `requirements.txt`, hướng dẫn chạy
- [ ] **[Ngày 76. Thực hành: công cụ đầu tiên](ngay/giai-doan-1/ngay-076.md)**
  - Học: Đóng gói và công bố
  - Làm: Đưa `logparser.py` lên GitHub kèm log mẫu do bạn tự tạo, thêm phát hiện: trên 5 lần sai trong 1 phút
  - Xong khi: Người khác clone về chạy được ngay
- [ ] **[Ngày 77. Ôn tập và nghỉ](ngay/giai-doan-1/ngay-077.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Khi nào cần `timeout` cho socket?
    2. Dùng AI viết script thì bạn kiểm tra bằng cách nào?
    3. Vì sao không được đẩy mật khẩu, API key lên GitHub?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.

<a id="tuan-12"></a>

## Tuần 12: Mật mã và tổng kết giai đoạn 1

**Mục tiêu tuần:** Dùng đúng mã hóa, băm, chữ ký số và kiểm tra lại toàn bộ nền tảng.

- [ ] **[Ngày 78. CIA và khái niệm mật mã](ngay/giai-doan-1/ngay-078.md)**
  - Học: Bí mật, toàn vẹn, sẵn sàng; mã đối xứng và bất đối xứng
  - Làm: TryHackMe: The CIA Triad; Cryptography Concepts; Cryptography Basics
  - Xong khi: Mỗi chữ trong CIA cho một ví dụ sự cố thật
- [ ] **[Ngày 79. Mã khóa công khai](ngay/giai-doan-1/ngay-079.md)**
  - Học: RSA, Diffie-Hellman, chữ ký số, chứng chỉ, PKI
  - Làm: TryHackMe: Public Key Cryptography Basics
  - Xong khi: Giải thích được trình duyệt tin một chứng chỉ HTTPS bằng cách nào
- [ ] **[Ngày 80. Hàm băm](ngay/giai-doan-1/ngay-080.md)**
  - Học: MD5, SHA-256, salt, bcrypt, argon2
  - Làm: TryHackMe: Hashing Basics
  - Xong khi: Giải thích được salt chặn cái gì
- [ ] **[Ngày 81. Mật khẩu yếu trông ra sao](ngay/giai-doan-1/ngay-081.md)**
  - Học: Tấn công từ điển và vét cạn trên hash
  - Làm: TryHackMe: John the Ripper: The Basics. Chỉ dùng hash do bạn tạo hoặc của room
  - Xong khi: So sánh thời gian phá MD5 và bcrypt với cùng một mật khẩu yếu
- [ ] **[Ngày 82. Hai góc nhìn](ngay/giai-doan-1/ngay-082.md)**
  - Học: Tư duy tấn công và phòng thủ trên cùng một hệ thống
  - Làm: TryHackMe: Become a Hacker; Become a Defender
  - Xong khi: Viết ra bạn thấy hứng thú phía nào hơn và vì sao
- [ ] **[Ngày 83. Bài kiểm tra giai đoạn 1](ngay/giai-doan-1/ngay-083.md)**
  - Học: Không học mới
  - Làm: Trong 3 giờ: dựng máy Ubuntu mới, khóa SSH, web nginx có TLS tự ký, tường lửa, script Python cảnh báo đăng nhập sai
  - Xong khi: Làm xong không cần tra từng lệnh. Chưa được thì ôn thêm 1 tuần, đừng bỏ qua
- [ ] **[Ngày 84. Ôn tập và nghỉ](ngay/giai-doan-1/ngay-084.md)**
  - Trả lời thành tiếng, không mở tài liệu:
    1. Từ gõ URL đến hiện trang: kể đủ DNS, TCP, TLS, HTTP
    2. Encode, encrypt, hash khác nhau thế nào?
    3. Phần nào yếu nhất của bạn sau 12 tuần?
  - Ghi nhật ký tuần, học bù ngày còn thiếu, rồi nghỉ.
