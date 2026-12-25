# Bandit Level 12 → Level 13

## Objective
Decode the file `data.txt`, which is a hexdump of a file that has been repeatedly compressed.

## Commands Used
```bash
mkdir /tmp/bandit12
cp data.txt /tmp/bandit12/
cd /tmp/bandit12
xxd -r data.txt decoded
file decoded
```

## Approach
1. Created a temporary working directory.
2. Copied `data.txt` into the directory.
3. Used `xxd -r` to convert the hexdump back into binary data.
4. Used `file` to identify the file type.
5. Repeatedly decompressed the file based on its identified format until the password became readable.

## What I Learned
- Converting hexdumps into binary files using `xxd`.
- Identifying file formats using `file`.
- Working with compressed files.
- Using temporary directories for analysis.

## Key Takeaway
The `file` command helps identify file formats, while tools such as `gzip`, `bzip2`, and `tar` help extract compressed data.
