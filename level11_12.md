# Level Goal
The password for the next level is stored in the file data.txt, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions

# Commands you may need to solve this level
grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd

Helpful Reading Material
Rot13 on Wikipedia

# Solution
- Command line: `echo "Gur cnffjbeq vf 7k16JArUVv5LxVuJfsSVdbbtaHGlw9D4" | tr 'A-Za-z' 'N-ZA-Mn-za-m'`

# Password 
7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4

# Theories
1.  ROT13 là gì?
-  ROT13 (Rotate by 13 places) là một phương pháp mã hóa đơn giản trong đó mỗi chữ cái trong bảng chữ cái được thay thế bằng chữ cái cách nó 13 vị trí.

| Văn bản gốc | ROT13 |
|-------------|-------------|
| `HELLO`     | `URYYB`     |
| `bandit`    | `onqvfg`    |
| `Password`  | `Cnfssbeq`  |

2. Cách sử dụng `tr` (translate) trong Linux

| Cú pháp              | Chức năng                                           |
|----------------------|---------------------------------------------------|
| `tr 'a-z' 'A-Z'`    | Chuyển chữ thường thành chữ hoa                   |
| `tr -d '0-9'`       | Xóa tất cả chữ số                                 |
| `tr -s ' '`         | Thay thế nhiều dấu cách liên tiếp bằng một dấu cách |

