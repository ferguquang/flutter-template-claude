Write tests for "$ARGUMENTS".

## Steps

1. Read the target file/feature to understand what needs testing.

2. Determine test type:
   - Repository / UseCase / Service / Util → **Unit test** in `test/unit/`
   - Screen / Page → **Widget test** in `test/widget/`
   - User flow → **Integration test** in `test/integration/`

3. Mirror the `lib/` path structure inside `test/`:
   - `lib/features/auth/data/repositories/auth_repository_impl.dart`
   - → `test/unit/features/auth/data/repositories/auth_repository_impl_test.dart`

4. Use **mocktail** for mocking:
```dart
import 'package:mocktail/mocktail.dart';

class MockUserRepository extends Mock implements UserRepository {}
```

5. Structure every test as **Arrange → Act → Assert**:
```dart
test('should return user when getById succeeds', () async {
  // Arrange
  when(() => mockRepo.getById('1')).thenAnswer((_) async => testUser);

  // Act
  final result = await usecase.execute('1');

  // Assert
  expect(result, equals(testUser));
  verify(() => mockRepo.getById('1')).called(1);
});
```

6. Always test:
   - ✅ Happy path (success case)
   - ✅ Error/failure cases (throws AppException)
   - ✅ Edge cases (empty list, null fields, invalid input)
   - ✅ Boundary conditions

7. For **widget tests** with Riverpod:
```dart
await tester.pumpWidget(
  ProviderScope(
    overrides: [
      someProvider.overrideWith((_) => mockValue),
    ],
    child: const MaterialApp(home: TargetScreen()),
  ),
);
```

8. For **provider tests**:
```dart
final container = ProviderContainer(
  overrides: [
    repositoryProvider.overrideWithValue(mockRepo),
  ],
);
addTearDown(container.dispose);
```

9. Run `flutter test <path_to_test_file>` to verify tests pass.
