# 📘 Linux Commands – Part 3 Notes

---

## 🔹 Login Related

### 1️⃣ `ssh` – Secure Shell

**Definition:**
Used to securely connect to remote Linux systems.

**Syntax:**

```bash
ssh username@hostname_or_ip
```

**Example:**

```bash
ssh viral@192.168.1.10
```

**Common Options:**

* `-p 2222` → specify port
* `-i keyfile.pem` → use private key for login

---

## 🔹 Disk Usage Commands

### 2️⃣ `df` – Disk Free

**Definition:**
Shows disk space usage of filesystems.

```bash
df
df -h   # human-readable (GB, MB)
```

**Output Columns:**

* Filesystem
* Size
* Used
* Available
* Mounted on

---

### 3️⃣ `du` – Disk Usage

**Definition:**
Shows disk usage of files/folders.

```bash
du foldername
du -h foldername   # human-readable
du -sh foldername  # summary of folder size
```

* `-s` → total size
* `-h` → human-readable

---

## 🔹 Process Related Commands

### 4️⃣ `ps` – Process Status

**Definition:**
Lists running processes.

```bash
ps
ps aux     # all processes detailed
ps -ef     # another format
```

---

### 5️⃣ `top` – Real-Time Process Monitor

**Definition:**
Shows live CPU, memory, and process usage.

```bash
top
```

**Key Commands Inside `top`:**

* `P` → sort by CPU
* `M` → sort by memory
* `k` → kill process
* `q` → quit

---

### 6️⃣ `fuser` – Process Using a File

**Definition:**
Shows which process is using a file or port.

```bash
fuser file.txt
fuser -k file.txt   # kill processes using file
```

---

### 7️⃣ `kill` – Terminate Process

**Definition:**
Send a signal to terminate a process.

```bash
kill PID
kill -9 PID   # force kill
```

* `-9` → SIGKILL (force)
* `-15` → SIGTERM (graceful)

---

### 8️⃣ `nohup` – Run Command Ignoring Hangup

**Definition:**
Run a process that keeps running after logout.

```bash
nohup command &
```

Example:

```bash
nohup python app.py &
```

* Output is stored in `nohup.out` by default.

---

### 9️⃣ `free` – Memory Usage

**Definition:**
Shows RAM and swap usage.

```bash
free
free -h   # human-readable
```

Columns:

* total
* used
* free
* shared
* buffers/cache

---

### 🔟 `vmstat` – Virtual Memory Stats

**Definition:**
Monitors system performance (CPU, memory, swap, IO, processes).

```bash
vmstat
vmstat 2 5   # update every 2 seconds, 5 times
```

Useful for performance monitoring.

---

# 🧠 Quick Summary Table

| Category | Command  | Purpose                      |
| -------- | -------- | ---------------------------- |
| Login    | `ssh`    | Remote login                 |
| Disk     | `df`     | Filesystem space usage       |
| Disk     | `du`     | Folder/file space usage      |
| Process  | `ps`     | View processes               |
| Process  | `top`    | Live process monitor         |
| Process  | `fuser`  | Processes using a file       |
| Process  | `kill`   | Terminate a process          |
| Process  | `nohup`  | Run command immune to logout |
| Memory   | `free`   | View RAM usage               |
| Memory   | `vmstat` | System performance stats     |