# 14 API & Service Catalog

## 1. ReceiptService API
- **`generateReceipt(List<LaundryItem> items, HouseholdMember member)`**: Formats a text summary of items, quantities, and pricing for sharing via WhatsApp or system share sheet (`share_plus`).
- **`exportEncryptedBackup(String password)`**: Serializes app state to JSON, encrypts payload via AES-256-CBC, and exports to local storage.
- **`importEncryptedBackup(File file, String password)`**: Validates PBKDF2 password hash, decrypts payload, and restores SQLite database state with pre-restore safety snapshot.
