# Hands-on Introduction to Linux Commands and Shell Scripting (IBM) — Complete Exam Prep

This guide covers every major concept from the four modules of the IBM Coursera course. Study each section, then try to recall commands/syntax from memory before checking.

---

## 📘 MODULE 1 — Introduction to Linux and Shell Commands

### 1.1 What is Linux?
- **Linux** is a free, open-source, Unix-like operating system kernel created by **Linus Torvalds** in 1991.
- Combined with GNU utilities, it forms a full OS (often called **GNU/Linux**).
- Key features: open-source, multi-user, multi-tasking, portable, secure, stable, supports networking.
- Used in servers, cloud, smartphones (Android), IoT, supercomputers, embedded systems.

### 1.2 Linux Architecture (4 Layers)
From bottom to top:
1. **Hardware** — CPU, RAM, disk, devices.
2. **Kernel** — Core of OS; manages memory, processes, device drivers, system calls.
3. **Shell** — Command interpreter between user and kernel (e.g., Bash, Zsh, Ksh, Csh).
4. **Applications / Utilities** — User-level programs (editors, browsers, etc.).

### 1.3 Linux Distributions (Distros)
A distro = Linux kernel + GNU tools + package manager + desktop environment.

| Family | Distros | Package Manager |
|---|---|---|
| Debian | Debian, **Ubuntu**, Linux Mint, Kali | `apt`, `dpkg` |
| Red Hat | RHEL, **CentOS**, **Fedora**, Rocky Linux | `yum`, `dnf`, `rpm` |
| SUSE | openSUSE, SLES | `zypper` |
| Arch | Arch Linux, Manjaro | `pacman` |

### 1.4 The Terminal and Shell
- **Terminal** — The program/window where you type commands.
- **Shell** — Program that interprets commands (Bash is default on most Linux).
- **Prompt** typically looks like: `username@hostname:~$` (`$` = regular user, `#` = root).

### 1.5 Linux File System Hierarchy
Everything in Linux is a file. Structure is a single tree starting at `/` (root).

| Directory | Purpose |
|---|---|
| `/` | Root directory (top of tree) |
| `/home` | User home directories |
| `/root` | Root user's home |
| `/bin` | Essential user binaries (ls, cp) |
| `/sbin` | System admin binaries |
| `/etc` | Configuration files |
| `/var` | Variable data (logs, mail) |
| `/tmp` | Temporary files |
| `/usr` | User programs, libraries |
| `/dev` | Device files |
| `/proc` | Running process info |
| `/opt` | Optional/third-party software |
| `/boot` | Boot loader files |

### 1.6 Paths
- **Absolute path** — Starts from root `/`. Example: `/home/user/file.txt`.
- **Relative path** — Starts from current directory. Example: `Documents/file.txt`.

**Path shortcuts:**
| Symbol | Meaning |
|---|---|
| `~` | Home directory of current user |
| `.` | Current directory |
| `..` | Parent directory |
| `-` | Previous directory (with `cd`) |
| `/` | Root directory |

### 1.7 Text Editors

**Nano** — beginner-friendly:
- Open: `nano filename`
- `Ctrl+O` = save, `Ctrl+X` = exit, `Ctrl+K` = cut line, `Ctrl+W` = search.

**Vim / vi** — modal editor:
- Modes: **Normal**, **Insert** (`i`), **Visual** (`v`), **Command-line** (`:`).
- Open: `vim filename`
- `i` = insert, `Esc` = normal mode
- `:w` save, `:q` quit, `:wq` or `ZZ` save+quit, `:q!` quit without saving
- `dd` delete line, `yy` copy line, `p` paste, `u` undo, `/text` search

**Other editors:** emacs, gedit, VS Code.

### 1.8 Software Package Managers
- Manage install/update/remove of software.

**Debian/Ubuntu (apt):**
```
sudo apt update              # refresh package list
sudo apt upgrade             # upgrade installed packages
sudo apt install <pkg>       # install
sudo apt remove <pkg>        # uninstall
sudo apt search <term>
dpkg -i package.deb          # install .deb
```

**Red Hat/CentOS/Fedora (yum / dnf):**
```
sudo yum install <pkg>
sudo yum update
sudo yum remove <pkg>
rpm -ivh package.rpm
```

`sudo` = run as superuser (administrator).

---

## 📘 MODULE 2 — Linux Commands

### 2.1 General Command Syntax
```
command [options] [arguments]
```
- Options start with `-` (short) or `--` (long). Example: `ls -l --all`.
- Use `man <command>` or `<command> --help` for documentation.

