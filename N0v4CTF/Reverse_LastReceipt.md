# **CTF Writeup — Last Receipt**
![alt text](images/image-10.png)
## **1. Challenge overview**

**Challenge:** Last Receipt\
**Category:** Reverse Engineering\
**Difficulty:** Easy\
**Platform:** Linux / Kali Linux\
**Binary:** `last_receipt`

### **Challenge description**

The objective was to reverse-engineer the executable, understand how it validates the input, reconstruct the expected 24-character ticket, and retrieve the accepted flag.

## **2. Initial binary inspection**

I started by identifying the executable:

```
file ./last_receipt
```

Then I inspected its security protections:

```
checksec --file=./last_receipt
```
![alt text](images/image-11.png)
The binary had the following protections:

| Protection   | Status     |
| ------------ | ---------- |
| RELRO        | Full RELRO |
| Stack Canary | Enabled    |
| NX           | Enabled    |
| PIE          | Enabled    |
| Symbols      | Stripped   |

These protections indicate that the executable was compiled with standard binary hardening mechanisms.

However, this challenge did not require exploiting a memory corruption vulnerability. The objective was to understand the program's validation logic.

### **Running the executable**

I executed the program without providing input:

```
./last_receipt
```

The output was:

```
LAST RECEIPT / kiosk 05
One ticket, one line. End input to settle.

Ticket rejected.
```

This revealed two important details:

- The program expects a ticket as input.
- The input must be provided on a single line.

I also tried an arbitrary string, but it was rejected.

![alt text](images/image-12.png)

## **3. Searching for useful strings**

The next step was to inspect the strings embedded in the executable:

```
strings -n 4 ./last_receipt
```
![alt text](images/image-13.png)

Among the output, I found:

```
LAST RECEIPT / kiosk 05
Ticket rejected.
Receipt settled.
NVR{strings_are_not_receipts}
NVR{receipt_chain_valid}
NVR{refund_approved}
One ticket, one line. End input to settle.
NVRSP01
```

The three flag-like strings were particularly interesting:

```
NVR{strings_are_not_receipts}
NVR{receipt_chain_valid}
NVR{refund_approved}
```

However, simply finding these strings did not mean that any of them was the correct flag.

The program likely contained several decoy strings, with the actual success condition depending on a hidden validation algorithm.

The string `NVRSP01` also looked like a custom identifier or header for a data structure.

## **4. Inspecting the binary's imported functions**

I used:

```
readelf -Ws ./last_receipt
```

The imported functions included:

- `puts`
- `getc`
- `__stack_chk_fail`
- `__libc_start_main`

The presence of `getc` suggested that the program reads the ticket character by character rather than using a conventional function such as `scanf` or `fgets`.

This was useful because it suggested that the input-handling routine and the validation routine could be analyzed separately.

## **5. Locating the hidden data structure**

I inspected the `.rodata` section:

```
objdump -s -j .rodata ./last_receipt
```
![alt text](images/image-14.png)

The output contained the strings discovered earlier, followed by a block of binary data.

To locate the custom header, I used:

```
strings -n 3 -t x ./last_receipt
```

The relevant output was:

```
2004 LAST RECEIPT / kiosk 05
201c Ticket rejected.
202d Receipt settled.
203e NVR{strings_are_not_receipts}
205c NVR{receipt_chain_valid}
2075 NVR{refund_approved}
2090 One ticket, one line. End input to settle.
20bb NVRSP01
```

The header was located at offset `0x20bb`.

I then dumped the bytes around it:

```
xxd -g 1 -s 0x20bb -l 100 ./last_receipt
```

The data began with:

```
000020bb: 4e 56 52 53 50 30 31 00 ...
```

The ASCII representation corresponds to:

```
NVRSP01
```

The bytes following the header appeared to describe a structured table rather than ordinary text.

## **6. Reverse-engineering the validation routine**

