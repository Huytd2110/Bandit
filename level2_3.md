# Level Goal
The password for the next level is stored in a file called spaces in this filename located in the home directory

# Commands you may need to solve this level
ls , cd , cat , file , du , find

Helpful Reading Material
Google Search for “spaces in filename”

# Solution
- Dùng command line:
    > cat spaces\ in\ this\ filename

# Password
MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx

# Theories
1. Làm việc với khoảng trắng có trong tệp
- Vấn đề khi xử lý tệp có dấu cách (space):
  - Trong Linux, dấu cách ( ) được dùng để phân tách các tham số trong dòng lệnh.
  - Khi một tệp có tên chứa dấu cách, shell sẽ hiểu mỗi phần của tên là một đối số riêng biệt.

2. Cách xử lý
- Dùng kí tự `\` trước khoảng trắng
  > cat spaces\ in\ this\ filename
- Dùng dấu nháy kép 
  > cat "spaces in this filename"