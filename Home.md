# OpenVault – Overview

**OpenVault** is an open-source password manager, two-factor authentication (2FA) generator, secure file locker, and encrypted notes application built with Python.  
It is designed for users who require a **secure, local-first, and zero-knowledge** solution for managing sensitive information.

---

## Features

### Core Modules
- **Password Manager** – Organize and securely store credentials with category support
- **Two-Factor Authentication (2FA)** – Generate TOTP codes with QR code import (image or webcam)
- **Secure File Locker** – Encrypt and store files of any size and type locally
- **Encrypted Notes** – Create and manage private text notes

### Security
- **Encryption** – Fernet (AES-128-CBC with HMAC-SHA256 authentication)
- **Key Derivation** – PBKDF2 with SHA-256, salted, and multiple iterations
- **Zero-Knowledge** – No remote storage; all encryption/decryption is local
- **Clipboard Management** – Automatic clearing of copied credentials
- **Session Locking** – Vault auto-locks after inactivity

### User Interface
- Rich CLI with styled menus, colored output, and status messages
- Guided first-time setup wizard
- Progress indicators for long-running encryption/decryption

---

## Installation

### Requirements
- **Python**: 3.8 or higher  
- **Pip**: Installed and available in your PATH

### From Source
```bash
git clone https://github.com/OR-6/OpenVault.git
cd OpenVault
pip install -r requirements.txt
python main.py
</code></pre>
<h3>Dependencies</h3>

Package | Purpose
-- | --
cryptography | Encryption and key handling
pyotp | Time-based one-time password codes
qrcode | QR code generation
rich | Styled terminal interface
pillow | Image processing for QR decoding
opencv-python* | Webcam QR scanning (optional)
pyzbar* | QR code decoding (optional)


<p><strong>Zero-Knowledge</strong>: All cryptographic operations occur locally.<br>
<strong>Local Storage Only</strong>: No cloud sync or remote data transfer.</p>
<p>For detailed threat model and security practices, see:<br>
<a href="https://github.com/OR-6/OpenVault/wiki/Security">Security Policy</a></p>
<hr>
<h2>Contributing</h2>
<p>We welcome contributions:</p>
<ol>
<li>
<p>Fork the repository</p>
</li>
<li>
<p>Create a feature branch</p>
</li>
<li>
<p>Submit a pull request with clear descriptions</p>
</li>
<li>
<p>Ensure all tests pass before submission</p>
</li>
</ol>
<p>For details, see: <a href="https://github.com/OR-6/OpenVault/wiki/Contributing">Contributing Guidelines</a></p>
<hr>
<h2>Support</h2>
<p>If you encounter issues:</p>
<ul>
<li>
<p>Review the <a href="https://github.com/OR-6/OpenVault/wiki">Documentation</a></p>
</li>
<li>
<p>Search <a href="https://github.com/OR-6/OpenVault/issues">Existing Issues</a></p>
</li>
<li>
<p>Open a <a href="https://github.com/OR-6/OpenVault/issues/new">New Issue</a></p>
</li>
</ul>
<hr>
<h2>License</h2>
<p>OpenVault is released under the <a href="https://opensource.org/licenses/MIT">MIT License</a>.<br>
See the <a href="https://github.com/OR-6/OpenVault/blob/main/LICENSE">LICENSE</a> file for details.</p>
<hr>
<p><em>Last updated: August 10, 2025</em></p>
<pre><code>
---

I kept it **formal and clean**, and linked to your other wiki pages (Security, Contributing) in a way GitHub Wiki will render correctly.  

If you want, I can now also make **separate wiki pages** for:
- **Installation**
- **Security**
- **Usage**
- **Configuration**

…so that your GitHub Wiki has multiple interlinked pages instead of one long one. That makes it more professional and navigable.  

Do you want me to prepare those extra wiki pages as well?
</code></pre></body></html><!--EndFragment-->
</body>
</html>Here’s a **GitHub Wiki** page draft for `OpenVault` that’s formal, professional, and ready for direct use in a repo’s wiki.
This is formatted for GitHub Markdown and uses headings, tables, and links properly.

---

````markdown
# OpenVault – Overview

**OpenVault** is an open-source password manager, two-factor authentication (2FA) generator, secure file locker, and encrypted notes application built with Python.  
It is designed for users who require a **secure, local-first, and zero-knowledge** solution for managing sensitive information.

---

## Features

### Core Modules
- **Password Manager** – Organize and securely store credentials with category support
- **Two-Factor Authentication (2FA)** – Generate TOTP codes with QR code import (image or webcam)
- **Secure File Locker** – Encrypt and store files of any size and type locally
- **Encrypted Notes** – Create and manage private text notes

### Security
- **Encryption** – Fernet (AES-128-CBC with HMAC-SHA256 authentication)
- **Key Derivation** – PBKDF2 with SHA-256, salted, and multiple iterations
- **Zero-Knowledge** – No remote storage; all encryption/decryption is local
- **Clipboard Management** – Automatic clearing of copied credentials
- **Session Locking** – Vault auto-locks after inactivity

### User Interface
- Rich CLI with styled menus, colored output, and status messages
- Guided first-time setup wizard
- Progress indicators for long-running encryption/decryption

---

## Installation

### Requirements
- **Python**: 3.8 or higher  
- **Pip**: Installed and available in your PATH

### From Source
```bash
git clone https://github.com/OR-6/OpenVault.git
cd OpenVault
pip install -r requirements.txt
python main.py
````

