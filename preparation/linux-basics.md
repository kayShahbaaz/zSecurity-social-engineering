# Preparation - Linux Basics

## Kali Linux Basics

Kali is Debian-based and comes loaded with security tools. The default desktop is XFCE — lightweight and gets out of the way.

### Key directories

| Path | What's there |
|---|---|
| `/home/kali` | My home directory |
| `/usr/share` | Installed tool data (wordlists, scripts, etc.) |
| `/etc` | Config files |
| `/tmp` | Temp files — cleared on reboot |
| `/var/log` | System and service logs |

### Package management

```bash
sudo apt update            # refresh package lists
sudo apt upgrade           # install updates
sudo apt install <tool>    # install a package
sudo apt remove <tool>     # remove a package
```

---

## The Linux Terminal & Basic Linux Commands

The terminal is where everything happens. No way around it.

### Navigation

```bash
pwd                  # where am I right now
ls                   # list files here
ls -la               # list all files including hidden, with permissions
cd /path/to/dir      # go to a directory
cd ..                # up one level
cd ~                 # go home
```

### Files and directories

```bash
touch file.txt           # create empty file
mkdir folder             # create directory
cp file.txt /tmp/        # copy
mv file.txt /tmp/        # move or rename
rm file.txt              # delete file
rm -rf folder/           # delete folder recursively (no undo)
cat file.txt             # print contents
nano file.txt            # edit in nano
```

### Searching

```bash
find / -name "file.txt"         # search filesystem live
locate file.txt                 # search from index (fast)
grep "keyword" file.txt         # search inside a file
grep -r "keyword" /path/        # search recursively
```

### Permissions

```bash
chmod +x script.sh       # make executable
chmod 755 script.sh      # rwx for owner, rx for group/others
chown kali:kali file     # change owner
```

### Networking

```bash
ip a                     # show interfaces and IPs
ifconfig                 # same (older tool)
ping 8.8.8.8             # test connectivity
ss -tulpn                # open ports and owning processes
```

### Useful shortcuts

```bash
Ctrl+C    # kill current process
Ctrl+L    # clear terminal
Tab       # autocomplete
!!        # repeat last command
sudo !!   # repeat last command as root
command > file.txt    # redirect output to file
command | grep word   # pipe output into grep
```

---


_@kayShahbaaz (kayn0x)_
