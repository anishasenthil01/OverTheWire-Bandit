# Bandit Level 11 → Level 12

## Objective
Decode the password stored in `data.txt`. All lowercase and uppercase letters have been rotated by 13 positions (ROT13).

## Command Used
```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

## Approach
1. Read the encoded content from `data.txt`.
2. Used `tr` to translate each letter by 13 positions.
3. Retrieved the decoded password.

## What I Learned
- Understanding ROT13 encoding.
- Translating characters using `tr`.
- Working with Linux pipes.

## Key Takeaway
ROT13 is a simple letter substitution technique that shifts each letter by 13 positions. It is not encryption.
