# Failure note 1: Permission denied (17 Dec 2026)

**What failed:** `cat plan.txt` and `./hi.sh` both said "Permission denied". Earlier, opsuser running `sudo apt update` was refused.

**Why:** I set plan.txt to 000, so nobody could read it, not even me. New scripts have no run (x) permission by default. opsuser isn't in the sudo group, so it can't run admin commands.

**Fix:** `chmod 644 plan.txt` and `chmod +x hi.sh`. The sudo refusal is correct: a normal user shouldn't be an admin.

**Lesson:** Permissions are set separately for the owner, the group and everyone else. "Permission denied" is often the system working as intended.
