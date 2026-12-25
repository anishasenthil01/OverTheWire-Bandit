# Bandit Level 1 → Level 2

## Objective
Find the next password stored in a file named `-` in the home directory.

## Command Used

```bash
ls
cat ./-
```

## Approach
1. Used `ls` to identify the file named `-`.
2. Used `cat ./-` to read the file.
3. Retrieved the password for the next level.

## What I Learned
- Handling filenames containing special characters.
- Using `./` to specify a file in the current directory.
- Reading files with unusual names.

## Key Takeaway
Using `./` helps Linux identify `-` as a filename instead of interpreting it as an option.
