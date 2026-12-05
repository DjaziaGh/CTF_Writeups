![alt text](images/image-4.png)
![alt text](images/image-8.png)

# Early Comparison — CyberZerk Web CTF

**Category:** Web  
**Difficulty:** Average    
**Author:** Perceval  
**Challenge:** Early Comparison  

---

## 1. Challenge Description

We were given access to a manager portal that accepted a PIN through a URL parameter.

The objective was to discover a valid PIN and obtain access to the manager area to retrieve the flag.

The wording suggested a possible vulnerability in the way the application compared MD5 hashes. However, during the investigation, I discovered another weakness that allowed us to recover the PIN directly.

## 2. Initial Reconnaissance

I inspected the application and tested the PIN parameter.

For example, I sent the following request:

```http
GET /?pin=123456 HTTP/1.1
Host: comparaison-hative.cyberzerk.fr
```

The server responded with the application page.

We also identified that the server was running:

```text
PHP/8.3.36
```

At this point, we knew that the application was processing a PIN supplied through the `pin` parameter.

## 3. Discovering the Exposed Backup File

Instead of immediately attempting to brute-force the PIN through the login form, we inspected the HTML source code returned by the application.

During this inspection, we discovered an HTML comment that disclosed the existence of a backup configuration file:

```text
config.php.bak
```
![alt text](images/image-6.png)

This was an important discovery because backup files can contain sensitive information that developers did not intend to expose publicly.

We accessed the file directly:

```text
https://comparaison-hative.cyberzerk.fr/config.php.bak
```

The server returned the contents of the backup configuration file.

Inside it, we discovered the following PHP variable:

```php
$PIN_HASH = "1a31076f2aeb1e7d69120c9f85c3a8da";
```

This was the MD5 hash used to validate the manager PIN.

I now had the hash without needing to interact with the authentication mechanism repeatedly.

## 4. Understanding the Hash

The application stored the PIN as an MD5 hash rather than storing the original PIN directly.

The discovered hash was:

```text
1a31076f2aeb1e7d69120c9f85c3a8da
```

MD5 is a cryptographic hash function that produces a 128-bit digest, usually represented by 32 hexadecimal characters.

The important point is that hashing is a one-way operation: we cannot simply reverse the MD5 hash to recover the original PIN.

However, because the challenge used a six-digit PIN, the possible values were limited:

```text
000000 to 999999
```

That meant there were only 1,000,000 possible combinations.

We could therefore perform an offline brute-force attack.

## 5. Cracking the MD5 Hash Offline

I wrote a Python script using the `hashlib` library to calculate the MD5 hash of every possible six-digit PIN and compare it with the hash extracted from the backup file.

Our script:

```python
import hashlib

target_hash = "1a31076f2aeb1e7d69120c9f85c3a8da"

for i in range(1000000):
    pin = str(i).zfill(6)

    hashed_pin = hashlib.md5(pin.encode()).hexdigest()

    if hashed_pin == target_hash:
        print("[+] PIN found:", pin)
        break
```

### Explanation

- `range(1000000)` generates all possible integers from 0 to 999999.
- `str(i).zfill(6)` converts each integer into a six-character string, preserving leading zeros.
- `hashlib.md5(pin.encode()).hexdigest()` calculates the MD5 hash of the candidate PIN.
- We compare the calculated hash against the hash extracted from `config.php.bak`.
- When both hashes match, we have recovered the original PIN.

### Result

The script successfully recovered the PIN:

```text
[+] PIN found: 496135
```

I have successfully recovered the manager PIN without performing an online brute-force attack.

## 6. Authentication

With the recovered PIN, we returned to the manager portal and submitted:

```text
496135
```

The PIN matched the hash stored in the application's configuration.

![alt text](images/image-7.png)

## 7. Vulnerabilities Identified

The challenge demonstrated several security weaknesses.

### 7.1. Information Disclosure

The application exposed the existence of a backup configuration file through an HTML comment.

This allowed us to locate a sensitive file that should never have been publicly accessible.

### 7.2. Exposed Backup File

The file `config.php.bak` was accessible directly through HTTP.

It contained a sensitive authentication value:

```php
$PIN_HASH = "1a31076f2aeb1e7d69120c9f85c3a8da";
```

Backup files should never be stored in publicly accessible web directories.

### 7.3. Weak PIN Entropy

The authentication mechanism relied on a six-digit PIN.

A six-digit numeric PIN provides only one million possible combinations, making exhaustive offline guessing practical.

### 7.4. Insecure Password Hashing

The application used MD5 to store the PIN hash.

MD5 is unsuitable for password storage because it is extremely fast to calculate and does not provide the computational cost required to resist offline brute-force attacks.

Password-storage algorithms such as Argon2id, bcrypt, or scrypt should be used instead.

## 8. Recommended Mitigations

To prevent these vulnerabilities:

1. **Protect configuration files:** Never expose configuration files or backup copies through the public web directory.
2. **Remove unnecessary backup files:** Delete files such as `.bak`, `.old`, and temporary configuration copies from production environments.
3. **Use secure password hashing:** Replace MD5 with Argon2id or bcrypt, using appropriate parameters.
4. **Increase authentication strength:** Use sufficiently complex credentials instead of short numeric PINs for administrator authentication.
5. **Implement rate limiting:** Restrict repeated authentication attempts to make online brute-force attacks more difficult.
6. **Review deployment practices:** Ensure that source files, configuration files, and backups cannot be downloaded by unauthorized users.

## 9. Conclusion

The Early Comparison challenge demonstrated how a seemingly simple information disclosure vulnerability can compromise an authentication mechanism.

Although the challenge description hinted at a potentially unsafe MD5 comparison, our investigation revealed a more direct attack path: an exposed backup configuration file containing the MD5 hash of the administrator PIN.

By retrieving the backup file and performing an offline brute-force attack against the six-digit PIN space, we recovered the valid PIN `496135` and used it to access the manager portal.

**Key takeaway:** Sensitive authentication information must never be exposed through publicly accessible backup files. Even when credentials are hashed, weak hashing algorithms combined with low-entropy secrets can make offline brute-force attacks successful.
