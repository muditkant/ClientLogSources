(base) muditkant@Mudits-MacBook-Pro ~ % date -u '+%Y-%m-%dT%H:%M:%SZ'
2026-12-29T14:53:56Z
(base) muditkant@Mudits-MacBook-Pro ~ % find "$HOME/dfir-lab2" -type f -exec shasum -a 256 {} \;
0d5c1affd4e35dae2ed0eb5178e9a8b91299dce2c817b3c54ff56c478881a61b  /Users/muditkant/dfir-lab2/work/note.txt
3f6bcdf777a359075c5c6302c72629f88da1f710fd5d158b2cb015d5eae22f43  /Users/muditkant/dfir-lab2/work/link.sh
04d7027434a413ec43d843bd593aee986e37dcedcba4f757948788f7ff850218  /Users/muditkant/dfir-lab2/work/sample.tgz
0d5c1affd4e35dae2ed0eb5178e9a8b91299dce2c817b3c54ff56c478881a61b  /Users/muditkant/dfir-lab2/work/copy.txt
b5bdccc69efcbe3cd5110acf54dbf7169d61bc756c56fed936ef72b78f922540  /Users/muditkant/dfir-lab2/work/job.sh
3f6bcdf777a359075c5c6302c72629f88da1f710fd5d158b2cb015d5eae22f43  /Users/muditkant/dfir-lab2/src/link.sh
b5bdccc69efcbe3cd5110acf54dbf7169d61bc756c56fed936ef72b78f922540  /Users/muditkant/dfir-lab2/src/job.sh
(base) muditkant@Mudits-MacBook-Pro ~ % 
