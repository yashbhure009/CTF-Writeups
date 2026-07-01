# CTF Writeup: Linux Fundamentals (Tutedude Practice Machine)

## 🎯 Environment
- **Target:** Ubuntu 24.04.3 LTS VM (`192.168.65.129`), accessed via SSH as `student`
- **Objective:** Practice basic Linux navigation, permissions, and scripting through a series of flag-based challenges

---

## Task 1 — Basic Navigation (`cd`, `ls`, `cat`)

```bash
student@hacking:~$ ls
loot  practice  read_secret.sh  run_secret  secret.txt
student@hacking:~$ cd loot
student@hacking:~/loot$ ls
readme.txt
student@hacking:~/loot$ cat readme.txt
```

**🚩 Flag:** `flag{you_know_cd_ls_cat_now}`

Straightforward — list the home directory, move into `loot`, and read the file inside.

---

## Task 2 — Finding Hidden Files

Regular `ls` doesn't show dotfiles. The `-a` flag reveals all entries, including hidden ones:

```bash
student@hacking:~/loot$ ls -a
.  ..  .hidden_file.txt  readme.txt
student@hacking:~/loot$ cat .hidden_file.txt
```

**🚩 Flag:** `flag{you_found_the_hidden_file}`

**Lesson:** any file starting with a `.` is hidden from default `ls` output — a common technique for stashing files out of casual view.

---

## Task 3 — File Permissions

```bash
student@hacking:~/practice$ ls
restricted_file.txt
student@hacking:~/practice$ cat restricted_file.txt
```

**🚩 Flag:** `flag{you_understood_permissions}`

Here the file was readable by the `student` user by default (owner/group permissions allowed it) — the exercise was about checking `ls -l` to understand the `rwx` permission bits before assuming access was blocked.

---

## Task 4 — Scripting + SUID Exploitation

This task was more interesting. The setup:
- `read_secret.sh` — an empty/editable script in `~`
- `run_secret` — a compiled **setuid** binary
- `secret.txt` — a file `student` cannot read directly (`Permission denied`)

### Step 1 — Edit the script

```bash
nano read_secret.sh
```

Contents written:

```bash
#!/bin/bash
cat secret.txt
```

### Step 2 — Run the compiled binary (not the script directly)

```bash
./run_secret
```

**🚩 Flag:** `flag{you_wrote_an_script}`

### 🔍 What's actually happening (the security lesson)

Disassembling `run_secret` shows it's a compiled C binary that:
1. Calls `setuid()`
2. Executes `/bin/bash /home/student/read_secret.sh`

Because `run_secret` is a **SUID binary** (owned by a privileged user, with the setuid bit set), it runs with elevated privileges regardless of who executes it. It then shells out to `read_secret.sh` — a file the *student* user can freely edit.

This is a classic **SUID script-hijacking pattern**: a privileged binary calls out to an unprivileged, user-writable script. Whatever you put in that script gets executed *with the binary's elevated privileges*, not your own:

```bash
cat secret.txt          # Permission denied — running as yourself
./run_secret             # Success — running as the privileged setuid owner
```

> **Key takeaway:** never let a SUID/SGID binary call a script or binary that a lower-privileged user can modify — it completely defeats the purpose of privilege separation. This mirrors real-world privilege escalation techniques (`find`, `sudo`, and SUID misconfigurations are among the most common Linux privesc vectors).

---

## 📋 Summary of Flags

| Task | Concept                     | Flag                                    |
|------|------------------------------|------------------------------------------|
| 1    | Basic navigation              | `flag{you_know_cd_ls_cat_now}`           |
| 2    | Hidden files (`ls -a`)        | `flag{you_found_the_hidden_file}`        |
| 3    | File permissions              | `flag{you_understood_permissions}`       |
| 4    | SUID/script hijacking         | `flag{you_wrote_an_script}`              |

---

## 🛠️ Tools Used
- `ssh` — remote access
- `ls`, `cat`, `cd` — navigation and file inspection
- `nano` — text editing
- `chmod` — permission management
- Manual binary inspection (`cat` on ELF output) to identify SUID + `system()`/exec behavior
