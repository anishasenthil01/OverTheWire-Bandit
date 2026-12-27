# Bandit Level 20 → Level 21

## Level Goal

There is a SUID binary named `suconnect` in the home directory. It connects to a specified localhost port, reads a password from the connection, and compares it with the previous level's password. If correct, it sends the next level's password.

## Commands Used

```bash
ls -l
nc -lv 1234
./suconnect 1234
ssh -p 2220 bandit21@bandit.labs.overthewire.org
```

## Steps Followed

### Step 1: Identify the SUID Binary

```bash
ls -l
```

Output:
```text
-rwsr-x--- 1 bandit21 bandit20 15604 Oct 25 13:37 suconnect
```

The `s` permission indicates that the binary has SUID permission.

### Step 2: Start a Netcat Listener

Opened the first terminal and started a listener:

```bash
nc -lv 1234
```

This listens for incoming connections on port 1234.

### Step 3: Connect Using suconnect

Opened a second terminal, logged into Bandit20, and executed:

```bash
./suconnect 1234
```

The binary connected to the Netcat listener.

### Step 4: Send the Previous Level Password

Sent the Bandit20 password through the first terminal.

The binary verified the password and returned the next level's password.

### Step 5: Login to Bandit21

```bash
ssh -p 2220 bandit21@bandit.labs.overthewire.org
```

Used the returned password to log in.

## Concepts Learned

1. **SUID Permission** – A program can execute with the file owner's privileges.
2. **Netcat (`nc`)** – Used to listen for incoming network connections.
3. **Client-Server Communication** – Understood how two terminal sessions communicate through a local port.
4. **Localhost** – Refers to the same machine (`127.0.0.1`).

## Learning Outcome

Successfully used Netcat and a SUID binary to establish local communication and retrieve the next level's password.

**Status: Completed**
