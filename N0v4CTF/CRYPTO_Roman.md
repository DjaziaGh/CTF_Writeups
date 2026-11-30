![alt text](images/image.png)
# Roman

**Category:** Crypto  
**Challenge Author:** NMinhCR7

## 1. Challenge Description

The challenge provides the following description:

> Use all the shirt numbers Cristiano has worn to crack this code.

The encrypted message is:

```text
UCY{pxxm_uzm_jfe}
```

The objective is to identify the cipher and use Cristiano Ronaldo's shirt numbers as keys to decrypt each part of the flag.

## 2. Initial Analysis

The challenge description gives us an important clue: **Cristiano Ronaldo's shirt numbers**.

Rather than using a single key to decrypt the entire message, each segment appears to require a different shift value.

This suggests that the encryption uses a **Caesar cipher**, where each letter is shifted by a specific number of positions in the alphabet.

The relevant shirt numbers used in this challenge are:

- **7:** Ronaldo's iconic and most recognizable number.
- **9:** Worn during his 2009–2010 Real Madrid debut season.
- **11:** Worn for Portugal's U21 team.
- **17:** Worn for Portugal's senior national team between 2003 and 2007.

The idea is to apply these numbers as backward Caesar shifts to the corresponding encrypted segments.

## 3. Decryption Process

A Caesar cipher shifts each letter by a fixed number of positions in the alphabet.

For this challenge, we decrypt each segment by shifting its letters backward using the corresponding shirt number.

### Step 1 – Decode the flag prefix

The encrypted prefix is:

```text
UCY
```

Using a backward shift of 7:

```text
U → N
C → V
Y → R
```

Therefore:

```text
UCY → NVR
```

This gives us the correct flag prefix.

### Step 2 – Decode the first segment

The encrypted segment is:

```text
pxxm
```

Using a backward shift of 9:

```text
p → g
x → o
x → o
m → d
```

The decoded result is:

```text
pxxm → good
```

### Step 3 – Decode the second segment

The encrypted segment is:

```text
uzm
```

Using a backward shift of 11:

```text
u → j
z → o
m → b
```

The decoded result is:

```text
uzm → job
```

### Step 4 – Decode the third segment

The encrypted segment is:

```text
jfe
```

Using a backward shift of 17:

```text
j → s
f → o
e → n
```

The decoded result is:

```text
jfe → son
```

## 4. Complete Decryption

Combining all the decoded segments gives us:

| Encrypted Segment | Shirt Number | Shift Direction | Decoded Result |
|---|---:|---|---|
| UCY | 7 | Backward | NVR |
| pxxm | 9 | Backward | good |
| uzm | 11 | Backward | job |
| jfe | 17 | Backward | son |

The complete decrypted message is:

```text
NVR{good_job_son}
```

## 5. Final Flag

<code>NVR{good_job_son}</code>

The flag was accepted successfully.

## 6. Conclusion

This challenge was a straightforward but interesting application of the Caesar cipher.


By identifying the relevant numbers (7, 9, 11, and 17) and applying them as backward Caesar shifts, we successfully recovered the original message.

