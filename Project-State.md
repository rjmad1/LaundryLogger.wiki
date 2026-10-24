# 00 Project State — LaundryLogger Production Architecture

## 1. Executive Status
- **Project Name**: LaundryLogger (Offline-First Household Laundry Tracking & Cost Management Mobile App)
- **Architecture Style**: Clean Architecture (Domain, Data, Presentation layers) combined with reactive BLoC state management.
- **Build & Test Health**: 100% passing across unit, widget, and integration test suites (`flutter test`, `flutter test integration_test/app_e2e_test.dart`).
- **Data Persistence**: SQLite v2 with Write-Ahead Logging (WAL) enabled, custom migration engine, and AES-256 encrypted backup export.
- **Security & Privacy**: PBKDF2/HMAC PIN hashing with hardware-backed secure storage (`flutter_secure_storage`).

## 2. Active Implementation Metrics
- **Core Modules**: `lib/features/laundry/`, `lib/core/database/`, `lib/core/encryption/`, `lib/core/services/`.
- **State Machine**: Hand-off lifecycle states (`sent` → `inProgress` → `returned` / `cancelled`).
- **Documentation Status**: Fully synchronized to Diátaxis and Universal Documentation standards, deployed to GitHub Wiki.
