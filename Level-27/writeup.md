# Bandit Level 27 → Level 28

## Level Goal

A Git repository is available on the OverTheWire server. The objective is to clone the repository from the local machine and find the password for Bandit 28.

## Commands Used

- `mkdir`
- `cd`
- `pwd`
- `git clone`
- `ls`
- `cat`

## Step 1: Create a Local Working Directory

Created a directory on the local Ubuntu machine:

```bash
mkdir -p ~/bandit-level27
cd ~/bandit-level27
```

Verified the working directory:

```bash
pwd
```

## Step 2: Clone the Git Repository

Used the Git SSH URL and port 2220:

```bash
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
```

Entered the Bandit 27 password when prompted.

The repository was successfully cloned.

## Step 3: Inspect the Repository

Entered the cloned repository:

```bash
cd repo
```

Listed the files:

```bash
ls -la
```

Found the `README.md` file.

## Step 4: Read the README

Executed:

```bash
cat README.md
```

The README contained the password for Bandit 28.

## Key Concepts Learned

1. Git Repository
2. Git Clone
3. SSH Authentication
4. Remote Repository Access
5. Local Working Directory
6. README Files

## What I Learned

This level introduced remote Git repositories and demonstrated how to clone a repository using SSH authentication and inspect its contents to retrieve information.
