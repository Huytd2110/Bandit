# Level Goal
The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties:

human-readable
1033 bytes in size
not executable
# Commands you may need to solve this level
ls , cd , cat , file , du , find

# Solution
- Sử dụng command line:
    > `find inhere/ -type f -size 1033c ! executable`

# Password
HWasnPhtq9AVKe0dmk45nxy20cvUa6EG

# Theories
1. Tìm kiếm tệp trong Linux với `find`
-  Lệnh `find` giúp tìm kiếm tệp dựa trên các tiêu chí như tên, kích thước, loại tệp, quyền truy cập,... Cùng với các điều kiện:
   - Có thể đọc được bởi con người (human-readable, ASCII text)
   - Kích thước chính xác là 1033 bytes
   - Không có quyền thực thi (not executable)

2. Cách sử dụng `find` với các điều kiện cụ thể
- `find inhere/ -type f -size 1033c ! -executable`
  - `inhere/` → Chỉ tìm trong thư mục inhere và các thư mục con.
  - `type f` → Chỉ tìm kiếm tệp (file), bỏ qua thư mục.
  - `size 1033c` → Tìm tệp có kích thước 1033 bytes (c là đơn vị byte).
  - `! -executable` → Loại bỏ các tệp có quyền thực thi (-x).
