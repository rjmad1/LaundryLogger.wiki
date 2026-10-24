# 03 Project Memory — Lessons Learned & Implementation Patterns

## 1. Architectural Decisions & Pitfalls Avoided
- **Offline-First Persistence**: Direct SQLite integration via `sqflite` with WAL mode enabled prevents data loss during intermittent connectivity or abrupt app termination.
- **Optimistic UI Updates**: Immediate state feedback combined with automatic background rollback prevents perceived UI latency during batch operations.
- **Secure Key Storage**: Never store raw PINs or backup passwords; always derive keys via PBKDF2 with salted HMAC hashes stored in platform keychain/secure storage.
