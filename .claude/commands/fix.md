Fix and clean up the codebase.

## Steps

1. Run analysis:
```bash
dart analyze
```

2. For each issue found:
   - **error** → Must fix. Read the file, understand context, apply fix.
   - **warning** → Should fix. Common ones: unused imports, missing const, missing return types.
   - **info** → Fix if trivial, skip if opinionated.

3. Auto-format:
```bash
dart format . --line-length=100
```

4. Check for common problems:
   - Unused imports → remove them
   - Missing `const` on constructors and widget subtrees → add `const`
   - `var` that could be `final` → change to `final`
   - Missing type annotations on public APIs → add types
   - `print()` statements → replace with `debugPrint()` or remove
   - Hardcoded strings → extract to `AppStrings`
   - Hardcoded colors → extract to `AppColors`
   - Hardcoded numbers → extract to `AppSizes`

5. Run tests to confirm nothing broke:
```bash
flutter test
```

6. Report summary: what was fixed, any remaining issues that need human decision.
