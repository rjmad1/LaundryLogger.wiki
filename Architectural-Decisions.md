# 07 Architectural Decisions (ADRs)

## ADR-001: SQLite with Write-Ahead Logging (WAL) Mode
- **Context**: Mobile app requires high-performance offline reads and writes without locking the main thread.
- **Decision**: Adopt SQLite with WAL mode enabled (`PRAGMA journal_mode=WAL;`).
- **Consequences**: Enables concurrent readers and writers, significantly improving UI smoothness.

## ADR-002: PBKDF2 and AES-256 for Encrypted Backups
- **Context**: Users require privacy and secure export of household financial and laundry activity logs.
- **Decision**: Use PBKDF2/HMAC for PIN verification and AES-256-CBC with randomized IV for backup file encryption.
