# Level Goal
The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters.

# Commands you may need to solve this level
grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd

# Solution
- Command line: `strings data.txt | grep "="`

# Password
FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey

# Theories
1. `strings` – Tìm kiếm chuỗi có thể đọc trong tệp nhị phân
- Trong Linux, tệp có thể ở dạng văn bản (text file) hoặc nhị phân (binary file).
- Nếu tệp chứa dữ liệu nhị phân, ta không thể đọc trực tiếp bằng cat.
- `strings` giúp trích xuất các chuỗi có thể đọc được từ tệp nhị phân.

2. Một số tùy chọn hữu ích của `strings`

| Tùy chọn | Chức năng |
|----------|------------------------------------------------------------|
| `-n X`   | Hiển thị các chuỗi có ít nhất X ký tự (`strings -n 8 file`) |
| `-e l`   | Tìm chuỗi Unicode (Little Endian) |
| `-e b`   | Tìm chuỗi Unicode (Big Endian) |
| `-t x`   | Hiển thị offset của chuỗi dưới dạng hexa |
