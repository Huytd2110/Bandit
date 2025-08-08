# Level Goal
The password for the next level can be retrieved by submitting the password of the current level to port 30001 on localhost using SSL/TLS encryption.

Helpful note: Getting “DONE”, “RENEGOTIATING” or “KEYUPDATE”? Read the “CONNECTED COMMANDS” section in the manpage.

# Commands you may need to solve this level
ssh, telnet, nc, ncat, socat, openssl, s_client, nmap, netstat, ss

Helpful Reading Material
Secure Socket Layer/Transport Layer Security on Wikipedia
OpenSSL Cookbook - Testing with OpenSSL

# Solution
- Command line: `openssl s_client -connect localhost:30001`

# Password
- Password để kết nối đến port 30001: **8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo**
- Password chính: **kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx**

# Theories
1. SSL/TLS là gì?
-  SSL (Secure Sockets Layer) và TLS (Transport Layer Security) là các giao thức bảo mật để mã hóa dữ liệu truyền tải qua mạng.
-  Chúng giúp đảm bảo tính bảo mật, xác thực và toàn vẹn dữ liệu giữa máy khách (client) và máy chủ (server).
-  HTTPS là một ví dụ điển hình sử dụng TLS để bảo vệ dữ liệu khi duyệt web.
-  

2. `openssl s_client` – Kết nối với máy chủ sử dụng SSL/TLS
- Kết nối với máy chủ SSL/TLS: `openssl s_client -connect localhost:30001`
  - `s_client`: Chế độ khách hàng của OpenSSL, dùng để kiểm tra máy chủ SSL/TLS.
  - `-connect localhost:30001`: Kết nối đến localhost qua cổng 30001.