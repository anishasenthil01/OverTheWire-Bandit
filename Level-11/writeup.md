# Bandit Level 10 → Level 11

## Objective
Decode the password stored in `data.txt`, which is encoded in Base64.

## Command Used
```bash
base64 -d data.txt
```

## Approach
1. Identified that the file contains Base64-encoded data.
2. Used `base64 -d` to decode the content.
3. Retrieved the next level's password.

## What I Learned
- Understanding Base64 encoding.
- Decoding data using the `base64` command.
- Difference between encoding and encryption.

## Key Takeaway
Base64 is an encoding method, not encryption. The `base64 -d` command decodes Base64 data.
