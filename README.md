# 🏴 OverTheWire: Bandit — Walkthrough Notes

> Personal notes and key concepts from solving the [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) wargame.
> Passwords are included for reference — but try to solve each level yourself first!

---

## 📌 What is Bandit?

Bandit is a beginner-friendly wargame designed to teach the basics of Linux, the command line, SSH, file permissions, scripting, and more. Each level gives you a password to SSH into the next level.

**SSH Format:**
```bash
ssh bandit<level>@bandit.labs.overthewire.org -p 2220
```

---

## 📋 Level Index

| Level | Key Concept | Password |
|-------|-------------|----------|
| [0 → 1](#level-0--1) | SSH basics | `ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If` |
| [1 → 2](#level-1--2) | Reading files with special names | `263JGJPfgU6LtdEvgfWU1XP5yac29mFx` |
| [2 → 3](#level-2--3) | Files with spaces in name | `MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx` |
| [3 → 4](#level-3--4) | Hidden files | `2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ` |
| [4 → 5](#level-4--5) | `find` + `xargs` | `4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw` |
| [5 → 6](#level-5--6) | `find` with size & permissions | `HWasnPhtq9AVKe0dmk45nxy20cvUa6EG` |
| [6 → 7](#level-6--7) | `find` with owner/group | `morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj` |
| [7 → 8](#level-7--8) | `grep` in large files | `dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc` |
| [8 → 9](#level-8--9) | `sort` + `uniq` | `4CKMh1JI91bUIZZPXDqGanal4xvAg0JM` |
| [9 → 10](#level-9--10) | `strings` command | `FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey` |
| [10 → 11](#level-10--11) | Base64 decode | `dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr` |
| [11 → 12](#level-11--12) | ROT13 with `tr` | `7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4` |
| [12 → 13](#level-12--13) | Hexdump + multiple compressions | `FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn` |
| [13 → 14](#level-13--14) | SSH private key (`scp`) | *(use SSH key)* |
| [14 → 15](#level-14--15) | `nc` (netcat) | `MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS` |
| [15 → 16](#level-15--16) | SSL with `ncat` | `kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx` |
| [16 → 17](#level-16--17) | Port scan + RSA key | *(use RSA key)* |
| [17 → 18](#level-17--18) | `diff` | `x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO` |
| [18 → 19](#level-18--19) | Bypassing `.bashrc` logout | `cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8` |
| [19 → 20](#level-19--20) | SetUID binary | `0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO` |
| [20 → 21](#level-20--21) | SetUID + `nc` listener | `EeoULMCra2q0dSkYj561DX7s1CpBuOBt` |
| [21 → 22](#level-21--22) | Cron jobs | `tRae0UfB9v0UzbCdn9cY0gQnds9GF58Q` |
| [22 → 23](#level-22--23) | Reading bash scripts | `0Zf11ioIjMVN551jX3CmStKLYqjk54Ga` |
| [23 → 24](#level-23--24) | Writing a cron script | `gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8` |
| [24 → 25](#level-24--25) | Bash brute-force scripting | `iCi86ttT4KSNe1armKiwbQNmB3YJP3q4` |
| [25 → 26](#level-25--26) | Escaping restricted shell via `vim` | `s0773xxkk0MXfdqOfPRVr9L3jJBUOgCZ` |
| [26 → 27](#level-26--27) | SetUID from restricted shell | `upsNCc7vzaRDx6oZC6GiR6ERwe1MowGB` |
| [27 → 28](#level-27--28) | `git clone` | `Yz9IpL0sBcCeuG7m9uQFt8ZNpS4HZRcN` |
| [28 → 29](#level-28--29) | `git log -p` (commit history) | `4pT1t5DENaYuqnqvadYs1oE4QLCdjmJ7` |
| [29 → 30](#level-29--30) | Git branches + `checkout` | `qp30ex3VLz5MDG1n91YowTv4Q8l7CDZL` |
| [30 → 31](#level-30--31) | Git tags | `fb5S2xb7bRyFmAvQYQGEqsbhVyJqhnDy` |
| [31 → 32](#level-31--32) | `git push` with force-add | `3O9RfhqyAlVBEZpVb6LYStshZoqoSx5K` |
| [32 → 33](#level-32--33) | Uppercase shell escape | `tQdtbs5D5i2vJwkO8mEyYEyTL8izoeJ0` |

---

## 🔍 Level Walkthroughs

### Level 0 → 1
**Password:** `ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If`

Connect via SSH and read the `readme` file in the home directory.
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
cat readme
```

---

### Level 1 → 2
**Password:** `263JGJPfgU6LtdEvgfWU1XP5yac29mFx`

The file is named `-` (a dash). You can't just `cat -` — use a path prefix.
```bash
cat ./-
```

---

### Level 2 → 3
**Password:** `MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx`

File has spaces in the name. Wrap in quotes or use tab-complete.
```bash
cat "spaces in this filename"
```

---

### Level 3 → 4
**Password:** `2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ`

File is hidden (starts with `.`). Use `ls -la` to see it.
```bash
ls -la inhere/
cat inhere/...Hiding-From-You
```

---

### Level 4 → 5
**Password:** `4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw`

**Key concept:** `find` + `xargs` — Find the only human-readable file.
```bash
find ./inhere -type f | xargs file | grep ASCII
cat ./inhere/-file07
```

---

### Level 5 → 6
**Password:** `HWasnPhtq9AVKe0dmk45nxy20cvUa6EG`

**Key concept:** `find` with size and permission filters.
```bash
find . -type f -size 1033c ! -executable
```

---

### Level 6 → 7
**Password:** `morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj`

File is somewhere on the server, owned by user `bandit7`, group `bandit6`, size 33 bytes.
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

---

### Level 7 → 8
**Password:** `dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc`

Password is next to the word "millionth" in `data.txt`.
```bash
grep "millionth" data.txt
```

---

### Level 8 → 9
**Password:** `4CKMh1JI91bUIZZPXDqGanal4xvAg0JM`

**Key concept:** `sort` + `uniq` — find the line that appears only once.
```bash
sort data.txt | uniq -u
```

---

### Level 9 → 10
**Password:** `FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey`

**Key concept:** `strings` — extract human-readable strings from a binary file.
```bash
strings data.txt | grep "=="
```

---

### Level 10 → 11
**Password:** `dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr`

**Key concept:** Base64 decoding.
```bash
base64 -d data.txt
```

---

### Level 11 → 12
**Password:** `7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4`

**Key concept:** ROT13 using `tr`.
```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

---

### Level 12 → 13
**Password:** `FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn`

**Key concept:** Hexdump reversal + multiple layers of compression.

```bash
# 1. Create a temp working directory
mktemp -d       # e.g. /tmp/tmp.XYZ
cd /tmp/tmp.XYZ
cp ~/data.txt .

# 2. Reverse the hex dump
xxd -r data.txt > data.bin

# 3. Repeatedly identify and decompress:
#    gzip  → mv file file.gz  → gunzip file.gz
#    bzip2 → mv file file.bz2 → bunzip2 file.bz2
#    tar   → tar -xf file
# Keep going until you get ASCII text 🎉
```

---

### Level 13 → 14
**Key concept:** Using a private SSH key + `scp` to copy it locally.

```bash
# On your local machine, copy the key:
scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private ./bandit14.key
chmod 600 bandit14.key

# Then SSH into bandit14 using the key:
ssh -i bandit14.key bandit14@bandit.labs.overthewire.org -p 2220
```

---

### Level 14 → 15
**Password:** `MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS`  →  `8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo`

**Key concept:** `nc` (netcat) — submit current password to localhost port 30000.
```bash
echo "MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS" | nc localhost 30000
```

---

### Level 15 → 16
**Password:** `kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx`

**Key concept:** SSL/TLS connection using `ncat --ssl`.
```bash
ncat --ssl localhost 30001
# Then paste the current password
```
> 💡 Use `man ncat` to learn about SSL options. `openssl s_client` also works.

---

### Level 16 → 17
**Key concept:** Port scanning + retrieving RSA private key.

```bash
# Scan ports 31000-32000
nmap -sV localhost -p 31000-32000

# Connect to the SSL port that responds with an RSA key
ncat --ssl localhost <port>
# Save the returned RSA key, chmod 600, use to SSH into bandit17
```

---

### Level 17 → 18
**Password:** `x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO`

**Key concept:** `diff` — find the one line that changed between two files.
```bash
diff passwords.old passwords.new
```

---

### Level 18 → 19
**Password:** `cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8`

**Key concept:** `.bashrc` logs you out immediately. Force a pseudo-terminal with a custom shell.
```bash
ssh -t bandit18@bandit.labs.overthewire.org -p 2220 /bin/sh
cat readme
```

---

### Level 19 → 20
**Password:** `0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO`

**Key concept:** SetUID binary — the binary runs as `bandit20`, so use it to read bandit20's password.
```bash
ls -la         # notice the setuid binary
./bandit20-do cat /etc/bandit_pass/bandit20
```

---

### Level 20 → 21
**Password:** `EeoULMCra2q0dSkYj561DX7s1CpBuOBt`

**Key concept:** SetUID binary + `nc` listener — use two terminals simultaneously.

```bash
# Terminal 1: start a listener that sends the current password
echo "0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO" | nc -l -p 4444

# Terminal 2: run the setuid binary connecting to your listener
./suconnect 4444
```

---

### Level 21 → 22
**Password:** `tRae0UfB9v0UzbCdn9cY0gQnds9GF58Q`

**Key concept:** Cron jobs — look in `/etc/cron.d/` for scheduled scripts.
```bash
ls /etc/cron.d/
cat /etc/cron.d/cronjob_bandit22
cat /usr/bin/cronjob_bandit22.sh
# Follow the script to find where it writes the password
```

---

### Level 22 → 23
**Password:** `0Zf11ioIjMVN551jX3CmStKLYqjk54Ga`

**Key concept:** Read and understand a bash script to figure out where it stores the password.
```bash
cat /etc/cron.d/cronjob_bandit23
cat /usr/bin/cronjob_bandit23.sh
# The script uses whoami — manually run it as bandit23 to find the target file
echo I am user bandit23 | md5sum | cut -d ' ' -f 1
cat /tmp/<resulting_hash>
```

---

### Level 23 → 24
**Password:** `gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8`

**Key concept:** Writing your own cron-executed script.

```bash
# 1. Make a temp dir and output file
mkdir /tmp/mydir
touch /tmp/mydir/b24pass
chmod 777 /tmp/mydir /tmp/mydir/b24pass

# 2. Write the script
cat > /tmp/mydir/getpass.sh << 'EOF'
#!/bin/bash
cat /etc/bandit_pass/bandit24 > /tmp/mydir/b24pass
EOF
chmod +x /tmp/mydir/getpass.sh

# 3. Copy it to the cron drop folder and wait
cp /tmp/mydir/getpass.sh /var/spool/bandit24/foo/
# Wait ~1 min, then:
cat /tmp/mydir/b24pass
```

---

### Level 24 → 25
**Password:** `iCi86ttT4KSNe1armKiwbQNmB3YJP3q4`

**Key concept:** Bash brute-force — try all 10000 PIN combos against port 30002.

```bash
# Write a brute-force script
for i in $(seq -w 0000 9999); do
  echo "gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8 $i"
done | nc localhost 30002 | grep -v Wrong
```

---

### Level 25 → 26
**Password:** `s0773xxkk0MXfdqOfPRVr9L3jJBUOgCZ`

**Key concept:** Bandit26's shell is `more`, not bash. Exploit `more` via a small terminal.

```bash
# 1. Resize your terminal to be very small (like 5 lines tall)
# 2. SSH in — it'll trigger `more` to paginate
ssh -i bandit26.sshkey bandit26@bandit.labs.overthewire.org -p 2220
# 3. While in `more`, press v to open vim
# 4. In vim:
:set shell=/bin/bash
:shell
# Now you have a bash shell!
```

---

### Level 26 → 27
**Password:** `upsNCc7vzaRDx6oZC6GiR6ERwe1MowGB`

**Key concept:** Once in bandit26's shell (from above), use the SetUID binary.
```bash
./bandit27-do cat /etc/bandit_pass/bandit27
```

---

### Level 27 → 28
**Password:** `Yz9IpL0sBcCeuG7m9uQFt8ZNpS4HZRcN`

**Key concept:** `git clone` a repo and find the password inside.
```bash
mkdir /tmp/myrepo && cd /tmp/myrepo
git clone ssh://bandit27-git@localhost:2220/home/bandit27-git/repo
cat repo/README
```

---

### Level 28 → 29
**Password:** `4pT1t5DENaYuqnqvadYs1oE4QLCdjmJ7`

**Key concept:** `git log -p` — password was in a previous commit.
```bash
git clone ssh://bandit28-git@localhost:2220/home/bandit28-git/repo /tmp/repo28
cd /tmp/repo28
git log -p        # look through commit diffs for the password
```

---

### Level 29 → 30
**Password:** `qp30ex3VLz5MDG1n91YowTv4Q8l7CDZL`

**Key concept:** Git branches — password is on a different branch.
```bash
git clone ssh://bandit29-git@localhost:2220/home/bandit29-git/repo /tmp/repo29
cd /tmp/repo29
git branch -a            # list all remote branches
git checkout dev         # switch to the dev branch
cat README.md
```

---

### Level 30 → 31
**Password:** `fb5S2xb7bRyFmAvQYQGEqsbhVyJqhnDy`

**Key concept:** Git tags — a tag is a label attached to a specific commit.
```bash
git clone ssh://bandit30-git@localhost:2220/home/bandit30-git/repo /tmp/repo30
cd /tmp/repo30
git tag             # list tags
git show <tagname>  # reveal the password
```

---

### Level 31 → 32
**Password:** `3O9RfhqyAlVBEZpVb6LYStshZoqoSx5K`

**Key concept:** `git push` — push a file to a remote repo to get the password.
```bash
git clone ssh://bandit31-git@localhost:2220/home/bandit31-git/repo /tmp/repo31
cd /tmp/repo31
echo "May I come in?" > key.txt
git add -f key.txt       # -f to override .gitignore
git commit -m "add key"
git push origin master   # server responds with the password
```
> 💡 You may need to configure git identity first:
> ```bash
> git config user.email "a@b.com"
> git config user.name "bandit"
> ```

---

### Level 32 → 33
**Password:** `tQdtbs5D5i2vJwkO8mEyYEyTL8izoeJ0`

**Key concept:** Uppercase shell — everything you type is converted to uppercase. Use `$0` to escape.
```bash
# The shell uppercases all input, so commands like "sh" become "SH"
# $0 refers to the current shell process itself — it's not uppercased!
$0
# Now you're in a normal shell
cat /etc/bandit_pass/bandit33
```

---

## 🧠 Key Commands Reference

| Command | Use Case |
|---------|----------|
| `find . -type f -size Xc ! -executable` | Find files by size, exclude executables |
| `find / -user X -group Y -size Zc 2>/dev/null` | Find files by owner/group |
| `sort \| uniq -u` | Find unique (non-duplicate) lines |
| `strings file` | Extract readable text from binaries |
| `base64 -d` | Decode base64 |
| `tr 'A-Za-z' 'N-ZA-Mn-za-m'` | ROT13 decode |
| `xxd -r` | Reverse a hex dump |
| `nc localhost <port>` | Connect via netcat |
| `ncat --ssl localhost <port>` | Connect with SSL |
| `ssh -t host /bin/sh` | Force pseudo-terminal |
| `git log -p` | Show commit history with diffs |
| `git branch -a` | List all branches |
| `git tag` | List all tags |
| `git add -f` | Force add (bypass .gitignore) |

---

## 📚 Resources

- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)
- [Linux Command Line Cheatsheet](https://cheatography.com/davechild/cheat-sheets/linux-command-line/)
- [Git Reference](https://git-scm.com/docs)
- [Netcat Guide](https://www.varonis.com/blog/netcat-commands)

---

*Happy hacking! 🚩*
