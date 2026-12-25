# Bandit Level 5 → Level 6

## Objective
Find the file inside the `inhere` directory that meets these conditions:
- Human-readable
- Exactly 1033 bytes
- Not executable

## Command Used

```bash
find . -type f -size 1033c ! -executable
```

To read the identified file:

```bash
cat ./maybehere07/.file2
```

## Approach
1. Entered the `inhere` directory.
2. Used `find` to search for files matching the given conditions.
3. Identified the file with the required size.
4. Used `cat` to read its contents.

## What I Learned
- Searching files using `find`.
- Filtering files by size using `-size`.
- Checking executable permissions using `! -executable`.

## Key Takeaway
The `find` command helps locate files based on specific conditions.
