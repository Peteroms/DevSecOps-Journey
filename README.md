# DevOps Journey

My hands-on path from Linux fundamentals to DevOps and DevSecOps.
Every phase is documented with what I built, what I learned, and what broke.

## Roadmap

- [ ] 01 - Linux and Bash
- [ ] 02 - Git and GitHub
- [ ] 03 - Networking basics
- [ ] 04 - Docker
- [ ] 05 - CI/CD (Jenkins, GitHub Actions)
- [ ] 06 - Cloud (AWS)
- [ ] 07 - Terraform and Ansible
- [ ] 08 - Kubernetes
- [ ] 09 - Monitoring and logging
- [ ] 10 - DevSecOps

## 01 - Linux and Bash

### What I did
- Practiced navigation, files, and permissions (`chmod`, `ls -l`)
- Wrote a system info script (`01-linux/project/src/app.sh`)
- Used text tools: `grep`, `cut`, `sort`, `wc`, `journalctl`

### What I learned
- Permission strings: owner / group / others, r=4 w=2 x=1
- `chmod 640` = owner read+write, group read, others nothing
- `/etc/passwd` is world-readable (account info needed by many programs);
  `/etc/shadow` is restricted because it holds password hashes
  (least privilege).

### Problems I hit
- Understanding the relationship between Linux system configuration and user management, interpreting account attributes and distinguishing betwwen privileged system accounts and service accounts.

### Lab 4 - Users, groups and sudo

**Goal:** understand access control and least privilege on Linux.

#### Commands used

| Command | Purpose |
|---|---|
| `sudo useradd -m -s /bin/bash devtest` | Create a user with a home directory and bash shell |
| `sudo passwd devtest` | Set the user's password |
| `sudo groupadd developers` | Create a group |
| `sudo usermod -aG developers devtest` | Add user to a group (`-a` appends, so existing groups are kept) |
| `id devtest` | Show a user's UID, GID and groups |
| `sudo mkdir /srv/shared` | Create a shared directory |
| `sudo chgrp developers /srv/shared` | Change the group owner |
| `sudo chmod 770 /srv/shared` | Owner and group: full access, others: none |
| `ls -ld /srv/shared` | Verify owner, group and permissions of the directory itself |
| `su - devtest` | Switch to another user with a fresh login |
| `sudo ls /root` | Test whether a user can run commands as root |
| `sudo usermod -aG sudo devtest` | Grant sudo rights |
| `sudo gpasswd -d devtest sudo` | Remove a user from a group |
| `sudo grep devtest /var/log/auth.log` | Review failed or successful sudo attempts |
| `ps -u devtest` | List processes owned by a user |
| `sudo kill <PID>` / `sudo pkill -u devtest` | Stop a process / all of a user's processes |
| `sudo userdel -r devtest` | Delete the user and their home directory |
| `sudo groupdel developers` | Delete the group |

#### What I did
1. Created a test user and a `developers` group, and added the user to it.
2. Created `/srv/shared` (owned by root, group `developers`) with mode `770`.
3. Logged in as `devtest` and confirmed access to the shared folder through
   group membership.
4. Ran `sudo ls /root` as `devtest` and got "devtest is not in the sudoers file".
5. Added `devtest` to the `sudo` group; `sudo ls /root` then worked after
   entering the user's own password.
6. Reversed the change and cleaned up all test accounts and folders.

#### What I learned
- Access comes from **group membership**, not from owning the file. The folder
  is owned by root; `devtest` gets in through the `developers` group.
- Permission `770` = owner `rwx`, group `rwx`, others none.
- `sudo` doesn't make a user root. It lets them run commands as root, using
  **their own password**, and every attempt is logged.
- Group changes apply at the next login, which is why `su - devtest` (a fresh
  login) picked them up.
- **Least privilege:** give users only the access they need, and remove it
  when it's no longer needed.

#### Problems I hit
- **`userdel: user devtest is currently used by process 7483`**
  - Cause: the `devtest` shell session was still open.
  - Fix: found it with `ps -u devtest`, exited the session (or used
    `sudo kill <PID>`; `kill -9` only as a last resort), then reran `userdel`.
  - Lesson: a user can't be deleted while they have running processes.

  ### Lab 5 - Processes

| Command | Purpose |
|---|---|
| `ps aux` / `ps -ef --forest` | List processes / show parent-child tree |
| `command &` | Run a command in the background |
| `jobs` | List background jobs of the current shell |
| `top` | Live view of CPU and memory usage |
| `kill <PID>` | Send SIGTERM (graceful stop) |
| `kill -9 <PID>` | Send SIGKILL (forced stop, no cleanup) |
| `pgrep` / `pkill` | Find or kill processes by name |

**Learned:**
- `&` runs a job in the background
- SIGTERM lets a program clean up; SIGKILL cannot be caught, so use it last
- Every process has a parent (PPID); a user can't be deleted while their processes run
- Security: investigate unknown high-CPU processes (`ps -fp`, `/proc/<PID>/exe`, `ss -tulpn`)