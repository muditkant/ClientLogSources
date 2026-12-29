COMMAND     PID      USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
python3.9 44651 muditkant    4u  IPv4 0x7de81099bd4b66dc      0t0  TCP 127.0.0.1:47834 (LISTEN)
python3.9 44651 muditkant    5u  IPv4 0x9b11048ec20c2307      0t0  TCP 127.0.0.1:47834->127.0.0.1:55538 (ESTABLISHED)
nc        45073 muditkant    3u  IPv4 0xd5316eda31f44cc1      0t0  TCP 127.0.0.1:55538->127.0.0.1:47834 (ESTABLISHED)
python3.9 45472 muditkant    4u  IPv4 0xe223541279687083      0t0  TCP 127.0.0.1:47835 (LISTEN)
(base) muditkant@Mudits-MacBook-Pro ~ % ps -axo pid,ppid,lstart,command | grep -E '[j]ob.sh|[l]ink.sh|[n]c -4|[h]ttp.server'
44651 41881 Tue Dec 29 03:41:08 2026     python3 -m http.server 47834 --bind 127.0.0.1
45069 44654 Tue Dec 29 03:44:32 2026     bash job.sh
45072 45069 Tue Dec 29 03:44:32 2026     sh link.sh
45073 45072 Tue Dec 29 03:44:32 2026     nc -4 -v 127.0.0.1 47834
45472 45081 Tue Dec 29 03:46:09 2026     python3 -m http.server 47835 --bind 127.0.0.1
(base) muditkant@Mudits-MacBook-Pro ~ % ls -lR ~/dfir-lab2
total 0
drwxr-xr-x  2 muditkant  staff   64 Dec 29 03:45 control
drwxr-xr-x  4 muditkant  staff  128 Dec 29 03:40 src
drwxr-xr-x  7 muditkant  staff  224 Dec 29 03:44 work

/Users/muditkant/dfir-lab2/control:
total 0

/Users/muditkant/dfir-lab2/src:
total 16
-rw-r--r--  1 muditkant  staff  94 Dec 29 03:39 job.sh
-rw-r--r--  1 muditkant  staff  35 Dec 29 03:40 link.sh

/Users/muditkant/dfir-lab2/work:
total 40
-rw-r--r--  1 muditkant  staff    7 Dec 29 03:44 copy.txt
-rw-r--r--  1 muditkant  staff   94 Dec 29 03:42 job.sh
-rw-r--r--  1 muditkant  staff   35 Dec 29 03:43 link.sh
-rw-r--r--  1 muditkant  staff    7 Dec 29 03:44 note.txt
-rw-r--r--  1 muditkant  staff  128 Dec 29 03:44 sample.tgz
(base) muditkant@Mudits-MacBook-Pro ~ % date "+%Y-%m-%dT%H:%M:%M:%S%z"
2026-12-29T12:01:01:50+0530
(base) muditkant@Mudits-MacBook-Pro ~ % lsof -nP -iTCP:47834 -iTCP:47835 
COMMAND     PID      USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
python3.9 44651 muditkant    4u  IPv4 0x7de81099bd4b66dc      0t0  TCP 127.0.0.1:47834 (LISTEN)
python3.9 44651 muditkant    5u  IPv4 0x9b11048ec20c2307      0t0  TCP 127.0.0.1:47834->127.0.0.1:55538 (ESTABLISHED)
nc        45073 muditkant    3u  IPv4 0xd5316eda31f44cc1      0t0  TCP 127.0.0.1:55538->127.0.0.1:47834 (ESTABLISHED)
python3.9 45472 muditkant    4u  IPv4 0xe223541279687083      0t0  TCP 127.0.0.1:47835 (LISTEN)
(base) muditkant@Mudits-MacBook-Pro ~ % ps -axo pid,ppid,lstart,command | grep -E '[j]ob.sh|[l]ink.sh|[n]c -4|[h]ttp.server'
44651 41881 Tue Dec 29 03:41:08 2026     python3 -m http.server 47834 --bind 127.0.0.1
45069 44654 Tue Dec 29 03:44:32 2026     bash job.sh
45072 45069 Tue Dec 29 03:44:32 2026     sh link.sh
45073 45072 Tue Dec 29 03:44:32 2026     nc -4 -v 127.0.0.1 47834
45472 45081 Tue Dec 29 03:46:09 2026     python3 -m http.server 47835 --bind 127.0.0.1
(base) muditkant@Mudits-MacBook-Pro ~ % ls -lR ~/dfir-lab2
total 0
drwxr-xr-x  2 muditkant  staff   64 Dec 29 03:45 control
drwxr-xr-x  4 muditkant  staff  128 Dec 29 03:40 src
drwxr-xr-x  7 muditkant  staff  224 Dec 29 03:44 work

/Users/muditkant/dfir-lab2/control:
total 0

/Users/muditkant/dfir-lab2/src:
total 16
-rw-r--r--  1 muditkant  staff  94 Dec 29 03:39 job.sh
-rw-r--r--  1 muditkant  staff  35 Dec 29 03:40 link.sh

/Users/muditkant/dfir-lab2/work:
total 40
-rw-r--r--  1 muditkant  staff    7 Dec 29 03:44 copy.txt
-rw-r--r--  1 muditkant  staff   94 Dec 29 03:42 job.sh
-rw-r--r--  1 muditkant  staff   35 Dec 29 03:43 link.sh
-rw-r--r--  1 muditkant  staff    7 Dec 29 03:44 note.txt
-rw-r--r--  1 muditkant  staff  128 Dec 29 03:44 sample.tgz
(base) muditkant@Mudits-MacBook-Pro ~ % echo "===== CURRENT TIME UTC =====" date -u '+%Y-%m-%dT%H:%M:%SZ'
echo "===== NETWORK CONNECTIONS =====" lsof -nP -iTCP:47834 -iTCP:47835
echo "===== PROCESS ACTIVITY =====" ps -axo pid,ppid,user,lstart,command | grep -E '[j]ob.sh|[l]ink.sh|[n]c -4|[h]ttp.server'
echo "===== FILESYSTEM ACTIVITY =====" ls -lR ~/dfir-lab2
echo "===== FILE HASHES =====" find ~/dfir-lab2 -type f -exec shasum -a 256 {} ; 
===== CURRENT TIME UTC ===== date -u +%Y-%m-%dT%H:%M:%SZ
===== NETWORK CONNECTIONS ===== lsof -nP -iTCP:47834 -iTCP:47835
===== FILESYSTEM ACTIVITY ===== ls -lR /Users/muditkant/dfir-lab2
===== FILE HASHES ===== find /Users/muditkant/dfir-lab2 -type f -exec shasum -a 256 {}
(base) muditkant@Mudits-MacBook-Pro ~ % 
