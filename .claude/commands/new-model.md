Create a data model named "$ARGUMENTS".

## Steps

1. Ask what fields this model needs if not specified.

2. Create the **Entity** (domain layer) with Freezed:
   - Path: `lib/features/<feature>/domain/entities/${ARGUMENTS}_entity.dart`
   - Use `@freezed` annotation
   - Pure Dart only — no Flutter or package imports
   - Include `part '${ARGUMENTS}_entity.freezed.dart';`

```dart
import 'package:freezed_annotation/freezed_annotation.dart';
part '${ARGUMENTS}_entity.freezed.dart';

@freezed
class ${PascalCase}Entity with _$${PascalCase}Entity {
  const factory ${PascalCase}Entity({
    required String id,
    // ... fields
  }) = _${PascalCase}Entity;
}
```

3. Create the **DTO** (data layer) with JsonSerializable:
   - Path: `lib/features/<feature>/data/models/${ARGUMENTS}_dto.dart`
   - Include `part '${ARGUMENTS}_dto.g.dart';`
   - Add `toEntity()` method that maps DTO → Entity
   - Add `fromEntity()` factory if needed (for create/update flows)
   - Use `@JsonKey(name: 'snake_case')` for API field name mapping

```dart
import 'package:json_annotation/json_annotation.dart';
import '../../domain/entities/${ARGUMENTS}_entity.dart';
part '${ARGUMENTS}_dto.g.dart';

@JsonSerializable()
class ${PascalCase}Dto {
  final String id;
  // ... fields with @JsonKey if needed

  const ${PascalCase}Dto({required this.id});

  factory ${PascalCase}Dto.fromJson(Map<String, dynamic> json) =>
      _$${PascalCase}DtoFromJson(json);

  Map<String, dynamic> toJson() => _$${PascalCase}DtoToJson(this);

  ${PascalCase}Entity toEntity() => ${PascalCase}Entity(id: id);
}
```

4. Do NOT generate `.g.dart` or `.freezed.dart` files. Remind the user to run:
   ```bash
   dart run build_runner build --delete-conflicting-outputs
   ```

5. Add unit test for DTO serialization at `test/unit/features/<feature>/data/models/${ARGUMENTS}_dto_test.dart`.
