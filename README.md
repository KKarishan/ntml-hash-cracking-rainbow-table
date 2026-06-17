# NTLM Hash Cracking Demo - Understanding Rainbow Table / Wordlist Attacks

A small lab exercise demonstrating how password hashing works, how an NTLM hash is generated, and how a cracking tool recovers the original password from that hash using a wordlist.

## Objective

Password databases never store plaintext passwords - they store hashes. This exercise simulates that process end-to-end:

1. Generate a real NTLM hash from a known password (simulating what Windows stores internally)
2. Format it the way password-cracking tools expect
3. Run a wordlist attack against it with `hashcat`
4. Observe the recovered plaintext password

This mirrors the real-world concept behind rainbow table / dictionary attacks: an attacker who obtains a password hash can recover the original password by comparing it against a precomputed or generated set of common password hashes, without ever needing to know the password in advance.

## Environment

- Kali Linux (attacker machine, used for hash generation and cracking)
- `hashcat` installed
- Python 3 (for hash generation)

## Step 1 - Generate an NTLM Hash

Windows stores credentials as NTLM hashes, which are MD4 hashes of the password encoded in UTF-16LE. The following Python snippet replicates that process:

```python
import hashlib

password = "Password@123"
ntlm_hash = hashlib.new('md4', password.encode('utf-16le')).hexdigest()
print(ntlm_hash)
```

Output:

```
a29f7623fd11550def0192de9246f46b
```
![python hash generation](screenshots/python_hash_generation.png)

This is a 32-character hexadecimal string - the same format Windows would store for this password.

## Step 2 - Format the Hash for Hashcat

Hashcat expects NTLM hashes in pwdump-style format:

```
username:RID:LM_hash:NTLM_hash:::
```

```bash
echo "testuser:1001:aad3b435b51404eeaad3b435b51404ee:a29f7623fd11550def0192de9246f46b:::" > hash.txt
```

![hash text contents](screenshots/hash_txt_contents.png)


| Field | Value | Meaning |
|---|---|---|
| Username | `testuser` | Account name |
| RID | `1001` | Relative ID (placeholder) |
| LM hash | `aad3b435b51404eeaad3b435b51404ee` | Standard "empty" LM hash on modern Windows (LM is disabled by default) |
| NTLM hash | `a29f7623fd11550def0192de9246f46b` | The hash being attacked |

## Step 3 - Download a Wordlist

Used the SecLists repository's curated common-password list:

```bash
wget https://github.com/danielmiessler/SecLists/raw/master/Passwords/Common-Credentials/2025-199_most_used_passwords.txt  
```
![wordlist download](screenshots/wordlist_download.png)

## Step 4 - Run the Attack

```bash
hashcat -m 1000 -a 0 hash.txt 2025-199_most_used_passwords.txt 
```

- `-m 1000` → specifies NTLM hash mode
- `-a 0` → straight wordlist attack (each entry hashed and compared against the target)

![hash cracked](screenshots/cracked_result_line.png)


## Result

Hashcat recovered the original password:

```
a29f7623fd11550def0192de9246f46b:Password@123
```

The hash on the left matches the value generated in Step 1, confirming the password was successfully recovered purely from its hash and a list of common passwords.

```bash
hashcat -m 1000 -a 0 hash.txt 2025-199_most_used_passwords.txt --show
```

![show results](screenshots/show_results.png)


## Key Takeaways

- **No encryption is reversed** - the hash function (MD4/NTLM) cannot be "undone." Instead, cracking tools hash candidate passwords and look for a matching output. If the candidate list contains the real password, the match is found.
- **This is why weak/common passwords are dangerous** - `Password@123` appears in nearly every common-password wordlist, making it crackable in milliseconds.
- **Rainbow tables take this further** - rather than hashing candidates on the fly, a rainbow table precomputes hash chains in advance, trading storage space for drastically faster lookups. This demo used a direct wordlist attack to illustrate the same underlying concept: comparing a stolen hash against a known set of password hashes.
- **Salting defeats this entirely** - modern systems (bcrypt, Argon2, salted SHA-256) add a random, unique value to each password before hashing, so the same password produces a different hash every time. Precomputed tables and shared wordlists become useless against properly salted hashes.

## Defensive Notes

- Enforce strong, unique passwords or passphrases (length matters more than complexity)
- Use multi-factor authentication so a recovered password alone isn't sufficient
- Ensure modern systems use salted hashing algorithms (bcrypt/Argon2/PBKDF2), not raw NTLM/MD5/SHA1
- Monitor for credential access attempts (e.g., LSASS access, SAM database reads) at the endpoint level

---
*Lab exercise performed in an isolated environment for educational purposes. - KKarishan*