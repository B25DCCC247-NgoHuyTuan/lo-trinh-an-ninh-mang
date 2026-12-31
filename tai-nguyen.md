# Tài nguyên, chi phí, cấu hình máy

## Trang học chính

| Trang | Dùng ở giai đoạn | Chi phí |
|---|---|---|
| [TryHackMe](https://tryhackme.com): các path [Pre Security](https://tryhackme.com/path/outline/presecurity), [Cyber Security 101](https://tryhackme.com/path/outline/cybersecurity101), [SOC Level 1](https://tryhackme.com/path/outline/soclevel1), [Jr Penetration Tester](https://tryhackme.com/path/outline/jrpenetrationtester) | 1, 2, 4, 5B | Miễn phí một phần, xem bên dưới |
| [PortSwigger Web Security Academy](https://portswigger.net/web-security) | 3, 5B | Miễn phí |
| [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) | 1 | Miễn phí |
| [Professor Messer, Security+ SY0-701](https://www.youtube.com/playlist?list=PLG49S3nxzAnl4QDVqK-hOnoqcSKEIDDuv) | 2 | Miễn phí |
| [OWASP Top 10:2025](https://owasp.org/Top10/2025/) và [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org) | 2, 3, 5B | Miễn phí |
| [MITRE ATT&CK](https://attack.mitre.org) | 4, 5A, 5B | Miễn phí |
| [CyberDefenders](https://cyberdefenders.org), [Blue Team Labs Online](https://blueteamlabs.online) | 5A | Có bài miễn phí |
| [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net) | 4, 5A | Miễn phí |

## Chi phí TryHackMe

Theo một [bài đánh giá cập nhật tháng 9/2026](https://hackerdna.com/blog/tryhackme-resena):

- **Miễn phí:** các room miễn phí, AttackBox 1 giờ mỗi ngày.
- **Premium:** khoảng 17-18 USD/tháng, hoặc 126-134 USD/năm. Gồm các path cho người mới (cả bốn path ở trên). Sinh viên xác minh được giảm thêm 20% gói năm.
- **MAX:** khoảng 29-31 USD/tháng. Lộ trình này không cần.

Giá đổi theo vùng và theo đợt, xem lại trang chính thức trước khi mua.

**Cách mua hợp lý:** học miễn phí hết giai đoạn 1. Chỉ mua khi bạn đã học đều được 12 tuần. Mua Premium theo tháng ở giai đoạn 2, tạm dừng ở giai đoạn 3 (dùng PortSwigger), mua lại ở giai đoạn 4 và 5B.

## Nếu không muốn trả tiền

| Phần cần Premium | Thay bằng |
|---|---|
| Room Linux, mạng, Windows | Bandit, tài liệu `man`, chuỗi Network+ của Professor Messer, Microsoft Learn |
| Room web | PortSwigger Academy phủ gần hết và sâu hơn |
| SOC Level 1 | Splunk Free kèm BOTS v1, CyberDefenders, malware-traffic-analysis.net, lab Wazuh tại nhà |
| Jr Penetration Tester | Metasploitable 2, máy miễn phí trên VulnHub và Hack The Box, room miễn phí của TryHackMe |

Khi thay, vẫn giữ nguyên mục "Học" và "Xong khi" của ngày đó.

## Cấu hình máy

| RAM | Làm được gì |
|---|---|
| 8 GB | 1 máy ảo mỗi lần. Dùng AttackBox trên trình duyệt thay cho Kali. Lab AD và Wazuh nên dùng bản có sẵn trên mạng |
| 16 GB | 2-3 máy ảo nhẹ. Đủ cho gần hết lộ trình |
| 32 GB | Chạy trọn lab SIEM hoặc AD |

Cần thêm khoảng 150 GB trống trên SSD và bật ảo hóa (VT-x hoặc AMD-V) trong BIOS.

Mẹo cho gói miễn phí: giới hạn 1 giờ chỉ áp dụng cho AttackBox. Nối OpenVPN từ máy ảo Kali của bạn thì không bị tính giờ.

## Tra cứu hằng ngày

- [CyberChef](https://gchq.github.io/CyberChef/): giải mã, chuyển đổi dữ liệu
- [GTFOBins](https://gtfobins.github.io) và [LOLBAS](https://lolbas-project.github.io): công cụ hợp pháp bị lạm dụng trên Linux và Windows
- [NVD](https://nvd.nist.gov) và [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog): lỗ hổng và lỗ hổng đang bị khai thác
- [SigmaHQ](https://github.com/SigmaHQ/sigma): luật phát hiện mẫu
- [explainshell](https://explainshell.com): giải thích lệnh Linux
