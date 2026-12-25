# Bandit Level 13 → Level 14

## Objective
Log in to Bandit Level 14 using the provided SSH private key instead of a password.

## Command Used
```bash
ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org
```

## Approach
1. Identified the provided SSH private key.
2. Used the `-i` option to specify the private key.
3. Connected to the Bandit server as `bandit14`.
4. Accessed the next level without using a password.

## What I Learned
- Understanding SSH private keys.
- Connecting to remote systems using key-based authentication.
- Using the `-i` option in SSH.

## Key Takeaway
SSH supports key-based authentication, allowing users to connect securely using a private key.
