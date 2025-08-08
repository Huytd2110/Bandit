# Level Goal
To gain access to the next level, you should use the setuid binary in the homedirectory. Execute it without arguments to find out how to use it. The password for this level can be found in the usual place (/etc/bandit_pass), after you have used the setuid binary.

# Helpful Reading Material
setuid on Wikipedia

# Solution
- Command line: `./bandit20-do cat /etc/bandit_pass/bandit20`

# Password
0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO

# Theories
1. SetUID là gì?
-  SetUID (Set User ID) là một cơ chế trong Linux cho phép một chương trình chạy với quyền của chủ sở hữu tệp, thay vì quyền của người thực thi.
-   Khi một chương trình có bit SetUID được đặt (s), nó sẽ thực thi với quyền của user sở hữu file, không phải user hiện tại.
-   Điều này thường được sử dụng cho các chương trình cần quyền root hoặc quyền của một user khác, như **passwd** (đổi mật khẩu).

2. Cách kiểm tra SetUID trong tệp thực thi
- Dùng ls -l để kiểm tra quyền của tệp thực thi
  - Ví dụ: `-rwsr-x---  1 bandit20 bandit19 7352 May 14 15:30 bandit20-do`
