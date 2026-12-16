# Linux & DevOps Complete Learning Repository

A practical beginner-to-advanced Linux curriculum for Ubuntu and RHEL-family systems, covering Linux administration, RHCSA/RHCE skills, networking, security, automation and DevOps.

## Learning approach
Each module includes concepts, command syntax, practical examples, hands-on labs, troubleshooting and interview questions. Use a disposable VM and take snapshots before storage, firewall or boot changes.

## Curriculum

| # | Module | Guide |
|---|---|---|
| 01 | Linux fundamentals and architecture | [01-linux-fundamentals](topics/01-linux-fundamentals.md) |
| 02 | Filesystem and file management | [02-files-and-directories](topics/02-files-and-directories.md) |
| 03 | Text processing and search | [03-text-processing](topics/03-text-processing.md) |
| 04 | stdin, stdout, stderr and pipes | [04-redirection-and-pipes](topics/04-redirection-and-pipes.md) |
| 05 | Users and groups | [05-users-and-groups](topics/05-users-and-groups.md) |
| 06 | Permissions, ownership and ACL | [06-permissions-and-acl](topics/06-permissions-and-acl.md) |
| 07 | Packages and repositories | [07-package-management](topics/07-package-management.md) |
| 08 | Processes and jobs | [08-process-management](topics/08-process-management.md) |
| 09 | systemd and services | [09-systemd-services](topics/09-systemd-services.md) |
| 10 | Disks, filesystems, swap and LVM | [10-storage-and-lvm](topics/10-storage-and-lvm.md) |
| 11 | Networking, DNS and firewall | [11-networking](topics/11-networking.md) |
| 12 | SSH, SCP, SFTP and jump hosts | [12-ssh-and-remote-access](topics/12-ssh-and-remote-access.md) |
| 13 | Cron and task scheduling | [13-scheduling](topics/13-scheduling.md) |
| 14 | Logs and troubleshooting | [14-logs-and-troubleshooting](topics/14-logs-and-troubleshooting.md) |
| 15 | CPU, memory and performance | [15-performance-monitoring](topics/15-performance-monitoring.md) |
| 16 | Bash scripting | [16-bash-scripting](topics/16-bash-scripting.md) |
| 17 | Advanced filesystem, NFS and quotas | [17-advanced-filesystems](topics/17-advanced-filesystems.md) |
| 18 | Linux security hardening | [18-security-hardening](topics/18-security-hardening.md) |
| 19 | Nginx and Apache | [19-web-servers](topics/19-web-servers.md) |
| 20 | MySQL and PostgreSQL | [20-databases](topics/20-databases.md) |
| 21 | Backup and recovery | [21-backup-and-recovery](topics/21-backup-and-recovery.md) |
| 22 | Advanced networking and RHCE | [22-advanced-networking](topics/22-advanced-networking.md) |
| 23 | Ansible automation | [23-ansible](topics/23-ansible.md) |
| 24 | Virtualization | [24-virtualization](topics/24-virtualization.md) |
| 25 | Docker and Compose | [25-docker](topics/25-docker.md) |
| 26 | Kubernetes | [26-kubernetes](topics/26-kubernetes.md) |
| 27 | Git, CI/CD and DevOps | [27-cicd-and-devops](topics/27-cicd-and-devops.md) |
| 28 | RHCSA/RHCE practical labs | [28-rhcsa-rhce-labs](topics/28-rhcsa-rhce-labs.md) |
| 29 | Production troubleshooting checklist | [29-production-troubleshooting](topics/29-production-troubleshooting.md) |

## Lab environment
Recommended: 2–3 Ubuntu Server or Rocky Linux VMs, a private virtual network, snapshots, and a non-root sudo user. Example addresses in lab guides are placeholders; replace them with your own subnet.

## Important safety
Do not run destructive disk, partition, filesystem, firewall or SSH-hardening commands on a production server without a tested rollback plan and console access. Never commit passwords, private SSH keys, API tokens or database secrets.

## Platform notes
Ubuntu/Debian examples use `apt`, Netplan and commonly UFW. RHEL/Rocky/AlmaLinux examples use `dnf`, NetworkManager and commonly firewalld; SELinux is central on RHEL-family systems.