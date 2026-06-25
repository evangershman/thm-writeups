# TryHackMe — W1seGuy Writeup

**Room:** [W1seGuy](https://tryhackme.com/room/w1seguy)  
**Difficulty:** Easy  
**Category:** Cryptography  
**Date:** June 25, 2026

---

## Overview

W1seGuy is a cryptography CTF room on TryHackMe that involves breaking a simple XOR encryption scheme. The server encrypts a flag using a randomly generated 5-character key and sends it back in hexadecimal. The goal is to recover the key and both flags.

---

## Concepts Covered

- XOR encryption and how it works
- Known plaintext attacks
- Python scripting for brute force key recovery
- Using CyberChef for cryptanalysis

---

## Tools Used

- Netcat (`nc`)
- CyberChef
- Python 3

---

## Step 1 — Connect to the Server

The room tells us the server is listening on port 1337 via TCP. I connected using Netcat:

```bash
nc <TARGET_IP> 1337
```

The server responded with an XOR encoded hex string and asked for the encryption key:

```
This XOR encoded text has flag 1: <hex_string>
What is the encryption key?
```

---

## Step 2 — Analyze the Source Code

The room provides the server's source code. Key observations:

- The flag is XOR encrypted with a randomly generated **5-character key**
- The encrypted output is returned as a **hex string**
- Providing the correct key back to the server returns **Flag 2**
- All TryHackMe flags follow the format `THM{...}`

---

## Step 3 — Known Plaintext Attack

Since we know every TryHackMe flag starts with `THM{`, we can use this as known plaintext to recover the first 4 characters of the key.

**How XOR works:**  
If `plaintext XOR key = ciphertext`, then `ciphertext XOR plaintext = key`.

I used CyberChef to do this:
1. Added **From Hex** to convert the hex string to bytes
2. Added **XOR** with key `THM{` (UTF8)
3. The first 4 characters of the output revealed the first 4 characters of the encryption key

---

## Step 4 — Brute Force the 5th Character

With 4 of the 5 key characters known, I wrote a Python script to brute force the final character:

```python
import string

encrypted = bytes.fromhex("<your_hex_string_here>")
key_prefix = "<first_4_chars_from_cyberchef>"

for char in string.printable:
    key = key_prefix + char
    decrypted = bytes([encrypted[i] ^ ord(key[i % 5]) for i in range(len(encrypted))])
    if decrypted.startswith(b"THM{") and decrypted.endswith(b"}"):
        print(f"Key: {key}")
        print(f"Flag: {decrypted.decode()}")
        break
```

The script iterates through all printable characters, appending each to the known prefix, and checks if the decrypted output matches the expected flag format.

---

## Step 5 — Retrieve Both Flags

**Flag 1** was obtained by decrypting the hex string with the recovered key.

**Flag 2** was obtained by reconnecting to the server and submitting the correct 5-character encryption key when prompted.

> Note: The key changes every session, so steps 3 and 4 must be repeated each time you connect.

---

## Key Takeaway

This room demonstrates a critical weakness in XOR encryption — if any portion of the plaintext is known, the key can be partially or fully recovered. This is called a **known plaintext attack**. Using a short, repeating key makes XOR encryption especially vulnerable, as seen here with the 5-character key repeating across the entire message.

---

## Flags

- **Flag 1:** `THM{p1alntExtAtt4ckcAnr3alLyhUrty0urxOr}`
- **Flag 2:** *Redacted — solve it yourself!*
