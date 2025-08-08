# Level Goal
A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.

# Commands you may need to solve this level
cron, crontab, crontab(5) (use “man 5 crontab” to access this)

# Solution
- Command 1: `cat cronjob_bandit22`
- Command 2: `cat /usr/bin/cronjob_bandit22.sh`
- Command 3: `cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv`

# Password
tRae0UfB9v0UzbCdn9cY0gQnds9GF58Q

# Theories
1. Cron là gì?
- Cron là một trình lập lịch công việc trong Linux, giúp tự động chạy lệnh hoặc script vào thời gian cố định.
- Crontab (Cron Table) là tệp chứa danh sách các công việc (cron jobs) cần thực thi.
  - Ví dụ về crontab: `* * * * * /home/user/script.sh`
    - * * * * * → Chạy mỗi phút.
    - **/home/user/script.sh** → Script sẽ được thực thi.
