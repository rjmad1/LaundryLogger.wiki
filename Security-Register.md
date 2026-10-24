# 18 Security & Compliance Register

- **Authentication**: PBKDF2-HMAC-SHA256 with 10,000 iterations and random salt.
- **Data Encryption**: AES-256 in CBC mode with PKCS7 padding for encrypted backup exports.
- **Data Leakage Prevention**: Zero sensitive credentials or plaintext passwords logged or committed to version control.
