# Information_Stealer

> **Educational cybersecurity tool for analyzing browser credential storage mechanisms.**

A Python-based utility that demonstrates how modern browsers store and encrypt user credentials, with a focus on Google Chrome's DPAPI and AES-GCM encryption schemes on Windows.

---

## Overview

This project extracts and decrypts saved passwords from Chrome's SQLite database (`Login Data`), leveraging Windows Data Protection API (DPAPI) and AES-GCM symmetric encryption. It serves as a practical reference for understanding:

- Browser password storage architecture
- Windows DPAPI key derivation and protection
- AES-GCM authenticated encryption with associated data (AEAD)
- Chrome's evolution from DPAPI to App-Bound Encryption (v10/v11 vs v20)

**Supported Formats:** `v10`, `v11` | **Not Supported:** `v20` (App-Bound Encryption, Chrome 124+)

---

## Architecture

```
Chrome Login Data (SQLite)
    ├── origin_url          -- Service domain
    ├── username_value      -- Plaintext username
    └── password_value      -- Encrypted password blob
            ├── v10/v11:    DPAPI-encrypted AES key + AES-GCM ciphertext
            └── v20:        App-Bound (process-tied, offline-inaccessible)
```

### Decryption Flow

1. **Key Extraction**: Reads `Local State` JSON, Base64-decodes the `os_crypt.encrypted_key`, strips the `DPAPI` prefix, and decrypts via `CryptUnprotectData` to obtain the 256-bit AES key.
2. **Password Parsing**: Copies Chrome's `Login Data` SQLite DB to avoid file locks, queries the `logins` table.
3. **Blob Decryption**: Inspects the 3-byte prefix:
   - `v10`/`v11`: Extracts 12-byte nonce, ciphertext, and 16-byte GCM auth tag; decrypts via `AES-GCM`.
   - Legacy (no prefix): Falls back to direct `CryptUnprotectData`.
   - `v20`: Skipped (requires live Chrome process context).

---

## Requirements

| Dependency | Purpose |
|------------|---------|
| `pycryptodome` | AES-GCM decryption |
| `pywin32` | Windows DPAPI (`win32crypt`) |
| `pyperclip` | Clipboard access |
| `requests` | External IP resolution |

**Platform:** Windows 10/11 (relies on `CryptUnprotectData`)

---

## Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/Information_Stealer.git
cd Information_Stealer

# Install dependencies
pip install pycryptodome pywin32 pyperclip requests
```

---

## Usage

```bash
python information_stealer.py
```

### Output

```
Extracted Browser Passwords
Profile: Default
URL: https://example.com
Username: user@example.com
Password: plaintext_password
----------------------------------------

Clipboard Content:
(last copied text)

System Information:
platform:Windows
platform-release:10
ip-address:192.168.1.100
global-ip-address:203.0.113.45
```

---

## Technical Notes

### Why v20 Fails

Chrome introduced **App-Bound Encryption** in 2024 (v20 prefix). The encryption key is no longer static in `Local State`; it is derived at runtime from the browser process identity using additional entropy. Offline decryption is cryptographically impossible without the live process context — this is by design.

### Security Considerations

- DPAPI binds encryption to the **current Windows user SID and password hash**. Running as a different user or on a cloned disk will fail with error `87` (parameter incorrect).
- The script must execute under the same user context that created the Chrome profile.
- `shutil.copy2` is used to bypass Chrome's file lock on `Login Data`; the temp copy is cleaned up in a `finally` block.

---

## Limitations

| Limitation | Cause |
|------------|-------|
| v20 passwords skipped | App-Bound Encryption requires Chrome process context |
| Windows-only | Relies on `win32crypt.CryptUnprotectData` |
| Same-user requirement | DPAPI ties keys to user identity |
| No Edge/Firefox support | Different database schemas and encryption schemes |

---

## Disclaimer

This tool is provided for **educational and authorized security research purposes only**. Unauthorized access to credentials you do not own is illegal under the Computer Fraud and Abuse Act (CFAA) and similar legislation worldwide. Always obtain explicit permission before analyzing systems you do not administer.

---

## License

MIT License — See `LICENSE` for details.

---

## Acknowledgments

- Chromium Project for open-source browser architecture documentation
- PyCryptodome team for the AES-GCM implementation
- Windows DPAPI documentation (Microsoft Learn)
