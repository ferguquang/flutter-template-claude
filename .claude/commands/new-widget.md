Create a reusable widget named "$ARGUMENTS".

## Steps

1. Decide scope:
   - Shared across features → `lib/shared/widgets/${ARGUMENTS}.dart`
   - Feature-specific → `lib/features/<feature>/presentation/widgets/${ARGUMENTS}.dart`

2. Use this structure:
   - `const` constructor with `{super.key}`
   - All configurable props as `final` fields with sensible defaults
   - Use `Theme.of(context)` for colors/text styles — never hardcode
   - Add `/// doc comment` explaining what the widget does and when to use it

3. Template:
```dart
import 'package:flutter/material.dart';

/// Brief description of this widget.
///
/// Usage:
/// ```dart
/// ${PascalCase}(
///   // required params
/// )
/// ```
class ${PascalCase} extends StatelessWidget {
  const ${PascalCase}({
    super.key,
    // required and optional params
  });

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);
    // ...
  }
}
```

4. If widget needs state from Riverpod → use `ConsumerWidget`.
5. If widget has complex local-only state (animations, controllers) → use `StatefulWidget`.
6. If build method > 60 lines, extract private sub-widgets or helper methods.
7. Make it responsive: consider `LayoutBuilder` or `MediaQuery` if layout varies by screen size.
8. Add widget test at appropriate path in `test/widget/`.

Follow conventions from CLAUDE.md.
