# Command journal

## Day 0 – 11 Dec 2026

| Command | What it does | What I saw |
|---|---|---|
| multipass launch lts --name opslab | Creates an Ubuntu VM called opslab | State: Stopped Release: --  |
| multipass shell opslab | Opens a terminal inside the VM | Prompt changed to ubuntu@opslab |
| whoami | Shows which user I am logged in as | [2K[0A[0EStarting opslab /-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\\|/-\ [2K[0A[0Eubuntu  |
| hostname | Shows the machine's name | opslab  |
| lsb_release -a | Shows the Ubuntu version | Ubuntu 26.04.1 LTS  |
| uname -m | Shows the CPU architecture | aarch64  |
| df -h | Shows disk space in human-readable sizes | /dev/sda1 19G 3.1G 16G 17% /  |
| free -h | Shows memory usage | Mem: 3.8Gi 422Mi 3.3Gi 1.1Mi 253Mi 3.4Gi  |
| sudo apt update && sudo apt upgrade -y | Refreshes the package list and installs updates | 13 packages can be upgraded. Run 'apt list --upgradable' to see them.  |

## Wednesday – 16 Dec 2026: users and groups

| Command | What it does | What I saw |
|---|---|---|
| pwd, cd .., cd | Show folder, go up one, go home | /home/ubuntu, then /home, then back |
| rmdir test | Remove an empty folder | Failed: directory not empty |
| rm -r test | Remove a folder and everything in it | Worked. No undo |
| cat file.txt | Show what's inside a file | hello |
| touch file.txt | Create a file or update its time | Time changed, content stayed |
| sudo adduser opsuser | Create a new user | Asked for a password, created it |
| sudo groupadd devops | Create a new group | Group devops made |
| sudo usermod -aG devops opsuser | Add the user to a group | id showed 1002(devops) |
| su - opsuser, then sudo apt update | Try admin as a normal user | Refused. opsuser can't use sudo. That's correct |

## Thursday – 17 Dec 2026: permissions, and removing users and groups

| Command | What it does | What I saw |
|---|---|---|
| ls -l plan.txt | Shows a file's permissions and owner | -rw-rw-r-- (owner, group, others) |
| chmod 600 plan.txt | Only the owner can read and write | -rw------- |
| chmod 000 plan.txt, then cat | Removes every permission | Permission denied, even for me |
| chmod 644 plan.txt | Owner reads and writes, others only read | cat worked again: secret plan |
| sudo chown opsuser:devops plan.txt | Changes the file's owner and group | Owner became opsuser, group devops |
| ./hi.sh | Runs a script | Permission denied: no x (run) permission |
| chmod +x hi.sh | Adds the run permission | Printed: Hello from my script |
| sudo adduser / groupadd / usermod -aG | Create a user, a group, then add the user to it | id testuser showed testers |
| sudo gpasswd -d testuser testers | Removes a user from a group | testers gone from id |
| sudo deluser --remove-home testuser | Deletes a user and their home folder | User gone. No undo |
| sudo groupdel testers | Deletes a group | Group gone |

**sudo vs su:** sudo runs one command as admin. su switches to another user until exit.
