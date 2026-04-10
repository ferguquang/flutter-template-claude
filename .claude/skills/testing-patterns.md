# Skill: Testing Patterns

## Setup
- Package: `mocktail` (not mockito)
- Pattern: Arrange → Act → Assert
- Structure: mirrors `lib/` inside `test/`

## Unit Test (Repository)
```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';

class MockRemoteDataSource extends Mock implements UserRemoteDataSource {}

void main() {
  late UserRepositoryImpl repo;
  late MockRemoteDataSource mockRemote;

  setUp(() {
    mockRemote = MockRemoteDataSource();
    repo = UserRepositoryImpl(mockRemote);
  });

  group('getAll', () {
    test('returns list of entities on success', () async {
      when(() => mockRemote.getAll())
          .thenAnswer((_) async => [UserDto(id: '1', name: 'A')]);

      final result = await repo.getAll();

      expect(result, isA<List<UserEntity>>());
      expect(result.length, 1);
      verify(() => mockRemote.getAll()).called(1);
    });

    test('throws AppException on failure', () async {
      when(() => mockRemote.getAll()).thenThrow(const AppException.network());

      expect(() => repo.getAll(), throwsA(isA<NetworkException>()));
    });
  });
}
```

## Widget Test
```dart
void main() {
  testWidgets('shows loading then data', (tester) async {
    await tester.pumpWidget(
      ProviderScope(
        overrides: [
          userListProvider.overrideWith((_) async => [testUser]),
        ],
        child: const MaterialApp(home: UserListScreen()),
      ),
    );

    // Loading state
    expect(find.byType(CircularProgressIndicator), findsOneWidget);

    // Wait for async
    await tester.pumpAndSettle();

    // Data state
    expect(find.text('Test User'), findsOneWidget);
  });
}
```

## Provider Test
```dart
void main() {
  test('notifier adds item to state', () {
    final container = ProviderContainer();
    addTearDown(container.dispose);

    final notifier = container.read(cartNotifierProvider.notifier);
    notifier.add(CartItem(id: '1', name: 'Item'));

    final state = container.read(cartNotifierProvider);
    expect(state.length, 1);
  });
}
```

## Checklist Per Test File
- [ ] Happy path
- [ ] Error / exception cases
- [ ] Edge cases (empty, null, boundary values)
- [ ] Verify mock interactions (`verify`, `verifyNever`)
- [ ] `setUp` / `tearDown` for shared state
