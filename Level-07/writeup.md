# Bandit Level 6 → Level 7

## Objective
Find the password stored somewhere on the server with these conditions:
- Owned by user `bandit7`
- Owned by group `bandit6`
- Exactly 33 bytes in size

## Command Used
```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

To read the identified file:
```bash
cat <found-file-path>
```

## Approach
1. Used `find` to search across the server.
2. Applied filters for owner, group, and file size.
3. Used `2>/dev/null` to hide permission-denied errors.
4. Read the matching file to retrieve the next password.

## What I Learned
- Searching files across the Linux filesystem.
- Filtering by user ownership using `-user`.
- Filtering by group ownership using `-group`.
- Redirecting error messages using `2>/dev/null`.

## Key Takeaway
The `find` command can locate files using ownership, group, and size conditions.
