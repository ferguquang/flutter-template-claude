Add an API endpoint for "$ARGUMENTS".

## Steps

1. Parse the argument. Expected format: `<feature> <METHOD> <path>` (e.g., `user GET /users/:id`).
   If format unclear, ask for: feature name, HTTP method, endpoint path, request/response shape.

2. Add method to **Remote DataSource** (`lib/features/<feature>/data/datasources/<feature>_remote_datasource.dart`):
   - Use `Dio` for HTTP calls
   - Return DTO type
   - Wrap in try-catch, map `DioException` → `AppException`

3. Add method to **Repository interface** (`domain/repositories/`) if not exists.

4. Implement in **Repository impl** (`data/repositories/`):
   - Call datasource
   - Map DTO → Entity via `.toEntity()`
   - Handle caching if applicable

5. Create or update **Provider** (`presentation/providers/`):
   - Use `@riverpod` class-based notifier for mutations (POST/PUT/DELETE)
   - Use `@riverpod` function for read-only queries (GET)

6. Pattern for Dio calls:
```dart
Future<EntityType> fetchSomething(String id) async {
  try {
    final response = await _dio.get('/endpoint/$id');
    return SomethingDto.fromJson(response.data).toEntity();
  } on DioException catch (e) {
    throw e.toAppException(); // use the extension or helper
  }
}
```

7. Remind user to run codegen if providers were added:
   ```bash
   dart run build_runner build --delete-conflicting-outputs
   ```
