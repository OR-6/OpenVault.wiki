# OpenVault – Project Wiki

## Overview
OpenVault is a secure, open-source password manager, 2FA (Two-Factor Authentication) generator, encrypted notes application, and secure file locker built with Python.  
It is designed to provide enterprise-grade security for personal use, while maintaining an intuitive, terminal-based interface.

OpenVault follows a zero-knowledge architecture: all encryption and decryption occur locally on the user’s device, ensuring that sensitive data never leaves the system.

---

## Features

### Password Manager
- Store, organize, and secure password entries with custom categories.
- Add, view, edit, and delete entries with ease.
- Integrated secure password generator with configurable complexity.
- Clipboard auto-clear functionality for sensitive data.
- Category-based organization and quick search/filtering.

### Two-Factor Authentication (2FA)
- TOTP generation compliant with RFC 6238.
- QR code import via:
  - Webcam scanning (optional dependency)
  - Image file decoding
  - Manual secret key entry
- Automatic detection of algorithm, code length, and period from otpauth URIs.
- Real-time countdown timer with live code updates.
- Option to export backup QR codes.

### Secure File Locker
- Encrypt and store files of any type and size.
- Organized storage with metadata tracking.
- Decrypt files to a chosen location with the option to open immediately.
- Secure deletion of temporary files.
- Compatible with nested folder structures.

### Encrypted Notes
- Create and manage encrypted text notes.
- Organize by category.
- Full search capabilities across notes.
- Edit and delete existing entries.

---

## Security Architecture

### Encryption Standards
- **Fernet (AES-128-CBC + HMAC-SHA256)**: Used for encrypting vault data and files.
- **Key Derivation**: PBKDF2 with SHA-256, a unique salt, and configurable iterations.
- **Random Number Generation**: OS-provided cryptographically secure random numbers.

### Zero-Knowledge Design
- No data is sent to external servers.
- All encryption/decryption happens locally.
- Master password is never stored in plaintext.

### Additional Security Measures
- Automatic clipboard clearing after a configurable timeout (default: 15 seconds).
- Secure temporary file handling with automatic cleanup.
- Vault automatically locks after inactivity.

---

## Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### From Source
```bash
git clone https://github.com/OR-6/OpenVault.git
cd OpenVault
pip install -r requirements.txt
python main.py
```

### Required Dependencies

* `cryptography` – Encryption and cryptographic operations
* `pyotp` – Time-based one-time password generation
* `qrcode[pil]` – QR code generation and handling
* `rich` – Terminal user interface
* `pillow` – Image processing for QR code decoding

### Optional Dependencies

* `opencv-python` – Webcam QR code scanning
* `pyzbar` – QR code decoding

---

## Configuration

OpenVault automatically creates its configuration and storage directories based on your operating system:

* **Linux/macOS**: `~/.config/openvault/`
* **Windows**: `%APPDATA%\openvault\`

Vault structure:

* `vault.enc` – Encrypted vault database
* `config.json` – Application configuration
* `locker/` – Directory for encrypted files

---

## Usage

Upon first run:

1. You will be prompted to set a master password.
2. A vault file will be created and encrypted using your master password.
3. Use the menu system to add passwords, 2FA entries, notes, or encrypted files.

### Main Menu Options

1. **Password Manager**
2. **2FA Authenticator**
3. **Secure File Locker**
4. **Secure Notes**
5. **About**
6. **Lock Vault**
7. **Exit**

### Example Flows

* **Adding a Password**: `Password Manager → Add Password`
* **Viewing a 2FA Code**: `2FA Authenticator → View 2FA`
* **Encrypting a File**: `Secure File Locker → Upload File`
* **Creating a Note**: `Secure Notes → Add Note`

---

## Contributing

We welcome contributions to OpenVault.
To get started:

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature-name
   ```
3. Implement changes and add tests.
4. Ensure all tests pass:

   ```bash
   python -m pytest
   ```
5. Submit a pull request.

---

## Reporting Issues & Security Vulnerabilities

### Bugs

* Report via GitHub Issues, including:

  * Python version
  * Operating system
  * Steps to reproduce
  * Expected vs actual behavior

### Security Vulnerabilities

* Create a private security advisory on GitHub or use the alternative contact method in `SECURITY.md`.
* Follow responsible disclosure guidelines.

---

## Known Issues

* File upload dialog may not open on systems without GUI support.
* QR code scanning via webcam may not work on systems with restricted camera access.
* Some antivirus programs may flag encrypted vault files as suspicious (false positives).

---

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/OR-6/OpenVault/blob/main/LICENSE) file for details.

---

## Disclaimer

While OpenVault uses strong encryption and security best practices, no software can guarantee complete security. Users are encouraged to:

* Use strong, unique passwords.
* Keep their vault backups secure.
* Stay updated with the latest release.

---

**Last Updated:** August 10, 2025

