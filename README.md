# 🕹️ OverTheWire — Bandit Level 5 → Level 6

In this short lab I completed **Bandit Level 5 → Level 6**.
The goal was to **find the password for the next level** inside a file somewhere under the `inhere` directory that meets **all** of the following:

* human-readable
* exactly **1033 bytes** in size
* **not executable**

---

## 📋 Lab Overview

**🎯 Goal**

* Search recursively under `inhere` to find a file that is **(1)** a regular file, **(2)** size **1033 bytes**, **(3)** not executable, and **(4)** human-readable (text).
* Read the file and record the password for the next level.

**💡 Why this matters**

This level teaches:

* How to use `find` with multiple filters (type, size, permissions).
* How to run `file` on matched results to determine human-readable text.
* How to safely read hidden files inside nested directories.

---

## 🧠 Learning Outcomes

| Skill                | Description                                                                 |
| -------------------- | --------------------------------------------------------------------------- |
| `find` with filters  | Search recursively with `-type f`, `-size`, `-not -executable`              |
| `-exec file {} +`    | Batch-run `file` on matches to detect text files                            |
| `grep` the output    | Filter `file` results for "text" (human-readable)                           |
| Paths & hidden files | Understand relative paths like `./maybehere07/.file2` and how to `cat` them |

---

## 🛠 Step-by-Step Journey

### Step 1 — SSH into Bandit Level 5

```bash
ssh -p 2220 bandit5@bandit.labs.overthewire.org
# use the password from level 4
pwd
ls
# you'll see: inhere
```

### Step 2 — Enter `inhere` and inspect

```bash
cd inhere
ls -a
# many entries like maybehere00 .. maybehere19 (they are directories)
```

Observation: the `maybehereXX` items are directories — not direct files.

### Step 3 — Use `find` to locate candidate files

Rather than manually opening everything, use `find` with chained filters and then check file types:

```bash
find . -type f -size 1033c -not -executable -exec file {} + | grep "text"
```

**What this does**

* `find .` — start from current directory
* `-type f` — only regular files (skip directories)
* `-size 1033c` — exact size 1033 **bytes** (`c` = bytes)
* `-not -executable` — skip files with execute permission
* `-exec file {} +` — run `file` on matched files (batched)
* `| grep "text"` — keep only entries `file` classifies as text (human-readable)

### Step 4 — Read the discovered file

`find` printed a matching path similar to:

```
./maybehere07/.file2: ASCII text
```

So read it with:

```bash
cat ./maybehere07/.file2
```

Output:

```
<password-for-level-6-goes-here>
```

(Record this exact string in your notes — this is the password for Bandit Level 6.)

### Step 5 — Exit the session

```bash
exit
```

---

## ✅ Key Commands Summary

|                                            Task | Command                                                      |              |
| ----------------------------------------------: | ------------------------------------------------------------ | ------------ |
|                                  SSH to level 5 | `ssh -p 2220 bandit5@bandit.labs.overthewire.org`            |              |
|                            Change into `inhere` | `cd inhere`                                                  |              |
| Find files meeting criteria and show text files | `find . -type f -size 1033c -not -executable -exec file {} + | grep "text"` |
|                       Display the password file | `cat ./maybehere07/.file2`                                   |              |
|                                            Exit | `exit`                                                       |              |

---

## 💡 Notes / Tips

* Use `c` with `-size` to specify **bytes** (e.g., `1033c`).
* `-not -executable` is important when the task explicitly excludes executable files.
* `file` is useful to distinguish ASCII/text from binary or data files.
* Using `-exec file {} +` runs `file` on all results in batches (more efficient than `-exec ... \;`).
* Always `grep` the `file` output to filter for `"text"` (or `"ASCII"`), which indicates human-readable content.
* Hidden files (names beginning with `.`) and nested directories are common in Bandit — use `find` rather than manual `ls`/`cat` loops.

---

## 🏁 End of Lab

You successfully located the file matching the criteria and extracted the password for the next level. Nice use of `find + file` logic to combine size, execute-permission, and human-readability filters into a single efficient command.

---

## 🔗 References / Further reading

* `find` manual (`man find`) — filters, `-size`, `-type`, `-not`, `-exec`.
* `file` command (`man file`) — identify file types (ASCII text vs data/binary).
* GNU `find` examples — combining predicates and actions.
