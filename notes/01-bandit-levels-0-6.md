# 🐧 OverTheWire Bandit: Levels 0 to 6

> My notes from learning Linux through the Bandit wargame.
> ⚠️ No passwords are stored here, only methods and what I learned.

---

## 🧠 Core concepts I learned

### Terminal and shell
- **Terminal**: the window where I type commands.
- **Shell (bash/zsh)**: the program that reads and runs my commands.
- **Prompt**: `bandit0@bandit:~$` → user `bandit0`, machine `bandit`, `~` = home folder, `$` = ready for a command.

### Command structure
```
ls  -la  /home/bandit0
│    │        └── argument (what to act on)
│    └── option/flag (how to do it, starts with -)
└── command (what to do)
```
**Important:** the shell treats anything starting with `-` as an option, not a filename.

### Paths
| Type | Example | Meaning |
|---|---|---|
| Absolute | `/home/bandit1/-` | Full address from root `/`. Works from anywhere |
| Relative | `./-` or `inhere` | Starts from where I am now |

| Symbol | Meaning |
|---|---|
| `/` | Root (top of the filesystem) |
| `~` | My home folder |
| `.` | Current folder |
| `..` | Parent folder (one level up) |

### SSH (Secure Shell)
- Lets me log in to another computer's terminal over an encrypted connection.
- **Host**: the remote server. **Port**: a numbered "door" (default 22; Bandit uses 2220).
- **Fingerprint**: the server's identity, checked the first time I connect (type `yes`).
- Typed passwords are invisible in the terminal. That's normal.

---

## 🎯 Level by level

### Level 0: Logging in
**Goal:** Connect to the Bandit server.
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```
**Learned:**
- Format: `ssh username@host -p port`
- `-p` (lowercase) sets the port for ssh
- `exit` logs out

---

### Level 0 → 1: Reading a file
**Goal:** The password is in a file called `readme` in the home folder.
```bash
pwd          # /home/bandit0, where am I?
ls           # readme, what's here?
cat readme   # print the file
```
**Learned:**
- `pwd` = print working directory
- `ls` = list files
- `cat` = print a file's contents

---

### Level 1 → 2: A file named `-`
**Goal:** Read a file whose name is a single dash.

**What went wrong:** `cat -` just hung, waiting.
**Why:** to `cat`, a lone `-` means **stdin** (read from the keyboard), not a file. `Ctrl + C` cancelled it.

**Solution:**
```bash
cat ./-
```
**Learned:**
- **stdin** = standard input (the keyboard)
- `./-` = "the file named `-` in this folder". It starts with `.`, so it isn't treated as an option
- `Ctrl + C` cancels a running command
- An absolute path works too: `cat /home/bandit1/-`

---

### Level 2 → 3: Spaces and dashes in a filename
**Goal:** Read `--spaces in this filename--`

**What went wrong:** `cat --spaces in this filename--` → `unrecognized option '--spaces'`
**Why (2 problems):**
1. The shell splits at spaces, so it saw 4 separate words.
2. `--` at the start looks like a long option (like `--help`).

**Solution:**
```bash
cat ./"--spaces in this filename--"
```
**Other ways:**
```bash
cat -- "--spaces in this filename--"     # -- means "no more options"
cat ./--spaces\ in\ this\ filename--     # \ escapes each space
```
**Learned:**
- `"quotes"` keep text together as one argument
- `\` = **escaping**: makes the next character plain text
- **Tab** auto-completes filenames and escapes them for me
- A lone `--` = "end of options"

---

### Level 3 → 4: A hidden file
**Goal:** The password is in a hidden file inside the `inhere` folder.
```bash
cd inhere    # go into the folder
ls           # shows nothing!
ls -a        # shows hidden files too
cat ./...Hiding-From-You
```
**Learned:**
- `cd` = change directory. `cd ..` goes up, `cd ~` goes home
- Files starting with `.` are **hidden**
- `ls -a` = show all files. `ls -la` = all files with details
- `.` and `..` always appear in `ls -a`. They're not files, they're folder shortcuts

---

### Level 4 → 5: The only human-readable file
**Goal:** 10 files (`-file00` to `-file09`). Only one has readable text.
```bash
cd inhere
file ./*         # check the type of every file at once
cat ./-fileXX    # the one marked "ASCII text"
```
**Learned:**
- `file` shows what kind of data a file really contains, whatever its name
- `data` = binary (unreadable). `ASCII text` = readable
- `*` = **wildcard**, matches every file
- `./*` adds `./` to every name, which also fixes the dash problem
- `reset` fixes the terminal if binary junk breaks it

---

### Level 5 → 6: Searching with find (bonus)
**Goal:** Find a file under `inhere` that is human-readable, **1033 bytes**, and **not executable**.
```bash
cd inhere
find . -type f -size 1033c ! -executable
cat <path it printed>
```
| Part | Meaning |
|---|---|
| `find .` | Search from here, including all folders inside |
| `-type f` | Only regular files |
| `-size 1033c` | Exactly 1033 bytes (`c` = bytes) |
| `! -executable` | NOT executable (`!` = NOT) |

**Pro version:**
```bash
find . -type f -size 1033c ! -executable -exec file {} +
```
**Learned:**
- `find` searches by name, type, size, permissions and more
- The file was hidden (name started with `.`), but `find` found it anyway
- In real security work, `find` is used to hunt for suspicious files

---

## 📋 Quick cheat sheet
| Problem | Solution |
|---|---|
| Filename starts with `-` | `cat ./-file` or `cat -- -file` |
| Filename has spaces | `cat "my file"` or `cat my\ file` |
| Hidden file | `ls -a` |
| Which file is text? | `file ./*` |
| Search with conditions | `find . -type f -size 1033c` |
| Terminal broken | `reset` |
| Command stuck | `Ctrl + C` |
| Long or tricky name | Press **Tab** |

---

## 🔐 Why this matters for cybersecurity
- SOC analysts use these commands every day to move around servers and read **log files**.
- Attackers hide files with dot names and odd characters, so knowing how to find and read them matters.
- `find` is used in incident response, for example to find recently changed or suspicious files.