### 2.2 Informational Commands

| Command | Purpose | Example |
|---|---|---|
| `whoami` | Show current user | `whoami` |
| `id` | User/group IDs | `id` |
| `uname` | System info | `uname -a` (all info) |
| `who` | Logged-in users | `who` |
| `w` | Who + what they're doing | `w` |
| `uptime` | System uptime | `uptime` |
| `hostname` | System hostname | `hostname` |
| `date` | Current date/time | `date` |
| `cal` | Calendar | `cal 2026` |
| `df` | Disk free space | `df -h` (human-readable) |
| `du` | Disk usage of files/dirs | `du -sh folder/` |
| `free` | Memory usage | `free -m` |
| `ps` | Process list | `ps -ef` |
| `top` / `htop` | Live process monitor | `top` |
| `man` | Manual pages | `man ls` |
| `history` | Command history | `history` |
| `echo` | Print text | `echo "Hello"` |
| `clear` | Clear terminal | `clear` |

### 2.3 Navigation Commands

| Command | Purpose |
|---|---|
| `pwd` | Print working directory |
| `cd <dir>` | Change directory |
| `cd ~` or `cd` | Go to home |
| `cd ..` | Up one level |
| `cd -` | Previous directory |
| `ls` | List contents |
| `ls -l` | Long listing format |
| `ls -a` | Include hidden (starts with `.`) |
| `ls -lh` | Human-readable sizes |
| `ls -R` | Recursive |
| `find <path> -name "*.txt"` | Find files by pattern |
| `locate filename` | Fast find (uses index) |

### 2.4 File and Directory Management

| Command | Purpose | Example |
|---|---|---|
| `touch file` | Create empty file / update timestamp | `touch a.txt` |
| `mkdir dir` | Make directory | `mkdir -p a/b/c` |
| `rmdir dir` | Remove empty directory | `rmdir old` |
| `rm file` | Remove file | `rm -rf folder` (force, recursive — **dangerous**) |
| `cp src dst` | Copy | `cp -r dir1 dir2` |
| `mv src dst` | Move or rename | `mv old.txt new.txt` |
| `ln -s target link` | Symbolic (soft) link | `ln -s /path/to/file link` |
| `wget URL` | Download from web | `wget https://...` |

### 2.5 File Content Exploration

| Command | Purpose |
|---|---|
| `cat file` | Display full content |
| `more file` | Page through (forward only) |
| `less file` | Page through (both directions) |
| `head file` | First 10 lines |
| `head -n 5 file` | First 5 lines |
| `tail file` | Last 10 lines |
| `tail -f log` | Follow file (live) |
| `wc file` | Word/line/char count (`wc -l` lines only) |

### 2.6 Text Processing Commands

- **`sort file`** — Sort lines. `-r` reverse, `-n` numeric, `-u` unique.
- **`uniq file`** — Remove adjacent duplicates (usually used after `sort`).
- **`cut`** — Extract columns. Example: `cut -d',' -f1,3 file.csv` (delim `,`, fields 1 and 3).
- **`tr`** — Translate/delete characters. Example: `tr 'a-z' 'A-Z'` (lowercase → uppercase).
- **`grep pattern file`** — Search. `-i` ignore case, `-v` invert, `-r` recursive, `-n` line numbers, `-c` count.
- **`sed 's/old/new/g' file`** — Stream editor for find/replace.
- **`awk '{print $1}' file`** — Pattern scanning; `$1` = first field.
- **`paste`** — Merge lines of files side-by-side.
- **`diff file1 file2`** — Show differences.

### 2.7 Networking Commands

| Command | Purpose |
|---|---|
| `hostname` | Show hostname |
| `ping host` | Test connectivity (`ping -c 4 google.com`) |
| `ifconfig` / `ip addr` | Network interfaces |
| `netstat` / `ss` | Network connections |
| `curl URL` | Transfer data from/to URL |
| `wget URL` | Download files |
| `ssh user@host` | Secure remote login |
| `scp file user@host:/path` | Secure copy |

**curl examples:**
```
curl https://example.com                 # GET and print
curl -o out.html https://example.com     # save output
curl -O https://site.com/file.zip        # save with original name
curl -X POST -d "a=1" https://api.com    # POST request
```

### 2.8 Archiving and Compression

