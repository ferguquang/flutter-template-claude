# CLAUDE.md

## Project

- **Name**: {{PROJECT_NAME}}
- **Type**: Flutter mobile app (iOS + Android + Web)
- **Flutter SDK**: >=3.22.0 | Dart SDK: >=3.5.0
- **State Management**: Riverpod 2.x (code-gen)
- **Architecture**: Feature-first Clean Architecture
- **Navigation**: GoRouter

## Commands

```bash
# Dev
flutter run                                              # Run debug
flutter run -d chrome                                    # Run web
flutter run --dart-define=API_BASE_URL=http://localhost:8080  # Custom env

# Build
flutter build apk --release
flutter build ios --release
flutter build web --release

# Test
flutter test                                             # All tests
flutter test test/unit/                                  # Unit only
flutter test test/widget/                                # Widget only
flutter test --coverage && genhtml coverage/lcov.info -o coverage/html

# Codegen (run after changing models/providers)
dart run build_runner build --delete-conflicting-outputs

# Lint
dart analyze
dart format . --line-length=100
```

## Architecture

```
lib/
├── main.dart                         # Entry point, ProviderScope
├── app.dart                          # MaterialApp.router config
├── core/
│   ├── constants/                    # AppColors, AppSizes, AppStrings
│   ├── theme/                        # ThemeData (light/dark)
│   ├── extensions/                   # Extension on BuildContext, String, etc.
│   ├── utils/                        # Validators, helpers, AppException
│   └── services/                     # DI, ApiClient(Dio), storage, logger
├── features/
│   └── <name>/
│       ├── data/
│       │   ├── datasources/          # Remote + Local data sources
│       │   ├── models/               # DTOs (json_serializable)
│       │   └── repositories/         # Repository implementations
│       ├── domain/
│       │   ├── entities/             # Pure Dart / Freezed classes
│       │   ├── repositories/         # Abstract interfaces
│       │   └── usecases/             # Single-responsibility use cases
│       └── presentation/
│           ├── providers/            # Riverpod providers (@riverpod)
│           ├── screens/              # Full-page widgets
│           └── widgets/              # Feature-specific widgets
├── shared/
│   ├── widgets/                      # Cross-feature reusable widgets
│   ├── models/                       # Shared data models
│   └── providers/                    # Shared providers
└── routing/
    ├── router.dart                   # GoRouter config
    └── routes.dart                   # Route path constants
```

### Layer rules
- `domain/` = Pure Dart only. ZERO Flutter imports. ZERO package imports.
- `data/` = Implements domain interfaces. Handles IO, serialization, caching.
- `presentation/` = Flutter + Riverpod. Never directly access data sources.
- Dependency: presentation → domain ← data (inward only).

## Naming

| Thing              | Convention          | Example                         |
| ------------------ | ------------------- | ------------------------------- |
| Files              | `snake_case.dart`   | `user_profile_screen.dart`      |
| Classes            | `PascalCase`        | `UserProfileScreen`             |
| Variables/funcs    | `camelCase`         | `getUserById()`                 |
| Constants          | `camelCase`         | `defaultPadding`                |
| Providers          | suffix `Provider`   | `userListProvider`              |
| Screens            | suffix `Screen`     | `HomeScreen`                    |
| Entities           | no suffix           | `User`, `Product`               |
| DTOs               | suffix `Dto`        | `UserDto`                       |
| Repos (abstract)   | suffix `Repository` | `UserRepository`                |
| Repos (impl)       | suffix `RepositoryImpl` | `UserRepositoryImpl`        |

## Code Rules

### General
- `const` everything possible — constructors, variables, widget subtrees
- `final` over `var` when value won't mutate
- Never use `dynamic` — always explicit types
- Never use `print()` — use `debugPrint()` or logger
- No hardcoded strings — use `AppStrings` or l10n
- Line length: 100
- Trailing commas on all multi-line argument lists

### Widgets
- Prefer `ConsumerWidget` over `StatefulWidget`
- Extract to separate widget when `build()` > 60 lines
- Always: `const WidgetName({super.key})`
- Handle all async states: `.when(data:, loading:, error:)`

### Riverpod
- Use `@riverpod` annotation (code-gen), not manual providers
- `ref.watch()` in `build()` only
- `ref.read()` in callbacks only
- `ref.listen()` for side-effects (snackbar, navigation)
- Never `ref.watch()` inside conditionals

### Error Handling
- Repositories return typed exceptions via `AppException` sealed class
- Never silently swallow exceptions
- Always show user-friendly message + retry option in UI

### Testing
- Mirror `lib/` structure in `test/`
- Use `mocktail` for mocking
- Arrange → Act → Assert pattern
- Minimum: test every repository, every use case, every notifier

## Don'ts (Claude Code must avoid)

- ❌ Don't generate `*.g.dart` or `*.freezed.dart` content — those are auto-generated
- ❌ Don't use `setState` when Riverpod handles the state
- ❌ Don't put business logic inside widgets
- ❌ Don't import `data/` layer from `domain/` layer
- ❌ Don't create God-classes — one class = one responsibility
- ❌ Don't skip error handling on async operations
- ❌ Don't use `Color(0xFF...)` inline — define in `AppColors`
- ❌ Don't use magic numbers — define in `AppSizes`
