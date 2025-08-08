# Level Goal
The password for the next level is stored in a file called - located in the home directory

# Commands you may need to solve this level
ls , cd , cat , file , du , find

Helpful Reading Material
Google Search for “dashed filename”
Advanced Bash-scripting Guide - Chapter 3 - Special Characters

# Solution
- Sử dụng command line:
    > cat ./-

# Password
263JGJPfgU6LtdEvgfWU1XP5yac29mFx

# Theories
1. Quản lý tệp và thư mục trong linux
- Kiểm tra danh sách tệp và thư mục
  - Liệt kê tệp trong thư mục hiện tại:
    > ls
  - Liệt kê chi tiết, bao gồm tệp được ẩn:
    > ls -a
  - Xác định loại tệp
    > file filename
- Điều hướng giữa các thư mục
  - Chuyển đến thư mục cụ thể:
    > cd /path/to/directory
  - Quay về thư mục trước đó:
    > cd ..
  - Trở về thư mục home:
    > cd ~

2. Hiểu về metacharacters (kí tự đặc biệt) trong Linux

| Cú pháp | Ý nghĩa |
|---------|----------------------------------------------|
| `.`     | Thư mục hiện tại |
| `./`    | Chạy hoặc tham chiếu tệp trong thư mục hiện tại |
| `/`     | Thư mục gốc (root) |
| `./-`   | Đọc tệp `-` trong thư mục hiện tại |
| `/-`    | Tìm tệp `-` trong thư mục gốc (không tồn tại) |
| `--`    | Chấm dứt tùy chọn, mọi thứ sau đó là tên tệp |


3. Làm việc với file có tên đặc biệt (-)
- Vấn đề chính:
  - Khi nhập `cat -`, shell sẽ hiểu là người dùng đang vào chế độ nhập từ bàn phím thay vì tệp nên sẽ không thể hiển thị được nội dung của tệp đó và sẽ bị chuyển vào giao duyện chờ nhậpnhập
- Cách xử lý:
  - Dùng `./` để chỉ định rõ tệp nằm trong thư mục hiện tại
  - Dùng đường dẫn  tuyệt đối  `cat /home/bandit1/-`
  