# Level Goal
The password for the next level is stored in the only human-readable file in the inhere directory. Tip: if your terminal is messed up, try the “reset” command.

# Commands you may need to solve this level
ls , cd , cat , file , du , find

# Solution
- Có nhiều file khác nhau nằm trong thư mục `inhere`
- Kiểm tra file nào được cho là **human-readable** bằng câu lệnh `file ./*`
- ASCII là file đọc được
- Dùng `cat filename` vào file đó để lấy mật khẩukhẩu

# Password
4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw

# Theories
1. Xác định loại tệp trong Linux
-  Tệp văn bản và tệp nhị phân
   -  Human-readable file (Tệp có thể đọc được): Tệp văn bản chứa chữ cái và ký tự mà con người có thể hiểu.
   - Binary file (Tệp nhị phân): Tệp chứa dữ liệu ở dạng mã hóa hoặc không thể đọc trực tiếp.
- MMật khẩu nằm trong tệp văn bản duy nhất trong thư mục inhere, tức là không phải tệp nhị phân.

2. Cách xác định loại tệp bằng lệnh file
- Hiển thị loại của tất cả tệp trong `inhere`
    > `file inhere./*`