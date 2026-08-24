# Linux Commands — Quick Revision

# 1. File Navigation

| Command | Purpose | Remember |
|---------|---------|----------|
| `pwd` | Print working directory | Where am I? |
| `ls` | List directory contents | What is here? |
| `cd` | Change directory | Move there |
| `mkdir` | Create directory | Create a folder |

### Essential forms

```bash
pwd -P              # physical path, resolves symlinks
ls -lah             # long + all (hidden) + human-readable sizes
cd ..               # parent
cd ~                # home (or just: cd)
cd -                # previous directory
mkdir -p a/b/c      # create nested path
```

**Key Idea:** `-l` long format, `-a` all including hidden, `-h` human-readable sizes.

---

# 2. File Manipulation

| Command | Purpose | Remember |
|---------|---------|----------|
| `cp` | Copy | Make another copy |
| `mv` | Move / Rename | Put it somewhere else |
| `rm` | Delete | Gone forever — no trash bin |
| `cat` | Print file contents | Show me the contents |
| `nano` | Terminal text editor | Edit from the terminal |

```bash
cp -r dir1 dir2         # recursive copy of a directory
cp -a src dst           # archive mode, preserves metadata
mv old.txt new.txt      # rename = move to same location
cat > notes.txt         # create file (Ctrl+D to finish)
cat >> notes.txt        # append
```

### ⚠️ Danger

```bash
rm -rf directory/
```

- `-r` = recursive
- `-f` = force, no confirmation

Deletes everything beneath without asking. **There is no undo.**

---

# 3. Permissions & Ownership

Linux permissions control who can:

```text
read    (r)
write   (w)
execute (x)
```

For three categories:

```text
rwx | r-x | r--
user  group others
```

### Numeric values

| Digit | Permission | Value |
|-------|-----------|-------|
| 7 | rwx | 4+2+1 |
| 6 | rw- | 4+2 |
| 5 | r-x | 4+1 |
| 4 | r-- | 4 |

```bash
chmod 755 script.sh     # owner=rwx, group=r-x, others=r-x
chmod 644 config.txt    # owner=rw-, group=r--, others=r--
chmod u+x script.sh     # symbolic: add execute for owner
chown user:group file   # change owner AND group
chown -R u:g project/   # recursive ownership change
```

### chmod vs chown

```text
chmod → permissions   → What are they allowed to do?
chown → ownership     → Who owns it?
```

> **Trick question:** Does `chown alice app/` give Alice write access?
>
> **Answer:** No. It only changes **ownership**. Access levels are controlled by `chmod`.

---

# 4. Processes

| Command | Purpose | Remember |
|---------|---------|----------|
| `ps` | Process snapshot | Photo 📷 |
| `top` | Live monitor | Live camera 🎥 |
| `kill` | Send signal to PID | Not necessarily force kill |

```bash
ps aux                  # detailed process list
ps aux | grep nginx     # find a specific process
top                     # q=quit, P=sort CPU, M=sort memory, k=kill
kill 1234               # SIGTERM (15) — graceful
kill -9 1234            # SIGKILL (9) — cannot be caught
```

### Important signals

| Signal | Number | Meaning |
|--------|--------|---------|
| SIGHUP | 1 | Reload configuration |
| SIGINT | 2 | Interrupt (Ctrl+C) |
| SIGKILL | 9 | Immediate, uncatchable termination |
| SIGTERM | 15 | Graceful termination (default) |

> **Best practice:** Always try `kill PID` first; use `kill -9` only as a last resort.

---

# 5. Services & Logs (systemd)

| Command | Purpose | Remember |
|---------|---------|----------|
| `systemctl` | Manage services | Control the service |
| `journalctl` | Read service logs | Inspect what happened |

```bash
systemctl status nginx        # is it running?
sudo systemctl start nginx    # start
sudo systemctl stop nginx     # stop
sudo systemctl restart nginx  # restart
sudo systemctl enable nginx   # start at boot
systemctl is-active nginx     # quick check
systemctl is-enabled nginx    # boot check

journalctl -u nginx           # logs for unit nginx (-u = unit)
journalctl -u nginx -f        # follow live (like tail -f)
journalctl -b                 # since last boot
journalctl -n 100             # last 100 entries
journalctl -p err             # errors only
```

**Shortcut:** `sudo systemctl enable --now nginx` = enable at boot **and** start immediately.

---

# 6. Networking

| Command | Purpose | Remember |
|---------|---------|----------|
| `ip` | Interfaces, addresses, routes | Network configuration |
| `ss` | Sockets and ports | Who is listening? |
| `curl` | HTTP/network requests | Make a request |
| `ping` | ICMP reachability | Can packets round-trip? |

