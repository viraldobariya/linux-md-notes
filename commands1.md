# 📘 Linux Basic Commands – Notes

---

## 1️⃣ `ls` – List Directory Contents

**Definition:**
Displays files and directories in the current directory.

**Syntax:**

```bash
ls [options]
```

**Common Options:**

```bash
ls -l    # long listing format
ls -a    # show hidden files
ls -lh   # human readable sizes
```

---

## 2️⃣ `cd` – Change Directory

**Definition:**
Used to navigate between directories.

**Syntax:**

```bash
cd directory_name
```

**Examples:**

```bash
cd /home/user
cd ..
cd ~
```

* `..` → move one level up
* `~` → home directory

---

## 3️⃣ `pwd` – Print Working Directory

**Definition:**
Displays the current directory path.

**Syntax:**

```bash
pwd
```

---

## 4️⃣ `mkdir` – Make Directory

**Definition:**
Creates a new directory.

**Syntax:**

```bash
mkdir directory_name
```

**Options:**

```bash
mkdir -p parent/child   # create nested directories
```

---

## 5️⃣ `rm` and `rmdir` – Delete Files & Directories

### 🔹 `rm`

Removes files or directories.

```bash
rm file.txt
rm -r folder_name
rm -rf folder_name
```

* `-r` → recursive (for folders)
* `-f` → force delete

⚠ Be careful with `rm -rf`

---

### 🔹 `rmdir`

Removes empty directories only.

```bash
rmdir folder_name
```

---

## 6️⃣ `cat` and `zcat`

### 🔹 `cat` – Concatenate and Display File

Displays file content.

```bash
cat file.txt
```

Can also combine files:

```bash
cat file1.txt file2.txt
```

---

### 🔹 `zcat`

Displays compressed `.gz` file content without extracting.

```bash
zcat file.txt.gz
```

---

## 7️⃣ `touch`

**Definition:**
Creates an empty file OR updates file timestamp.

```bash
touch file.txt
```

---

## 8️⃣ `head`

**Definition:**
Displays first 10 lines of a file (default).

```bash
head file.txt
```

Custom lines:

```bash
head -n 5 file.txt
```

---

## 9️⃣ `tail`

**Definition:**
Displays last 10 lines of a file.

```bash
tail file.txt
```

Custom lines:

```bash
tail -n 5 file.txt
```

### 🔥 `tail -f`

Live monitoring (used for logs):

```bash
tail -f logfile.log
```

Shows real-time updates.

---

## 🔟 `less` and `more`

Used to view large files page by page.

### 🔹 `more`

Basic paging viewer.

```bash
more file.txt
```

Limited navigation.

---

### 🔹 `less`

Advanced viewer (recommended).

```bash
less file.txt
```

Features:

* Scroll up/down
* Search using `/word`
* Quit with `q`

👉 "less is more powerful than more"

---

# 🧠 Quick Summary Table

| Command   | Purpose              |
| --------- | -------------------- |
| `ls`      | List files           |
| `cd`      | Change directory     |
| `pwd`     | Show current path    |
| `mkdir`   | Create directory     |
| `rm`      | Delete files/folders |
| `rmdir`   | Delete empty folder  |
| `cat`     | Show file content    |
| `zcat`    | Show compressed file |
| `touch`   | Create empty file    |
| `head`    | First lines          |
| `tail`    | Last lines           |
| `tail -f` | Live log             |
| `less`    | Advanced file viewer |
