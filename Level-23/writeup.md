# Bandit Level 23 → Level 24

## Level Goal

Retrieve the next level's password by understanding a cron job that executes and deletes scripts automatically.

## Commands Used

```bash
ls -la /etc/cron.d/
cat /etc/cron.d/cronjob_bandit24
cat /usr/bin/cronjob_bandit24.sh
nano /tmp/getpass.sh
chmod +x /tmp/getpass.sh
cp /tmp/getpass.sh /var/spool/bandit24/foo/
cat /tmp/myresult
```

## Approach

1. Inspected the cron configuration to identify the scheduled job.
2. Read the shell script executed by the cron job.
3. Identified the directory monitored by the cron job.
4. Created my own Bash script using `nano`.
5. Added commands to read the Bandit24 password and save it to a temporary file.
6. Used `chmod +x` to make the script executable.
7. Copied the script into the cron monitoring directory.
8. Waited for cron to execute the script.
9. Retrieved the password from the temporary file.
10. Successfully logged in to Bandit24.

## What I Learned

- Creating Bash shell scripts.
- Understanding the Bash shebang (`#!/bin/bash`).
- Changing file permissions using `chmod`.
- Understanding cron job automation.
- Working with Linux directory permissions.
- Understanding script execution under another user's permissions.

## Key Takeaway

Cron jobs can execute scripts automatically with the permissions of the configured user. Understanding Linux permissions and script execution helps identify how automated processes work.

## Status

Completed
