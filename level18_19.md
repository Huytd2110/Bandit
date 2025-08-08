# Level Goal
The password for the next level is stored in a file readme in the homedirectory. Unfortunately, someone has modified .bashrc to log you out when you log in with SSH.

# Commands you may need to solve this level
ssh, ls, cat

# Solution
- Command line: `ssh bandit18@bandit.labs.overthewire.org -p 2220 "cat readme"`

# Password
cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8

# Theories
1. **.bashrc** là gì?
- **.bashrc** là tập tin cấu hình của Bash, chạy tự động mỗi khi một shell mới không phải shell đăng nhập được mở.

2. **.bashrc** có thể bị chỉnh sửa để tự động đăng xuất
- .**bashrc** có thể chứa lệnh thoát khỏi shell ngay khi đăng nhập, như: `exit`, `logout`. Khi mở terminal hoặc đăng nhập SSH, sẽ ngay lập tức bị thoát.

3. Cách tránh bị auto logout khi đăng nhập SSH
- Thay vì đăng nhập vào shell, thực thi lệnh trực tiếp khi SSH: `ssh bandit18@bandit.labs.overthewire.org -p 2220 "cat readme"`
