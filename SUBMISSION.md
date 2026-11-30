# Submission

Fork URL: https://github.com/gabriel-zeta/devops-lab-linux-permissions-gabo.git

## Files to commit

- [X] `fix.sh`: your fix as a script, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. List at least six problems you found. For each: the path, what was wrong, and the risk.

1) Path: `/srv/clippy/confog/app.env`. This was owned by the intern and with mode 666. The intern and every user on the machine could read and modify the production secrets. Representing a big risk.

2) Path: `/srv/clippy/config/`. Also owned by the intern (755). The intern could control the config folder of the secrets, delete, rename or replace.

3) Path: `/srv/clippy` was owned by the intern. That means that the least trusted user owned all the application and could change anything in it.

4) Path: `/srv/clippy/app/releases/`. This path was with mode 700, owned by intern. Mobody conuld enter it, except by the intern. Therefore, the group deploy could not reach the v1/main.py and every deployment failed.

5) Path: `/srv/clippy/app/releases/v1/main.py` with mode 666. That means that any user could have access to the code, creating a dangerous path for malicious script that could run as the app.

6) Path: `/srv/clippy/scripts/deploy.sh` with mode 644. It was owned by intern. The developers could not run the deploy script, leaving the intern as a developer.

### Q2. `deploy` got `Permission denied` even though the script's own permissions looked fine. Which tool showed you the real cause, and what was it? Paste the output that proves it.

**Your answer:**

Tool: `namei -l`. It shows the permissions of every folder in the path.
Cause: `releases/` had mode 70` and was owned by the intern. deploy falls under others , so it had no execution priviledges to enter the folder and could never reach main.py.
Output:
```
$ sudo namei -l /srv/clippy/app/releases/v1/main.py
f: /srv/clippy/app/releases/v1/main.py
drwxr-xr-x root   root   /
drwxr-xr-x root   root   srv
drwxr-xr-x intern intern clippy
drwxr-xr-x intern intern app
drwx------ intern intern releases
drwxr-xr-x intern intern v1
-rw-rw-rw- intern intern main.py
```

### Q3. Explain the SGID bit on a directory in your own words. What happened to a file created in `logs/` before and after you set it?

**Your answer:**

SGID on a directory (the 2 in 2775, shown as s in drwxrwsr-x) makes every new file created inside it inherit the directory's group, instead of the creator's primary group.

Before: a file that `clippy` created in `logs/` got the group `clippy`, so the developers (`devs`) could not use it.
After: a file that `clippy` creates in `logs/` gets the group `devs` automatically, so the developers can read it.

### Q4. Paste the output of `sudo ./verify.sh` after running your `fix.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**
~~~
fix.sh finished. Now run: sudo ./verify.sh
== Secrets ==
PASS  intern can NOT read config/app.env
PASS  clippy (the app) CAN read config/app.env
PASS  config/app.env is root:clippy with mode 640
PASS  config/ can be entered by clippy only (750 root:clippy)
== Logs ==
PASS  logs/ is clippy:devs with SGID (2775)
PASS  a file clippy creates in logs/ gets group devs
PASS  deploy (in devs) can read the logs
PASS  intern can NOT write to logs/
== Deployment ==
PASS  deploy can walk into app/releases/ and list v1
PASS  deploy can execute scripts/deploy.sh
PASS  nobody but root can modify scripts/deploy.sh
PASS  clippy can read main.py but NOT modify it
== Keys ==
PASS  keys/deploy_key is deploy:deploy with mode 600
PASS  intern can NOT read the private key
== Data and backups ==
PASS  clippy can write to data/
PASS  intern can NOT read data/
== Whole tree ==
PASS  no world-writable files or directories
PASS  no setuid or setgid files

ALL CHECKS PASSED (18/18)
~~~

### Q5. Now run `sudo ./panic.sh` and then `sudo ./verify.sh` again. Paste the output, then explain why `chmod -R 777` is never the fix: name two concrete problems `verify.sh` reported.

**Your answer:**
OUTPUT:
~~~
gabo@gz:~/DevOpsIH/Projects/devops-lab-linux-permissions-gabo$ sudo ./panic.sh
sudo ./verify.sh
Running the infamous quick fix: chmod -R 777 /srv/clippy
Done. The deploy works now. What could possibly go wrong?
== Secrets ==
FAIL  intern can NOT read config/app.env
PASS  clippy (the app) CAN read config/app.env
FAIL  config/app.env is root:clippy with mode 640
FAIL  config/ can be entered by clippy only (750 root:clippy)
== Logs ==
FAIL  logs/ is clippy:devs with SGID (2775)
PASS  a file clippy creates in logs/ gets group devs
PASS  deploy (in devs) can read the logs
FAIL  intern can NOT write to logs/
== Deployment ==
PASS  deploy can walk into app/releases/ and list v1
PASS  deploy can execute scripts/deploy.sh
FAIL  nobody but root can modify scripts/deploy.sh
FAIL  clippy can read main.py but NOT modify it
== Keys ==
FAIL  keys/deploy_key is deploy:deploy with mode 600
FAIL  intern can NOT read the private key
== Data and backups ==
PASS  clippy can write to data/
FAIL  intern can NOT read data/
== Whole tree ==
FAIL  no world-writable files or directories
PASS  no setuid or setgid files

11 CHECK(S) FAILED (7 passed)
~~~
`chmod -R 777` hides the real problem and gives everyone full access. Two problems `verify.sh` reported:

1) `intern can NOT read config/app.env` FAILED: anyone can read the secrets.
2) `intern can NOT read the private key` FAILED: anyone can steal the deploy key.


### Q6. **Tear down.** Paste the output of `sudo ./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**
~~~
gabo@gz:~/DevOpsIH/Projects/devops-lab-linux-permissions-gabo$ sudo ./teardown.sh
sudo ./verify-teardown.sh
Lab environment removed.
PASS  user clippy is gone
PASS  user deploy is gone
PASS  user intern is gone
PASS  group devs is gones
PASS  /srv/clippy is gone

TEARDOWN VERIFIED (5/5)
~~~
