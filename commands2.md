# 📘 Linux Commands – Part 2 Notes

---

## 1️⃣1️⃣ `cp` – Copy Files and Directories

**Definition:**
Used to copy files or directories.

**Syntax:**

```bash
cp source destination
```

**Examples:**

```bash
cp file1.txt file2.txt
cp -r folder1 folder2
```

* `-r` → copy directories recursively
* `-i` → confirm before overwrite
* `-v` → verbose (show progress)

---

## 1️⃣2️⃣ `mv` – Move or Rename

**Definition:**
Moves files/directories OR renames them.

**Syntax:**

```bash
mv oldname newname
mv file.txt /home/user/
```

Used for:

* Renaming
* Moving

---

## 1️⃣3️⃣ `wc` – Word Count

**Definition:**
Counts lines, words, and characters in a file.

```bash
wc file.txt
```

**Options:**

```bash
wc -l file.txt   # lines
wc -w file.txt   # words
wc -c file.txt   # characters
```

---

## 1️⃣4️⃣ `vi` Editor (Unix/Linux)

**Definition:**
A powerful text editor used in Unix and Linux systems.

**Open file:**

```bash
vi file.txt
```

### 🔹 Modes in `vi`

1. **Normal Mode** (default)
2. **Insert Mode** → press `i`
3. **Command Mode** → press `Esc`

### 🔹 Important Commands

| Command | Action              |
| ------- | ------------------- |
| `i`     | Insert mode         |
| `Esc`   | Exit insert mode    |
| `:w`    | Save                |
| `:q`    | Quit                |
| `:wq`   | Save and quit       |
| `:q!`   | Quit without saving |

---
---

## **`gedit`** → Simple **text editor** for Linux with GUI.

* Used to **create/edit text or scripts**.
* Friendly like Notepad on Windows.
* Supports **syntax highlighting** for code.

Example:

```bash
gedit script.sh
```

Opens `script.sh` in gedit for editing.

---
---

## 1️⃣5️⃣ `ln` – Create Links

### 🔹 Hard Link

```bash
ln file.txt hardlink.txt
```

### 🔹 Soft Link

```bash
ln -s file.txt softlink.txt
```

### 🔹 Hard Link

* Same **actual file data**
* Shares the **same inode**
* If you delete original file → file still exists
* Works only inside same filesystem

👉 It’s like giving the same house **another name**, not a copy.

---

### 🔹 Soft Link (Symbolic Link)

* Just stores the **path of original file**
* Different inode
* If you delete original → link breaks ❌
* Can link across different filesystems

👉 It’s like a **Google Maps location** to the house.

---

If you remember only one thing:
**Hard = real file reference**
**Soft = path reference (shortcut)**


---

## 1️⃣6️⃣ `cut`

**Definition:**
Extracts specific columns or fields from text.

**By character position:**

```bash
cut -c 1-4 file.txt
```

**By delimiter (like CSV):**

```bash
cut -d "," -f 1 file.csv
```

* `-d` → delimiter
* `-f` → field number

---

## 1️⃣7️⃣ `tee`

**Definition:**
Displays output AND writes it to a file.

```bash
command | tee file.txt
```

Example:

```bash
ls | tee output.txt
```

Append mode:

```bash
ls | tee -a output.txt
```

---

## 1️⃣8️⃣ `sort`

**Definition:**
Sorts lines in a file.

```bash
sort file.txt
```

**Options:**

```bash
sort -r file.txt   # reverse order
sort -n file.txt   # numeric sort
```

---

## 1️⃣9️⃣ `clear`

**Definition:**
Clears terminal screen.

```bash
clear
```

Shortcut:

```
Ctrl + L
```

---

## 2️⃣0️⃣ `diff`

**Definition:**
Compares two files and shows differences.

```bash
diff file1.txt file2.txt
```

Output shows:

* Lines added
* Lines removed
* Changes

---

# 🧠 Quick Summary Table

| Command | Purpose                 |
| ------- | ----------------------- |
| `cp`    | Copy                    |
| `mv`    | Move / Rename           |
| `wc`    | Count lines/words       |
| `vi`    | Text editor             |
| `ln`    | Create links            |
| `cut`   | Extract fields          |
| `tee`   | Output to file + screen |
| `sort`  | Sort lines              |
| `clear` | Clear screen            |
| `diff`  | Compare files           |
