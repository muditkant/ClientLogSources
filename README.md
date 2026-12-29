lsof -nP -iTCP:47834 -iTCP:47835
ps -axo pid,ppid,lstart,command | grep -E '[j]ob.sh|[l]ink.sh|[n]c -4|[h]ttp.server'
ls -lR ~/dfir-lab2

echo "===== CURRENT TIME UTC ====="
date -u '+%Y-%m-%dT%H:%M:%SZ'

echo "===== NETWORK CONNECTIONS ====="
lsof -nP -iTCP:47834 -iTCP:47835

echo "===== PROCESS ACTIVITY ====="
ps -axo pid,ppid,user,lstart,command | grep -E '[j]ob.sh|[l]ink.sh|[n]c -4|[h]ttp.server'

echo "===== FILESYSTEM ACTIVITY ====="
ls -lR ~/dfir-lab2

echo "===== FILE HASHES ====="
find ~/dfir-lab2 -type f -exec shasum -a 256 {} \;
