Refactor "$ARGUMENTS".

## Steps

1. Read the target file(s) thoroughly.

2. Identify issues:
   - **God class** (>300 lines, too many responsibilities) → split into focused classes
   - **Fat widget** (build() >60 lines) → extract sub-widgets
   - **Business logic in widget** → move to provider/use case
   - **Duplicated code** → extract to shared util/widget/extension
   - **Wrong layer** (e.g., API call in widget) → move to correct architecture layer
   - **Missing error handling** → add try-catch + AppException
   - **Hardcoded values** → extract to constants

3. Apply refactoring:
   - Preserve all existing functionality (no behavior changes)
   - Keep public API stable when possible
   - Update imports in all files that reference changed code
   - Follow naming conventions from CLAUDE.md

4. After refactoring:
   - Run `dart analyze` — must pass with zero errors
   - Run `flutter test` — all existing tests must still pass
   - If tests fail, fix the tests to match the refactored structure (not the other way around, unless the test was testing implementation detail)

5. Report what changed and why.
