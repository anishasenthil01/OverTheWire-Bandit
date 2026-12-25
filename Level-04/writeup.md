# Bandit Level 3 → Level 4

## Objective
Find the password stored in a hidden file inside the `inhere` directory.

## Commands Used

```bash
ls
cd inhere
ls -a
cat .hidden
```

## Approach
1. Used `ls` to locate the `inhere` directory.
2. Used `cd inhere` to enter the directory.
3. Used `ls -a` to display hidden files.
4. Identified the `.hidden` file.
5. Used `cat .hidden` to read its contents.

## What I Learned
- Navigating directories using `cd`.
- Listing hidden files using `ls -a`.
- Identifying hidden files in Linux.

## Key Takeaway
In Linux, filenames beginning with a dot (`.`) are hidden by default. Use `ls -a` to display them.