### Dependencies

| Package         | Purpose                            |
| --------------- | ---------------------------------- |
| cryptography    | Encryption and key handling        |
| pyotp           | Time-based one-time password codes |
| qrcode          | QR code generation                 |
| rich            | Styled terminal interface          |
| pillow          | Image processing for QR decoding   |
| opencv-python\* | Webcam QR scanning (optional)      |
| pyzbar\*        | QR code decoding (optional)        |

---

## Usage Guide

### 1. First Launch

When run for the first time:

* You will be prompted to create a **master password**.
* The vault will be initialized and encrypted.

### 2. Password Manager

* **Add Password**: Store credentials with optional category.
* **View Passwords**: Search, filter, copy, or edit entries.
* **Generate Passwords**: Create secure random passwords.

### 3. Two-Factor Authentication

* Import 2FA from a QR code (image or webcam) or enter manually.
* Automatically detects:

  * Algorithm (SHA1, SHA256, SHA512)
  * Digits (6 or 8)
  * Period
* Real-time countdown for current OTP.

### 4. Secure File Locker

* Encrypt files of any type.
* Organized by metadata.
* Option to decrypt and open files immediately.

### 5. Secure Notes

* Create private text notes.
* Organize into categories.
* Search by keyword.

---

## File Structure

OpenVault stores files in the following locations:

**Linux/macOS**

```
~/.config/openvault/
```

**Windows**

```
%APPDATA%\openvault\
```

### Main Components:

* `vault.enc` – Encrypted vault database
* `config.json` – App settings
* `locker/` – Encrypted file storage

---

## Security Model

### Cryptographic Details

| Function             | Algorithm/Method                                 |
| -------------------- | ------------------------------------------------ |
| Symmetric Encryption | AES-128-CBC (via Fernet)                         |
| Authentication       | HMAC-SHA256                                      |
| Key Derivation       | PBKDF2 with SHA-256, salted, 100,000+ iterations |
| Randomness           | OS-provided cryptographically secure RNG         |

**Zero-Knowledge**: All cryptographic operations occur locally.
**Local Storage Only**: No cloud sync or remote data transfer.

For detailed threat model and security practices, see:
[[Security Policy](https://github.com/OR-6/OpenVault/wiki/Security)](https://github.com/OR-6/OpenVault/wiki/Security)

---

## Contributing

We welcome contributions:

1. Fork the repository
2. Create a feature branch
3. Submit a pull request with clear descriptions
4. Ensure all tests pass before submission

For details, see: [[Contributing Guidelines](https://github.com/OR-6/OpenVault/wiki/Contributing)](https://github.com/OR-6/OpenVault/wiki/Contributing)

---

## Support

If you encounter issues:

* Review the [[Documentation](https://github.com/OR-6/OpenVault/wiki)](https://github.com/OR-6/OpenVault/wiki)
* Search [[Existing Issues](https://github.com/OR-6/OpenVault/issues)](https://github.com/OR-6/OpenVault/issues)
* Open a [[New Issue](https://github.com/OR-6/OpenVault/issues/new)](https://github.com/OR-6/OpenVault/issues/new)

---

## License

OpenVault is released under the [[MIT License](https://opensource.org/licenses/MIT)](https://opensource.org/licenses/MIT).
See the [[LICENSE](https://github.com/OR-6/OpenVault/blob/main/LICENSE)](https://github.com/OR-6/OpenVault/blob/main/LICENSE) file for details.

---

*Last updated: August 10, 2025*

```

---

I kept it **formal and clean**, and linked to your other wiki pages (Security, Contributing) in a way GitHub Wiki will render correctly.  

If you want, I can now also make **separate wiki pages** for:
- **Installation**
- **Security**
- **Usage**
- **Configuration**

…so that your GitHub Wiki has multiple interlinked pages instead of one long one. That makes it more professional and navigable.  

Do you want me to prepare those extra wiki pages as well?
```