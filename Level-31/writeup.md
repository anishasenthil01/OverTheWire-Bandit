

# Bandit Level 31 → Level 32

## Level Goal

Push a file named `key.txt` to the remote Git repository with the exact content:

```text
May I come in?
```

The file must be pushed to the `master` branch.

## Commands Used

```bash
git clone ssh://bandit31-git@bandit.labs.overthewire.org:2220/home/bandit31-git/repo bandit31-repo
cd bandit31-repo
cat README.md
cat .gitignore
echo "May I come in?" > key.txt
git add key.txt
git add -f key.txt
git status
git commit -m "Add key.txt"
git push origin master
```

## Steps

1. Cloned the remote Git repository using the Bandit 31 credentials.
2. Read `README.md` to understand the required filename, content, and branch.
3. Created `key.txt` with the exact required text.
4. Tried `git add key.txt`, but Git ignored the file because `.gitignore` contained a rule matching `.txt` files.
5. Used `git add -f key.txt` to force-add the ignored file.
6. Verified the staged file using `git status`.
7. Committed the file using `git commit`.
8. Pushed the commit to the `master` branch.

## Important Concepts

- **Git clone:** Copies a remote repository to the local machine.
- **Git status:** Shows modified, staged, and untracked files.
- **.gitignore:** Specifies files Git should ignore.
- **git add -f:** Force-adds a file even if it matches a `.gitignore` rule.
- **Git commit:** Saves staged changes as a commit.
- **Git push:** Sends local commits to a remote repository.
- **Pre-receive hook:** A server-side Git hook that can validate incoming pushes.

## Important Observation

The remote server displayed:

```text
Well done! Here is the password for the next level:
```

After validation, the server rejected the push with:

```text
remote rejected
(pre-receive hook declined)
```

This rejection is expected in this challenge. The server-side validation succeeded and revealed the next-level password.

## What I Learned

I learned how `.gitignore` affects Git staging, how to force-add ignored files, and how commits are pushed to remote repositories. I also understood how server-side Git hooks can validate submissions.

