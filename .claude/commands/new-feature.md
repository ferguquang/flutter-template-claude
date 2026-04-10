Create a new feature module named "$ARGUMENTS" following Clean Architecture.

## Steps

1. Create the full folder structure:
```
lib/features/$ARGUMENTS/
├── data/
│   ├── datasources/
│   │   ├── ${ARGUMENTS}_remote_datasource.dart
│   │   └── ${ARGUMENTS}_local_datasource.dart
│   ├── models/
│   │   └── ${ARGUMENTS}_dto.dart
│   └── repositories/
│       └── ${ARGUMENTS}_repository_impl.dart
├── domain/
│   ├── entities/
│   │   └── ${ARGUMENTS}_entity.dart
│   ├── repositories/
│   │   └── ${ARGUMENTS}_repository.dart
│   └── usecases/
│       └── get_${ARGUMENTS}.dart
└── presentation/
    ├── providers/
    │   └── ${ARGUMENTS}_provider.dart
    ├── screens/
    │   └── ${ARGUMENTS}_screen.dart
    └── widgets/
```

2. **Entity** (domain): Use `@freezed` with `const factory`. Pure Dart only.
3. **DTO** (data/models): Use `@JsonSerializable()`. Include `fromJson`, `toJson`, and `toEntity()` mapper.
4. **Repository interface** (domain): Abstract class with CRUD methods returning `Future`.
5. **Repository impl** (data): Implements the interface. Catches exceptions → throws `AppException`.
6. **Remote datasource** (data): Takes `Dio`, makes HTTP calls, returns DTOs.
7. **Provider** (presentation): Use `@riverpod` class-based notifier. Watches repository provider.
8. **Screen** (presentation): `ConsumerWidget` with `AsyncValue.when()` pattern for loading/error/data.
9. Add a route constant in `lib/routing/routes.dart`.
10. Add a `GoRoute` entry in `lib/routing/router.dart`.
11. Create test stubs:
    - `test/unit/features/$ARGUMENTS/data/repositories/${ARGUMENTS}_repository_impl_test.dart`
    - `test/widget/features/$ARGUMENTS/presentation/screens/${ARGUMENTS}_screen_test.dart`

Follow all conventions from CLAUDE.md. Use existing `AppException`, `AppColors`, `AppSizes` from `core/`.
