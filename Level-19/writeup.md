# Bandit Level 18 → Level 19

## Level Goal
Retrieve the next password from the `readme` file even though the modified `.bashrc` closes interactive SSH sessions.

## Command Used
```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```

## Approach
1. Tried normal SSH login, but the session was closed.
2. Used SSH to execute the `cat readme` command directly.
3. Retrieved the next level's password from the output.

## What I Learned
- Executing remote commands through SSH.
- Understanding non-interactive SSH sessions.
- Reading remote files without opening an interactive shell.

## Key Takeaway
SSH can execute remote commands directly, even when an interactive login is unavailable.
