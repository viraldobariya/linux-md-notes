# 📝 Linux Text Processing Commands

# `grep` | `sed` | `awk`

These tools are used to **search, filter, modify, and analyze text files**.

---

# 🔎 1️⃣ `grep` (Search Tool)

## ✅ Purpose:

Search for a pattern inside a file.

```bash
grep "word" file.txt
```

### Example:

```bash
grep "error" logs.txt
```

👉 Shows all lines containing the word **error**

---

## 🔥 Important Options

| Option | Meaning                 |
| ------ | ----------------------- |
| `-i`   | Ignore case             |
| `-n`   | Show line number        |
| `-v`   | Show lines NOT matching |
| `-r`   | Search recursively      |
| `-c`   | Count matches           |

### Example:

```bash
grep -i "error" logs.txt
```

(Search ignoring case)

---

## 🧠 Real Use Case

Find failed login attempts:

```bash
grep "Failed" /var/log/auth.log
```

---

# ✂️ 2️⃣ `sed` (Stream Editor)

## ✅ Purpose:

Modify or replace text inside a file.

---

## 🔹 Replace word

```bash
sed 's/old/new/' file.txt
```

Replace first occurrence per line.

---

## 🔹 Replace globally

```bash
sed 's/old/new/g' file.txt
```

Replace all occurrences.

---

## 🔹 Replace directly in file

```bash
sed -i 's/old/new/g' file.txt
```

`-i` → edit file permanently

---

## 🧠 Real Example

Change port 8080 to 9090 in config file:

```bash
sed -i 's/8080/9090/g' config.txt
```

---

# 📊 3️⃣ `awk` (Data Processing Tool)

## ✅ Purpose:

Process structured data (column-based data).

Very powerful for:

* Reports
* Extracting columns
* Calculations

---

## 🔹 Print specific column

```bash
awk '{print $1}' file.txt
```

Print first column.

---

## 🔹 Print multiple columns

```bash
awk '{print $1, $3}' file.txt
```

---

## 🔹 Use custom separator

If file is CSV:

```bash
awk -F "," '{print $2}' file.csv
```

`-F` → Field separator

---

## 🧠 Real Example

Check logged-in users:

```bash
who | awk '{print $1}'
```

Print only usernames.

---

# 🔥 Difference Between grep, sed, awk

| Command | Main Use                |
| ------- | ----------------------- |
| `grep`  | Search text             |
| `sed`   | Modify text             |
| `awk`   | Analyze structured data |

---

# 🎯 Real Practical Example (Logs File)

Suppose log file:

```
INFO user1 login
ERROR user2 failed
INFO user3 login
```

### 🔹 Find errors

```bash
grep "ERROR" log.txt
```

### 🔹 Replace ERROR with WARNING

```bash
sed 's/ERROR/WARNING/g' log.txt
```

### 🔹 Print only usernames

```bash
awk '{print $2}' log.txt
```

---

# 🧠 Simple Memory Trick

* **grep** → Grab
* **sed** → Substitute/Edit
* **awk** → Analyze Words & Columns

---

# 🚀 Interview-Level Example

Count number of failed logins:

```bash
grep "Failed" auth.log | wc -l
```

Extract usernames from failed logs:

```bash
grep "Failed" auth.log | awk '{print $9}'
```
