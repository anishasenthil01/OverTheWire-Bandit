# Bandit Level 16 → Level 17

## Objective
Find the correct port between 31000 and 32000 that provides an SSL/TLS service and returns the next level's credentials.

## Commands Used
```bash
nmap -p 31000-32000 localhost
```

To connect to a candidate SSL/TLS port:
```bash
openssl s_client -connect localhost:<port>
```

## Approach
1. Used Nmap to scan ports between 31000 and 32000.
2. Identified ports running services.
3. Tested the candidate ports using OpenSSL.
4. Found the service that accepted the current password and returned an SSH private key.
5. Saved the private key securely to access the next level.

## What I Learned
- Scanning port ranges using Nmap.
- Identifying network services.
- Testing SSL/TLS connections using OpenSSL.
- Understanding SSH private-key authentication.

## Key Takeaway
Nmap helps discover open ports, while OpenSSL can test secure services running on those ports.

**Security Note:** Never upload SSH private keys or passwords to GitHub.
