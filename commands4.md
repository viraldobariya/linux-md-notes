# 🖥️ System-Level Commands (Linux)

## 1️⃣ `uname`

**Purpose:** Shows system information.

**Common Usage:**

```bash
uname
uname -a
```

**Important Options:**

* `-a` → Shows all system info (kernel name, version, architecture)
* `-r` → Kernel version
* `-m` → Machine hardware name

**Example:**

```bash
uname -a
```

---

## 2️⃣ `uptime`

**Purpose:** Shows how long the system has been running.

**Usage:**

```bash
uptime
```

**Output Includes:**

* Current time
* System running time
* Number of users
* Load average

---

## 3️⃣ `date`

**Purpose:** Displays current date and time.

**Usage:**

```bash
date
```

**Set Date (Admin only):**

```bash
sudo date MMDDhhmmYYYY
```

---

## 4️⃣ `who` and `whoami`

### `who`

**Purpose:** Shows currently logged-in users.

```bash
who
```

### `whoami`

**Purpose:** Shows current logged-in username.

```bash
whoami
```

---

## 5️⃣ `which`

**Purpose:** Shows the location of a command.

```bash
which python
```

**Output Example:**

```
/usr/bin/python
```

---

## 6️⃣ `id`

**Purpose:** Shows user ID (UID) and group ID (GID).

```bash
id
```

**Output Includes:**

* UID
* GID
* Groups

---

## 7️⃣ `sudo`

**Purpose:** Run command as superuser (root).

```bash
sudo command_name
```

**Example:**

```bash
sudo apt update
```

Used for administrative tasks.

---

## 8️⃣ `shutdown`

**Purpose:** Shut down the system safely.

**Immediate shutdown:**

```bash
sudo shutdown now
```

**Shutdown after 10 minutes:**

```bash
sudo shutdown +10
```

---

## 9️⃣ `reboot`

**Purpose:** Restart the system.

```bash
sudo reboot
```

---

## 🔟 `apt`

**Purpose:** Package management tool (Debian/Ubuntu).

**Update packages:**

```bash
sudo apt update
```

**Upgrade packages:**

```bash
sudo apt upgrade
```

**Install package:**

```bash
sudo apt install package_name
```

**Remove package:**

```bash
sudo apt remove package_name
```

---

# 📝 Quick Exam Revision Table

| Command    | Purpose             |
| ---------- | ------------------- |
| `uname`    | System information  |
| `uptime`   | System running time |
| `date`     | Show date & time    |
| `who`      | Logged-in users     |
| `whoami`   | Current username    |
| `which`    | Command location    |
| `id`       | User & group IDs    |
| `sudo`     | Run as admin        |
| `shutdown` | Turn off system     |
| `reboot`   | Restart system      |
| `apt`      | Package management  |