**tar** — bundle files (does not compress by itself):
```
tar -cvf archive.tar dir/       # create
tar -xvf archive.tar            # extract
tar -czvf archive.tar.gz dir/   # create + gzip
tar -xzvf archive.tar.gz        # extract gzipped tar
tar -cjvf archive.tar.bz2 dir/  # bzip2 compression
tar -tvf archive.tar            # list contents
```
Flags: `c`=create, `x`=extract, `v`=verbose, `f`=file, `z`=gzip, `j`=bzip2, `t`=list.

**zip / unzip:**
```
zip -r archive.zip dir/
unzip archive.zip
```

**gzip / gunzip:** compress single files (replaces original).
```
gzip file         # → file.gz
gunzip file.gz    # → file
```

### 2.9 Access Control: File Permissions

Every file has three permission sets: **owner**, **group**, **others**.
Three permissions each: **r** (read=4), **w** (write=2), **x** (execute=1).

Example `ls -l` output:
```
-rwxr-xr-- 1 user group 100 Jan 1 file
```
- `-` = regular file (`d` = directory, `l` = link)
- `rwx` = owner can read/write/execute
- `r-x` = group can read/execute
- `r--` = others can read only

**chmod** — Change permissions.

Symbolic: `chmod u+x file` (add execute for user), `chmod go-w file` (remove write for group+others).

Numeric (octal): `chmod 755 file` = `rwxr-xr-x`. Common values:
- `755` — executable files/scripts
- `644` — regular readable files
- `700` — private to owner
- `777` — everyone can do everything (avoid)

**chown** — Change ownership: `sudo chown user:group file`.

---

## 📘 MODULE 3 — Shell Scripting

### 3.1 What Is a Shell Script?
- A **shell script** is a text file containing a sequence of shell commands, executed by a shell interpreter.
- Used for: **automation**, repetitive tasks, system administration, batch processing, scheduled jobs.

### 3.2 The Shebang `#!`
- The **first line** of a script tells the OS which interpreter to use.
- Syntax: `#!/path/to/interpreter`
- Common examples:
  ```
  #!/bin/bash        # Bash shell
  #!/bin/sh          # POSIX shell
  #!/usr/bin/env python3
  ```

### 3.3 Creating and Running a Script
1. Create: `nano myscript.sh`
2. Contents:
   ```bash
   #!/bin/bash
   echo "Hello, World!"
   ```
3. Make executable: `chmod +x myscript.sh`
4. Run one of:
   - `./myscript.sh` (as executable)
   - `bash myscript.sh` (pass to interpreter)
   - `sh myscript.sh`

### 3.4 Comments
- Single line: `# this is a comment`
- No native multi-line, but use `: '...'` or multiple `#` lines.

### 3.5 Variables

**Shell (local) variables:**
```bash
name="Alice"          # NO spaces around =
echo $name            # Alice
echo "${name}"        # braces for clarity
```

**Environment variables** — available to child processes:
```bash
export MY_VAR="value"
```

**Common built-in variables:**
| Variable | Meaning |
|---|---|
| `$HOME` | User's home directory |
| `$USER` | Current username |
| `$PWD` | Current working directory |
| `$PATH` | Search path for commands |
| `$SHELL` | Current shell |
| `$?` | Exit status of last command (0 = success) |
| `$$` | PID of current shell |
| `$0` | Script name |
| `$1 $2 ...` | Script arguments |
| `$#` | Number of arguments |
| `$@` | All arguments (as separate words) |
| `$*` | All arguments (as single string) |

**Reading user input:**
```bash
read -p "Enter name: " username
echo "Hello $username"
```

### 3.6 Quoting
- **Double quotes `"..."`** — Variables and command substitution expand: `echo "$name"`.
- **Single quotes `'...'`** — Literal; nothing expands: `echo '$name'` prints `$name`.
- **Backticks `` ` ` ``** or `$(...)` — Command substitution.

### 3.7 Command Substitution
```bash
today=$(date)
echo "Today is $today"
files=`ls`          # older syntax
```

### 3.8 Arithmetic
```bash
result=$((5 + 3))         # 8
result=$((a * b))
let x=5+2                 # alternative
expr 5 + 3                # external command (spaces required)
```

### 3.9 Metacharacters & Wildcards

