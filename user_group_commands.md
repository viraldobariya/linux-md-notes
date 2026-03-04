Perfect 👌 Now let’s make **clear, exam-ready Markdown notes** for:

# 👤 User & Group Management Commands (Linux)

---

## 1️⃣ `sudo`

**Purpose:** Run command as superuser (root).

```bash
sudo command_name
```

📌 Example:

```bash
sudo useradd rahul
```

👉 Used when administrative permission is required.

---

## 2️⃣ `useradd`

**Purpose:** Create a new user.

```bash
sudo useradd username
```

📌 Example:

```bash
sudo useradd virat
```

### With home directory:

```bash
sudo useradd -m virat
```

---

## 3️⃣ `whoami`

**Purpose:** Shows current logged-in user.

```bash
whoami
```

📌 Output:

```
virat
```

---

## 4️⃣ `su`

**Purpose:** Switch user.

```bash
su username
```

📌 Example:

```bash
su virat
```

Switch to root:

```bash
su -
```

👉 Requires password of that user.

---

## 5️⃣ `passwd`

**Purpose:** Set or change password.

```bash
sudo passwd username
```

📌 Example:

```bash
sudo passwd virat
```

Change your own password:

```bash
passwd
```

---

## 6️⃣ `userdel`

**Purpose:** Delete a user.

```bash
sudo userdel username
```

📌 Example:

```bash
sudo userdel virat
```

Delete user with home directory:

```bash
sudo userdel -r virat
```

---

## 7️⃣ `groupadd`

**Purpose:** Create a new group.

```bash
sudo groupadd groupname
```

📌 Example:

```bash
sudo groupadd developers
```

---

## 8️⃣ `gpasswd`

Used for managing group members.

### Add user to group:

```bash
sudo gpasswd -a username groupname
```

📌 Example:

```bash
sudo gpasswd -a virat developers
```

### Add multiple users to group:

```bash
sudo gpasswd -M username1 username2 groupname
```

### Remove user from group:

```bash
sudo gpasswd -d username groupname
```

---

⚠️ Note:
`-a` → add user
`-M` → add multiple users
`-d` → delete user from group

(Some systems may use `usermod -aG group username` more commonly.)

---

## 9️⃣ `groupdel`

**Purpose:** Delete a group.

```bash
sudo groupdel groupname
```

📌 Example:

```bash
sudo groupdel developers
```

---

# 🔥 Real Practical Flow Example

Imagine company setup:

1. Create user:

```bash
sudo useradd -m rahul
```

2. Set password:

```bash
sudo passwd rahul
```

3. Create group:

```bash
sudo groupadd devteam
```

4. Add user to group:

```bash
sudo gpasswd -a rahul devteam
```

5. Check current user:

```bash
whoami
```

---

# 📝 Quick Revision Table

| Command    | Purpose              |
| ---------- | -------------------- |
| `sudo`     | Run as admin         |
| `useradd`  | Create user          |
| `whoami`   | Current user         |
| `su`       | Switch user          |
| `passwd`   | Change password      |
| `userdel`  | Delete user          |
| `groupadd` | Create group         |
| `gpasswd`  | Manage group members |
| `groupdel` | Delete group         |

---

If you want, I can also explain:

* Difference between `su` and `sudo`
* What is UID & GID
* Real DevOps server user management example
* Viva-style answers

Tell me what you need next 👌
