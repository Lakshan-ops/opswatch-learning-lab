# Failure note 3: opswatch-web won't start (26 Dec 2026)

**Impact:** My test web service on port 8080 was down.

**What I saw:** `systemctl status opswatch-web` showed failed. Restarting didn't help.

**Investigation:** `journalctl -u opswatch-web` showed "No such file or directory" and status=203/EXEC: systemd couldn't launch the program in ExecStart.

**Cause:** ExecStart pointed to /usr/bin/python9, which doesn't exist. I changed it on purpose.

**Fix:** Changed it back to /usr/bin/python3, ran `systemctl daemon-reload`, restarted, and confirmed with curl.

**Compare:** When I killed the process with `pkill -9`, it came back by itself because of Restart=on-failure. A crash heals itself; a wrong config keeps failing until a person reads the logs and fixes it.

**Prevention:** Check the path in ExecStart exists (`ls -l /usr/bin/python3`), and run `daemon-reload` after every edit.