| Char | Meaning |
|---|---|
| `*` | Match any characters (`*.txt`) |
| `?` | Match any single character |
| `[abc]` | Match any char in set |
| `;` | Command separator |
| `&&` | Run next if previous succeeds |
| `\|\|` | Run next if previous fails |
| `&` | Run command in background |
| `#` | Comment |
| `\` | Escape special character |

### 3.10 Input/Output Redirection

| Operator | Purpose |
|---|---|
| `>` | Redirect stdout (overwrite) |
| `>>` | Redirect stdout (append) |
| `<` | Read stdin from file |
| `2>` | Redirect stderr |
| `2>>` | Append stderr |
| `&>` or `2>&1` | Redirect both stdout + stderr |
| `/dev/null` | Discard output |

Examples:
```bash
ls > out.txt              # save list
ls >> out.txt             # append
command 2> err.log        # errors only
command &> all.log        # both streams
command > /dev/null 2>&1  # silence everything
```

### 3.11 Pipes and Filters
- **Pipe `|`** sends stdout of one command to stdin of the next.
- Commands that work with piped input = **filters** (grep, sort, wc, cut, awk, sed, tr).

Examples:
```bash
ls -l | grep ".txt"                      # list only .txt
cat file | sort | uniq                    # sorted unique lines
ps -ef | grep python | wc -l              # count python processes
cat data.csv | cut -d',' -f2 | sort -u    # unique values in col 2
```

### 3.12 Conditional Statements

```bash
if [ condition ]; then
    commands
elif [ condition ]; then
    commands
else
    commands
fi
```

**Test operators — numbers:**
| Operator | Meaning |
|---|---|
| `-eq` | equal |
| `-ne` | not equal |
| `-lt` | less than |
| `-le` | less than or equal |
| `-gt` | greater than |
| `-ge` | greater than or equal |

**String operators:**
| Operator | Meaning |
|---|---|
| `=` or `==` | equal |
| `!=` | not equal |
| `-z str` | empty string |
| `-n str` | non-empty |

**File test operators:**
| Operator | Meaning |
|---|---|
| `-e file` | exists |
| `-f file` | is regular file |
| `-d file` | is directory |
| `-r file` | readable |
| `-w file` | writable |
| `-x file` | executable |
| `-s file` | not empty |

Example:
```bash
if [ -f "$1" ]; then
    echo "$1 is a file"
else
    echo "Not found"
fi
```

**`case` statement:**
```bash
case $var in
    start) echo "Starting";;
    stop)  echo "Stopping";;
    *)     echo "Unknown";;
esac
```

### 3.13 Loops

**for loop:**
```bash
for i in 1 2 3 4 5; do
    echo "Number: $i"
done

for f in *.txt; do
    echo "Found: $f"
done

for ((i=0; i<5; i++)); do
    echo $i
done
```

**while loop:**
```bash
count=1
while [ $count -le 5 ]; do
    echo $count
    ((count++))
done
```

**until loop** (runs until condition becomes true):
```bash
until [ $x -ge 10 ]; do
    echo $x
    ((x++))
done
```

**Loop control:** `break` exits loop, `continue` skips to next iteration.

### 3.14 Functions
```bash
greet() {
    echo "Hello, $1"
    return 0
}

