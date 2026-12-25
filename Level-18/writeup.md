# Bandit Level 17 → Level 18

## Objective
Find the only line that has changed between `passwords.old` and `passwords.new`.

## Command Used
```bash
diff passwords.old passwords.new
```

## Approach
1. Identified the two files in the home directory.
2. Used `diff` to compare their contents.
3. Found the line that was different.
4. Retrieved the next level's password.

## What I Learned
- Comparing files using `diff`.
- Identifying changes between two text files.
- Analyzing differences in file contents.

## Key Takeaway
The `diff` command helps identify differences between two files by displaying their changed lines.
