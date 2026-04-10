# Architecture

## Clean Architecture Layers

```
┌─────────────────────────────────┐
│      Presentation Layer         │
│  Screens · Widgets · Providers  │
│  (Flutter + Riverpod)           │
├─────────────────────────────────┤
│        Domain Layer             │
│  Entities · Repo Interfaces     │
│  Use Cases                      │
│  (Pure Dart — zero dependencies)│
├─────────────────────────────────┤
│         Data Layer              │
│  Repo Impls · DataSources · DTOs│
│  (Dio, SharedPrefs, Hive, etc.) │
└─────────────────────────────────┘
```

## Data Flow

```
User taps button
  → Widget calls ref.read(notifier).doAction()
    → Notifier calls repository method
      → Repository calls data source
        → DataSource hits API / DB
        → Returns DTO
      → Repository maps DTO → Entity
    → Notifier updates state
  → Widget rebuilds via ref.watch()
```

## Feature Folder

Every feature is a vertical slice containing all three layers:

```
features/auth/
├── data/           # HOW we get data
├── domain/         # WHAT the data is
└── presentation/   # HOW we show data
```

## Dependency Injection

All DI is done through Riverpod providers:

```dart
// data source provider
@riverpod
UserRemoteDataSource userRemoteDataSource(Ref ref) =>
    UserRemoteDataSource(ref.watch(dioProvider));

// repository provider
@riverpod
UserRepository userRepository(Ref ref) =>
    UserRepositoryImpl(ref.watch(userRemoteDataSourceProvider));

// feature provider (consumes repository)
@riverpod
Future<List<UserEntity>> userList(Ref ref) =>
    ref.watch(userRepositoryProvider).getAll();
```

No service locator (get_it) needed — Riverpod handles everything.

## When to Create a Use Case

Use cases are **optional**. Create one when:
- Business logic involves multiple repositories
- Logic is reused across multiple providers
- Complex validation or transformation before/after repo call

Skip when the provider simply delegates to a single repo method.