greet "Alice"        # call
```
- Arguments accessed as `$1, $2, ...` inside function.
- `return` sets exit status (0–255); use `echo` to return values to capture.

### 3.15 Arrays
```bash
fruits=("apple" "banana" "cherry")
echo ${fruits[0]}          # apple
echo ${fruits[@]}          # all
echo ${#fruits[@]}         # length
fruits+=("date")           # append
```

### 3.16 Exit Codes
- Every command returns an exit code: **0 = success**, **non-zero = error**.
- Check with `$?`.
- Use `exit <code>` in scripts to terminate.

### 3.17 Cron Jobs and Scheduling

**cron** is a time-based scheduler. **crontab** is the user's schedule file.

**Crontab commands:**
```
crontab -e       # edit schedule
crontab -l       # list current jobs
crontab -r       # remove all jobs
```

**Cron syntax — 5 fields:**
```
* * * * * command_to_run
│ │ │ │ │
│ │ │ │ └── Day of week  (0-6, Sun=0)
│ │ │ └──── Month        (1-12)
│ │ └────── Day of month (1-31)
│ └──────── Hour         (0-23)
└────────── Minute       (0-59)
```

**Special characters:**
- `*` = every value
- `,` = list (`1,15,30`)
- `-` = range (`1-5`)
- `/` = step (`*/5` = every 5)

**Examples:**
| Schedule | Meaning |
|---|---|
| `0 5 * * *` | Daily at 5:00 AM |
| `*/15 * * * *` | Every 15 minutes |
| `0 0 * * 0` | Weekly, Sunday midnight |
| `30 2 1 * *` | 2:30 AM on 1st of month |
| `0 9-17 * * 1-5` | Hourly 9–5, Mon–Fri |

Example entry:
```
0 3 * * * /home/user/backup.sh >> /var/log/backup.log 2>&1
```

---

## 📘 MODULE 4 — Final Project & Exam Focus

### 4.1 ETL (Extract, Transform, Load)
- **Extract** — Get raw data from a source (API, file, website). Common tools: `curl`, `wget`.
- **Transform** — Clean/reshape data. Common tools: `cut`, `tr`, `sed`, `awk`, `grep`, `sort`.
- **Load** — Save cleaned data to destination (file, database). Often uses redirection `>` or append `>>`.

**Typical ETL script skeleton:**
```bash
#!/bin/bash

# 1. EXTRACT
curl "https://api.weather.com/data" -o raw_data.json

# 2. TRANSFORM — parse and format
cat raw_data.json | grep "temp" | cut -d':' -f2 | tr -d '",' > temps.txt

# 3. LOAD — append to master log
echo "$(date) - $(cat temps.txt)" >> weather_log.txt
```

### 4.2 Backup Script Pattern
```bash
#!/bin/bash
SRC="/home/user/data"
DEST="/home/user/backups"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="backup_$TIMESTAMP.tar.gz"

tar -czvf "$DEST/$BACKUP_FILE" "$SRC"

if [ $? -eq 0 ]; then
    echo "Backup successful: $BACKUP_FILE"
else
    echo "Backup failed" >&2
    exit 1
fi
```
Then schedule with `crontab -e`:
```
0 2 * * * /home/user/backup.sh
```

---

## 🎯 Quick Exam Cheat Sheet

**Must-memorize commands:**
`ls, cd, pwd, mkdir, rmdir, rm, cp, mv, touch, cat, more, less, head, tail, wc, grep, sort, uniq, cut, tr, sed, awk, find, chmod, chown, tar, gzip, zip, curl, wget, ping, ps, top, df, du, free, date, echo, man, history, sudo, apt, whoami, id, uname`

**Must-know script concepts:**
- Shebang `#!/bin/bash`
- Variables (no spaces around `=`)
- `$1 $2 $# $@ $? $$`
- `if/then/elif/else/fi`
- `for`, `while`, `until` loops
- Test operators: `-eq -lt -f -d -z`
- Pipes `|` and redirects `> >> < 2>`
- Command substitution `$(...)`
- crontab 5-field syntax

**Frequent exam traps:**
- `=` in variable assignment — **no spaces** (`x=5` ✔, `x = 5` ✘).
- `[ ]` test brackets — **spaces required** inside (`[ $a -eq 1 ]`).
- `chmod 755` vs `chmod 777` — know the octal → rwx mapping.
- `>` **overwrites**, `>>` **appends**.
- `rm -rf /` is catastrophic — know what flags mean.
- `cron` minute field comes **first**, not hour.
- Single quotes `'...'` do **not** expand variables; double quotes `"..."` do.
- `tar -czvf` to create, `-xzvf` to extract (mnemonic: **c**reate vs e**x**tract).

---

## ✍️ Practice Problems (try solving before looking up)

1. Write a one-liner to count how many `.log` files exist in `/var/log`.
2. Write a script that takes a filename as argument and prints whether it exists, is a directory, or neither.
3. Schedule a script to run every Monday at 6:30 AM.
4. Using pipes, print the 10 largest files in the current directory.
5. Write a `for` loop that renames all `.txt` files to `.bak`.
6. Use `curl` to download a file and check the exit status.
7. Write an ETL script: extract the first column of a CSV, remove duplicates, save the result.

**Sample answers:**

```bash
# 1
ls /var/log/*.log | wc -l

# 2
#!/bin/bash
if [ -d "$1" ]; then echo "Directory"
elif [ -f "$1" ]; then echo "File"
else echo "Not found"; fi

# 3
30 6 * * 1 /path/to/script.sh

# 4
du -ah . | sort -rh | head -n 10

# 5
for f in *.txt; do mv "$f" "${f%.txt}.bak"; done

# 6
curl -O https://example.com/file.zip
if [ $? -eq 0 ]; then echo "OK"; else echo "Failed"; fi

# 7
cut -d',' -f1 input.csv | sort -u > output.txt
```

Good luck with your exam! Focus on hands-on practice — run every command at least once.
