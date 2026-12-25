# Bandit Level 9 → Level 10

## Objective
Find the password stored in `data.txt`. It is one of the few human-readable strings preceded by several `=` characters.

## Commands Used
```bash
strings data.txt
```

To filter lines containing `=`:
```bash
strings data.txt | grep "=="
```

## Approach
1. Used `strings` to extract readable text from the file.
2. Used `grep` to filter lines containing `=`.
3. Identified the password from the matching output.

## What I Learned
- Extracting readable text using `strings`.
- Searching command output using `grep`.
- Analyzing files containing binary data.

## Key Takeaway
The `strings` command helps extract readable text from binary or non-text files.
