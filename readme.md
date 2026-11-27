# Linux Cheatsheet

A practical, visually friendly cheat sheet of essential Linux commands for **Debian-based distros** (Debian, Ubuntu, Mint...).

🌐 **Live version:** https://gabriele-1.github.io/linux-cheatsheet/

## What's inside

| Section | Highlights |
|---|---|
| 📦 Package Management | `apt`, `dpkg` — install, remove, purge, fix broken deps |
| ⚙️ Processes | `ps`, `top`/`htop`, `kill`, `pkill`, job control |
| 📁 Files & Navigation | `ls`, `cd`, `cp`, `mv`, `rm`, `mkdir` |
| 📝 Viewing & Editing Text | `cat`, `less`, `head`/`tail`, `nano`, `vim` |
| 🔐 Permissions | `chmod`, `chown`, numeric modes |
| 💻 System & Disk | `df`, `du`, `free`, `uname`, `uptime` |
| 🌍 Networking | `ping`, `ip`, `curl`, `ss` |
| 🚀 Misc / Power User | `grep`, `find`, `man`, `history`, `systemctl`, `tar` |

Every command includes a short explanation — and many come with realistic
terminal examples showing what the output actually looks like.

## Quick taste

```bash
sudo apt update && sudo apt upgrade   # refresh + upgrade packages
kill -9 <PID>                         # force-kill a stubborn process
df -h                                 # check disk space
ss -tuln                              # list listening ports
