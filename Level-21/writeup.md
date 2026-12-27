# Bandit Level 21 → Level 22

## Level Goal

Find the password for the next level by investigating a cron job that runs automatically.

## Commands Used
ls -la /etc/cron.d/
cat /etc/cron.d/cronjob_bandit22
cat /usr/bin/cronjob_bandit22.sh
cat /tmp/<temporary-file-name>
  
## Approach

1. Explored `/etc/cron.d/` to find the scheduled cron job.
2. Read the `cronjob_bandit22` configuration file.
3. Identified the script executed by the cron job.
4. Inspected the script to understand its operations.
5. Found the temporary file containing the next level's password.

## What I Learned

- Understanding Linux cron jobs.
- Reading cron job configuration files.
- Inspecting shell scripts executed automatically.
- Understanding how scheduled tasks can write data to temporary files.

## Key Takeaway

Cron jobs automate tasks in Linux. By investigating their configuration and scripts, we can understand how scheduled processes work and where they store their output.
