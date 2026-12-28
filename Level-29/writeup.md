# Bandit Level 29 → Level 30

## Level Goal

The password for Bandit 30 is stored in a Git repository. The default branch does not reveal the password. The objective is to inspect the available Git branches and find the hidden information.

## Commands Used

- `git clone`
- `cd`
- `ls`
- `cat`
- `git branch -a`
- `git switch`

## Step 1: Clone the Repository

Cloned the remote repository into a separate local directory:

```bash
git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo bandit29-repo
```

Entered the Bandit 29 password when prompted.

## Step 2: Inspect the Repository

Entered the repository:

```bash
cd bandit29-repo
```

Listed the files:

```bash
ls -la
```

Read the README:

```bash
cat README.md
```

The README contained:

```text
username: bandit30
password: <no passwords in production!>
```

The password was not available in the default branch.

## Step 3: Inspect Git Branches

Listed all local and remote branches:

```bash
git branch -a
```

Available branches:

```text
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/dev
  remotes/origin/master
  remotes/origin/sploits-dev
```

This revealed additional remote branches that could contain useful information.

## Step 4: Investigate Other Branches

Attempted to read `origin/master` directly using `cat`, but it was not a file. Git branches must be accessed using Git commands.

Switched to the development branch:

```bash
git switch dev
```

Inspected the README:

```bash
cat README.md
```

## Key Concepts Learned

1. Git Repository Cloning
2. Local and Remote Branches
3. `git branch -a`
4. `git switch`
5. Branch References
6. Information Exposure in Git Repositories

## What I Learned

Git branches maintain different versions of project files. The default branch may not contain all available information. Inspecting other branches is useful during Git repository security investigations.

## Result

Password retrieval and final verification to be completed.
