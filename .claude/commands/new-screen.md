Create a new screen named "$ARGUMENTS".

## Steps

1. Determine which feature this screen belongs to. If unclear, ask.
2. Create `lib/features/<feature>/presentation/screens/${ARGUMENTS}_screen.dart`.
3. Use this template:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

class ${PascalCase}Screen extends ConsumerWidget {
  const ${PascalCase}Screen({super.key});

  static const routePath = '/${ARGUMENTS}';

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final theme = Theme.of(context);

    return Scaffold(
      appBar: AppBar(
        title: const Text('${Title}'),
      ),
      body: // TODO: implement body
    );
  }
}
```

4. Add route constant in `lib/routing/routes.dart`.
5. Add `GoRoute` in `lib/routing/router.dart`.
6. If the screen needs data, create a provider in the same feature's `providers/` folder.
7. Handle loading/error states with `AsyncValue.when()` if async data is involved.
8. Create a widget test stub at `test/widget/features/<feature>/presentation/screens/${ARGUMENTS}_screen_test.dart`.

Follow all naming and style conventions from CLAUDE.md.
