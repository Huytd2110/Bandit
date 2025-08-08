# Level Goal
The password for the next level is stored in a file called readme located in the home directory. Use this password to log into bandit1 using SSH. Whenever you find a password for a level, use SSH (on port 2220) to log into that level and continue the game.

# Commands you may need to solve this level
ls , cd , cat , file , du , find

TIP: Create a file for notes and passwords on your local machine!

Passwords for levels are not saved automatically. If you do not save them yourself, you will need to start over from bandit0.

Passwords also occasionally change. It is recommended to take notes on how to solve each challenge. As levels get more challenging, detailed notes are useful to return to where you left off, reference for later problems, or help others after you’ve completed the challenge.

# Solution:
Dùng command line: 
   > ssh bandit0@bandit.labs.overthewire.org -p 2220 

# Password:
ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If

# Theories:
1. SSH (secure shell) là gì?
- Một giao thức mạng giúp kết nối từ xa đến máy tính hoặc máy chủ một cách an toàn thông qua mã hóa. Nó được sử dụng để quản trị hệ thống, truyền tệp và thực thi lệnh từ xa mà không để lộ thông tin đăng nhập hay dữ liệu truyền tải.

2. Các chức năng chính
- **Truy cập máy tính từ xa**: Cho phép quản trị viên đăng nhập vào máy chủ từ xa
- **Giao tiếp mã hóa**: Bảo vệ mật khẩu khỏi bị nghe lén hoặc tấn công trung gian (Man in the middle)
- **Xác thực bảo mật**: Hỗ trợ mật khẩu hoặc khóa SSH (SSH key authentication) để có thể đăng nhập
- **Truyền tệp an toàn**: SCP (Secure copy protocol) và SFTP (SSH file transfer protocol) để sao chép giữa các máy
  
3. Cách SSH hoạt động
- Client gửi yêu cầu kết nối đến server thông qua địa chỉ IP hoặc hostname
- Server gửi fingerprint để xác thực danh tính
- Client và server thiết lập các session làm việc được mã hóa bằng AES, RSA, ...
- Client cung cấp thông tin xác thực 
- Nếu thành công thì client sẽ có quyền truy cập vào server

4. Các cú pháp phổ biến
- Kết nối máy từ xa:
    > ssh username@hostname -p port
- Chạy lệnh từ xa mà không cần đăng nhập:
    > ssh username@hostname -p port "command"
- Sao chép tệp bằng SCP:
  - Từ máy local lên máy server 
    > scp file.txt username@hostname:/remote/path
  - Từ máy server về máy local
    > scp username@hostname:/remote/path/file.txt /local/path/
- Sao chép tệp bằng SFTP:
    > sftp username@hostname -p port

5. Xác thực trong SSH
- Bằng mật khẩu: Dễ triển khai nhưng kém an toàn, dễ bị tấn công brute-forec
- Bằng SSH-key: Bảo mật hơn, không cần tái đăng nhập