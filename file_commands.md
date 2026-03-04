# 🔐 File Permission Commands

---

## 1️⃣ `umask`

**Purpose:** Sets default permission for new files and directories.

```bash
umask
```

### 🧠 Meaning:

When you create a new file, Linux does not give full permission.
`umask` decides what permissions to remove.

### Example:

If umask = `022`

* File default = `666`
* Folder default = `777`
* After applying umask →
  File = `644`
  Folder = `755`

👉 Common value: `022`

---

## 2️⃣ `ls -l`

**Purpose:** Shows file permissions in long format.

```bash
ls -l
```

### Output Example:

```
-rwxr-xr-- 1 user group 1234 file.txt
```

### Breakdown:

* First part → File type (`-` file, `d` directory)
* Next 3 → Owner permissions
* Next 3 → Group permissions
* Last 3 → Others permissions

`r` = read
`w` = write
`x` = execute

---

## 3️⃣ `chmod`

**Purpose:** Change file permissions.

### Symbolic method:

```bash
chmod u+x file.txt
```

* `u` = user
* `g` = group
* `o` = others
* `+` add
* `-` remove

### Numeric method:

```bash
chmod 755 file.sh
```

Numbers meaning:

* 4 = read
* 2 = write
* 1 = execute

So 7 = 4+2+1 = rwx

---

## 4️⃣ `chown`

**Purpose:** Change file owner.

```bash
sudo chown user file.txt
```

Change owner and group:

```bash
sudo chown user:group file.txt
```

---

## 5️⃣ `chgrp`

**Purpose:** Change file group.

```bash
sudo chgrp groupname file.txt
```

---

# 📦 Compression Commands

---

## 1️⃣ `zip`

**Compress file:**

```bash
zip file.zip file.txt
```

## `gzip`

Compress:

```bash
gzip file.txt
```

It creates:

```
file.txt.gz
```

## `gunzip`

Uncompress:

```bash
gunzip file.txt.gz
```

---

## 2️⃣ `tar`

Used for archiving multiple files.

### Create tar file:

```bash
tar -cvf files.tar folder/
```

* `c` = create
* `v` = verbose
* `f` = file

### Extract:

```bash
tar -xvf files.tar
```

---

# 📂 File Transfer Commands

---

## 1️⃣ `scp` (Secure Copy)

Copy file to remote server:

```bash
scp file.txt user@server:/path
```

Copy from server:

```bash
scp user@server:/path/file.txt .
```

Uses SSH.

---

## 2️⃣ `rsync`

Advanced file copy (fast + sync).

```bash
rsync -av file.txt user@server:/path
```

* `a` = archive
* `v` = verbose

👉 Only transfers changed parts (very efficient).

---

# 🔥 Quick Revision Table

| Command    | Purpose               |
| ---------- | --------------------- |
| `umask`    | Default permission    |
| `ls -l`    | View permissions      |
| `chmod`    | Change permission     |
| `chown`    | Change owner          |
| `chgrp`    | Change group          |
| `zip/gzip` | Compress files        |
| `tar`      | Archive files         |
| `scp`      | Secure copy           |
| `rsync`    | Sync & transfer files |
