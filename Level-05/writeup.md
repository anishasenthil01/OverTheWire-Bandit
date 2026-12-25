# Bandit Level 4 → Level 5

## Objective
Find the only human-readable file inside the `inhere` directory.

## Commands Used

```bash
cd inhere
file ./*
cat ./-file07
```

## Approach
1. Entered the `inhere` directory.
2. Used `file ./*` to identify the file types.
3. Found the human-readable file.
4. Used `cat` to read its contents.

## What I Learned
- Identifying file types using `file`.
- Using wildcards (`*`) to work with multiple files.
- Finding human-readable text files.

## Key Takeaway
The `file` command helps identify file types based on their content.
