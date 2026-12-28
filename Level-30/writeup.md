# Bandit Level 30 → Level 31

## Level Goal

The Git repository contains an empty README file. The objective is to discover the hidden information stored in the repository and retrieve the password for Bandit 31.

## Commands Used

- `git clone`
- `cd`
- `ls -la`
- `cat`
- `git tag -l`
- `git show`

## Step 1: Clone the Repository

Cloned the remote repository into a local directory:

```bash
git clone ssh://bandit30-git@bandit.labs.overthewire.org:2220/home/bandit30-git/repo bandit30-repo
```

## Step 2: Inspect the Repository

Entered the repository:

```bash
cd bandit30-repo
```

Listed the files:

```bash
ls -la
```

Read the README:

```bash
cat README.md
```

Output:

```text
just an epmty file... muahaha
```

The README did not contain useful information.

## Step 3: Discover Git Tags

Listed the available Git tags:

```bash
git tag -l
```

Output:

```text
secret
```

A tag named `secret` was discovered.

## Step 4: Inspect the Tag

Executed:

```bash
git show secret
```

This displayed the information stored in the tagged commit, revealing the password for Bandit 31.

## Key Concepts Learned

1. Git Tags
2. `git tag -l`
3. `git show`
4. Git Commit References
5. Hidden Information in Git Metadata
6. Git Repository Investigation

## What I Learned

Git tags are references to specific commits. Even when the current README is empty, tags can point to older or specially created commits containing useful information.

This level demonstrated why Git tags and repository metadata should also be inspected during security investigations.
