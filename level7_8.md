# Level Goal
The password for the next level is stored in the file data.txt next to the word millionth

# Commands you may need to solve this level
man, grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd

# Solution
- Command line:
    > `cat data.txt | grep "millionth"`

# Password
dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc

# Theories
1.  `grep` – Tìm kiếm nội dung trong tệp
- `grep` là lệnh dùng để tìm kiếm chuỗi trong một hoặc nhiều tệp.
  
2. Một số tùy chọn quan trọng của `grep`
   
| Tùy chọn | Chức năng |
|----------|------------------------------------------------------------------|
| `-i`     | Không phân biệt chữ hoa/thường (`grep -i "text" file.txt`) |
| `-v`     | Hiển thị dòng **không chứa** từ khóa (`grep -v "text" file.txt`) |
| `-c`     | Đếm số dòng chứa từ khóa (`grep -c "text" file.txt`) |
| `-n`     | Hiển thị số dòng có từ khóa (`grep -n "text" file.txt`) |
| `-w`     | Chỉ tìm từ khớp chính xác (`grep -w "word" file.txt`) |