Since the binary had stripped symbols, I used `objdump` to inspect its assembly:

```
objdump -d -M intel ./last_receipt
```


I focused on the function beginning around address `0x1250`:

```
objdump -d -M intel \
  --start-address=0x1250 \
  --stop-address=0x1380 \
  ./last_receipt
```
![alt text](images/image-15.png)

This function contained the main ticket-verification algorithm.

By following the instructions, I identified several important operations:

- A table traversal.
- A visited-record tracking mechanism.
- XOR-based integrity checks.
- Character transformations involving addition and bit rotation.
- A final condition requiring the complete chain to terminate correctly.

The algorithm processes 24 records.

### **6.1. Understanding the records**

Each record occupies four bytes:

| Byte | Meaning                                    |
| ---- | ------------------------------------------ |
| `a`  | Index of the next record                   |
| `b`  | Value used in the character transformation |
| `c`  | Another transformation value               |
| `d`  | Integrity-check byte                       |

The verifier begins with record index:

```
14
```

It follows the first byte of each record to determine the next record to process.

The traversal continues until all 24 iterations have been completed.

The final record must contain:

```
0xff
```

This indicates the end of the chain.

### **6.2. Record integrity check**

Before processing the ticket character, the program verifies each record using XOR:

\\[ a \oplus b \oplus c \oplus 0x5A = d \\]

Here, \\(\oplus\\) represents bitwise XOR.

This check ensures that the record's contents satisfy the expected relationship.

If a record fails this condition, the validation routine rejects the ticket.

### **6.3. Preventing repeated records**

The program also maintains a bitset to track previously visited records.

For each subsequent record, it calculates:

\\[ mask = 1 \ll index \\]

It then checks whether that bit has already been set.

If the record has already been visited, the verifier rejects the chain.

This prevents repeated traversal of records and ensures that the chain follows the expected structure.

## **7. Understanding the ticket transformation**

The most important part of the challenge was reversing the transformation applied to each input character.

The verifier does not compare the input directly against a stored ticket.

Instead, it transforms each character using values extracted from the current record.

The relevant assembly instructions perform the following operations:

1. XOR the input character with a changing seed.
2. Add the record's `b` value.
3. Rotate the result to the left.
4. XOR the result with another value derived from the record and a changing constant.
5. Check that the final result is zero.

### **7.1. Input character selection**

The program does not process the input characters sequentially.

Instead, it uses a permutation:

\\[ j_i = (3 + 5i) \bmod 24 \\]

Where:

- \\(i\\) is the current iteration.
- \\(j_i\\) is the position of the input character being processed.

Because 5 and 24 are coprime, this sequence visits all 24 positions exactly once.

This means that the verifier processes the ticket in a scrambled order.

### **7.2. Changing constants**

The algorithm uses two changing values.

The first is the rolling constant:

\\[ R_i = (0xA7 + 0x0D \times i) \bmod 256 \\]

The second is the evolving seed.

It starts at:

\\[ S_0 = 0x6D \\]

After processing each record, the seed is updated using:

\\[ S\_{i+1} = \left( ROL_8(c_i \oplus S_i,1) +i+0x3D \right)\bmod 256 \\]

Here, \\(ROL_8\\) means an 8-bit rotate-left operation.

These changing values ensure that the same character would not necessarily produce the same result at different positions.

### **7.3. Reversing the character transformation**

The verifier effectively checks:

\\[ ROL_8((input[j_i]\oplus S_i)+b_i,r_i) \oplus(c_i\oplus R_i)=0 \\]

Where:

\\[ r_i=(i\bmod 7)+1 \\]

Since the final result must be zero, we can reverse the operations.

First, isolate the rotated value:

\\[ ROL_8((input[j_i]\oplus S_i)+b_i,r_i) = c_i\oplus R_i \\]

Apply rotate-right:

\\[ (input[j_i]\oplus S_i)+b_i = ROR_8(c_i\oplus R_i,r_i) \\]

