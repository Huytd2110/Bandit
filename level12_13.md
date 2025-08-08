# Level Goal
The password for the next level is stored in the file data.txt, which is a hexdump of a file that has been repeatedly compressed. For this level it may be useful to create a directory under /tmp in which you can work. Use mkdir with a hard to guess directory name. Or better, use the command “mktemp -d”. Then copy the datafile using cp, and rename it using mv (read the manpages!)

# Commands you may need to solve this level
grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd, mkdir, cp, mv, file

Helpful Reading Material
Hex dump on Wikipedia

# Solution
- Các command line chính đưọc dùng trong bài như:
  - `mv currentfile changefile` 
  - `xxd -r currentfile > changefile`
  - `cd $(mktemp -d)`
  - `gzip -d filename`
  - `bzip2 -d filename`
  - `tar -xf filename`
  - `file filename`
  - `cp [position] .`

# Password
FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn

# Theories
1. Hexdump là gì?
- Hexdump là cách hiển thị nội dung của tệp ở dạng hexadecimal (hệ thập lục phân).
- Dữ liệu gốc có thể được chuyển thành hex để dễ lưu trữ và xử lý.

2. `xxd` – Chuyển đổi giữa hex và nhị phân
-  Chuyển từ hex về tệp nhị phân: `xxd -r data.txt > output_file`
-   Tạo hexdump từ tệp nhị phân (ngược lại với trên): `xxd original_file > hex_output.txt`
  
3. Giải nén nhiều lớp với `gzip`, `bzip2`, `tar`

| Định dạng  | Lệnh giải nén |
|-----------|----------------------|
| `.gz` (gzip)  | `gzip -d filename` |
| `.bz2` (bzip2) | `bzip2 -d filename` |
| `.tar` (tarball) | `tar -xf filename` |


4. Làm việc trong thư mục /tmp an toàn với `mktemp`
- Tạo thư mục tạm thời: `cd $(mktemp -d)`
