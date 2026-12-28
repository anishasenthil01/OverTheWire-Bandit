# Bandit Level 26 → Level 27

## Level Goal

After escaping the restricted shell in the previous level, the objective is to retrieve the password for Bandit 27.

## Commands Used

- `ls -la`
- `whoami`
- `./bandit27-do`
- `cat`

## Step 1: Inspect the Home Directory

Listed all files, including hidden files:

```bash
ls -la
```

Found the executable:

```text
-rwsr-x--- 1 bandit27 bandit26 ... bandit27-do
```

## Step 2: Understand the SUID Binary

Executed:

```bash
./bandit27-do whoami
```

Output:

```text
bandit27
```

This confirmed that the executable runs commands with the privileges of its owner, `bandit27`.

## Step 3: Retrieve the Bandit 27 Password

Executed:

```bash
./bandit27-do cat /etc/bandit_pass/bandit27
```

The command successfully displayed the Bandit 27 password.

## Key Concepts Learned

1. **SUID:** Special Linux permission that allows an executable to run with its owner's privileges.
2. **File Owner:** The user account that owns a file.
3. **Command Execution:** Passing commands as arguments to an executable.
4. **Privilege Context:** The effective user can differ from the account that launched the program.

## What I Learned

This level reinforced how SUID permissions work and how a specially designed executable can provide access to files belonging to another user.
