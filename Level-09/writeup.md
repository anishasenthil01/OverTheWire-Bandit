# Bandit Level 8 → Level 9

## Objective
Find the password in `data.txt`. It is the only line that occurs once.

## Commands Used
```bash
sort data.txt | uniq -u
```

## Approach
1. Used `sort` to arrange the lines alphabetically.
2. Used `uniq -u` to display only lines that appear once.
3. Identified the unique line containing the next password.

## What I Learned
- Sorting text using `sort`.
- Finding unique lines using `uniq -u`.
- Combining commands using a pipe (`|`).

## Key Takeaway
The `uniq -u` command identifies lines that occur only once, and sorting first helps it work correctly.
