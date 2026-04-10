# Skill: Riverpod Patterns

## Provider Types

### Read-only (function-based)
```dart
@riverpod
Future<List<User>> userList(Ref ref) async {
  final repo = ref.watch(userRepositoryProvider);
  return repo.getAll();
}
```

### Mutable state (class-based Notifier)
```dart
@riverpod
class CartNotifier extends _$CartNotifier {
  @override
  List<CartItem> build() => [];

  void add(CartItem item) => state = [...state, item];
  void remove(String id) => state = state.where((e) => e.id != id).toList();
}
```

### Parameterized (family)
```dart
@riverpod
Future<User> userById(Ref ref, String id) async {
  return ref.watch(userRepositoryProvider).getById(id);
}
// Usage: ref.watch(userByIdProvider('abc'))
```

### Keep-alive (never auto-disposed)
```dart
@Riverpod(keepAlive: true)
AuthService authService(Ref ref) => AuthService(ref.watch(dioProvider));
```

## UI Consumption Rules

| Context          | Use            | Why                           |
| ---------------- | -------------- | ----------------------------- |
| Inside `build()` | `ref.watch()`  | Reactive — rebuilds on change |
| In callbacks     | `ref.read()`   | One-shot — no rebuild         |
| Side effects     | `ref.listen()` | Snackbar, navigate, log       |
| Force refresh    | `ref.invalidate()` | Refetch data              |

## AsyncValue Pattern (ALWAYS use in UI)
```dart
final asyncData = ref.watch(someAsyncProvider);
return asyncData.when(
  loading: () => const AppLoadingIndicator(),
  error: (err, _) => AppErrorWidget(
    message: err.toString(),
    onRetry: () => ref.invalidate(someAsyncProvider),
  ),
  data: (data) => DataWidget(data: data),
);
```

## Anti-patterns (NEVER do)
- ❌ `ref.watch()` inside `onPressed` or any callback
- ❌ `ref.watch()` inside `if` / `switch` (conditional watch)
- ❌ Accessing `ref` after widget disposal
- ❌ Manual `StateProvider` / `StateNotifierProvider` — use codegen `@riverpod`
