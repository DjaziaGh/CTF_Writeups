# Web CTF — Command

![alt text](images/image-23.png)

## Challenge Description

The challenge, named **Command**, presents an internal staff directory with a username search feature. The objective is to exploit the application's vulnerable search mechanism and retrieve the flag in the format `NVR{...}`.
![alt text](images/image-22.png)

## 1. Reconnaissance

The application displayed an Internal Staff Directory page with a search form.

The form used:
- HTTP method: `POST`
- Input parameter: `username`
- Search service: Corporate LDAP Proxy (according to the page footer)

The initial search results exposed the following file:

```text
/app/users.txt:admin:x
/app/users.txt:alice:x
/app/users.txt:bob:x
/app/users.txt:guest:x
/app/users.txt:test:x
```

The output format was interesting because it resembled the output of the Linux `grep` command, which displays matching lines from files.

This suggested that the backend might be using a shell command to search through `/app/users.txt`.
![alt text](images/image-24.png)
![alt text](images/image-25.png)

## 2. Identifying the Search Mechanism

I started by testing different inputs to understand how the search function behaved.

A few important observations:

| Input | Result |
|---|---|
| `admin` | Returned the admin account |
| `ad` | Returned admin |
| `^a` | Returned admin and alice |
| `.*` | Returned all users |
| `a*` | Returned all users |
| `b*` | Returned all users |
| `z*` | Returned all users |

These results suggested that the application was interpreting the username input as a regular expression rather than performing a simple literal string search.

For example:

- `^a` matches lines beginning with the letter `a`.
- `.*` matches any sequence of characters.
- `a*` matches zero or more occurrences of `a`. Since the expression can match an empty string, it can match every line.

This behavior strengthened the hypothesis that the application was using `grep` or an equivalent regular-expression-based search mechanism.
![alt text](images/image-26.png)
![alt text](images/image-27.png)

## 3. Discovering Command Injection

The next step was to investigate whether the user-controlled input was being passed directly into a system command.

I tested several special characters and payloads. The application returned `WAF ALERT` for certain characters, including parentheses and command separators.
![alt text](images/image-19.png)
![alt text](images/image-20.png)
However, single and double quotes were accepted.

This was particularly interesting because quotes can alter how a shell interprets a command when user input is inserted into a quoted string.

The likely underlying implementation was similar to:

```bash
grep -H '$username' /app/users.txt
```

This is a reconstruction based on the observed behavior; the backend source code was not available.

If the application constructs its command this way without safely escaping user input, an attacker can close the quoted search pattern and introduce additional command arguments.

This creates an **OS Command Injection vulnerability**.

## 4. Exploitation — Reading the Flag

After identifying the likely command structure, I used the following payload in the username field:

```bash
.' /flag #
```

The payload works by manipulating the shell command.

Assuming the reconstructed command:

```bash
grep -H '$username' /app/users.txt
```

the injected input transforms it into:

```bash
grep -H '.' /flag #' /app/users.txt
```

Breaking down the payload:

| Part | Purpose |
|---|---|
| `.` | Regular expression matching any character |
| `'` | Closes the original single-quoted search pattern |
| `/flag` | Supplies the flag file as the file to search |
| `#` | Starts a shell comment, preventing the remaining original command from being interpreted |

As a result, instead of searching `/app/users.txt`, the application executes `grep` against `/flag`.

The application then returns the contents of the flag file.
![alt text](images/image-21.png)

**The challenge was successfully solved.**

Flag format:

```text
NVR{...}
```

## 5. Vulnerability Analysis

The vulnerability was caused by constructing a shell command using unsanitized user input.

The application trusted the supplied username and inserted it directly into a single-quoted shell argument.

Because the input was not safely escaped, it was possible to terminate the quoted argument and modify the command's arguments.

The WAF did not prevent this particular technique.

### Root Cause

- User-controlled input was incorporated into a system command.
- Shell metacharacters and quoting were not handled safely.
- The application allowed the search input to influence the file argument.
- The WAF relied on filtering suspicious characters instead of eliminating the underlying injection vulnerability.

## 6. Security Recommendations

To prevent this vulnerability:

1. **Avoid shell command construction:** Use safer programming interfaces instead of building shell commands with string concatenation.
2. **Disable shell interpretation:** When using Python's `subprocess`, pass arguments as a list and set `shell=False`.
3. **Validate user input:** Restrict usernames to an appropriate allowlist of characters.
4. **Use fixed file paths:** Never allow user input to determine which files are accessed.
5. **Apply least privilege:** Ensure the application runs with only the filesystem permissions it requires.
6. **Use a WAF as an additional defense:** A WAF should complement secure coding practices, not replace them.

For example, a safer Python implementation could use:

```python
import subprocess

result = subprocess.run(
    ["grep", "-F", "--", username, "/app/users.txt"],
    capture_output=True,
    text=True,
    shell=False
)
```

This prevents shell interpretation of the username and treats the search term as a fixed string.

## 7. Conclusion

This challenge demonstrated an OS Command Injection vulnerability caused by unsafe handling of user input in a shell command.

The main clues were the `grep`-like output format, regular-expression behavior, and the acceptance of quote characters.

The decisive step was using quote manipulation to escape the original search argument, introduce `/flag` as the target file, and comment out the remaining command.

The challenge highlights why user input must never be directly concatenated into shell commands, even when a WAF is present.