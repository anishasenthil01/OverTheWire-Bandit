# Bandit Level 28 → Level 29

## Level Goal

A Git repository is provided on the OverTheWire server. The repository contains a README file with hidden information. The objective is to inspect Git commit history and recover the Bandit 29 password.

## Commands Used

- `git clone`
- `cd`
- `ls -la`
- `cat`
- `git log`
- `git show`

## Step 1: Clone the Git Repository

Cloned the remote repository from the local Ubuntu machine:

```bash
git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo
```

Entered the Bandit 28 password when prompted.

## Step 2: Inspect the Repository

Entered the repository:

```bash
cd repo
```

Listed the files:

```bash
ls -la
```

Found the `README.md` file.

## Step 3: Read the README

Executed:

```bash
cat README.md
```

The README contained the username but the password was hidden and replaced with placeholder characters.

## Step 4: Inspect Git Commit History

Checked the commit history:

```bash
git log --oneline
```

Found three commits:

- `fix info leak`
- `add missing data`
- `initial commit of README.md`

The commit history showed that the README had been modified.

## Step 5: Inspect an Earlier Commit

Inspected the previous commit:

```bash
git show 26663cf
```

The earlier version of the README revealed the password that had been removed from the latest version.

Successfully recovered the Bandit 29 password.

## Key Concepts Learned

1. Git Commit History
2. `git log --oneline`
3. `git show`
4. Git Commit Hash
5. Repository Version History
6. Sensitive Information Exposure
7. Information Leakage through Git History

## What I Learned

Deleting sensitive information from the latest version of a file does not remove it from earlier Git commits. Old commits may still contain confidential information.

This demonstrates why passwords, API keys, private keys, and other secrets should never be committed to a Git repository.
