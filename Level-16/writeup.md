# Bandit Level 15 → Level 16

## Objective
Submit the current level's password to port `30001` on localhost using an SSL/TLS connection.

## Command Used
```bash
openssl s_client -connect localhost:30001
```

## Approach
1. Used `openssl s_client` to establish an SSL/TLS connection.
2. Connected to port `30001` on localhost.
3. Submitted the current level's password.
4. Retrieved the next level's password from the server.

## What I Learned
- Understanding SSL/TLS connections.
- Using OpenSSL for secure communication.
- Connecting to services through specific ports.
- Difference between plain TCP and TLS connections.

## Key Takeaway
OpenSSL helps establish and test secure connections using SSL/TLS protocols.
