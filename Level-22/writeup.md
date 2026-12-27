# Bandit Level 22 → Level 23

## Level Goal

Retrieve the next level's password by investigating a cron job that automatically executes a shell script.

## Commands Used

```bash
cat /etc/cron.d/cronjob_bandit23
cat /usr/bin/cronjob_bandit23.sh
echo I am user bandit23 | md5sum
cat /tmp/<generated-hash>
```

## Approach

1. Checked `/etc/cron.d/` to identify the scheduled cron job.
2. Inspected the `cronjob_bandit23.sh` script.
3. Understood how `whoami` identifies the user running the script.
4. Used `md5sum` to generate the temporary filename.
5. Retrieved the next level's password from the generated temporary file.

## What I Learned

- Understanding cron job execution.
- Reading and analyzing shell scripts.
- Using `whoami` to identify the current user.
- Generating MD5 hashes using `md5sum`.
- Understanding how scripts use dynamic filenames.

## Key Takeaway

Cron jobs can automate scripts that process and store sensitive information. Understanding script logic helps identify where the output is stored.