Subtract \\(b_i\\):

\\[ input[j_i]\oplus S_i = ROR_8(c_i\oplus R_i,r_i)-b_i \\]

Finally, XOR with the seed:

\\[ \boxed{ input[j_i] = \left( ROR_8(c_i\oplus R_i,r_i)-b_i \right)\oplus S_i } \\]

All arithmetic is performed modulo 256.

This equation allows us to recover each ticket character directly from the record data.

## **8. Extracting the complete record table**

To obtain the entire table, I used:

```
xxd -g 1 -s 0x20cb -l 96 ./last_receipt
```
![alt text](images/image-16.png)

The output was:

```
000020cb: 04 eb 4f fa ff aa 64 6b 01 e5 64 da 0d 92 54 91
000020db: 09 af 99 65 11 b4 2d 1d 03 7f ba 9c 00 77 d9 f4
000020eb: 0a ab 9e 65 12 52 8e 94 07 f5 b6 1e 15 ed 4a e8
000020fb: 16 d4 11 89 10 9f 1c c9 08 e2 56 e6 0c cf 1b 82
0000210b: 02 f2 b4 1e 06 f4 56 fe 13 e3 41 eb 0f dc 78 f1
0000211b: 17 f5 38 80 05 19 63 25 14 a3 a9 44 0b f8 b7 1e
```

The table contains:

\\[ 24 \times 4 = 96 \text{ bytes} \\]

Each group of four bytes represents one record.

The first record is:

```
04 eb 4f fa
```

The next record is selected using the first byte of the current record.

Starting from index 14, I followed the chain and used the corresponding record values to recover the ticket characters.

## **9. Reconstructing the ticket**

The recovery process consisted of:

1. Starting at record index 14.
2. Reading the current record's four bytes.
3. Verifying its integrity using the XOR condition.
4. Calculating the input position using the permutation formula.
5. Reversing the character transformation.
6. Storing the recovered character at its original input position.
7. Updating the evolving seed.
8. Following the record's next-index byte.
9. Repeating the process for 24 records.

Once the 24 characters had been recovered, the result was the accepted ticket:

```
NVR{Nay_la_flag_that_^^}
```
![alt text](images/image-18.png)

The important detail is that the characters had to be placed at their original positions using the permutation formula, rather than simply concatenated in record traversal order.

## **10. Validating the solution**

Finally, I executed the binary again:

```
./last_receipt
```

I supplied the recovered ticket:

```
NVR{Nay_la_flag_that_^^}
```

The program accepted it and displayed:

```
LAST RECEIPT / kiosk 05
One ticket, one line. End input to settle.

Receipt settled.
```

Challenge solved

## **11. Technical lessons learned**

This challenge demonstrated several useful reverse-engineering concepts:

- **Static binary analysis:** Using `file`, `checksec`, `strings`, `readelf`, and `objdump` to understand an executable without its source code.
- **Stripped binaries:** Even when symbols are removed, assembly instructions can reveal the program's internal logic.
- **Data structure reconstruction:** Recognizing a binary table and interpreting its entries as linked records.
- **XOR validation:** Understanding how XOR can be used for simple integrity checks and reversible transformations.
- **Bitwise rotations:** Reversing `ROL` operations using `ROR`.
- **Input permutation:** Recovering characters processed in a non-sequential order.
- **Stateful validation:** Tracking changing seeds and constants across multiple iterations.
- **Algorithm reversal:** Reconstructing the expected input by mathematically inverting the verification process instead of guessing possible tickets.

### **Conclusion**

The challenge initially appeared to be a simple input-validation program containing several misleading flag strings. However, the actual solution required analyzing the assembly, locating the hidden 24-record table, understanding its linked traversal, and reversing the character transformation.

The key was to stop treating the executable as a black box and reconstruct the exact validation algorithm. Once the transformation was understood, the correct ticket could be recovered deterministically.

