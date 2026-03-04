Perfect 😎🔥
Now we’re covering **all important Linux Networking Commands** in one clean, beginner-friendly Markdown note.

You can literally revise this before exam or interview.

---

# 🌐 Linux Networking Commands – Complete Beginner Notes

---

# 🧭 1️⃣ Basic Connectivity Commands

---

## 🔹 `ping`

**Purpose:** Check if a host/server is reachable.

```bash
ping google.com
```

### What it does:

* Sends ICMP packets
* Checks response time
* Shows packet loss

👉 Used to test network connection.

Stop with `Ctrl + C`.

---

## 🔹 `hostname`

**Purpose:** Shows system hostname.

```bash
hostname
```

Change hostname:

```bash
sudo hostname newname
```

---

# 🌍 2️⃣ IP Address & Interface Commands

---

## 🔹 `ifconfig` (Old command)

Shows network interface details.

```bash
ifconfig
```

Shows:

* IP address
* MAC address
* Interface status

⚠️ Mostly replaced by `ip` command.

---

## 🔹 `ip` (Modern command)

More powerful replacement of `ifconfig`.

### Show IP address:

```bash
ip addr
```

### Show routes:

```bash
ip route
```

---

## 🔹 `iwconfig`

Shows wireless (WiFi) information.

```bash
iwconfig
```

---

## 🔹 `arp`

Shows ARP table (IP ↔ MAC mapping).

```bash
arp -a
```

---

# 🛣️ 3️⃣ Routing Commands

---

## 🔹 `route`

Shows routing table.

```bash
route -n
```

⚠️ Old command (use `ip route` instead).

---

## 🔹 `traceroute`

Shows path packets take to reach destination.

```bash
traceroute google.com
```

Shows:

* Each router (hop)
* Time taken

---

## 🔹 `tracepath`

Similar to traceroute but simpler.

```bash
tracepath google.com
```

---

## 🔹 `mtr`

Combines `ping + traceroute`.

```bash
mtr google.com
```

Shows:

* Continuous path monitoring
* Packet loss per hop

---

# 🔍 4️⃣ DNS & Domain Commands

---

## 🔹 `nslookup`

Check DNS resolution.

```bash
nslookup google.com
```

---

## 🔹 `dig`

Advanced DNS lookup tool.

```bash
dig google.com
```

More detailed than nslookup.

---

## 🔹 `whois`

Shows domain registration info.

```bash
whois google.com
```

---

# 🔌 5️⃣ Port & Connection Monitoring

---

## 🔹 `netstat` (Old tool)

Shows network connections.

```bash
netstat -tuln
```

* `t` → TCP
* `u` → UDP
* `l` → Listening ports
* `n` → Numeric

⚠️ Replaced by `ss`.

---

## 🔹 `ss` (Modern tool)

Faster replacement for netstat.

```bash
ss -tuln
```

---

## 🔹 `telnet`

Test connection to specific port.

```bash
telnet google.com 80
```

Used for port testing.

---

## 🔹 `nc` (Netcat)

Advanced networking tool.

Test port:

```bash
nc -zv google.com 80
```

Can:

* Test ports
* Transfer files
* Create simple servers

---

# 📥 6️⃣ Download & Transfer Commands

---

## 🔹 `wget`

Download files from internet.

```bash
wget https://example.com/file.zip
```

Good for:

* resume downloads
* Background downloads
* Large files

---

## 🔹 `curl`

Transfer data from or to server.

```bash
curl https://example.com
```

Supports:

* flags: -X POST, -d "name:viral", -H "Authorization: Bearer  " ...
* APIs
* POST requests
* File upload/download

---

## 🔹 `curl vs wget`

| Feature             | curl | wget    |
| ------------------- | ---- | ------- |
| Download files      | ✅    | ✅       |
| API requests        | ✅    | Limited |
| Recursive download  | ❌    | ✅       |
| Background download | ❌    | ✅       |

👉 Use `curl` for APIs
👉 Use `wget` for downloading files

---

## 🔹 `scp`

Secure file copy via SSH.

```bash
scp file.txt user@server:/path
```

---

## 🔹 `rsync`

Efficient file sync tool.

```bash
rsync -av file.txt user@server:/path
```

Only transfers changed data.

---

# 🔥 7️⃣ Security & Firewall

---

## 🔹 `nmap`

Network scanning tool.

```bash
nmap 192.168.1.1
```

Used to:

* Scan open ports
* Detect services

---

## 🔹 `iptables`

Linux firewall management.

View rules:

```bash
sudo iptables -L
```

Used to:

* Allow/block traffic
* Control ports

---

# ⏱️ 8️⃣ Monitoring Command

---

## 🔹 `watch`

Runs a command repeatedly.

```bash
watch netstat -tuln
```

Updates output every 2 seconds.

---

# 🎯 Quick Concept Mapping

| Category      | Commands                          |
| ------------- | --------------------------------- |
| Connectivity  | ping                              |
| IP Info       | ifconfig, ip, iwconfig            |
| Routing       | route, traceroute, tracepath, mtr |
| DNS           | nslookup, dig, whois              |
| Ports         | netstat, ss, telnet, nc           |
| Download      | wget, curl                        |
| File Transfer | scp, rsync                        |
| Security      | nmap, iptables                    |
| Monitoring    | watch                             |

---

# 🧠 Beginner Understanding Flow

If website not working:

1. `ping google.com`
2. `nslookup google.com`
3. `traceroute google.com`
4. `ss -tuln`
5. `curl google.com`
6. `iptables -L`

That’s real troubleshooting order.

---

If you want next level:

* 🧠 Networking troubleshooting interview flow
* 📘 Difference between TCP & UDP (important)
* 💻 DevOps real server debugging example
* 📝 One-page quick exam revision sheet

Tell me what you want next 😎🔥
