# 02 Engineering Knowledge — Clean Architecture & BLoC Implementation

## 1. Layered Architecture
LaundryLogger strictly enforces Clean Architecture boundaries:
- **Domain Layer (`lib/domain/`)**: Pure Dart entities (`LaundryItem`, `HouseholdMember`), use cases (`GetItemsUseCase`, `ProcessHandOffUseCase`), and repository interfaces.
- **Data Layer (`lib/data/`)**: Concrete repository implementations, SQLite database helpers, local data sources, and JSON backup serializers.
- **Presentation Layer (`lib/presentation/`)**: Flutter widgets, screens, and BLoC / Cubit state management classes (`LaundryBloc`, `SpendSummaryCubit`).

## 2. Dependency Injection & State Management
- **DI Container**: Managed via `get_it` service locator for singleton repository and database instances.
- **Reactive State**: `flutter_bloc` emits immutable state transitions (`LaundryLoading`, `LaundryLoaded`, `LaundryError`), ensuring predictable UI rendering and testability.
