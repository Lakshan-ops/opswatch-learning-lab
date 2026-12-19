# Failure note 2: nginx won't start (19 Dec 2026)

**Impact:** The web server was down. curl localhost: Connection refused.

**What I saw:** `systemctl restart nginx` said "Job for nginx.service failed", which doesn't say why.

**Investigation:** `journalctl -u nginx` showed "unknown directive" with a line number in /etc/nginx/nginx.conf. `nginx -t` confirmed the same line.

**Cause:** An invalid line ("this is broken;") at the end of the config. I added it on purpose.

**Fix:** Restored the backup (nginx.conf.bak), checked with `nginx -t`, restarted, and confirmed with curl.

**Prevention:** Always back up a config before editing it, and run `nginx -t` before restarting.
