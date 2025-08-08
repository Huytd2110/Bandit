# Level Goal
The password for the next level is stored somewhere on the server and has all of the following properties:

owned by user bandit7
owned by group bandit6
33 bytes in size

# Commands you may need to solve this level
ls , cd , cat , file , du , find , grep

# Solution
- Command line:
    > `find / -size 33c -user bandit7 -group bandit6 2>/dev/null`
# Password
morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj

# Theories
1. Cách đọc quyền truy cập tệp (rwx)
- Quyền truy cập có dạng: `rw-r--rwx`
  
| Vị trí  | Ý nghĩa |
|---------|--------------------------------|
| `-`     | Loại tệp (`-` = tệp thường, `d` = thư mục) |
| `rw-`   | Quyền của **chủ sở hữu** (user) |
| `r--`   | Quyền của **nhóm sở hữu** (group) |
| `r--`   | Quyền của **người khác** (other) |

