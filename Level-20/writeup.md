# Bandit Level 19 → Level 20

## Level Goal
Use the setuid binary `bandit20-do` to execute a command as another user and retrieve the next password.

## Commands Used
```bash
ls -l
./bandit20-do
./bandit20-do whoami
./bandit20-do cat /etc/bandit_pass/bandit20
```

## Approach
1. Identified the setuid binary using `ls -l`.
2. Executed the binary to understand its usage.
3. Used `whoami` to verify that commands run as `bandit20`.
4. Read the next level's password file.

## What I Learned
- Setuid (SUID) permissions.
- How Linux executes commands with another user's privileges.
- Basic Linux file permissions.

## Key Takeaway
A setuid program can execute commands with the permissions of its file owner.