```bash
ip a                        # IP addresses (ip addr)
ip link                     # interfaces
ip route                    # routing table

ss -tuln                    # listening TCP/UDP ports
sudo ss -tulpn              # + process using the socket
sudo ss -tulpn | grep :8080 # who occupies port 8080?

curl https://example.com    # GET request
curl -I https://example.com # headers only
curl -v https://example.com # verbose (DNS/TCP/TLS debug)
curl -L https://example.com # follow redirects
curl -X POST -H "Content-Type: application/json" \
     -d '{"name":"Mehdi"}' https://example.com/api/users

ping -c 4 google.com        # send exactly 4 echoes
```

### ss flags

```text
-t = TCP
-u = UDP
-l = listening
-n = numeric (don't resolve names)
-p = show processes (needs sudo)
```

> **Trick question:** Ping fails but the website works. Is the server down?
>
> **Answer:** Not necessarily. ICMP may be blocked by a firewall/security group. Use `curl` for application-level checks.
>
> **Related:** Can Docker run Windows inside a Linux container? No — containers share the host kernel.

---

# 7. Troubleshooting Flow

App on port `8080` is not responding:

```text
Is the process running?      ps aux | grep myapp
      ↓
Is the service running?      systemctl status myapp
      ↓
What do the logs say?        journalctl -u myapp -f
      ↓
Is anything listening?       sudo ss -tulpn | grep :8080
      ↓
Reachable locally?           curl http://localhost:8080
      ↓
Network configuration OK?    ip a && ip route
      ↓
Remote host reachable?       ping 192.168.1.10
```

---

# 8. Mental Models

### Everything is a filesystem

```text
/
├── home
│   └── user
├── etc
├── var
├── tmp
└── usr
```

Navigation commands interact with this hierarchy.

### Program → Process → Service

```text
Program
   ↓
Process (PID)
   ↓
Service (systemd)
   ↓
Logs (journald)
```

### Networking layers

```text
Interface → IP → Route → Connection → Port → Application
   ip        ip    ip       ss          ss      curl/ping
```

---

# Interview Cheat Sheet

| Question | Answer |
|----------|--------|
| Current directory? | `pwd` |
| Hidden files? | `ls -a` |
| Nested directories? | `mkdir -p a/b/c` |
| Copy a directory? | `cp -r src dst` |
| Rename a file? | `mv old new` |
| Dangerous command? | `rm -rf` — recursive force delete, no undo |
| `chmod 755`? | owner rwx, group r-x, others r-x |
| `chmod` vs `chown`? | permissions vs ownership |
| `ps` vs `top`? | snapshot vs live view |
| `kill` vs `kill -9`? | graceful SIGTERM vs uncatchable SIGKILL |
| Restart a service? | `sudo systemctl restart SERVICE` |
| Follow service logs? | `journalctl -u SERVICE -f` |
| Machine's IPs? | `ip a` |
| Routing table? | `ip route` |
| Process on port 8080? | `sudo ss -tulpn \| grep :8080` |
| HTTP request from CLI? | `curl URL` |

---

# One-Line Summary

```text
pwd → ls → cd → mkdir      navigate
cp / mv / rm / cat / nano  manipulate
chmod / chown              permissions / ownership
ps / top / kill            inspect / monitor / signal processes
systemctl / journalctl     manage services / read logs
ip / ss / curl / ping      configure / ports / request / reachability
```

---

# Key Takeaways

- Linux represents almost everything through a **filesystem hierarchy**.
- `mv` both moves **and renames**; unlike `cp`, the original is gone from its old location.
- `rm -rf` has **no trash bin and no undo** — treat it with respect.
- Permissions are `r=4, w=2, x=1` summed per category: **user, group, others**.
- `kill` sends **signals**; the default (`SIGTERM`) is graceful, `SIGKILL` cannot be caught.
- `ps` is a **photo**, `top` is a **live camera**.
- `systemctl` **controls** services; `journalctl` **reads their logs**.
- A failed `ping` does **not** mean a server is down — ICMP can be blocked; verify with `curl`.

> **Remember this sentence for interviews:**
>
> *"Linux administration comes down to four groups: navigate and manipulate files (`pwd`, `ls`, `cd`, `cp`, `mv`, `rm`, `cat`), control access (`chmod` = permissions, `chown` = ownership), manage processes and services (`ps`/`top`/`kill`, `systemctl`/`journalctl`), and troubleshoot networking (`ip`, `ss`, `curl`, `ping`) — following a diagnostic chain from process, to service, to logs, to ports, to HTTP."*
