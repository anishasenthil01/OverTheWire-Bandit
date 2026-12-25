# Bandit Level 14 → Level 15

## Objective
Retrieve the next password by submitting the current level's password to port `30000` on localhost.

## Command Used
```bash
nc localhost 30000
```

## Approach
1. Connected to port `30000` on localhost using `nc`.
2. Submitted the current level's password.
3. Received the next level's password from the server.

## What I Learned
- Understanding localhost.
- Connecting to network ports using Netcat (`nc`).
- Basic client-server communication.
- Working with TCP connections.

## Key Takeaway
Netcat is a useful networking tool for establishing connections and communicating with services through TCP or UDP ports.
