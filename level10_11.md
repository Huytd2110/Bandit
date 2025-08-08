# Level Goal
The password for the next level is stored in the file data.txt, which contains base64 encoded data

# Commands you may need to solve this level
grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd

Helpful Reading Material
Base64 on Wikipedia

# Solution
- Command line: `base64 -d data.txt`

# Password
dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr

# Theories
1. Base64 là gì?
-  Base64 là một phương pháp mã hóa dữ liệu dưới dạng chuỗi ASCII.
- Dữ liệu Base64 không phải là mã hóa bảo mật, chỉ là một cách biểu diễn dữ liệu nhị phân dưới dạng văn bản để dễ lưu trữ và truyền tải.
- Ứng dụng của Base64:
  - Mã hóa dữ liệu trong email.
  - Mã hóa hình ảnh hoặc tệp nhị phân trong JSON/XML.
  - Truyền tải dữ liệu trong HTTP headers.

2. Cách sử dụng `base64` trong Linux
- Mã hóa dữ liệu thành Base64: `base64 -e filename`
- Giải mã một chuỗi Base64: `base64 -d filename`