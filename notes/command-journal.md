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

## Saturday – 19 Dec 2026: packages, services and nginx

| Command | What it does | What I saw |
|---|---|---|
| sudo apt update | Refreshes the list of available software | Package lists updated |
| sudo apt install -y nginx | Installs the nginx web server | nginx installed |
| systemctl status nginx | Checks whether the service is running | active (running) |
| curl localhost | Fetches the web page in the terminal | HTML with "Welcome to nginx!" |
| sudo systemctl stop nginx, then curl | Switches the service off | Connection refused |
| sudo systemctl start nginx | Switches it back on | Page came back |
| sudo cp nginx.conf nginx.conf.bak | Backs up the config before changing it | Backup made |
| echo "this is broken;" \| sudo tee -a nginx.conf | Breaks the config on purpose | Line added to the end |
| sudo systemctl restart nginx | Restarts so nginx reads its config | Job for nginx.service failed |
| sudo journalctl -u nginx -n 20 | Reads the service's recent logs | unknown directive, with the line number |
| sudo nginx -t | Tests the config without starting | Pointed at the same bad line |
| cp nginx.conf.bak nginx.conf, then restart | Restores the backup | syntax is ok, page back |

## Monday – 21 Dec 2026: SSH keys

| Command | What it does | What I saw |
|---|---|---|
| ls -l ~/.ssh | Lists my existing SSH keys | Checked before making a new one, so I didn't overwrite my GitHub key |
| ssh-keygen -t ed25519 -f ~/.ssh/opslab_key -C "lakshan-opslab" | Creates a key pair just for opslab | Made opslab_key (private) and opslab_key.pub (public), plus a randomart picture |
| ls -l ~/.ssh/opslab_key* | Shows the two key files | Private key is -rw------- (600): only I can read it |
| multipass list | Shows the VM's IP address | 192.168.252.2 |
| multipass exec ... authorized_keys | Puts my public key on the server | No output, which means it worked |
| ssh -i ~/.ssh/opslab_key ubuntu@192.168.252.2 | Logs in with my key, no password | Asked to trust the server's fingerprint (yes), then the Ubuntu welcome message |
| whoami && hostname | Checks where I am | ubuntu, opslab |
| ~/.ssh/config entry "Host opslab" | Creates a shortcut | Now `ssh opslab` logs me straight in |

**Mistake I made:** I first ran ssh-keygen inside the VM, so the key was created on the server instead of my Mac, and step 5 said "No such file or directory". Fix: exit to the Mac (prompt ends in %) and create the key there. Lesson: always check the prompt before running a command.

**How it works:** the private key stays on my Mac and is never shared. The public key goes on the server in ~/.ssh/authorized_keys. On AWS, the public key is added for you when the server is created.

## Saturday – 26 Dec 2026: locking down SSH and running my own service

| Command | What it does | What I saw |
|---|---|---|
| sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak | Backs up the SSH server settings | Backup made |
| sudo sshd -T \| grep -E "passwordauthentication\|permitrootlogin" | Shows the settings SSH is actually using | Checked before and after the change |
| printf ... \| sudo tee /etc/ssh/sshd_config.d/99-hardening.conf | Turns off password logins and root login | PasswordAuthentication no, PermitRootLogin no |
| sudo sshd -t | Tests the SSH config | No output, config OK |
| sudo systemctl restart ssh | Applies the new settings | Key login still worked |
| ssh -o PubkeyAuthentication=no ... ubuntu@IP | Tries to log in with a password only | Permission denied (publickey): keys only now |
| sudo tee /etc/systemd/system/opswatch-web.service | Creates my own service (Python web server on port 8080) | Service file written |
| sudo systemctl daemon-reload | Makes systemd read new or changed service files | Needed after every edit |
| sudo systemctl enable --now opswatch-web | Starts the service now and at every boot | active (running) |
| curl localhost:8080 | Checks the service answers | <h1>OpsWatch test service</h1> |
| sudo pkill -9 -f "http.server 8080" | Simulates a crash | New Main PID: systemd restarted it (Restart=on-failure) |
| sed -i python3 -> python9, then restart | Breaks the config on purpose | Service failed |
| sudo journalctl -u opswatch-web -n 20 | Reads the service's logs | No such file or directory, status=203/EXEC |
| sed -i python9 -> python3, reload, restart | Fixes it | curl worked again |

## Saturday – 26 Dec 2026: locking down SSH and running my own service

| Command | What it does | What I saw |
|---|---|---|
| sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak | Backs up the SSH server settings | Backup made |
| sudo sshd -T \| grep -E "passwordauthentication\|permitrootlogin" | Shows the settings SSH is actually using | Checked before and after the change |
| printf ... \| sudo tee /etc/ssh/sshd_config.d/99-hardening.conf | Turns off password logins and root login | PasswordAuthentication no, PermitRootLogin no |
| sudo sshd -t | Tests the SSH config | No output, config OK |
| sudo systemctl restart ssh | Applies the new settings | Key login still worked |
| ssh -o PubkeyAuthentication=no ... ubuntu@IP | Tries to log in with a password only | Permission denied (publickey): keys only now |
| sudo tee /etc/systemd/system/opswatch-web.service | Creates my own service (Python web server on port 8080) | Service file written |
| sudo systemctl daemon-reload | Makes systemd read new or changed service files | Needed after every edit |
| sudo systemctl enable --now opswatch-web | Starts the service now and at every boot | active (running) |
| curl localhost:8080 | Checks the service answers | <h1>OpsWatch test service</h1> |
| sudo pkill -9 -f "http.server 8080" | Simulates a crash | New Main PID: systemd restarted it (Restart=on-failure) |
| sed -i python3 -> python9, then restart | Breaks the config on purpose | Service failed |
| sudo journalctl -u opswatch-web -n 20 | Reads the service's logs | No such file or directory, status=203/EXEC |
| sed -i python9 -> python3, reload, restart | Fixes it | curl worked again |

## Saturday – 26 Dec 2026: locking down SSH and running my own service

| Command | What it does | What I saw |
|---|---|---|
| sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak | Backs up the SSH server settings | Backup made |
| sudo sshd -T \| grep -E "passwordauthentication\|permitrootlogin" | Shows the settings SSH is actually using | Checked before and after the change |
| printf ... \| sudo tee /etc/ssh/sshd_config.d/99-hardening.conf | Turns off password logins and root login | PasswordAuthentication no, PermitRootLogin no |
| sudo sshd -t | Tests the SSH config | No output, config OK |
| sudo systemctl restart ssh | Applies the new settings | Key login still worked |
| ssh -o PubkeyAuthentication=no ... ubuntu@IP | Tries to log in with a password only | Permission denied (publickey): keys only now |
| sudo tee /etc/systemd/system/opswatch-web.service | Creates my own service (Python web server on port 8080) | Service file written |
| sudo systemctl daemon-reload | Makes systemd read new or changed service files | Needed after every edit |
| sudo systemctl enable --now opswatch-web | Starts the service now and at every boot | active (running) |
| curl localhost:8080 | Checks the service answers | <h1>OpsWatch test service</h1> |
| sudo pkill -9 -f "http.server 8080" | Simulates a crash | New Main PID: systemd restarted it (Restart=on-failure) |
| sed -i python3 -> python9, then restart | Breaks the config on purpose | Service failed |
| sudo journalctl -u opswatch-web -n 20 | Reads the service's logs | No such file or directory, status=203/EXEC |
| sed -i python9 -> python3, reload, restart | Fixes it | curl worked again |
