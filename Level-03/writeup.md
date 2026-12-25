# Bandit Level 2 → Level 3

## Objective
Find the password stored in a file with spaces in its filename.

## Commands Used

```bash
ls
cat "spaces in this filename"
```

## Approach
1. Used `ls` to list files in the home directory.
2. Identified the filename containing spaces.
3. Used quotation marks around the filename.
4. Read the file contents to retrieve the next password.

## What I Learned
- Handling filenames containing spaces.
- Using quotation marks in Linux commands.
- Reading files with unusual filenames.

## Key Takeaway
Quotation marks help Linux treat a filename containing spaces as a single argument.
