# 06 Ecosystem Inventory — Directory & Module Structure

```text
/laundry-logger
├── lib/
│   ├── core/               # Database helpers, encryption, secure storage, themes
│   ├── domain/             # Entities, repository contracts, use cases
│   ├── data/               # SQLite datasources, models, repository implementations
│   └── presentation/       # BLoCs, screens, widgets, navigation
├── test/                   # Unit and widget test suites
├── integration_test/       # E2E integration test suite (app_e2e_test.dart)
├── docs/                   # Architecture, database schema, security specs
└── technical_documentation_engineering/ # Diátaxis & synchronization framework
```
