# Level Goal
The password for the next level is stored in the file data.txt and is the only line of text that occurs only once

# Commands you may need to solve this level
grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd

Helpful Reading Material
Piping and Redirection

# Solution
- Dùng command line:
    >  `sort data.txt | uniq -c`

# Password
4CKMh1JI91bUIZZPXDqGanal4xvAg0JM

# Theories
1. `sort` – Sắp xếp dữ liệu trong Linux
- `sort` là lệnh dùng để sắp xếp nội dung của tệp theo thứ tự chữ cái hoặc số.
- Các tùy chọn quan trọng của `sort`

| Tùy chọn | Chức năng |
|----------|------------------------------------------|
| `-r`     | Sắp xếp ngược (descending order) |
| `-n`     | Sắp xếp theo số thay vì chữ cái |
| `-u`     | Xóa các dòng trùng lặp trong khi sắp xếp |
| `-k`     | Sắp xếp theo cột cụ thể |

2. `uniq` – Loại bỏ hoặc đếm dòng trùng lặp
- `uniq` giúp lọc hoặc đếm số lần xuất hiện của mỗi dòng trong dữ liệu đã sắp xếp.