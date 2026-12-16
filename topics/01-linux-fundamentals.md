# 01 — Linux Fundamentals

## What is Linux?
Linux is an open-source kernel. A Linux distribution combines the kernel, system utilities, package manager and applications (Ubuntu, Debian, Rocky Linux, RHEL).

## Architecture
- Hardware: CPU, RAM, disks, NIC.
- Kernel: processes, memory, devices, networking and filesystems.
- Shell: command interpreter such as Bash.
- User space: commands, services and applications.

## Identify your system
```bash
cat /etc/os-release
uname -a
hostnamectl
whoami
id
pwd
date
uptime
lscpu
free -h
lsblk
```

## Help
```bash
man ls
ls --help
which bash
type cd
```

## Run commands safely
```bash
echo "Hello Linux"
printf 'User: %s\n' "$USER"
sudo -v
```

## Practice
1. Identify distribution, kernel, hostname and current user.
2. Record CPU count, RAM and root filesystem size.
3. Find the manual page for `uname` and explain `-r`.

## Interview check
- Kernel vs distribution?
- What is a shell?
- What does `sudo` do?
- Difference between `uname -r` and `cat /etc/os-release`?
