# 01 Product Knowledge — Vision, Personas & User Journeys

## 1. Product Vision
LaundryLogger replaces informal paper logs and memory-based tracking with a robust, offline-first mobile application designed for households and families to manage clothing items sent to and received from ironing/laundry professionals.

## 2. Core User Personas
- **Household Administrator / Cost Manager**: Tracks monthly spending, category totals, and per-person cost breakdowns.
- **Daily Family Member**: Logs dropped-off items, verifies return status in real time, and uses batch operations ("Mark All Returned").

## 3. Key User Journeys & Workflows
```mermaid
sequenceDiagram
    participant User
    participant UI as Flutter UI (BLoC)
    participant Repo as ItemRepository
    participant DB as SQLite WAL DB

    User->>UI: Add Laundry Item (Shirt, $5)
    UI->>Repo: addItem(ItemEntity)
    Repo->>DB: INSERT INTO items (name, price, status, timestamp)
    DB-->>Repo: Row inserted (id: 104)
    Repo-->>UI: Success (Optimistic Update)
    UI-->>User: Render item in 'Sent' state with Undo option
```
