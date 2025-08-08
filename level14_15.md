# Level Goal
The password for the next level can be retrieved by submitting the password of the current level to port 30000 on localhost.

# Commands you may need to solve this level
ssh, telnet, nc, openssl, s_client, nmap

Helpful Reading Material
How the Internet works in 5 minutes (YouTube) (Not completely accurate, but good enough for beginners)
IP Addresses
IP Address on Wikipedia
Localhost on Wikipedia
Ports
Port (computer networking) on Wikipedia

# Solution
- Command line: `cat /etc/bandit_pass/bandit14 | nc localhost 30000`

# Password
8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo

# Theories
1. Cổng mạng (Ports) là gì?
- Cổng (Port) là một địa chỉ logic trong giao thức mạng dùng để phân biệt các dịch vụ trên cùng một máy tính.
- Các dịch vụ mạng như SSH (port 22), HTTP (port 80), HTTPS (port 443) sử dụng cổng để giao tiếp.

2. `nc` (Netcat) – Công cụ giao tiếp qua mạng
- Netcat (nc) là một công cụ mạnh mẽ để gửi và nhận dữ liệu qua TCP/UDP.
- Dùng để kiểm tra kết nối mạng, truyền dữ liệu, hoặc thực hiện kiểm tra bảo mật.

