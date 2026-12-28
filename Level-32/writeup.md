

# Bandit Level 32 → Level 33

## Level Goal

Escape the restricted UPPERCASE SHELL and obtain access to a normal shell.

## Initial Observation

After logging in, the terminal displayed:

```text
WELCOME TO THE UPPERCASE SHELL
>>
```

The shell automatically converted entered commands into uppercase.

For example:

```text
>> whoami
sh: 1: WHOAMI: Permission denied
```

Normal Linux commands could not be executed because their names were converted to uppercase.

## Command Used

```bash
$0
```

## Steps

1. Logged in as `bandit32`.
2. Observed that the terminal was running an uppercase-restricted shell.
3. Tried the `whoami` command and received a permission error because it was converted to `WHOAMI`.
4. Executed `$0`.
5. The shell prompt changed from `>>` to `$`, indicating that a normal shell had started.
6. Executed:

```bash
whoami
```

Output:

```text
bandit33
```

This confirmed that the shell was running with the `bandit33` user identity.

## Important Concepts

- **Restricted Shell:** A shell that limits or modifies command execution.
- **$0:** A special shell variable that expands to the name or path of the currently executing shell or script.
- **Shell Expansion:** The process through which the shell evaluates variables and special expressions.
- **SUID (Set User ID):** A permission mechanism that allows an executable to run with the effective user ID of its owner.

## Why `$0` Worked

The uppercase shell converted normal text commands into uppercase.

However, `$0` contains no alphabetic characters to convert. The shell expanded it to its own shell name and executed it, starting a normal shell.

The `uppershell` executable is owned by `bandit33` and has the SUID permission bit set. This explains why the new shell provided the `bandit33` user identity.

## What I Learned

I learned how shell variables work, how command restrictions can be bypassed through shell expansion in this challenge, and how SUID permissions affect process privileges.

## Completion

```bash
whoami
```

Output:

```text
bandit33
```

This confirmed successful completion of Bandit Level 32 → 33.

